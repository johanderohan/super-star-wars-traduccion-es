# Super Star Wars — Traducción al español

[![Invítame a un café en Ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/johanderohan)

Ficha del proyecto, capturas y más traducciones al castellano en **[Parches en Castellano](https://parchesencastellano.com/traducciones/super-nintendo/super-star-wars)**.

Traducción al **español de España** de *Super Star Wars* (Super Nintendo, 1992), el
juego de acción y plataformas de LucasArts y Sculptured Software basado en la primera
película de la saga, que nunca salió en español.

La traducción se reparte como **parche**: no incluye el juego. Necesitas tu propia
copia para aplicarlo. Se hace **desde el inglés** de la versión estadounidense.

## Estado

Última versión: **[v1.2 — Colores y compatibilidad con Redux](../../releases/tag/v1.2)**. Estado: **en revisión**.

| Parte | Estado |
|---|---|
| Menús, opciones, mando, HUD, bonificaciones y tarjetas de nivel | Traducidos |
| Avisos de recogida, armas y nombres de jefes y enemigos | Traducidos |
| Pantalla de selección de héroe (rótulos dentro de la imagen) | Traducida |
| Frase «Hace mucho tiempo…» y crawl de apertura | Redibujados en castellano |
| Diálogos de las escenas de historia, mensaje final y créditos | Traducidos |
| Caracteres españoles | **Á É Í Ó Ú Ñ ¡ ¿ ?** en todas las pantallas (ver «Limitaciones») |
| Revisión durante una partida | Parcial |

El texto del juego va casi todo en **mayúsculas** (la fuente original solo las tiene). El parche
rehace los gráficos de texto con los recursos del propio juego y añade los signos que faltaban.

### Qué se conserva a propósito

Los **logotipos y rótulos de marca** se dejan como en el original: el logo STAR WARS (título,
tarjeta de nivel y crawl), el logo de LucasArts y «IN STEREO», el rótulo rojo GAME OVER y el
póster del título. Para entender la historia y jugar no hacen falta.

### Limitaciones conocidas

- **Tildes en mayúsculas**: la fuente mide 7 píxeles de alto y la tilde se dibuja en la fila de
  arriba. Donde el juego no deja esa fila libre (nombres de fase, marcador, armas y nombres de jefe)
  se ha **reformulado** el texto para que no haga falta tilde (por ejemplo «PISTOLA» en vez de
  «BLÁSTER», «AERODESLIZADOR DE COMBATE», «OPCIONES DE JUEGO»), en lugar de dejar faltas.
- Por anchura se usan «TIRO» y «SEGUIR» (en vez de «DISPARO» y «CONTINUAR»), «SABLE DE SALUD»,
  «BANDA SONORA» y «QUE LA FUERZA SEA CONTIGO».
- Algunas líneas de crawl y de diálogos quedan **justificadas con huecos** grandes, como en el original.
- El rótulo «TURBO» sustituye a «JETS» (la barra de impulso de la fase del deslizador).

### Qué se ha comprobado

Pruebas acumuladas en **emulador** (snes9x mediante libretro; arranque, título, crawl y primer nivel también en
bsnes). En las pruebas anteriores se jugó desde un arranque en frío: logos, título, opciones y mando,
frase de apertura, crawl, tarjeta de nivel, el nivel 1 hasta la zona de pozos, la muerte, «SEGUIR 03»
y «FIN DEL JUEGO». Las escenas de historia, la selección de héroe y las fases siguientes se han visto
ejecutando el **código real del juego** para pasar de nivel desde un estado de partida (no jugándolas):
la secuencia de escenas es idéntica a la del original en todas las fases válidas y no hay pantallas
negras ni gráficos corruptos.

En v1.1 se ha visto además en juego real el nombre del primer jefe y, por el código real del juego,
el final de los créditos. Los avisos y los nombres de jefe se han comprobado forzando sus variables;
la pantalla final de puntuación, solo de forma indirecta (sus tildes, y los signos «¿?» sobre el mismo
fondo y con la misma fuente que los créditos).

**No se ha probado**: una partida completa, la pantalla de bonificaciones de fin de nivel y el mensaje
«¡BUEN DISPARO, CHICO!» (solo revisión estática de sus pantallas), guardar/cargar (el juego no guarda
partidas), consola real ni flashcart. La redacción y las revisiones están hechas con
asistencia de IA, **sin revisión humana independiente**. No se han probado las ediciones Rev 1, europea
ni japonesa.

## Cómo aplicar el parche

### Cómo elegir el parche

**Para la experiencia original**, aplica `super-star-wars-snes-es-v1.2.xdelta` directamente a la ROM USA de 1 MiB sin cabecera de copiador.

**Para jugar con [Super Star Wars Redux 1.0 de BillyTime! Games](https://romhackplaza.org/romhacks/super-star-wars-redux-snes/)**, empieza con otra copia limpia de la misma ROM USA. Aplica primero **uno** de los IPS de Redux. Comprueba el MD5 del resultado de 1.572.864 bytes y aplica el XDELTA correspondiente de la tabla. No combines variantes ni apliques Redux después de traducir. Aunque las instrucciones de Redux mencionan BPS, el ZIP probado contiene tres IPS.

| Base | IPS previo | Parche de castellano | MD5 antes de traducir | MD5 final |
|---|---|---|---|---|
| USA original | — | `super-star-wars-snes-es-v1.2.xdelta` | `ea840d3722f90dee824f5064e171e510` | `79fcd8485b13e49ff432a2d7c34a0afd` |
| Redux normal | `Super Star Wars Redux.ips` | `super-star-wars-snes-es-v1.2-redux.xdelta` | `f07fef3ba857e97f8a378ab83fdc48c1` | `90dd58b702a2c8ba40d2d298efa6785a` |
| Redux con regeneración de salud | `Super Star Wars Redux (Health Regen).ips` | `super-star-wars-snes-es-v1.2-redux-regen.xdelta` | `5f2e0a9b1770d2287c3c3a286a5297c5` | `7c3301799183b7765329048141d93a83` |
| Redux con salto del Sandcrawler | `Super Star Wars Redux (Skip Sandccrawler Stages).ips` | `super-star-wars-snes-es-v1.2-redux-skip.xdelta` | `28b2749d9de153d2c8fb09aeffb482e4` | `b2ec52d0947eb805d71cb91d36988a7f` |

### Aplicación sobre la ROM USA sin Redux

1. Descarga el parche `.xdelta` de la sección **[Releases](../../releases)**.
2. Consigue tu copia del juego en versión **USA** (la original, no «Rev 1» ni la europea). El parche solo
   funciona con esa versión exacta.
3. **Comprueba que tu copia es la correcta** antes de nada:

   | | |
   |---|---|
   | Archivo | `Super Star Wars (USA).sfc` |
   | Tamaño | 1.048.576 bytes (8 Mbit), sin cabecera de copiador |
   | MD5 | `ea840d3722f90dee824f5064e171e510` |
   | SHA-1 | `dbff9bbb155f09376c4c7fe3d68e77c4a444ae3c` |

   ```bash
   md5sum "Super Star Wars (USA).sfc"     # Linux
   md5 "Super Star Wars (USA).sfc"        # macOS
   CertUtil -hashfile "Super Star Wars (USA).sfc" MD5   # Windows
   ```

   Si tu archivo mide 1.049.088 bytes, tiene cabecera de 512 bytes: quítasela antes. Si no coincide,
   el parche fallará o dará un resultado corrupto.
4. Aplica el parche con una de estas herramientas:
   - **Windows**: [Delta Patcher](https://github.com/marco-calautti/DeltaPatcher/releases)
   - **Linux / macOS**: `xdelta3 -d -s "Super Star Wars (USA).sfc" super-star-wars-snes-es-v1.2.xdelta "Super Star Wars (Castellano).sfc"`
5. Comprueba que la ROM resultante mide **2.097.152 bytes** (2 MiB) y que su MD5 es
   **`79fcd8485b13e49ff432a2d7c34a0afd`** (v1.2).
6. Carga la ROM resultante en tu emulador o flashcart. **Necesitas un emulador o flashcart que admita
   ROM de 16 Mbit**: el parche amplía la ROM de 1 a 2 MiB para alojar los gráficos y textos nuevos.

Conserva una copia limpia del original. Si quieres usar Redux, sigue el orden de la tabla.

### SHA-256 de los parches

- `super-star-wars-snes-es-v1.2.xdelta` · `c8130af18f1315a163f1eab1d9f5a0dede490c409589c89dcac232cc3f38f54b`
- `super-star-wars-snes-es-v1.2-redux.xdelta` · `d91feaeda30bd0c8d05d137fecf00b6f782549f6ceb702ab08946c9a66111968`
- `super-star-wars-snes-es-v1.2-redux-regen.xdelta` · `8eb1bc1f67d4623066ac345877e12712d443458a160b6c17760c2e8531f84b8d`
- `super-star-wars-snes-es-v1.2-redux-skip.xdelta` · `47bf308a31caa9e4718458bb57ae661d5fcf38025beb3ffd947578bba93c79da`

## Cambios por versión

### v1.2 — Colores y compatibilidad con Redux

- Se corrigen las letras verdes del título y de Opciones y la T de TIEMPO en el marcador.
- Se conserva el logotipo de la tarjeta de nivel y se ajustan las tildes, la selección de héroe y los avisos del deslizador.
- La traducción deja libre la zona que usa Redux 1.0. Se ofrecen tres parches opcionales para quienes ya usan esa modificación.

Las cuatro variantes se han probado desde el arranque hasta el primer nivel en Snes9x y bsnes. En pruebas dirigidas de Snes9x se verificaron las vidas en Fácil, la recuperación de salud y el cambio de ruta del Sandcrawler. Quedan pendientes una partida completa y las pruebas en consola real.

### v1.1 — signos de interrogación y tildes

- La fuente gana **«¿» y «?»**: las preguntas se escriben ya como preguntas («DIME, JOVEN LUKE,
  ¿QUÉ TE TRAE TAN LEJOS?», «¿TE ATREVES EN MODO VALIENTE?», «¿NECESITAS AYUDA?»).
- Los avisos, opciones y mensajes finales dibujan ya las tildes y los signos de apertura
  («ESTÉREO», «FÁCIL», «DETONADOR TÉRMICO», «PUNTUACIÓN», «¡PUNTOS X2!»).
- Donde el juego no deja sitio para la tilde se reformula en vez de dejar la falta («OPCIONES DE
  JUEGO», «CENTRO DEL RAYO TRACTOR», «PISTOLA», «AERODESLIZADOR DE COMBATE», «JEFE DE GUARDIAS DEL
  CALABOZO», «POTENCIA DEL RAYO TRACTOR»).
- Diálogos con la misma sangría en todos los párrafos; «Guerras Clon» como en España;
  «la princesa Leia» en minúscula en el crawl.

### v1.0 — primera versión

Traducción completa de menús, HUD, avisos, jefes, selección de héroe, diálogos, créditos, frase de
apertura y crawl. Primera publicación: en revisión.

## Créditos

- Traducción y herramientas: johanderohan, con asistencia de modelos de IA para la ingeniería
  inversa, la redacción y las revisiones.
- La frase «Hace mucho tiempo, en una galaxia muy, muy lejana….» se ha dibujado a partir de
  **Open Sans Condensed Bold** (Steve Matteson, licencia SIL Open Font License 1.1).
- Pruebas: snes9x y bsnes mediante libretro. Parches: xdelta3.

## Aviso

Este proyecto es una traducción hecha por afición, sin ánimo de lucro y sin relación alguna con
LucasArts, Lucasfilm, Disney, Sculptured Software, JVC ni Nintendo. *Star Wars* y todos los nombres,
personajes y marcas asociados pertenecen a sus titulares. Aquí no se distribuye el juego ni ninguna
parte de él: solo un parche que modifica una copia que ya tengas.

Si eres el titular de los derechos y quieres que retire esto, abre una incidencia y lo hago.
