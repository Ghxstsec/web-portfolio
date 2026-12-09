---
title: "De 12 a 5: ingeniería de detección sobre un agente en C++17"
description: "Cómo bajé de 12 a 5 detecciones en VirusTotal un agente en C++17 para pentests, con una hipótesis por escaneo y builds de referencia byte-reproducibles. Los tres pasos que funcionaron, los dos que no, y por qué un resultado negativo también es un resultado."
date: 2026-12-09
categoria: "Malware Development"
author: "Ghxstsec"
draft: false
type: "post"
---

# De 12 a 5: ingeniería de detección sobre un agente en C++17

Doce de unos setenta motores marcaban mi binario. Eso no importa en malware de laboratorio, pero sí en un pentest: el cliente sube la herramienta a su consola de EDR, la consola pregunta a la nube, la nube contesta `Malicious (high Confidence)` y el ejercicio termina antes de empezar. La campaña nunca fue "pasar VirusTotal" como fin, sino bajar el ruido estático para que el agente no estorbara en un entorno real. Lo interesante no es el número final: es el método.

## Método: una hipótesis por escaneo

La regla que sostiene todo es aburrida: **un paso, un envío**. Si cambias dos cosas y el contador baja, no sabes cuál lo movió, y en la siguiente iteración estás adivinando. Con ~70 motores y veredictos que cambian entre builds, adivinar sale caro.

Lo segundo: el artefacto escaneado tiene que ser siempre el mismo. Mantengo un perfil de build de referencia con las claves de ofuscación de cadenas fijadas, el `TimeDateStamp` del PE congelado y la firma sin timestamp RFC3161. Dos rebuilds seguidos dan el mismo SHA-256; si el hash cambia, el resultado no es comparable y se vuelve a empezar. Eso convierte el escaneo en un experimento y no en una lotería.

Lo tercero: se escanea la referencia, no el deploy. Cada deploy es un hash nuevo con prevalencia cero y no dice nada sobre la forma del código.

Y lo cuarto, el control que ahorró más trabajo: compilé una variante silenciosa y otra deliberadamente ruidosa, con volcado completo en el primer arranque. **Los mismos doce motores en ambas.** Eso descarta el runtime como variable: lo que puntúan estos motores es contenido estático y reputación.

| Paso | Cambio | Tamaño | Motores | Δ |
|---|---|---|---|---|
| Baseline | — | 1 248 256 B | 12 | — |
| C1 | sqlite fuera, DLL del sistema | 673 280 B | 11 | −1 |
| C2 | sin libstdc++ | 613 376 B | 8 | −3 |
| C3 | clang/lld (A/B) | 541 696 B | 9 | +1 |
| C4 | sin CRT de MinGW | 606 208 B | 5 | −3 |
| C5 | Authenticode autofirmado | 608 296 B | 8 | +3 |
| C6 | limpieza final de msvcrt | 603 136 B | 5 | 0 |

## C1 — Fuera sqlite (12 → 11)

El binario llevaba compilada la amalgama de SQLite: unos 467 KB de C con GCC que solo aportaban superficie. Windows 10 y 11 traen `winsqlite3.dll` en la caja, así que resolví sus puntos de entrada en runtime y borré el código del enlace.

Resultado: −574 KB y un motor menos. Los cuatro `Win32:Dh-A [Heur]` seguían ahí, y ese patrón era la pista: es lo que Avast, AVG, Avira y WithSecure le ponen a cualquier binario construido con MinGW/GCC. No te detectan por lo que haces; te detectan por con qué te compilaron.

## C2 — Fuera libstdc++ (11 → 8)

Con `-fno-exceptions` y `-fno-rtti` ya no hay `try`, pero el enlazador seguía metiendo `eh_personality`, `RaiseException`, `RtlUnwindEx`, `__C_specific_handler` y literales de diagnóstico de `std::string`/`std::vector` que delatan un binario de libstdc++ a cualquiera que mire las cadenas.

Tres piezas: `operator new`/`delete` propios respaldados por `malloc` (corta la cadena `new_op` → `eh_alloc` → `unwind-seh`, única fuente de las `Rtl*`), un header forzado con `-include` que reescribe las rutas imposibles de `__throw_*` a un `abort()` local, e instanciaciones explícitas de los miembros de `basic_string` que uso. El último objeto de libstdc++ desaparece del mapa del enlazador.

Tres motores menos y 181 → 166 imports con nombre. Seguían los Dh-A.

## C3 — El eje del compilador (8 → 9, negativo)

Hipótesis: si el veredicto es "compilado con GCC", clang/lld debería romperlo. Mismo código, mismo sysroot, `-fuse-ld=lld`. 541 696 B — el binario más pequeño de la campaña — y **nueve** motores: perdió Kaspersky, ganó Arctic Wolf y Cynet. Los Dh-A, intactos.

Descartado. Y lo incómodo: ya había probado clang antes y el resultado no significaba nada, porque en aquel árbol el 75% del binario era SQLite compilado con GCC. Estaba midiendo sqlite, no el compilador. Un A/B solo es válido cuando la variable que crees mover es la dominante.

## C4 — Sin CRT (8 → 5)

La hipótesis que quedaba era el arranque: los objetos de inicio de MinGW arrastran imports con nombre reconocible (`__set_app_type`, `_initterm`, `__wgetmainargs`, `_fmode`, `calloc`, `exit`, `fprintf`, `signal`, `TlsGetValue`…). Los quité con `-nostartfiles` y un punto de entrada propio.

