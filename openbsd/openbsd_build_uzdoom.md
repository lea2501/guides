# Compilar UZDoom en OpenBSD

UZDoom se compila desde el código fuente. **Esta receta todavía no se probó en OpenBSD**; la existencia del script no garantiza que la versión actual compile allí.

- Código y versiones: <https://github.com/UZDoom/UZDoom>
- Seguimiento del soporte BSD: <https://github.com/UZDoom/UZDoom/issues/176>

## Con el instalador local

```sh
ksh "$HOME/src/scripts/openbsd/games/install_uzdoom.sh"
```

El script usa `doas` para instalar dependencias y prevé clonar y compilar en `~/src/UZDoom`. Si el repositorio ya está actualizado pero falta el ejecutable (por ejemplo, después de un fallo de compilación), usar los comandos manuales.

## Compilación manual

```sh
doas pkg_add git cmake gmake ninja sdl2 openal bzip2 jpeg libvpx libwebp
mkdir -p "$HOME/src"
# Solo si todavía no existe el checkout:
git clone https://github.com/UZDoom/UZDoom.git "$HOME/src/UZDoom"
```

Con el repositorio ya disponible:

```sh
cmake -S "$HOME/src/UZDoom" -B "$HOME/src/UZDoom/build" -G Ninja \
    -DCMAKE_BUILD_TYPE=RelWithDebInfo -DCMAKE_EXPORT_COMPILE_COMMANDS=ON &&
cmake --build "$HOME/src/UZDoom/build"
```

UZDoom trae su propia copia de ZMusic en el código fuente; esta receta no instala un ZMusic aparte. La compilación no requiere `doas`.

## Comprobar el resultado

En una sesión gráfica, reemplazar la ruta de ejemplo por la de un IWAD propio:

```sh
"$HOME/src/UZDoom/build/uzdoom" -iwad /ruta/a/doom2.wad
```

Para dar la receta por probada, comprobar que se abre el menú y que se puede iniciar un mapa con audio. Registrar la versión de OpenBSD, arquitectura, revisión de UZDoom y cualquier ajuste necesario.
