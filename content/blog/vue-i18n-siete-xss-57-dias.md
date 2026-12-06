---
title: "Siete XSS en 57 días: el sanitizer de vue-i18n"
description: "Análisis N-day de sanitizeTranslatedHtml (vue-i18n): 8 advisories en la misma función desde 2025, 7 de ellos en 57 días, y cómo el fix de un XSS en SSR creó otro XSS en cliente. Reproducido con vue-i18n real, SSR y Chromium en 9 versiones distintas."
date: 2026-12-06
categoria: "Análisis N-Day"
author: "Ghxstsec"
draft: false
type: "post"
---

# Siete XSS en 57 días: anatomía de un sanitizer que se rompe cada vez que lo arreglan

Hay una función en vue-i18n que se llama `sanitizeTranslatedHtml`. Su trabajo es que puedas renderizar traducciones como HTML sin comerte un XSS. Entre el 10 de octubre y el 6 de diciembre de 2026 acumuló siete advisories de seguridad, y el último se publicó el mismo día en que se arregló. En total van ocho desde 2025.

Lo interesante no es el número. Lo interesante es el patrón: **cada reescritura del sanitizer produjo el advisory siguiente**, y el fix del 17 de noviembre creó la vulnerabilidad del 6 de diciembre. Eso es lo que voy a desmontar aquí, con la matriz de versiones que lo demuestra.

## TL;DR

- `sanitizeTranslatedHtml` es, literalmente, un parser HTML escrito a mano: tokenizer + un subconjunto del tree builder, con SVG, MathML y integration points.
- 8 advisories en esa función desde julio de 2025. **7 en 57 días** (oct–dic 2026). El paquete suma 10 advisories en esa ventana (7 del sanitizer, 2 del escapado de parámetros, 1 de prototype pollution).
- Los tres casos que reproduje caen exactamente en la versión que dice su advisory: el XSS de `CVE-2026-144408` se arregla en 11.4.19, el de `CVE-2026-144406` en 11.4.22 y el de `GHSA-c5hr-7299-fgvf` en 11.4.26.
- **11.4.19 es inmune al tercero y 11.4.22 no**: la regresión la introdujo el commit que arreglaba el segundo.
- El último (`GHSA-c5hr-7299-fgvf`, high, 7.2) es XSS en cliente con `v-html`, sin necesidad de SSR. Salió el 2026-12-06 a las 15:05 UTC, sin CVE asignado y sin PoC público todavía.
- Fuzzé la última versión con el harness diferencial del propio repo (~100k inputs): **no encontré un cuarto bypass**. Resultado negativo, pero el mismo harness sí caza los tres anteriores en sus versiones.

## El punto de partida: `escapeParameter`

vue-i18n permite que un mensaje de traducción contenga HTML. Para que eso no sea una puerta abierta, existe `escapeParameter` (en la Legacy API, `escapeParameterHtml`). Cuando lo activas, toda traducción pasa por el sanitizer antes de llegar a `v-html` o a un render en servidor.

```js
const i18n = createI18n({
  legacy: false,
  locale: 'en',
  escapeParameter: true,
  messages: {
    en: { hello: 'Hola <b>{name}</b>' }
  }
})
```

El modelo de amenaza no es el usuario escribiendo en un input: es **el mensaje**. Traducciones crowdsourced, un TMS tipo Crowdin o Lokalise, un CMS que alimenta mensajes, un `setLocaleMessage()` que recibe datos de una API. Si el atacante controla el mensaje, el sanitizer es la única barrera que queda entre su string y el DOM.

## Qué promete la documentación

La guía oficial, en la sección de `escapeParameter`, dice literalmente:

> Tags and attributes are read in the same way as the HTML parser of browsers, so that every attribute is checked

> Event handler attributes (`onclick`, `onerror`, etc.) are neutralized

> JavaScript URLs in `href` (and `xlink:href` of SVG), `src`, `action`, `formaction`, and `style` attributes are disabled

Y unas líneas más abajo, en un aviso añadido en noviembre de 2026:

> `escapeParameter` protects HTML messages that you trust from the values passed to them. It does not make messages from untrusted sources safe to render with `v-html`.

O sea: el mantenedor advierte que esto no es una garantía para mensajes no confiables, y a la vez publica advisories para exactamente ese atacante. Ambas cosas son verdad y conviene tenerlas presentes al leer el resto.

