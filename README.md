# Teoría Matemática de la Luz — Henri Poincaré

Traducción al español latino, edición y reformato como libro guía de
*Théorie mathématique de la lumière*, las lecciones de física matemática que
Henri Poincaré dictó en la Facultad de Ciencias de París (Cours de la
Faculté des Sciences de Paris), publicadas originalmente en dos volúmenes:

- **Volumen I** (1889) — teoría ondulatoria de la luz: pequeños movimientos
  en un medio elástico, interferencia, principio de Huygens, difracción,
  polarización rotatoria y dispersión, doble refracción, reflexión y
  aberración astronómica.
- **Volumen II** (1892) — nuevos estudios sobre difracción y la teoría de la
  dispersión de Helmholtz.

Ambas obras son de dominio público. Las fuentes originales en francés
(digitalizadas por Google Books a partir de ejemplares de las bibliotecas de
la Universidad de Michigan y del Observatorio de Harvard) se conservan en
[`fuentes-originales/`](fuentes-originales/) como referencia de la
traducción.
Al escaneo del Volumen II de Google Books le faltan las páginas impresas
225-240; por eso se incluye además una copia completa, tomada de
[Internet Archive](https://archive.org/details/thoriemathma00poin)
(`TheorieMathematiqueDeLaLumiere_2_completo.pdf`).

## Qué es este proyecto

No es solo una traducción literal: es una edición pensada para leerse como
libro guía de física matemática en español, manteniendo el rigor y la
notación del original pero:

- desarrollando explícitamente, paso a paso, los cálculos que Poincaré y sus
  redactores dan por evidentes, con el nivel de detalle que necesita un
  estudiante de pregrado;
- rehaciendo todas las figuras del libro como ilustraciones vectoriales
  (Inkscape → PDF), con una paleta de color propia (azul y rojo) consistente
  en todo el libro;
- conservando el espíritu de las portadillas tipográficas originales de cada
  capítulo, adaptadas al español.

## Estado del proyecto

✅ **Los dos volúmenes están completos y publicados en este repositorio:**
[Volumen I](volumen-1/main.pdf) (353 páginas) y
[Volumen II](volumen-2/main.pdf) (336 páginas). El
plan de trabajo está en [`ROADMAP.md`](ROADMAP.md) y
[`volumen-2/PLAN.md`](volumen-2/PLAN.md).

### Etapas del Volumen I

- ✅ **Etapa 0-1 (infraestructura y piloto)** — plantilla LaTeX, paleta
  azul/rojo, portadillas de capítulo y de volumen al estilo del original,
  cajas de "enunciado importante" (solo para principios y resultados
  centrales, nunca para demostraciones) y "nota histórica", figuras
  vectoriales en Inkscape, índice de figuras, y flujo de verificación
  matemática con Opus, todo validado con el **Capítulo III — Principio de
  Huygens** como capítulo piloto completo.
- ✅ **Etapa 2 (traducción capítulo por capítulo) — completa.** Los 8
  capítulos del Volumen I, más las Conclusiones finales del libro, están
  traducidos y verificados ecuación por ecuación:
  - Capítulo I — Estudio de los pequeños movimientos en un medio elástico.
  - Capítulo II — Propagación de una onda plana. Interferencias.
  - Capítulo III — Principio de Huygens (piloto).
  - Capítulo IV — Difracción (el más extenso del volumen).
  - Capítulo V — Polarización rotatoria. Dispersión.
  - Capítulo VI — Doble refracción (el capítulo más extenso del volumen,
    con las subteorías de Fresnel, Cauchy, Neumann, Sarrau y Boussinesq,
    más la superficie de onda y los medios hemiedros).
  - Capítulo VII — Reflexión (vítrea, cristalina y metálica; tres
    enunciados distintos del Teorema de Mac-Cullagh).
  - Capítulo VIII — Aberración astronómica (coeficiente de arrastre de
    Fresnel).
  - Conclusiones (unidad propia, sin número de capítulo, como en el
    original).
- ✅ **Etapa 3 — completa.** Integración y maquetación final del Volumen I:
  - Frente de materia: prólogo del traductor, prefacio e introducción
    originales de Poincaré, numeración de capítulos unificada en números
    romanos en toda la portadilla y el índice.
  - Revisión global de consistencia entre los 8 capítulos (terminología,
    estilo de cajas y notas, referencias cruzadas) — encontró dos párrafos
    que habían quedado sin traducir y los tradujo, corrigió una figura mal
    dibujada, y confirmó tres referencias cruzadas que ya vienen erróneas
    en el propio original de 1889.
  - Las notas al pie distinguen con "(N. del T.)" las que son nuestras de
    las que son del propio Poincaré.
  - Revisión tipográfica final de lectura corrida, de principio a fin:
    sin hallazgos.
- ✅ **Etapa 4 — Volumen I publicado en este repositorio.** 353 páginas,
  cero avisos de diseño al compilar, disponible en
  [`volumen-1/main.pdf`](volumen-1/main.pdf).

### Etapas del Volumen II

Sigue las mismas etapas que el Volumen I. Edición compilada en
[`volumen-2/main.pdf`](volumen-2/main.pdf); detalle en
[`volumen-2/PLAN.md`](volumen-2/PLAN.md).

- ✅ **Etapa 0-1 (preparación e infraestructura) — completa.** Tabla de
  materias de los 12 capítulos confirmada contra el original, estructura de
  carpetas, portada, y reutilización de la plantilla, la paleta y el glosario
  del Volumen I. No requiere un nuevo capítulo piloto.
- ✅ **Etapa 2 (traducción capítulo por capítulo) — completa, 12 de 12.** Cada
  capítulo se traduce, se amplían sus cálculos, se vectorizan sus figuras y se
  verifica ecuación por ecuación antes de darlo por cerrado.
  - ✅ Capítulo I — Teoría elástica de la luz.
  - ✅ Capítulo II — Teoría electromagnética de la luz.
  - ✅ Capítulo III — Integración de las ecuaciones: ondas planas.
  - ✅ Capítulo IV — Estudio de las interferencias.
  - ✅ Capítulo V — Teoría de la reflexión. Reflexión vítrea.
  - ✅ Capítulo VI — Propagación rectilínea de la luz.
  - ✅ Capítulo VII — Principio de Huygens (el más extenso del volumen).
  - ✅ Capítulo VIII — Problema general de la difracción. Hipótesis de
    Kirchhoff.
  - ✅ Capítulo IX — Difracción de las ondas convergentes.
  - ✅ Capítulo X — Teoría de la dispersión de Helmholtz.
  - ✅ Capítulo XI — Dispersión y absorción por los medios anisótropos.
  - ✅ Capítulo XII — Polarización rotatoria. Teoría de M. Mallard.
- ✅ **Etapa 3 (integración y maquetación final) — completa.** Prólogo del
  traductor, Introducción original, revisión global de consistencia entre
  capítulos (terminología, notación, títulos, notas y referencias cruzadas) y
  revisión tipográfica de lectura corrida. 336 páginas.
- ✅ **Etapa 4 — Volumen II publicado en este repositorio.** 336 páginas,
  sin errores ni avisos al compilar, disponible en
  [`volumen-2/main.pdf`](volumen-2/main.pdf).

## Estructura del repositorio

```
fuentes-originales/   Escaneos originales en francés (dominio público)
volumen-1/            Fuente LaTeX, figuras y capítulos del Volumen I
volumen-2/            Plan, fuente LaTeX, figuras y capítulos del Volumen II
recursos/             Glosario de terminología francés–español
ROADMAP.md            Plan de trabajo detallado por etapas
```

## Licencia

El texto original de Henri Poincaré es de dominio público, igual que las
digitalizaciones de `fuentes-originales/`, que se incluyen como referencia.

La traducción, los desarrollos de cálculo, las notas, las figuras y el código
LaTeX de esta edición se publican bajo la licencia
[Creative Commons Atribución 4.0 Internacional (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/deed.es):
cualquier persona puede leerlos, copiarlos, adaptarlos y redistribuirlos,
incluso con fines comerciales, siempre que cite la autoría (GoofyCorleone),
enlace la licencia e indique si hizo cambios. El texto legal está en
[`LICENSE`](LICENSE).
