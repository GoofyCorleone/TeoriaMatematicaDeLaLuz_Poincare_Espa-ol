# Plan — Volumen II

Reglas generales, asignación de modelos y convenciones de estilo en
[`../ROADMAP.md`](../ROADMAP.md) y en `CLAUDE.md` (local, no versionado) —
se aplican sin cambios a este volumen.

## Fuente

*Théorie mathématique de la lumière II — Nouvelles études sur la
Diffraction. Théorie de la dispersion de Helmholtz.* Lecciones del primer
semestre 1891-1892, redactadas por M. Lamotte y D. Hurmuzescu.
`../fuentes-originales/TheorieMathematiqueDeLaLumiere_2.pdf`.

- 318 páginas de PDF en total. El texto principal termina en la página
  impresa 306 ("FIN"); le siguen la tabla de materias (impresas 307-310,
  sin numerar en la portada de esa sección) y contraportada/guardas.
- Frente de materia original: portada, e "Introduction" (sin "Préface"
  separada como en el Volumen I) — Poincaré explica ahí que estas lecciones
  completan las del primer volumen, con los temas que el tiempo no le
  permitió tratar antes (Helmholtz, Kirchhoff, Maxwell/Hertz), y agradece a
  Lamotte y Hurmuzescu por redactarlas.

### ⚠️ Correspondencia de páginas: NO es constante, a diferencia del Volumen I

En el Volumen I, página de PDF = página impresa + 16 en todo el libro. En
este volumen **eso no se cumple de principio a fin**:
- Confirmado: offset +16 en los Capítulos I a VIII (impresas 1-198 = PDF
  17-214). El Capítulo IX empieza en PDF 215.
- Confirmado: PDF ~305-308 = impresas ~305-308 (cerca del final, tabla de
  materias) → offset ~0 ahí.

El offset se reduce en algún punto intermedio del escaneo (probablemente
páginas insertadas o duplicadas por Google Books). **Cada capítulo debe
confirmar por su cuenta, leyendo el PDF directamente, dónde empieza y
termina su tramo** — no asumir ningún offset fijo para todo el volumen.
Las páginas de PDF que se dan más abajo junto a cada capítulo son solo una
estimación de partida (calculada con el offset +16 confirmado al inicio);
verificarlas y corregirlas al empezar cada capítulo.