## Metodología

Nada de leer código y deducir. Para cada versión que quería comparar instalé el paquete real de npm (`vue-i18n` + `vue@3` + `@vue/server-renderer`), generé una página con `renderToString` donde la traducción se inyecta con `h('small', { innerHTML: i18n.global.t('hello') })`, la serví por `http://127.0.0.1` para tener un origen real y la abrí en Chromium capturando los `dialog`. Si el `alert` salta, el handler corrió; si no, no. Nada de "según parse5 esto debería".

Entorno: Chromium 156.0.8078.129, node v24.22.1, playwright-core 1.65.2, jsdom 31.0.1. Para los chequeos estáticos compilé `packages/shared/src/sanitize.ts` de cada tag con esbuild y ejecuté la función aislada en 9 versiones.

## La línea de tiempo

| Publicado | Advisory | CVE | Fix | Qué rompía |
|---|---|---|---|---|
| 2025-07-16 | GHSA-x8qp-wqqm-57ph | CVE-2025-53892 | 11.1.11 | `escapeParameterHtml` no miraba atributos como `onerror`; aquí nace el sanitizer |
| 2026-10-10 | GHSA-83rm-6c8r-g728 | CVE-2026-118257 | 11.4.14 | `<iframe srcdoc>`: el valor se reparsea como documento anidado |
| 2026-11-01 | GHSA-473g-cvf6-mfxj | — | 11.4.17 | `javascript:` en `xlink:href`, `<animate>` y `<set>` |
| 2026-11-03 | GHSA-jrxq-gc2q-9357 | — | 11.4.18 | `<script>` en el mensaje: inerte con `innerHTML`, vivo en SSR |
| 2026-11-12 | GHSA-7356-3q55-jvxm | CVE-2026-144407 | 11.4.19 | una comilla dentro de un valor sin comillas desincroniza el regex |
| 2026-11-12 | GHSA-9qc3-h48f-7h96 | CVE-2026-144408 | 11.4.19 | valor de atributo sin cerrar: el `javascript:` sobrevive |
| 2026-11-17 | GHSA-4fx6-3h3f-fh66 | — | 11.4.21 | un parámetro de interpolación no-string inyecta markup |
| 2026-11-17 | GHSA-786j-gfwp-vhm5 | CVE-2026-144406 | 11.4.22 | un elemento queda abierto y el resto de la página SSR cambia de namespace |
| 2026-12-06 | GHSA-c5hr-7299-fgvf | (pendiente) | 11.4.26 | el sanitizer borra un `</style>` y el comentario pasa a ser marcado vivo |

Las tres fechas que importan son 11.4.19, 11.4.22 y 11.4.26, porque no son parches: son **reescrituras del parser**. En 11.4.19 se reescribió el tokenizer para leer tags como el navegador. En 11.4.22 se añadió el tree builder (abrir/cerrar elementos, SVG, MathML). En 11.4.26 se corrigió cómo se lee el contenido de SVG y MathML. Cada una arregló lo suyo y movió la frontera del bug.

## Caso 1 — CVE-2026-144408: el atributo que no se cierra

La versión corta: si un mensaje termina con un atributo abierto, el sanitizer no ve el `javascript:` y el navegador sí.

```
<input>  <iframe src="javascript:alert(document.domain)//
<output> <iframe src="javascript:alert(document.domain)//
```

El sanitizer tiene dos pases de atributos y **los dos exigen que la comilla de cierre esté dentro del mensaje**. El pase de comillas necesita el `"` final; el pase de valores sin comillas rechaza cualquier valor que empiece por `"`. Un valor que abre comilla y no la cierra no lo caza ninguno de los dos.

El navegador, en cambio, no se detiene al final del mensaje: sigue tokenizando la página que viene detrás y cierra el valor en la **siguiente** `"` que encuentra en el markup de la aplicación. Ahí el elemento se emite con el `javascript:` del atacante, y el `//` comenta todo lo que se ha tragado. Un `<iframe src="javascript:...">` ejecuta sin interacción del usuario, en el origen de la aplicación.

