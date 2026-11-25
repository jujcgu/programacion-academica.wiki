# Guía de Instalación y Actualización: Skill `java-springboot`

Esta guía detalla cómo instalar, verificar, utilizar y mantener actualizada la skill **`java-springboot`** (`github/awesome-copilot`) para **Claude Code** y **Google Antigravity** en Windows.

---

## 1. Requisitos previos

1. **Node.js 18 o superior:** Necesario para ejecutar el CLI de `skills.sh` mediante `npx`. Verifica tu versión en PowerShell:
   ```powershell
   node -v
   npx -v
   ```
2. **Permisos para enlaces simbólicos (symlinks) en Windows:** El instalador crea la carpeta base en `.agents\skills\` (para Antigravity) y genera un enlace simbólico en `.claude\skills\` (para Claude Code). Para evitar errores de permisos (`EPERM`), cumple una de estas condiciones:
   * Activa el **Modo de desarrollador** en Windows 11 (**Configuración → Sistema → Para programadores → Modo de desarrollador**) para trabajar desde cualquier terminal normal (como la integrada de VS Code).
   * O ejecuta PowerShell como **Administrador**.

---

## 2. Instalación paso a paso

### Paso 1: Ubicarse en la raíz del proyecto
Abre PowerShell y navega hasta la carpeta raíz de tu proyecto Spring Boot (donde se encuentra tu `pom.xml` o `build.gradle`).

> **Importante:** Si abriste PowerShell como Administrador, la consola iniciará en `C:\WINDOWS\System32`. Cambia de directorio antes de instalar para evitar errores de escritura en carpetas del sistema.

```powershell
cd C:\ruta\a\tu-proyecto-springboot
```

* **Verificación:** El prompt de la terminal debe mostrar la ruta de tu proyecto y no `System32`.

---

### Paso 2: Ejecutar el instalador de `skills.sh`

Elige el alcance de instalación según tus necesidades:

#### Opción A: Instalación por proyecto (recomendada)
Instala la skill únicamente dentro del repositorio actual:

```powershell
npx skills add [https://github.com/github/awesome-copilot](https://github.com/github/awesome-copilot) --skill java-springboot -a claude-code -a antigravity -y
```

#### Opción B: Instalación global (`-g`)
Deja la skill disponible para todos los proyectos de tu usuario en el equipo:

```powershell
npx skills add [https://github.com/github/awesome-copilot](https://github.com/github/awesome-copilot) --skill java-springboot -a claude-code -a antigravity -g -y
```

* **Verificación:** La consola debe mostrar `Installation complete` y confirmar que la skill quedó vinculada para ambos agentes (`universal: Antigravity` y `symlinked: Claude Code`) sin bloques de error `EPERM`.

---

### Paso 3: Verificar los archivos instalados

Comprueba que tanto la carpeta principal como el enlace simbólico contengan el archivo `SKILL.md` y la subcarpeta `references`:

* **Si instalaste por proyecto:**
  ```powershell
  Get-ChildItem .agents\skills\java-springboot, .claude\skills\java-springboot
  ```

* **Si instalaste de forma global:**
  ```powershell
  Get-ChildItem ~\.agents\skills\java-springboot, ~\.claude\skills\java-springboot
  ```

| Alcance | Google Antigravity | Claude Code |
| :--- | :--- | :--- |
| **Proyecto (local)** | `.agents\skills\java-springboot\SKILL.md` | `.claude\skills\java-springboot\SKILL.md` |
| **Usuario (global)** | `~\.agents\skills\java-springboot\SKILL.md` | `~\.claude\skills\java-springboot\SKILL.md` |

---

## 3. Cómo usar la skill en cada agente

### En Claude Code
Inicia `claude` en la terminal de tu proyecto y utiliza cualquiera de estas dos modalidades:

1. **Invocación explícita (slash command):** Fuerza la lectura de las reglas antes de generar código:
   ```text
   /java-springboot Revisa el pom.xml y la estructura de paquetes de este proyecto e indícame qué versión de Spring Boot, Java y convenciones detectaste.
   ```
2. **Activación automática:** Al pedir crear controladores REST, DTOs con validación, servicios transaccionales, repositorios JPA o pruebas con Testcontainers, Claude Code detectará el contexto y cargará `SKILL.md` automáticamente.

### En Google Antigravity
Abre el workspace del proyecto (si ya estaba abierto, inicia un chat nuevo con el agente para que indexe `.agents\skills\`):

1. **Activación automática:** Al trabajar sobre archivos `.java`, `pom.xml` o `build.gradle`, Antigravity leerá `SKILL.md` en su fase de análisis antes de proponer cambios.
2. **Invocación directa en el prompt:**
   ```text
   Usa la skill java-springboot para auditar la capa de servicios y repositorios JPA de este módulo antes de implementar nuevos endpoints.
   ```

---

## 4. Configuración recomendada para Git

* **Si deseas versionar las skills en el repositorio del equipo:** Asegúrate de que Git conserve los enlaces simbólicos en Windows ejecutando:
  ```powershell
  git config core.symlinks true
  ```
* **Si prefieres mantener las skills solo en tu entorno local:** Agrega ambas carpetas al archivo `.gitignore` del proyecto:
  ```gitignore
  .agents/
  .claude/
  ```

---

## 5. Guía de actualización

Cuando `github/awesome-copilot` publique mejoras o soporte para nuevas versiones de Spring Boot, actualiza la skill siguiendo cualquiera de estos dos métodos.

### Método 1: Verificar y actualizar con el CLI (recomendado)

1. **Ubícate en la raíz del proyecto** (omite este paso si la instalaste con `-g`):
   ```powershell
   cd C:\ruta\a\tu-proyecto-springboot
   ```

2. **Comprueba si existen nuevas versiones disponibles:**
   ```powershell
   npx skills check
   ```
   *(Añade `-g` al final si deseas revisar las skills globales).*

3. **Descarga e instala las actualizaciones pendientes:**
   ```powershell
   npx skills update
   ```
   *(Añade `-g` al final si actualizas una instalación global).*

* **Verificación:** Al actualizarse `.agents\skills\java-springboot`, el enlace simbólico `.claude\skills\java-springboot` refleja los cambios automáticamente para Claude Code.

---

### Método 2: Reinstalación forzada de la skill

Si deseas sobrescribir únicamente `java-springboot` sin afectar otras skills instaladas, vuelve a ejecutar el comando de instalación en la carpeta del proyecto:

```powershell
npx skills add [https://github.com/github/awesome-copilot](https://github.com/github/awesome-copilot) --skill java-springboot -a claude-code -a antigravity -y
```

---

### Notas posteriores a la actualización

* **Reinicia la sesión activa:** Abre una nueva sesión de terminal en Claude Code o un nuevo chat en Google Antigravity después de actualizar para asegurar que ambos agentes recarguen en memoria la última versión de `SKILL.md`.
* **No edites `SKILL.md` manualmente:** Cualquier cambio directo dentro de `.agents\skills\java-springboot` se sobrescribirá al ejecutar `npx skills update`. Si deseas añadir reglas propias de tu proyecto (arquitectura hexagonal, convenciones de nombres o auditoría), colócalas en `CLAUDE.md` y `.agent\rules\`.