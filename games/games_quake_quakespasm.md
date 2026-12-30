# Usage

Ejecutable local: `~/src/quakespasm/Quake/quakespasm`

```shell
$ ~/src/quakespasm/Quake/quakespasm -width 1920 -height 1080 -fullscreen -basedir ~/games/quake/ -heapsize 256000 -zone 4096 -game GAME_DIR +map MAP_BSP +skill 1 +exec ~/games/quake/id1/autoexec.cfg -fitz
$ ~/src/quakespasm/Quake/quakespasm -width 1920 -height 1080 -fullscreen -basedir ~/games/quake/ -heapsize 256000 -zone 4096 -game GAME_DIR +map MAP_BSP +skill 1 +mlook +r_particles 2 +r_lerpmodels 0 +r_lerpmove 0 +r_viewmodel_quake 1 +r_scale 3 +scr_ofsx -2.8 +scr_sbaralpha 1 +v_gunkick 2 +gamma 1.2 +contrast 1.5 +fov 85 +fog 0.02 -fitz
> D:\Games\quakespasm\quakespasm.exe -width 1920 -height 1080 -fullscreen -basedir D:\Games\quake -heapsize 256000 -zone 4096 -game GAME_DIR +map MAP_BSP +skill 1 +exec D:\Games\quake\id1\autoexec.cfg -fitz
```

## Selector con dmenu

```sh
~/bin/quake-maps
# También: ~/src/scripts/common/desktop/dmenu_quake.sh
```

Implementado en un único script POSIX `sh`, sin Python. Usa utilidades POSIX,
dmenu y Quakespasm. Busca en `~/games/quake/<game>/`: muestra los paths completos
de los BSP sueltos bajo `maps/` y una entrada `pak0.pak` por mod empaquetado.
`-basedir` es `~/games/quake`; `-game` es el subdirectorio del mod, no `maps`.
Para `id1` se omite `-game`; hipnotic, rogue y quoth usan su opción específica.

Al seleccionar `pak0.pak`, el motor carga los PAK numerados del mod y el script
intenta arrancar en `start`. No inspecciona los PAK ni comprueba que ese mapa
exista. Si el mod tiene otro mapa de entrada, usar `map nombre` en la consola
del juego. No lista mapas internos de los PAK ni paquetes sin `pak0.pak`.
Los `.map` son fuentes de edición: primero deben compilarse a `.bsp`.
Los PAK numerados se cargan hasta el primer número ausente, igual que el motor.
Los PAK tienen prioridad sobre archivos sueltos con el mismo nombre de mapa.
Los nombres de archivo con saltos de línea no son compatibles con el menú.

Se conserva la configuración del primer comando, ejecutando el autoexec y
fijando skill antes de cargar el mapa. El log queda en
`~/.cache/quake-launcher/quakespasm.log` (o bajo `XDG_CACHE_HOME`).
Esc cancela. `quake-maps --list` permite inspeccionar el catálogo sin abrir dmenu.
No detecta dependencias de otros mods ni garantiza compatibilidad con mapas
que requieren otro motor: esos casos necesitan opciones específicas.

## Random map bsp file game:
```shell
$ mapfile=$(find ~/games/quake/*/maps/*.bsp -type f | shuf -n 1) && ~/src/quakespasm/Quake/quakespasm -width 1920 -height 1080 -fullscreen -basedir ~/games/quake/ -heapsize 256000 -zone 4096 -game $(awk -F/ '{print $6}' <<< "${mapfile}") +map $(basename -- "${mapfile%.*}") +skill 1 +exec ~/games/quake/id1/autoexec.cfg -fitz && echo ${mapfile}
$ mapfile=$(find ~/games/quake/*/{maps/*.bsp,pak0.pak} -type f | shuf -n 1) && ~/src/quakespasm/Quake/quakespasm -width 1920 -height 1080 -fullscreen -basedir ~/games/quake/ -heapsize 256000 -zone 4096 -game $(awk -F/ '{print $6}' <<< "${mapfile}") +map $(basename -- "${mapfile%.*}") +skill 1 +exec ~/games/quake/id1/autoexec.cfg -fitz && echo ${mapfile}
$ mapfile=$(find ~/games/quake/*/{maps/*.bsp,pak0.pak} -type f | shuf -n 1) && if [ $(basename -- "${mapfile%.*}") != "pak0" ]; then mapname=$(basename -- "${mapfile%.*}"); else mapname=start; fi && ~/src/quakespasm/Quake/quakespasm -width 1920 -height 1080 -fullscreen -basedir ~/games/quake/ -heapsize 256000 -zone 4096 -game $(awk -F/ '{print $6}' <<< "${mapfile}") +map ${mapname} +skill 1 +exec ~/games/quake/id1/autoexec.cfg -fitz && echo ${mapfile}
```

## MULTIPLAYER
### Server create:
```shell
$ ~/src/quakespasm/Quake/quakespasm -width 1280 -height 720 -window -nocdaudio -basedir ~/games/quake/ -ip 192.168.19.164 -dedicated +deathmatch 0 +coop 1 +teamplay 1
```
### Server connect:
```shell
$ ~/src/quakespasm/Quake/quakespasm -width 1280 -height 720 -window -nocdaudio -basedir ~/games/quake/ +connect 192.168.19.164 +color 0 0
```

## Console screenshot
```text
+notarget +crosshair 0 +r_drawviewmodel 0 +viewsize 120
```

## Old-school look
```text
+r_particles 2 +r_lerpmodels 0 +r_lerpmove 0 +r_viewmodel_quake 1 +r_scale 3 +scr_ofsx -2.8 +scr_sbaralpha 1 +v_gunkick 2 +gamma 1.2 +contrast 1.5 +fov 85 +fog 0.02 +gl_texturemode 1
```
