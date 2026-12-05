# Repositorio APT de debfactory

*Español · [English](user.md)*

debfactory publica versiones recientes de software libre (herramientas de línea de órdenes y de
desarrollo, editores, terminales y otras aplicaciones) que no está al día en Debian ni en Ubuntu,
empaquetado en `.deb` firmados para amd64 y arm64. Cada paquete pasó
lintian y una prueba de instalación real en cada distribución antes de publicarse.

La referencia pública, en inglés y en español, es la portada del repositorio:
<https://apt.opentepache.org/>, con el comando para agregarlo (detecta tu versión) y una página
por paquete. Esta guía documenta los mismos pasos.

| Paquete | Qué es | No disponible en |
|---|---|---|
| `fnm` | gestor de versiones de Node.js | — |
| `bob` | gestor de versiones de Neovim | bookworm (requiere glibc ≥ 2.39; bookworm tiene 2.36) |
| `buf` | herramientas para Protocol Buffers | — |
| `aqua` | gestor declarativo de herramientas CLI | — |
| `ghostty` | emulador de terminal rápido y nativo | bookworm y noble (GTK y libadwaita demasiado viejos); sid (usa `forky`) |
| `k9s` | interfaz de terminal para administrar clústeres de Kubernetes | — |
| `lazygit` | interfaz de terminal para git | — |
| `uv` | gestor rápido de paquetes y proyectos de Python | — |
| `fzf` | buscador difuso de propósito general para la línea de órdenes | — |
| `neovim` | editor de texto basado en Vim, extensible | — |
| `atuin` | historial de la shell en una base de datos con búsqueda | — |
| `lazydocker` | interfaz de terminal para Docker y Docker Compose | — |
| `zls` | servidor de lenguaje (LSP) para Zig | — |
| `superfile` | gestor de archivos para la terminal (orden `spf`) | — |
| `difftastic` | diff estructural que entiende la sintaxis (orden `difft`) | — |
| `hyperfine` | herramienta para medir el tiempo de órdenes (benchmarks) | — |
| `du-dust` | `du` más intuitivo: qué directorios ocupan más (orden `dust`) | — |
| `xh` | cliente HTTP amigable y rápido para la terminal | — |
| `ripgrep` | búsqueda recursiva que respeta `.gitignore` (orden `rg`) | — |
| `starship` | prompt mínimo, rápido y configurable para cualquier shell | — |
| `fresh-editor` | editor de texto para la terminal, fácil y rápido (orden `fresh`) | — |

**Llave del repositorio** (llave maestra; compruébala antes de confiar en el repositorio):

```text
Fingerprint: 7267 1CD2 2168 4BF7 FDCD  FB39 65B2 7897 5D4F E04B
```

## Suites

Elige el valor de `<suite>` según tu distribución. En Debian sid, `/etc/os-release` declara el
codename de testing (`forky`): puedes usar `forky` (los paquetes son los mismos) o `sid`.

| Distribución | `<suite>` |
|---|---|
| Debian 12 | `bookworm` |
| Debian 13 | `trixie` |
| Debian 14 (testing) | `forky` |
| Debian sid (inestable) | `sid` |
| Ubuntu 24.04 LTS | `noble` |
| Ubuntu 26.04 LTS | `resolute` |
| Ubuntu 26.10 | `stonking` |

## Agregar el repositorio

Copia el bloque, cambia `<suite>` por el valor de la tabla y ejecútalo:

```sh debfactory:add
sudo apt-get update && sudo apt-get install -y curl ca-certificates
sudo curl -fsSLo /etc/apt/keyrings/debfactory.gpg https://apt.opentepache.org/debfactory.gpg
sudo tee /etc/apt/sources.list.d/debfactory.sources >/dev/null <<'EOF'
Types: deb
URIs: https://apt.opentepache.org/
Suites: <suite>
Components: main
Architectures: amd64 arm64
Signed-By: /etc/apt/keyrings/debfactory.gpg
EOF
sudo apt-get update
```

La llave solo se usa para este repositorio (`Signed-By`): no afecta a la confianza en los
repositorios de tu distribución.

## Verificar la llave (opcional)

Requiere `gnupg` (`sudo apt-get install -y gnupg`):

