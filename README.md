# OpenTepache packages

*Español · [English](README.en.md)*

Recetas del repositorio APT [OpenTepache](https://apt.opentepache.org): herramientas de
desarrollo recientes empaquetadas como `.deb` firmados para Debian (`bookworm`, `trixie`, `sid`)
y Ubuntu (`noble`, `resolute`, `stonking`), en `amd64` y `arm64`.

**¿Quieres instalar los paquetes?** Sigue la [guía del usuario](docs/usuario.md).

## Qué hay aquí

| Ruta | Qué es |
|---|---|
| `packages/<p>/<p>.yaml` | manifiesto de cada paquete: versión, artefactos de upstream, licencia, archivos |
| `packages/<p>/<p>.lock.yaml` | sha256 verificados de cada artefacto (lockfile) |
| `packages/<p>/debian/` | solo en paquetes compilados desde el código fuente (nivel 2) |
| `config/debfactory.yaml` | configuración del repositorio: suites, arquitecturas, firma, repositorios comunitarios conocidos |
| `config/licenses.yaml` | licencias aceptadas |
| `repo/state.yaml`, `repo/audit.jsonl` | qué está publicado y el registro de cada publicación (los escribe el pipeline) |
| `debfactory.version` | versión de la herramienta que construye y publica |
| `.github/workflows/` | el pipeline: `pr.yml` prueba cada PR y `main.yml` publica |

Cada cambio integrado en `main` se construye, pasa lintian, se prueba instalándolo en un
contenedor limpio de cada suite y arquitectura, y solo entonces se firma y se publica. Cada
`.deb` publicado tiene una entrada en `repo/audit.jsonl` con el commit que lo produjo.

## Gratis, para siempre

OpenTepache es gratis: instalar y actualizar sus paquetes no cuesta nada y no pide registro ni
cuenta. Busca seguir siéndolo para siempre.

Mantenerlo sí cuesta: el almacenamiento y la transferencia de los paquetes, y el equipo que los
construye, prueba y firma. Con el tiempo buscaremos cómo cubrir esos costos, con donaciones
voluntarias o algún otro medio, justamente para que siga siendo gratis. Apoyar el proyecto nunca
será un requisito para usarlo.

## Contribuir

1. **Antes de proponer un paquete**, comprueba que aporta algo:
   - su autor no publica un repositorio APT oficial;
   - la versión en Debian estable no está al día con la última versión estable de upstream;
   - ningún repositorio comunitario de `config/debfactory.yaml` (`community_repos`) lo
     distribuye **gratis, sin registro y al día**. Los repositorios de pago o con suscripción
     no cuentan.
2. **Solo versiones estables**: nada de alpha, beta, rc, preview, nightly, tip, canary, dev ni
   releases marcadas como pre-release por upstream.
3. Abre un PR con el manifiesto (`packages/<p>/<p>.yaml`), explicando en `value` por qué aporta valor.
4. **Lockfile** (`packages/<p>/<p>.lock.yaml`): lo genera
   [`debfactory`](https://github.com/opentepache/debfactory), que descarga los artefactos de
   upstream, los verifica contra sus checksums y pasa el filtro de licencias. Usa la versión que
   fija `debfactory.version`; en la raíz del repositorio (Linux; cambia `amd64` por `arm64` si
   hace falta):

   ```sh
   v=$(cat debfactory.version)
   curl -fsSLO https://github.com/opentepache/debfactory/releases/download/tool-$v/debfactory-linux-amd64
   curl -fsSLO https://github.com/opentepache/debfactory/releases/download/tool-$v/SHA256SUMS
   sha256sum --ignore-missing -c SHA256SUMS
   install -m 755 debfactory-linux-amd64 ~/.local/bin/debfactory
   rm debfactory-linux-amd64 SHA256SUMS
   debfactory lock <p>
   ```

   Sube el lockfile en el mismo PR. Para una versión nueva de un paquete que ya existe, cambia
   la versión en el manifiesto y vuelve a correr `debfactory lock <p>`.

   Si no puedes generarlo, tienes dos opciones:
   - abre el PR sin lockfile: el check fallará en la coherencia del lockfile, y el mantenedor lo
     genera y lo sube a la rama de tu PR (deja marcado *Allow edits by maintainers*);
   - o [abre un issue para solicitar el paquete](https://github.com/opentepache/packages/issues/new?template=solicitar-paquete.yml)
     y el mantenedor se encarga del manifiesto y del lockfile.
5. El código de un PR de un fork se ejecuta solo cuando el mantenedor lo aprueba, sin acceso a
   la llave de firma ni a credenciales.

Las reglas completas están en la constitución del proyecto; las de arriba son las que afectan a
una contribución.

## Licencia

Las recetas y la configuración de este repositorio están bajo licencia [MIT](LICENSE). Cada
paquete conserva la licencia de su upstream.