Hay un detalle que no cuenta el advisory y que me costó un intento fallido: **si la página no tiene ninguna `"` después del mensaje, no pasa nada**. Al llegar a EOF con la comilla abierta, el tokenizer descarta el tag entero (`eof-in-tag parse error`) y el iframe ni siquiera se crea. Mi primera página de prueba no disparaba porque el `footer` de después no tenía atributos; añadirle un `class="site-footer"` fue lo que hizo saltar el `alert`. Es decir: la explotabilidad depende del markup que rodea a la traducción, y eso es exactamente lo que hace difícil razonar sobre esto sin ejecutarlo.

## Caso 2 — CVE-2026-144406: el elemento que queda abierto

Aquí el vector es otro: el mensaje deja un elemento sin cerrar y en SSR el resto de la página se parsea dentro.

```
<input>  © Example<object><svg>
```

Si la traducción se renderiza en un `<footer><small v-html="t('footer')"></small></footer>` y después la página emite su bloque de estado serializado:

```html
<footer><small>© Example<object><svg></small></footer>
<script>window.__STATE__ = {"greeting":"Say &quot;-alert(document.cookie)-&quot; hi"}</script>
```

El `</small>` y el `</footer>` se ignoran mientras `<object>` está abierto. El `<script>` acaba siendo un **SVG script**, y el contenido de un script SVG se parsea como markup: `&quot;` se decodifica a `"` **antes** de ejecutar. Resultado: se cierra el string de JavaScript del estado serializado y el `-alert(document.cookie)-` que había dentro pasa a ser código.

Lo bonito del bug es que la munición no es del atacante: es el propio estado serializado de la aplicación. El atacante solo necesita que su traducción deje abierto el contenedor correcto.

## Caso 3 — GHSA-c5hr-7299-fgvf: el fix que creó el siguiente bug

Este es el caso que me hizo escribir el artículo. Se publicó hoy, no tiene CVE y no hay PoC público (búsqueda de código en GitHub por el identificador: 0 resultados).

El fix de 11.4.22 (el del caso 2) añadió dos reglas nuevas al sanitizer: seguir cómo abren y cierran los elementos como el navegador, y **eliminar los end tags que no cierran nada**. Esas dos reglas, combinadas, producen esto:

```
<input>  <math><annotation-xml encoding="text&sol;html"><style/>a</style><!--</style><img src=x onerror=alert(1)>--></annotation-xml></math>
<output> <math><annotation-xml encoding="text&sol;html"><style/>a<!--</style><img src=x onerror=alert(1)>--></annotation-xml></math>
```

Fíjate en lo que desapareció: el `</style>` de después de la `a`. El sanitizer decidió que ese end tag no cerraba nada y lo borró. El `onerror` sigue ahí, en la salida, tan tranquilo.

### Por qué funciona, paso a paso

1. El sanitizer decide si un `<annotation-xml>` es un *HTML integration point* comparando su `encoding` con `text/html`. Para ello decodifica **solo las referencias numéricas** (`&#x2F;`), no las nombradas. `&sol;` es `/` para el navegador, pero no para el sanitizer. Así que el sanitizer cree que el contenido es MathML y el navegador lo lee como HTML.
2. Dentro de ese contenido, `<style/>` es un elemento cuyo contenido es texto. En el modelo *foreign* del sanitizer, `/>` cierra el elemento, así que no lo apila: solo lee `a` como contenido hasta el siguiente `</style>`.
3. Ese `</style>` no cierra nada en su pila, luego se elimina (regla nueva de 11.4.22).
4. Para el sanitizer, `<!--</style><img src=x onerror=...>-->` es un comentario. Los atributos dentro de un comentario no se revisan. Se copia tal cual.

Y en el navegador, que sí ha entrado en modo HTML: `<style/>` es un `<style>` HTML (el `/>` se ignora), su raw text termina en el primer `</style>`... que es **el que está dentro del comentario**. A partir de ahí, `<img src=x onerror=alert(1)>` es un elemento normal con un handler vivo.

El comentario era la munición. El sanitizer borró el cierre real y dejó el falso.

### El mismo fallo sin MathML

No hace falta `annotation-xml`. Basta con que el sanitizer y el navegador discrepen del namespace, por ejemplo renderizando la traducción dentro de una celda de tabla:

```html
<table><tbody><tr>
  <td><svg><foreignObject><td></td></foreignObject><style/>a</style><!--</style><img src=x onerror=alert(document.domain)>--></td>
  <td>otra celda</td>
</tr></tbody></table>
```

