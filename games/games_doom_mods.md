# Mods de Doom — biblioteca local

Actualización de referencias: **2026-11-29**. Biblioteca: `~/games/doom/mods/`.
Estas son versiones instaladas y seleccionadas, no una auditoría exhaustiva. Se conservan las versiones viejas de la primera revisión, salvo Guncaster, Wrath of Cronos y Shades of Doom, de los que quedó solo la última versión.

## Versiones y rutas

Las rutas de la tabla son relativas a `~/games/doom/mods/`.

| Mod | Versión | PK3 principal |
|---|---|---|
| Project Brutality | 0.4.1 | `zdoom/brutal/project_brutality_master_merge/PB-0_4_1.pk3` |
| Brutal Hexen RPG | **8.0 beta** | `zdoom/brutal/brutal_hexen/BrutalHexenRPG_V8.0_beta.pk3` |
| Brutal Heretic RPG | 6.5 | `zdoom/brutal/brutal_heretic/BrutalHereticRPG_V6.5.pk3` |
| Brutal Doom Black Edition | 3.38 | `zdoom/brutal/brutal_doom_black_edition/bdbe_v3.38.pk3` |
| Doom Incarnate | 4.0.3 | `zdoom/gameplay/doom_incarnate/DoomIncarnate-v4.0.3.pk3` |
| Walpurgis | 1.0A | `zdoom/gameplay/walpurgis/walpurgis-jt-1.0a.pk3` |
| Trailblazer | 1.5e | `zdoom/gameplay/trailblazer/trailblazer_v1.5e.pk3` |
| Dusted's Pandemonia | 2.6.7.5 | `zdoom/gameplay/dusted_s_pandemonia/Pandemonia-v2.6.7.5.pk3` |
| Samsara Reincarnation | **2.2.1 Public Beta** | `zdoom/randomizer/samsara/reincarnation/SamsaraReincarnation_v2.2.1-PublicBeta.pk3` |
| Samsara ReMixer | **1.2.3 Public Beta** | `zdoom/randomizer/samsara/remixer/SamsaraReMixer_v1.2.3-PublicBeta.pk3` |
| Guncaster | [4.1](https://gitlab.com/outrageous-productions/the-guncaster/-/releases/4.1) | `zdoom/gameplay/guncaster/Guncaster-4.1.pk3` |
| Wrath of Cronos | [V3A](https://forum.zdoom.org/viewtopic.php?t=35846) | `zdoom/gameplay/wrath_of_cronos/woc_v3a.pk3` |
| Shades of Doom | [4.1](https://forum.zdoom.org/viewtopic.php?t=57310) | `zdoom/randomizer/shades_of_doom/1Shades41.pk3` |

Brutal Doom sigue teniendo dos ramas distintas: `zdoom/brutal/brutal_doom/brutal22test6.pk3` (**beta**) y Community Expansion en `zdoom/brutal/brutal_doom_community_expansion/brutalv21.50.1.pk3`. La estable original es `zdoom/brutal/brutal_doom/brutalv21.pk3`. No mezclar estas ramas ni confundir Project Brutality oficial con Badass Edition.

## Scripts de lanzamiento

Las rutas compartidas están en `~/src/scripts/games/_common_mods_zdoom.sh`; los perfiles actualizados de UZDoom importan ese archivo para no mantener versiones duplicadas.

```shell
~/src/scripts/games/uzdoom_doom2_projectbrutality.sh
~/src/scripts/games/uzdoom_heretic_brutal.sh
~/src/scripts/games/uzdoom_hexen_brutal.sh
```

Estos perfiles eligen un mapa al azar. Los de Hexen usan **8.0 beta**. Conservan su selección previa de recursos: Hexen carga texturas HD y música; Heretic carga sólo música además del mod. No se agregaron addons de coop ni se aplicaron los INI incluidos por los autores.

El lanzador interactivo también toma Project Brutality 0.4.1 y Relighting 4.0165b de las variables comunes. Puede comprobarse sin abrir el juego ni marcar mapas como jugados:

```shell
~/src/scripts/games/doom_random_launcher.sh --dry-run
```

`launchGzdoom.sh --brutal` conserva su rama **Community Expansion 21.50.1** para Doom; para Heretic usa 6.5 y para Hexen 8.0 beta. No equivale al perfil de Brutal Doom 22 Test 6 de los otros scripts.

```shell
~/src/scripts/games/launchGzdoom.sh --iwad doom2 --wad "$HOME/games/doom/maps/doom2/vanilla/resurgence/resurge.wad" --brutal
```

## Lanzamiento mínimo y orden de carga

Elegir **un mod base por vez**. Para probar los mods de Doom de la tabla, ajustar `mod` y usar el IWAD correspondiente; Walpurgis también funciona con Heretic y Hexen y requiere GZDoom 4.13.1 o posterior.

```shell
engine="$HOME/src/UZDoom/build/uzdoom"
game_dir="$HOME/games/doom"
mod="$game_dir/mods/zdoom/brutal/project_brutality_master_merge/PB-0_4_1.pk3"
"$engine" -noautoload -config "$game_dir/config/zdoom/config_zdoom.ini" \
  -iwad "$game_dir/maps/iwads/doom2.wad" -file "$mod" \
  -savedir "$game_dir/savegames/doom2/" -skill 3 -warp 1
```

Para GZDoom compilado, sustituir el motor por `~/src/gzdoom/build/gzdoom`.

### Heretic 6.5 y Hexen 8.0 beta, sin extras

```shell
~/src/UZDoom/build/uzdoom -noautoload \
  -config ~/games/doom/config/zdoom/config_zdoom_heretic.ini \
  -iwad ~/games/doom/maps/iwads/heretic.wad \
  -file ~/games/doom/mods/zdoom/brutal/brutal_heretic/BrutalHereticRPG_V6.5.pk3 \
  -savedir ~/games/doom/savegames/heretic/ -skill 3 -warp 1 1

~/src/UZDoom/build/uzdoom -noautoload \
  -config ~/games/doom/config/zdoom/config_zdoom_hexen.ini \
  -iwad ~/games/doom/maps/iwads/hexen.wad \
  -file ~/games/doom/mods/zdoom/brutal/brutal_hexen/BrutalHexenRPG_V8.0_beta.pk3 \
  -savedir ~/games/doom/savegames/hexen/ -skill 3 -warp 1
```

### Samsara: cargar Reincarnation antes de ReMixer

```shell
~/src/UZDoom/build/uzdoom -noautoload \
  -config ~/games/doom/config/zdoom/config_zdoom.ini \
  -iwad ~/games/doom/maps/iwads/doom2.wad -file \
  ~/games/doom/mods/zdoom/randomizer/samsara/reincarnation/SamsaraReincarnation_v2.2.1-PublicBeta.pk3 \
  ~/games/doom/mods/zdoom/randomizer/samsara/remixer/SamsaraReMixer_v1.2.3-PublicBeta.pk3 \
  -savedir ~/games/doom/savegames/doom2/ -skill 3 -warp 1
```

Ambos archivos son **Public Beta**. No cargar simultáneamente las versiones viejas de Samsara. No se garantiza compatibilidad de partidas guardadas entre versiones.

## Opcionales: no cargar todo junto

- **Guncaster:** cargar `Guncaster-4.1.pk3` y, si se quiere el addon oficial, `Guncaster-Addon-4.1.pk3` después. El `meta.ini` mantiene el addon activado.
- **Wrath of Cronos:** para Hexen, solo `woc_v3a.pk3`. Para Doom, Heretic o Strife, cargar la base, luego `woc_nothexen.pk3` y luego **un solo** parche: `woc_v3doompatch.pk3`, `woc_v3hereticpatch.pk3` o `woc_v3strifepatch.pk3`, respectivamente. Para los monstruos opcionales de Doom, agregar `woc_v3doommonsters.pk3` al final. El parche de Strife emitió diagnósticos de luces dinámicas en UZDoom, aunque completó `-norun`.
- **Shades of Doom:** `1Shades41.pk3` es la base; `2SoDWolf.pk3`, `3SoDKeen.pk3`, `4SoDGore.pk3` y `5SoDInvi.pk3` son opcionales y van después. Los PK3 de `compat/` solo se usan con el mod de gameplay correspondiente.

- **Doom Incarnate:** `DoomIncarnate-ZMovement.pk3` va después de `DoomIncarnate-v4.0.3.pk3`, si se quiere ese movimiento.
- **Brutal Hexen:** recursos en `zdoom/brutal/brutal_hexen/Hexen_v8.0_beta/`. Texturas: `2_HD_TEXTURES/hexen_gz.pk3`; música: `3_HEXEN64_MUSIC/3_HEXEN64.wad`.
- **Brutal Heretic:** recursos en `zdoom/brutal/brutal_heretic/Heretic-Shadow_Collection_v6.5/`. Texturas: `2_HD_TEXTURES/heretic_gz.pk3`; música: `3_HD_SOUNDTRACK/H20MUS.wad`.
- **Black Edition:** voces/pisadas en `zdoom/brutal/brutal_doom_black_edition/addons_v3.38/`. Elegir alternativas, no todas las voces a la vez.
- **Pandemonia:** Anarchy Monsters 1.4.5.3, Anarchy Weapons 1.4.5.2, Ascension 0.5, Cards 1.2.3, Insurrection 1.4.4.3 y Renovation 0.6 están junto al mod base. Consultar `docs_2.6.7.5/Pandemonia File Guide.docx` antes de combinarlos. Cards necesita una versión compatible de Corruption Cards, no incluida en esta actualización.
- **Walpurgis:** el alias antiguo `hexen_walpurgis/meta.ini` apunta al PK3 compartido de `../walpurgis/`; no necesita otra copia.

Los `args` de los `meta.ini` actualizados seleccionan el mod base actual y documentan opcionales; no enumeran todas las versiones históricas para cargarlas juntas. Los generadores de metadatos son herramientas de inventario: regenerarlos puede perder esta selección y los campos añadidos; revisar el diff antes de aceptar sus resultados.

## Verificaciones y advertencias

Pruebas de regresión de los lanzadores, sin abrir motores ni modificar partidas:

```shell
python3 -m unittest discover -s ~/src/scripts/games/tests -v
```

Usan la biblioteca local para verificar rutas y sustituyen UZDoom/GZDoom/Flatpak por capturadores de argumentos en un HOME temporal. `DOOM_LIBRARY` permite indicar otra biblioteca; si no está disponible, las pruebas se omiten.

Los respaldos, descargas temporales y reportes de la actualización del 2026-11-15 se eliminaron a pedido. Las versiones instaladas y las pruebas de los lanzadores se conservan; ya no hay una copia automática de los metadatos o scripts anteriores.

Los PK3 instalados pasaron comprobación de integridad y diez pruebas de inicialización `UZDoom -norun`. Ese motor devuelve intencionalmente 1337, visto como **57 en POSIX**, al completar ese modo: no tratarlo como error genérico. Hay diagnósticos recuperables, especialmente de Brutal Hexen/Heretic. Esto **no** garantiza gameplay ni compatibilidad de todas las combinaciones de addons.

Para usar una versión anterior que todavía esté en la biblioteca, seleccionar su PK3 y sus recursos de la misma versión y ajustar manualmente los metadatos y las variables del lanzador. No sobrescribir la configuración personal con los INI suministrados por los mods. La compatibilidad de partidas entre versiones no está garantizada.

Russian Overkill sigue en 3.0e según el enlace del autor; no se sustituyó por la variante 3.0.1f de procedencia no confirmada. SpriteShadow 2.0 está integrado en GZDoom moderno: no hace falta agregar un PK3 redundante.
