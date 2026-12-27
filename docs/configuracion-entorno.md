# Oxygen · Fase 2 · Configuración del entorno local

Guía para preparar Ubuntu Server en cada equipo del grupo. Se parte de un clon de Oxygen con Git instalado. Las descargas corresponden a Linux x64. Antes de continuar, comprobar con `uname -m` que aparece `x86_64`.

## 1. Comprobar la firma de los commits

Desde la raíz del proyecto, comprobar primero la configuración existente.

```bash
git remote -v
git config user.email
git config gpg.format
git config user.signingkey
git config commit.gpgsign
ls -l ~/.ssh/*.pub
```

Si ya se firma con SSH y los commits propios aparecen como **Verified** en GitHub, se puede pasar al apartado 2. La configuración global también se aplica a Oxygen salvo que el clon tenga otra configuración.

Cada integrante puede reutilizar su propio par de claves. En los comandos siguientes, se sustituye `id_ed25519.pub` por el nombre de la clave pública elegida. Solo si se necesita una clave nueva, se ejecuta este comando con el correo asociado a GitHub, sin sobrescribir claves existentes.

```bash
ssh-keygen -t ed25519 -C "correo-asociado-a-GitHub"
```

La clave pública se registra en la **cuenta personal de GitHub**. Desde la foto de perfil, abrir [Settings → SSH and GPG keys](https://github.com/settings/keys).

- Si figura como **Signing Key**, ya está registrada para firmar.
- Si solo figura como **Authentication Key**, se añade la misma clave pública una segunda vez como **Signing Key**.
- Si aún no figura en la cuenta, se añade como **Signing Key**.

Para añadirla, pulsar **New SSH key**, elegir **Signing Key** y pegar únicamente la salida del siguiente comando. La clave privada permanece en el equipo.

```bash
cat ~/.ssh/id_ed25519.pub
```

No hace falta subir ninguna clave al repositorio compartido. Si la firma aún no está configurada, desde la raíz de Oxygen se ejecutan estos comandos con `--local` para aplicarla únicamente a este clon.

```bash
git config --local gpg.format ssh
git config --local user.signingkey "$HOME/.ssh/id_ed25519.pub"
git config --local commit.gpgsign true
git config --local tag.gpgsign true
```

Comprobar en el siguiente commit de la rama de trabajo que aparece **Verified**. La firma SSH también permite utilizar un remoto HTTPS.

## 2. Instalar Gitleaks y pre-commit

Gitleaks busca credenciales en el código. Con pre-commit se revisan los cambios preparados mediante `git add` antes de crear cada commit. El hook `gitleaks-system` necesita que Gitleaks esté instalado en el equipo.

### 2.1. Instalación

Se instalan pre-commit y wget. Si Gitleaks ya está disponible, se puede pasar a la comprobación de versiones.

```bash
sudo apt update
sudo apt install pre-commit wget
```

Se descarga Gitleaks 8.30.1 en una carpeta temporal, se comprueba la suma SHA-256 y se instala el ejecutable.

```bash
(
  set -e
  cd "$(mktemp -d)"
  base=https://github.com/gitleaks/gitleaks/releases/download/v8.30.1
  archivo=gitleaks_8.30.1_linux_x64.tar.gz
  wget "$base/$archivo" "$base/gitleaks_8.30.1_checksums.txt"
  grep -F "$archivo" gitleaks_8.30.1_checksums.txt | sha256sum -c -
  tar -xzf "$archivo" gitleaks
  sudo install -m 755 gitleaks /usr/local/bin/gitleaks
)
```

Se comprueban las versiones.

```bash
pre-commit --version
gitleaks version
```

### 2.2. Activación en cada clon

Desde la raíz de Oxygen se comprueba que la rama contiene el archivo de configuración.

```bash
ls -l .pre-commit-config.yaml
```

Si el archivo todavía no está disponible, se deja la activación pendiente hasta que la rama lo incluya. Una vez disponible, se ejecuta lo siguiente en cada clon.

```bash
pre-commit install
pre-commit run --all-files
```

El resultado esperado al ejecutar el hook es **Passed**. Si aparece **Skipped**, la comprobación se ha omitido. El hook revisa los cambios preparados. Para revisar el directorio completo y el historial local se utilizan, respectivamente, estos comandos.

```bash
gitleaks dir . --redact
gitleaks git . --redact
```

La opción `--redact` oculta los valores sensibles en la salida.

## 3. Preparar CodeQL en local (opcional)

Cada integrante puede analizar sus cambios antes de subirlos a GitHub y comprobar si una corrección resuelve el problema sin esperar a que se ejecute el pipeline.

### 3.1. Instalación y enlace simbólico

Si `codeql version` ya funciona, se puede pasar al apartado 3.2. Para una instalación nueva se descarga el [paquete oficial de CodeQL 2.27.7](https://github.com/github/codeql-action/releases/tag/codeql-bundle-v2.27.7). Si ya existe `/opt/codeql` o `/usr/local/bin/codeql`, se revisa la instalación anterior antes de continuar.

```bash
(
  set -e
  cd "$(mktemp -d)"
  wget https://github.com/github/codeql-action/releases/download/codeql-bundle-v2.27.7/codeql-bundle-linux64.tar.gz
  sudo tar -xzf codeql-bundle-linux64.tar.gz -C /opt
  sudo ln -s /opt/codeql/codeql /usr/local/bin/codeql
)
```

El enlace simbólico permite ejecutar `codeql` desde cualquier directorio. Como Ubuntu suele incluir `/usr/local/bin` en la variable `PATH`, no hace falta añadir `/opt/codeql` a esa variable.

### 3.2. Comprobación

Se comprueban la ruta del ejecutable, la versión y los paquetes disponibles.

```bash
command -v codeql
codeql version
codeql resolve packs
```

### 3.3. Creación de la base de datos de la API

Desde la raíz de Oxygen se crea una base de datos con el código de la API. Se guarda fuera del repositorio para evitar incluirla en un commit.

```bash
codeql database create ../db-oxygen \
  --language=javascript \
  --source-root=Oxygen8Service
```

Con `--source-root` se selecciona la carpeta de la API. En este ejemplo no hacen falta exclusiones adicionales mediante `paths-ignore`. Esa opción filtra las rutas que se analizan y es independiente de la variable `PATH` del sistema.

### 3.4. Análisis de seguridad

Para probar el análisis se ejecutan las consultas de seguridad ampliadas de JavaScript y se guarda el informe SARIF junto a la base de datos.

```bash
codeql database analyze ../db-oxygen --download \
  codeql/javascript-queries:codeql-suites/javascript-security-extended.qls \
  --format=sarif-latest --output=../codeql.sarif

ls -lh ../codeql.sarif
```

La base de datos refleja el código del momento en que se creó. Para comprobar cambios posteriores, se genera otra base de datos en una carpeta nueva y se utiliza esa misma ruta en el comando de análisis.