```sh debfactory:verify
gpg --show-keys --with-fingerprint /etc/apt/keyrings/debfactory.gpg
```

El fingerprint de la llave maestra (`pub`) debe coincidir con el de arriba. Si no coincide,
quita el repositorio y no instales nada.

## Instalar

```sh debfactory:install
sudo apt-get install -y fnm buf aqua bob k9s lazygit uv ghostty
```

Instala solo los que quieras. En bookworm, sin `bob` ni `ghostty`; en noble y en sid, sin
`ghostty`.

Como backports, el repositorio tiene prioridad baja (`NotAutomatic` y `ButAutomaticUpgrades`):
si tu distribución también tiene un paquete, `apt` instala el suyo, y lo que instales de aquí se
sigue actualizando desde aquí. Hoy pasa con atuin, du-dust, fzf, hyperfine, lazygit, neovim, ripgrep, starship, uv y xh en algunas
versiones de Debian y Ubuntu. Para instalar el de este repositorio, usa la orden de tu versión
(con neovim de ejemplo):

| Distribución | Orden |
|---|---|
| Debian 12 | `sudo apt-get install -t bookworm-opentepache neovim` |
| Debian 13 | `sudo apt-get install -t trixie-opentepache neovim` |
| Debian 14 (testing) | `sudo apt-get install -t forky-opentepache neovim` |
| Debian sid (inestable) | `sudo apt-get install -t sid-opentepache neovim` |
| Ubuntu 24.04 LTS | `sudo apt-get install -t noble-opentepache neovim` |
| Ubuntu 26.04 LTS | `sudo apt-get install -t resolute-opentepache neovim` |
| Ubuntu 26.10 | `sudo apt-get install -t stonking-opentepache neovim` |

Tu versión es la de la línea `Suites:` de `/etc/apt/sources.list.d/debfactory.sources`. En
Debian sid, si agregaste el repositorio con la detección automática, es la de testing (`forky`);
en las derivadas (Linux Mint, Pop!_OS…), la de la versión de la que parten.

## Actualizar

```sh debfactory:upgrade
sudo apt-get update
sudo apt-get upgrade -y
```

Los índices del repositorio caducan a los 30 días de firmarse y se vuelven a firmar cada
semana. Si `apt-get update` dice que el `Release` de `apt.opentepache.org` *is expired*, el
repositorio no se ha refirmado a tiempo: no instales nada de él y avisa abriendo un issue.

## Volver a una versión anterior

El repositorio conserva las últimas 3 versiones de cada paquete. Para ver cuáles hay y volver a
una de ellas:

```sh
apt-cache policy fnm
```

```sh debfactory:downgrade
sudo apt-get install -y --allow-downgrades fnm=<version>
```

Si una versión se retira por un defecto, `apt upgrade` no te la cambia sola: usa este mismo
comando con la versión anterior. Para que `apt upgrade` no vuelva a subirla hasta que quieras,
retenla con `sudo apt-mark hold fnm` (y `sudo apt-mark unhold fnm` para soltarla).

## Cambio de llave

Si se anuncia un cambio de llave, vuelve a descargar el keyring con la segunda línea del
bloque de "Agregar el repositorio":

```sh
sudo curl -fsSLo /etc/apt/keyrings/debfactory.gpg https://apt.opentepache.org/debfactory.gpg
```

El archivo `.sources` no cambia.

## Quitar el repositorio

```sh debfactory:remove
sudo rm -f /etc/apt/sources.list.d/debfactory.sources /etc/apt/keyrings/debfactory.gpg
sudo apt-get update
```

Los paquetes instalados se conservan. Para desinstalarlos también:

```sh
sudo apt-get purge fnm bob buf aqua k9s lazygit uv ghostty fzf neovim atuin lazydocker zls superfile difftastic hyperfine du-dust xh ripgrep starship fresh-editor
```

## Pedir un paquete

¿Falta algún programa? Pídelo abriendo un issue con la plantilla
[Solicitar un paquete](https://github.com/opentepache/packages/issues/new?template=solicitar-paquete.yml).
Se acepta cualquier software libre con versiones estables, siempre que Debian y Ubuntu no tengan su
versión actual y su autor no mantenga un repositorio APT o PPA al día. Si el repositorio te es
útil, [dale una estrella en GitHub](https://github.com/opentepache/packages).