**Al escaneo de `fuentes-originales/` le faltan las páginas impresas 225-240**
(un pliego): salta de la 224 (PDF 240) a la 241 (PDF 241). Eso explica que el
offset pase de +16 a 0. Afecta al final del Capítulo IX y al comienzo del X.
Hay una copia completa en
`../fuentes-originales/TheorieMathematiqueDeLaLumiere_2_completo.pdf`, tomada
de Internet Archive, `thoriemathma00poin`
(<https://archive.org/details/thoriemathma00poin>), donde página de PDF =
impresa + 12 (comprobado en las impresas 199-226). El Capítulo IX ocupa las
impresas 199-226 y el X empieza en la 227.

## Capítulos (confirmados contra la tabla de materias original)

Páginas impresas y tamaño aproximado de cada capítulo:

0. ✅ **Frente de materia** — Portada, prólogo del traductor e Introducción
   (sin Prefacio separado).
1. ✅ **Teoría elástica de la luz** — impresas 1-18 (≈18 pp., offset +16
   confirmado en todo el capítulo). Movimiento del éter, fuerza viva,
   energía potencial, ecuaciones del movimiento, ondas planas, intensidad
   luminosa. Traducido, verificado ecuación por ecuación (un error de
   traducción corregido, siete erratas del propio original de 1892
   documentadas con nota), 3 figuras. Sin caja `enunciado` — es un
   recapitulado sin principio nuevo con nombre propio.
2. ✅ **Teoría electromagnética de la luz. Comparación de esta teoría con
   la teoría elástica** — impresas 19-33 (≈15 pp., offset +16 confirmado).
   Ecuaciones de Maxwell, ecuaciones de Hertz, comparación, propagación de
   ondas planas. Traducido y verificado: 2 errores de traducción
   corregidos, numeración de ecuaciones restituida (faltaban los `\tag`),
   y 7 erratas del propio original de 1892 documentadas con nota (el
   primer intento de verificación no las había visto todas — confirma la
   importancia de la revisión al 100%, no solo de los pasajes "dudosos").
   1 figura; sin caja `enunciado`. "Energía cinética" aquí usa la
   convención con ½, consistente con el Capítulo I de este volumen.
3. ✅ **Integración de las ecuaciones: caso particular de las ondas planas**
   — impresas 34-47 (PDF 50-63, offset +16 confirmado). §§21-32: luz
   homogénea, ondas planas y evanescentes, trayectoria, intensidad,
   polarización. Traducido y verificado al 100%; erratas del original de
   1892 y aclaraciones documentadas con nota. 1 figura; sin caja
   `enunciado`.
4. ✅ **Estudio de las interferencias** — impresas 48-64 (PDF 64-80, offset
   +16 confirmado). §§33-50. Teoría elástica y electromagnética de las
   interferencias, experiencia de Wiener. Traducido y verificado; erratas del
   original de 1892 documentadas con nota. 1 figura; sin caja `enunciado`.
5. ✅ **Teoría de la reflexión. Reflexión vítrea** — impresas 65-95 (PDF
   81-111, offset +16 confirmado). §§51-79. Teoría de Maxwell, reflexión
   total, experiencias de Wiener, anillos coloreados, reflexión metálica,
   oscilaciones hertzianas. Traducido y verificado; erratas del original de
   1892 documentadas con nota. 4 figuras; sin caja `enunciado`.
6. ✅ **Propagación rectilínea de la luz** — impresas 96-122 (PDF 112-138,
   offset +16 confirmado). §§80-88. Ondas esféricas, haces muy delgados, luz
   no paralela. Traducido y verificado; erratas del original de 1892
   documentadas con nota. 2 figuras; sin caja `enunciado`.
7. ✅ **Principio de Huygens** — impresas 123-181 (PDF 139-197, offset +16
   confirmado), el más extenso del volumen. §§89-114. Ecuación fundamental,
   principio de Huygens, ondas reflejadas y refractadas, líneas focales y
   focos. Traducido en tres partes y verificado; erratas del original de 1892
   documentadas con nota. 10 figuras (Figs. 13-22).
8. ✅ **Problema general de la difracción. Hipótesis de Kirchhoff** —
   impresas 182-198 (PDF 198-214, offset +16 confirmado). §§115-122.
   Experiencias de Gouy, integrales de Fresnel. Traducido y verificado;
   erratas del original de 1892 documentadas con nota. 6 figuras (Figs.
   23-28); la 24 corrige la permutación de M y M' del original.
9. ✅ **Difracción de las ondas convergentes** — impresas 199-226. §§123-135.
   Ondas cilíndricas y esféricas, polarización por difracción. Traducido y
   verificado sobre la copia completa de Internet Archive (ver arriba);
   erratas del original de 1892 documentadas con nota. 3 figuras (Figs.
   29-31); la 30 corrige un rótulo.
10. ✅ **Teoría de la dispersión de Helmholtz** — impresas 227-255 (PDF
    239-267 de la copia completa). §§136-145. Traducido y verificado; erratas
    del original de 1892 documentadas con nota, entre ellas la desigualdad de
    la condición del bucle (§141). 8 figuras (Figs. 32-39); la 35 se corrigió.
11. ✅ **Dispersión y absorción por los medios anisótropos** — impresas
    256-274 (PDF 268-286 de la copia completa). §§146-154. Traducido y
    verificado; erratas del original de 1892 documentadas con nota. 1 figura
    (Fig. 40).
12. ✅ **Polarización rotatoria. Teoría de M. Mallard** — impresas 275-306 (PDF
    287-318 de la copia completa). §§155-170. Traducido y verificado; los
    últimos tres párrafos, que el original numera otra vez 158-160, pasan a
    168-170 con nota. 13 figuras (Figs. 41-53), varias recalculadas para que
    concuerden con el texto.

Total: ≈306 páginas impresas, comparable en extensión al Volumen I.

## Al empezar cada capítulo

Mismo pipeline que el Volumen I (ver `ROADMAP.md`, Etapa 2, y `CLAUDE.md`):

1. Confirmar el rango real de páginas de PDF del capítulo (ver advertencia
   de offset arriba) y leer el original.
2. Traducción fiel, con `\tag{N}` para la numeración de ecuaciones de
   Poincaré (reinicios documentados con nota al pie, nunca inventados).
3. Extender en prosa, sin caja ni pasos numerados, los cálculos que el
   original da por evidentes.
4. Notas al pie del traductor con `~(N.~del T.)`; las de Poincaré, sin
   marcar.
5. Figuras vectorizadas en Inkscape, paleta azul (`#14315D`) / rojo
   (`#9E1B32`), mismo estilo que el Volumen I.
6. Cajas `enunciado` solo para hipótesis fundamentales y resultados
   culminantes con nombre propio (ya hay precedentes claros: Capítulo VII
   es el "Principio de Huygens" de este volumen, con tratamiento mucho más
   extenso que el Capítulo III del Volumen I — probablemente amerite su
   propia caja de enunciado, distinguida si hace falta).
7. Verificación matemática del 100% del capítulo con un subagente Opus,
   igual que en el Volumen I.
8. Capítulos grandes (>50 páginas: el VII) se dividen en 2-3 partes
   traducidas en secuencia, nunca en paralelo, con una sola verificación
   final del capítulo completo.
9. Vínculos internos: cada ecuación, párrafo y mención de capítulo debe
   poder pulsarse en el PDF (`\label`, `\anclapar`, `\hyperref`,
   `\hyperlink`), como en los capítulos ya traducidos.

## Cuestiones abiertas

- Fig. 12 (Cap. VI): rotula solo dω, como el original, aunque el texto
  habla de dω' y dω''.
- §88: el título de la memoria de Poincaré que cita el texto se conserva
  como está impreso; falta cotejarlo con la publicación original.
- §75: la conductibilidad del cobre (1,25·10⁻⁴) parece baja; se conserva
  sin nota por ser el dato que usa Poincaré.
- Fig. 26 (Cap. VIII, §117): las letras de la figura no concuerdan con las
  del texto; se conservan las originales y el pie lo advierte.
- §§129 y 131: el original remite al §104 para la finura de las franjas, que
  se trata en el §105; se conserva sin nota.
- §135: no se cotejó la cita de Fizeau (*Comptes rendus*, t. LII).
- §141: se afirma sin prueba que el bucle es muy pequeño si ρ₁ no es muy
  pequeño y H₁ supera notablemente a P₁; se conserva sin extensión.
- §106: la remisión a la «Théorie de l'Élasticité», §50, no se pudo cotejar.
- §105: no se comprobó la atribución de la fórmula a M. Gilbert.

Opinables señalados por la revisión global (Etapa 3), sin tocar:
- §105: la remisión al Vol. I, §93, es fiel; allí el desarrollo ocupa §§93-97.
- §13: «corriente de inducción» es lo impreso; el contexto pide «conducción».
- Cap. VII: los títulos de la tabla de materias y del cuerpo no coinciden; se
  mantienen los del cuerpo. Tres títulos de sección del Cap. III son nuestros.
- Las letras de puntos van en cursiva en el Cap. I y en redonda en el resto.
- Variantes menores: «respecto a»/«respecto de», \leq/\leqq, redacción de las
  notas de reinicio de numeración.

**Orden sugerido**: secuencial, I → XII, salvo que se decida lo contrario.
No hay necesidad de un "capítulo piloto" nuevo — el estilo y el flujo ya
están validados en el Volumen I; se reutilizan sin cambios.

## Infraestructura ya creada

- `volumen-2/main.tex` — reutiliza `../volumen-1/preambulo/estilo.tex`
  (misma paleta, mismas cajas, mismo índice de figuras).
- `volumen-2/00-frontmateria/` — portada hecha; introducción pendiente.
- `volumen-2/NN-nombre-capitulo/` — una carpeta por cada uno de los 12
  capítulos; las de I a VI ya tienen su `capitulo.tex`.
- `volumen-2/figuras/svg/` y `volumen-2/figuras/pdf/` — figuras del
  volumen, numeradas `capNN-figM` para evitar colisión con las del
  Volumen I.
- `recursos/GLOSARIO.md` — compartido con el Volumen I; se amplía, no se
  duplica.

Este archivo se actualiza (marcando ✅ cada capítulo) a medida que avanza
la traducción, igual que se hizo con `ROADMAP.md` para el Volumen I.