Se llevó la sección `.tls`, bajó msvcrt de 52 a 37 nombres y **tres de los cuatro Dh-A** cayeron de golpe. De 8 a 5. Nadie había mirado el arranque en toda la campaña.

Destapó además dos bugs latentes que el CRT tapaba:

- **Desbordamiento de pseudo-relocaciones.** Cada uno de los ~380 destructores estáticos resolvía `atexit` contra msvcrt y generaba un thunk más una pseudo-relocación; la lista se salía del parche de 32 bits y el proceso moría al cargar, antes del primer log. La solución fue un `atexit` local vacío: como el proceso termina con `ExitProcess`, ningún destructor corre, la lista queda vacía y la invariante es exacta.
- **Globales sin construir.** Un `std::string` de namespace se quedaba a cero porque ya nadie recorría `.ctors`; la primera asignación desreferenciaba un puntero nulo y el binario salía con código 5 antes del segundo log. Recorrer `[-1][ctors…][NULL]` a mano lo arregló.

Ninguno era un problema de detección: eran el precio de entrar en terreno que el CRT mantenía domado.

## C5 — Firmar (5 → 8, negativo)

Con el CRT fuera, el único Dh-A que quedaba era Avira. Firmar con Authenticode autofirmado parecía el movimiento obvio: en 2026, un ejecutable sin firma es un ejecutable sin editor.

Firmado: 8 de 68. Volvieron Avast, AVG y WithSecure. Pero el set de motores había pasado de 56 a 68 entre escaneos, así que la comparación no probaba nada por sí sola. **Control:** reescané el hash sin firmar que ya tenía. Seguía en 5. La firma no era neutral: era activamente negativa, y con un certificado anónimo sin cadena de confianza tiene sentido — le dices al motor que lo firmó alguien que no conoce nadie, que es peor señal que no firmar. Se queda como opción para el día que haya un OV/EV de verdad.

## C6 — Los últimos imports de msvcrt (5 → 5)

Quedaban tres nombres de la CRT de MinGW: `__iob_func`, `___lc_codepage_func`, `___mb_cur_max_func`. Ninguno venía de mi código, y el diagnóstico salió del mapa del enlazador (`-Wl,-Map`), que dice qué objeto pidió qué símbolo. `__iob_func` tenía dos culpables: un `fputs(..., stdout)` fuera del `#if` de consola y el reportero de errores del objeto de pseudo-relocaciones; fuera el `fputs`, y el relocador pasó a ser mío. Las dos funciones de locale las pide el `wcrtomb` de mingwex dentro de `vsnprintf`, incluso con formatos sin `%lc`; devuelvo las constantes de la C locale, exacto porque `setlocale` no se llama nunca.

msvcrt 37 → 30, imports 149 → 141. Con ellos se fue Avira — la heurística de MinGW en sí — y Cynet. Entraron Bkav Pro y Rising.

## Números finales

| Métrica | Inicio | Final |
|---|---|---|
| Tamaño | 1 248 256 B | 603 136 B (−52%) |
| `.text` | 990 720 B | 475 520 B |
| `.rdata` | 95 232 B | 33 424 B |
| Imports con nombre | 181 | 141 |
| msvcrt | 52 | 30 |
| Motores VT | 12 | 5 |

Las seis importaciones de desenrollado y excepciones (`RaiseException`, `RtlUnwindEx`, `RtlVirtualUnwind`, `RtlLookupFunctionEntry`, `RtlCaptureContext`, `__C_specific_handler`) desaparecieron en C2 y no volvieron. Los imports se contaron con sqlite ya fuera, para que la comparación fuera entre variantes del mismo árbol.

Final: **Elastic, SecureAge, Bkav Pro, Rising, Symantec**. Ninguno es un motor de forma de código: Elastic y Symantec son ML puro, SecureAge y Rising heurísticos de reputación, Bkav un heurístico genérico. La forma del binario está agotada; no queda nada que quitar que mueva un contador.

## Lo que queda, y lo que no

La siguiente capa no es código: prevalencia (el binario no tiene ninguna), whitelisting en los portales de falsos positivos de cada vendor y firma con una cadena OV/EV real. Nada de eso se resuelve compilando distinto.

Y un dato que no sale de VirusTotal: sobre Windows real, con Defender y todas las protecciones activas excepto el envío automático de muestras, el build final no se detecta. Ni al escribir ni al ejecutar. Eso resuelve un veredicto viejo de Defender que llevaba meses sin explicación y que resultó ser un artefacto del arranque del CRT, no del payload.

## Lo que aprendí

**Los resultados negativos son resultados.** Clang (9 vs 8) y la firma autofirmada (8 con control en 5) costaron dos builds y varios escaneos, y ahorraron semanas en una dirección muerta. Un `+3` documentado con su control vale más que un `−1` sin explicación.

**El mapa del enlazador es la herramienta de diagnóstico.** Cada import molesto tiene un objeto dueño y el `-Wl,-Map` lo nombra. Perseguir nombres en la tabla de imports sin el mapa es leer las hojas y adivinar la raíz.

**La reproducibilidad también tiene fugas.** CMake guarda variables en su caché: un `-DTG_TOKEN=...` de una prueba se quedó dentro y acabó horneado en un build "de referencia" que no debía llevarlo. El hash era estable; el contenido no era el esperado. Se arregla con un `-U` explícito para los valores que no deben persistir. Reproducible significa reproducible *y* correcto, y la caché de una herramienta de build es estado oculto como cualquier otro.

Al final el número es lo de menos. Lo que me llevo es el hábito: una hipótesis, un artefacto congelado, un escaneo, un control.