En 11.4.25 el `<img>` queda vivo. En 11.4.26, no. Y esto es **XSS en cliente**: `v-html` con `innerHTML`, sin SSR, sin click y sin nada especial en el resto de la página.

## La matriz que lo demuestra

Nueve versiones, tres payloads, `dialog` capturado en Chromium. `XSS` significa que el handler corrió.

| Versión | A · 144408 | B · 144406 | C · c5hr |
|---|---|---|---|
| 11.4.18 | XSS | XSS | — |
| 11.4.19 | — | XSS | — |
| 11.4.21 | — | XSS | — |
| 11.4.22 | — | — | **XSS** |
| 11.4.23 | — | — | **XSS** |
| 11.4.24 | — | — | **XSS** |
| 11.4.25 | — | — | **XSS** |
| 11.4.26 | — | — | — |
| 12.0.0-alpha.17 | — | — | — |

Dos cosas se ven de un vistazo. La primera: cada XSS cae exactamente en el rango que declara su advisory, lo cual valida el método. La segunda, y la importante: **11.4.19 es inmune a C y 11.4.22 no**. El bug no venía de antes; lo metió el commit `813da5ee`, que es el fix de B. La ventana vulnerable de C son cuatro releases, del 17 de noviembre al 6 de diciembre: 19 días.

Los 18 casos de regresión que añadió el fix (elementos de contenido textual self-closing en SVG/MathML, en distintos contenedores y contextos de render) dan esto al correrlos contra cada build:

```
11.4.19          18 pass / 0 fail
11.4.22           0 pass / 18 fail
11.4.25           0 pass / 18 fail
11.4.26          18 pass / 0 fail
12.0.0-alpha.17  18 pass / 0 fail
```

## Lo que no encontré

Sería fácil terminar diciendo "y la versión actual es segura". No es lo que he demostrado. Lo que hice fue portar el harness diferencial del propio repositorio (comparar la salida del sanitizer con lo que hace un parser real, en fragmento y en página SSR, y comprobar que el resto de la página no cambia y que sanitizar dos veces da lo mismo) y atacarlo con más volumen y más contextos de los que usa su test suite:

- fuzz de piezas de tokenizer: 15–20k inputs por semilla, 5 semillas;
- pares exhaustivos de piezas de elementos (7225 combinaciones) en 10 contenedores distintos;
- generador de anidamiento (contenedor + foreign + integration point + tag + `<style/>` + comentario) evaluado en 5 contextos de render, cliente y SSR, 24k casos;
- 38 payloads manuales: atributos duplicados, `&#106;avascript:`, `&colon;`, `&Tab;`, `url(javascript:)`, `<![CDATA[`, `srcdoc` en mayúsculas, `encoding` con espacios o mayúsculas, `<plaintext>`, `<noscript>`, `<template>`, formularios anidados, `mglyph`.

Resultado: **cero hallazgos en 11.4.26**. Un resultado negativo así solo vale algo si el mismo harness detecta los bugs conocidos cuando se le pone delante la versión vulnerable, y los detecta (es de donde salen las filas de la matriz). Aun así, tiene un límite: JSDOM no es Chromium al 100% (por ejemplo, mantiene reglas antiguas de `<select>`), así que cualquier hallazgo en los contextos raros habría que confirmarlo en navegador antes de reportarlo.

Queda pendiente atacar `sanitizeStyleValue`, que es un parser de CSS propio con su propio manejo de `url()` anidado, comillas y escapes, y los esquemas que `hasJavascriptScheme` no contempla (`vbscript:`, `data:`, `blob:`).

## Lecciones

**Un sanitizer es un parser.** Si no delegas en el parser del navegador, estás reimplementando el HTML Standard: tokenizer, tree construction, content models, integration points, scopes y decodificación de referencias en contextos distintos. Es un trabajo enorme y cada iteración deja una frontera nueva. Los tres arreglos grandes de esta historia son tres intentos de acercarse al parser real, y los tres abrieron el advisory siguiente.

**El fix de hoy es el CVE de dentro de un mes.** No es una crítica al mantenedor, que arregla rápido y publica con detalle; es una propiedad del problema. Cuando tocas el modelo del parser, tocas todos los inputs a la vez.

