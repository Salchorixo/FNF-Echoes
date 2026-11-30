# ADR-0014: La cámara del OSD ya no sobrevive como "zombi" al salir de una pantalla con cinta

**Estado:** Accepted (Zyra, 2026-11-29)
**Fecha:** 2026-11-29
**Decide:** Salchorizo (Zyra)
**Issue:** sin issue (el Linear conectado a la sesión era el de SICDA, no el de FNF Echoes)
**Rama:** `zyra/fix/FIX-camara-zombie-cinta`
**PR:** (se rellena al abrirla)
**Relacionados:** ADR-0008 (la cinta como un solo filtro), trampa nº 33

## Contexto

Al entrar en una canción desde el menú principal, la imagen del juego se quedaba casi siempre negra, con una línea horizontal blanca en el centro (la "brechita" de la cinta mordida), sin Zyra ni fondo; las flechas y el texto sí se veían. Reiniciar la canción lo arreglaba. Zyra lo vio en la prueba de Limbo que se abre con la tecla 0 del menú. Entrando desde un estado sin cinta no pasaba.

## Decisión

`mods/fnf-echoes/scripts/effects/vhsShader.hx` guarda cada cámara que saca de la cinta junto con su `flashSprite` (`lifted`). Al quitar una cámara (`drop`) y al irse la cinta (`detach`) usa esa pareja, no `cam.flashSprite`, y `detach` solo devuelve a `FlxG.game` las de cámaras que siguen vivas (en `FlxG.cameras.list`); las demás se descartan.

## Opciones consideradas

### Opción A: recordar el `flashSprite` al sacarlo (ELEGIDA)
A favor: arregla la causa, en el único sitio que mueve cámaras fuera de `FlxG.game`, y vale para cualquier pantalla con cinta. En contra: ninguno conocido.

### Opción B: que la transición de la cinta no se ponga en las cámaras sacadas
`tapeTransition.attachShaders`, desde que la cinta es un filtro de `FlxG.game` (ADR-0008), ya no encuentra cámaras con filtro y se pone en todas, también en la del OSD (su comentario dice que el OSD no debería doblarse). Quitarla de ahí haría invisible al zombi, pero el zombi seguiría en la ventana. Descartada como arreglo; queda anotada en Pendiente.

## Problemas encontrados y cómo se resolvieron

- **Síntoma:** la línea blanca descrita arriba, solo entrando desde el menú.
  **Causa:** al cambiar de estado, Flixel destruye las cámaras antes de avisar con `preStateSwitch`. La cámara del OSD del menú estaba fuera de `FlxG.game`, en la capa de la cinta; `drop` la buscaba por `cam.flashSprite`, que ya era `null`, así que se quedaba en la capa, y `detach` la devolvía a `FlxG.game`. Ahí seguía dibujándose sobre la canción, sin cámara, con el shader de la cinta mordida (estirado a una línea).
  **Arreglo:** la Opción A. Trampa nº 33.

## Cómo se probó

- macOS, juego compilado, entrando de verdad por el menú (tecla 0 de la rama de prueba de Limbo) con una sonda que lista los hijos de `FlxG.game`:
  - Antes: entre la cámara del juego y la siguiente había un `Sprite` sin cámara viva con un filtro, y la imagen salía aplastada en una línea.
  - Después: ese `Sprite` ya no está, solo quedan las cámaras vivas, y la canción se ve entera (Zyra, fondo, flechas).
- El menú, con su OSD fuera de la cinta, se sigue viendo bien.
- **NO PROBADO:** los cambios entre las pantallas de la cinta (menú, Echoes, mapa, créditos) uno por uno, Windows y pantalla completa.

## Consecuencias

- **A favor:** ninguna pantalla con cinta deja restos dibujados en la siguiente.
- **En contra o riesgos:** ninguno conocido.
- **Lo que cambia para quien venga después:** si algo más saca el `flashSprite` de una cámara fuera de `FlxG.game`, tiene que guardarlo igual (trampa nº 33).

## Pendiente

- [ ] Decidir si la transición de la cinta debe dejar quieto el OSD (Opción B), como dice su comentario.
- [ ] Zyra: entrar a Limbo desde el menú y comprobar que ya no sale la línea.