**El fuzzing diferencial es el método.** Leyendo el código no se ven estos bugs: se ven comparando la salida del sanitizer contra un parser de verdad, sobre inputs generados, y en más de un contexto de render. El propio repositorio tiene ese harness; el hallazgo estaba en ampliarle el espacio de búsqueda, no en leer mejor.

**Para defensores:** si usas `escapeParameter` con mensajes que no controlas al 100%, actualiza a la 11.4.26 (o 12.0.0-alpha.17). Y mejor todavía: no renderices traducciones no confiables con `v-html`. Usa component interpolation (`<i18n-t>`), que no pasa por el sanitizer y no tiene este problema.

## Reproducción

El repro mínimo no necesita Vue ni navegador: la función es pública en `@intlify/shared`.

```bash
mkdir vue-i18n-repro && cd vue-i18n-repro && npm init -y
npm i @intlify/shared@11.4.25

cat > t.cjs <<'JS'
const { sanitizeTranslatedHtml } = require('@intlify/shared')
const msg = '<math><annotation-xml encoding="text&sol;html">' +
  '<style/>a</style><!--</style><img src=x onerror=alert(1)>-->' +
  '</annotation-xml></math>'
console.log(sanitizeTranslatedHtml(msg))
JS

node t.cjs
```

Salida en 11.4.25 (el `</style>` intermedio ha desaparecido y el `<img>` sigue entero):

```
<math><annotation-xml encoding="text&sol;html"><style/>a<!--</style><img src=x onerror=alert(1)>--></annotation-xml></math>
```

Salida en 11.4.26:

```
<math>&lt;annotation-xml encoding="text&sol;html"><style>a</style><!--</style><img src=x onerror=alert(1)>--></math>
```

Ojo con la lectura de esa segunda línea: el texto `onerror` sigue ahí. Lo que cambia es dónde acaba: el `<style>` va cerrado, así que su raw text termina en su propio `</style>` y el `<img>` se queda dentro de un comentario inerte, además de que el `<annotation-xml>` se ha convertido en texto. Comparar strings no basta; hay que parsear la salida (o abrirla en un navegador) para saber si el handler existe.

Para la matriz completa hace falta el paquete real y un navegador: instalar cada versión en su propio directorio, generar la página SSR, servirla por HTTP y capturar los `dialog` con Playwright. Los scripts están en el repositorio de investigación.

## Fuentes

- GitHub Advisory Database, consultada el 2026-12-06. Endpoint por repositorio: `repos/intlify/vue-i18n/security-advisories`.
- GHSA-c5hr-7299-fgvf (2026-12-06, high, 7.2): https://github.com/intlify/vue-i18n/security/advisories/GHSA-c5hr-7299-fgvf
- GHSA-9qc3-h48f-7h96 / CVE-2026-144408: https://github.com/advisories/GHSA-9qc3-h48f-7h96
- GHSA-786j-gfwp-vhm5 / CVE-2026-144406: https://github.com/advisories/GHSA-786j-gfwp-vhm5
- GHSA-7356-3q55-jvxm / CVE-2026-144407: https://github.com/advisories/GHSA-7356-3q55-jvxm
- GHSA-83rm-6c8r-g728 / CVE-2026-118257: https://github.com/advisories/GHSA-83rm-6c8r-g728
- Código: `packages/shared/src/sanitize.ts` y `packages/shared/test/sanitize.test.ts` en https://github.com/intlify/vue-i18n
- Commits relevantes: `ef52989d` (11.4.19), `813da5ee` (11.4.22), `ee4bc28e` (11.4.26), `f3975d2b` (master, 12.0.0-alpha.17)
- Notas de release: https://github.com/intlify/vue-i18n/releases
- Documentación de `escapeParameter`: https://vue-i18n.intlify.dev/guide/essentials/syntax.html

## Alcance

Los payloads de los casos 1 y 2 son los de sus advisories, reutilizados tal cual para que la reproducción fuera fiel. El del caso 3 sale del test que acompañó al fix, y la variante con la celda de tabla es una reducción propia. Lo que es mío es el harness, la matriz de versiones, la explicación del mecanismo del caso 3 y el resultado negativo del fuzzing. No hay ningún bypass nuevo en este artículo, y no pretendo que lo haya: el valor está en la secuencia.
