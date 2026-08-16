# Guía Definitiva y Avanzada de Git y GitHub

Esta guía es una recopilación completa y estructurada de conceptos, comandos de terminal y buenas prácticas para el manejo de versiones con Git y la colaboración en repositorios remotos, partiendo desde los conceptos básicos hasta las estrategias arquitectónicas más avanzadas.

---

## 1. Diferencia entre Git y GitHub

### Git (El Motor Local)
Git es el software de control de versiones distribuido que opera directamente en la máquina local. 
- **Propósito:** Registrar un historial inmutable de cambios en el código fuente.
- **Ventajas:** Permite guardar diferentes versiones de tu código, viajar en el tiempo entre versiones del proyecto, aislar el desarrollo de nuevas características mediante ramas (branches) y revertir errores sin afectar el proyecto principal.
- **Funcionamiento:** Es completamente offline. Toda la base de datos de versiones se almacena en el disco duro.

### GitHub (La Plataforma en la Nube)
GitHub es un servicio de alojamiento (hosting) web que utiliza Git como su infraestructura subyacente.
- **Propósito:** Centralizar repositorios online para facilitar la colaboración distribuida a nivel global.
- **Ventajas:** Permite que múltiples desarrolladores sincronicen su trabajo desde cualquier lugar.
- **Herramientas de Ecosistema:** Añade funciones extra sobre Git, como *Pull Requests* y revisiones de código, *Issues* para organizar tareas, y soporte para integración continua (CI/CD).

---

## 2. Instalación y Configuración Inicial

### Instalación
Se debe descargar el instalador desde la página oficial de Git e instalarlo con las opciones por defecto ("next"). En entornos Windows, es fundamental ejecutar **Git Bash**, ya que emula un entorno de terminal, estandarizando los comandos.

### Configuración de Identidad (Firma Digital)
Al abrir Git por primera vez, es obligatorio registrar una firma digital para identificar quién realiza los cambios. Existen tres niveles jerárquicos de configuración, dándole siempre prioridad al nivel más específico:

1. **Local (`--local`):** Aplica únicamente al repositorio actual. Permite tener un usuario distinto para cada proyecto.
2. **Global (`--global`):** Aplica a todos los repositorios del usuario de la sesión del computador. Es el más utilizado.
3. **System (`--system`):** Aplica a todos los usuarios del sistema operativo de la computadora.

```bash
# Configuración a nivel Global
git config --global user.name "Tu Nombre"
git config --global user.email "tu_correo@ejemplo.com"

# Visualizar datos guardados
git config --global user.name
git config --global user.email
git config --list                 # Muestra todas las configuraciones
git config --global --list        # Muestra solo la configuración global

# Eliminar una configuración específica o completa
git config --global --unset user.email
```
> *Nota: Para eliminar la configuración completa de golpe, puedes borrar físicamente el archivo `.gitconfig` ubicado en tu perfil de usuario (`%userprofile%`).*

### Configuración del Entorno y Editor
El flujo de trabajo en consola genera mucho texto impreso. Para limpiar la vista de la consola, usamos:
```bash
clear
```

Git requiere un editor de texto para redactar mensajes de confirmación (commits) complejos. Para configurar Visual Studio Code (VS Code):
```bash
# core.editor define el editor. 'code' abre VS Code. 
# '--wait' obliga a Git a pausar el proceso en la terminal hasta que cierres el archivo en VS Code.
git config --global core.editor "code --wait"

# Habilitar mensajes con colores en la terminal para facilitar la lectura
git config --global color.ui true
```

### Gestión de Saltos de Línea (CRLF vs LF)
Cada sistema operativo codifica el salto de línea (Enter) de forma distinta:
- Windows usa `\r\n` (CRLF).
- Linux/macOS usa solo `\n` (LF).

Para evitar que Git registre cambios innecesarios al colaborar entre sistemas:
```bash
# En Windows: Convierte a CRLF en tu máquina, pero sube a \n al repositorio.
git config --global core.autocrlf true

# En Linux/macOS: Mantiene \n y bloquea conversiones accidentales a \r\n (input).
git config --global core.autocrlf input
```

---

## 3. Comandos Básicos de Terminal (CLI)

```bash
# Navegación y manipulación de carpetas
pwd                             # Imprime la ruta absoluta en la que estás ubicado (Print Working Directory).
cd nombre_carpeta               # Entrar a una carpeta.
cd ../                          # Regresar una carpeta hacia atrás.
ls                              # Mostrar el contenido del directorio actual.
clear                           # Limpiar todo el texto visible en la consola (útil para no saturarse).
mkdir nombre                    # Crear una nueva carpeta.
mkdir -p cap1/cap2/cap3         # Crear varias carpetas anidadas de una vez.
rmdir nombre                    # Eliminar una carpeta vacía.

# Listados avanzados (ls)
ls -a o ls -la                  # Mostrar archivos ocultos (como .git) con/sin detalle.
ls -l                           # Listar contenido con detalles (permisos, propietario, peso).
ls -lt                          # Ordenar por fecha de modificación.
ls -ltr                         # Ordenar de más antiguos a más nuevos.
ls -lS                          # Ordenar por tamaño.

# Manipulación de archivos
touch carpeta/archivo.txt       # Crear un archivo dentro de una ruta específica.
mv archivo.txt carpeta/         # Mover un archivo a otra carpeta.
mv archivo.txt nuevo_nombre.txt # Renombrar un archivo.
mv carpeta1 carpeta2/           # Mover una carpeta completa.
mv carpeta1 carpeta3            # Renombrar una carpeta, siempre y cuando no exista
rm archivo.txt                  # Eliminar un archivo.

# Modificación directa por terminal
echo "Texto nuevo" > archivo.txt    # Escribir en un archivo (sobrescribe el contenido).
echo "Nueva línea" >> archivo.txt   # Agregar texto al final del documento (sin sobrescribir).
cat archivo.txt                     # Mostrar todo el contenido del archivo en consola.
nano archivo.txt                    # Podemos abrir un editor en la misma terminal, ctrl + o para guardar, ctrl + x para guardar
```

---

## 4. Primeros Pasos y Flujo de Trabajo en Git

Un repositorio es un espacio de almacenamiento para tu proyecto. Al inicializarlo, Git maneja tres áreas lógicas:
1. **Working Directory (Directorio de Trabajo):** La carpeta local donde editas tus archivos.
2. **Staging Area (Área de Preparación):** Donde se preparan y seleccionan los archivos que serán registrados.
3. **Repository (Commit):** El registro histórico definitivo de los cambios.

### Inicialización y Registro
```bash
# Inicializar Git en un proyecto. Crea la carpeta oculta .git y la rama principal (master/main).
git init

# Truco Pro (.gitkeep): Git no rastrea carpetas vacías por defecto. Si necesitas que una carpeta vacía (ej. /logs) exista en el repositorio, crea un archivo vacío llamado '.gitkeep' dentro de ella para forzar a Git a subirla.
touch logs/.gitkeep

# Si deseas destruir un repositorio de Git local, simplemente elimina la carpeta oculta o desde la terminal:
rm -rf .git
```

Subiendo cambios:
```bash
git add archivo.txt             # Sube un archivo específico al área de preparación.
git add .                       # Sube todos los archivos (usar con precaución).
git status                      # Muestra el estado general de los archivos.
git status -s                   # Versión resumida del status.

# Confirmar cambios. Si no incluyes -m, se abrirá VS Code (por tu configuración) para escribirlo.
git commit -m "Mensaje descriptivo"

# Atajo: Confirmar saltando el comando add (solo funciona con archivos previamente rastreados)
git commit -a -m "Mensaje descriptivo"
```

### Modificación y Eliminación con Git
```bash
# Eliminar un archivo para que Git deje de rastrearlo, pero conservándolo en tu PC local.
git rm --cached archivo.txt

# Renombrar un archivo y subirlo al área de preparación automáticamente.
git mv nombre_viejo nombre_nuevo

# Restaurar un archivo eliminado (antes de hacer commit) desde el área de preparación.
git restore archivo.txt

# Sacar un archivo del Staging Area y devolverlo al Working Directory.
git restore --staged archivo.txt

# Descartar todos los cambios locales en un archivo y volver a su estado original del último commit.
git checkout archivo.txt

# Rescatar un archivo específico de un commit antiguo sin afectar el resto del proyecto.
git restore --source=hash_del_commit archivo.txt
```

---

## 5. Análisis del Historial, Diferencias y Concepto de HEAD

### Concepto de HEAD
En Git, `HEAD` es un puntero que indica en qué commit te encuentras posicionado actualmente. Normalmente apunta al último commit de tu rama activa. Todo restablecimiento o comparación toma a `HEAD` como punto de referencia.

### Análisis del Historial (Log) y Cambios
```bash
# Obtener el hash (ID), autor, fecha y mensaje de todos los commits.
git log
git log --oneline               # Resumen: solo los 7 caracteres del hash y el mensaje.
git config --global core.abbrev 10 # Aumentar a 10 caracteres los hash resumidos para evitar cruces.

# Inspeccionar el contenido exacto de un commit (archivos modificados).
git show hash_del_commit        

# Auditoría Forense: Ver quién escribió cada línea de un archivo, en qué commit y cuándo.
git blame archivo.txt

# Ver diferencias a nivel de código
git diff archivo.txt                  # Diferencia entre Staging Area y Working Directory para un archivo.
git diff --staged archivo.txt         # Diferencia entre Commit y Staging Area para un archivo.
git diff hash_1 hash_2                # Comparar dos commits distintos.
git diff --name-only hash_1 hash_2    # Ver solo los nombres de los archivos que cambiaron.
git diff --word-diff hash_1 hash_2    # Ver las diferencias por palabras exactas, no por líneas completas.
git diff --name-only hash_1 hash_2 -- archivo.txt #Ver solo el nombre del archivo que cambio
```

### Viajes en el Tiempo (Reset) y Reescritura
```bash
# Modificar el mensaje o añadir archivos al ÚLTIMO commit (hacer 'git add' primero).
git commit --amend

# Reset: Mover el HEAD a un commit del pasado
git reset --soft hash_commit    # Mueve HEAD, pero lleva todos los cambios posteriores al Staging Area.
git reset --soft HEAD~1         # Truco Pro: Deshace rápidamente el último commit y deja los archivos listos en el Staging Area (Ideal para cuando olvidaste agregar un archivo).
git reset --mixed hash_commit   # Mueve HEAD, deja los cambios en Working Directory pero vacía el Staging.
git reset --hard hash_commit    # Mueve HEAD y DESTRUYE todos los cambios posteriores (Staging y Local).
```

---

## 6. Ramas (Branches) y Fusiones (Merge)

Una rama es una línea de desarrollo independiente. Permite a varios desarrolladores trabajar en características nuevas simultáneamente sin afectar la rama principal (`main` o `master`). Son temporales y específicas.

### Gestión de Ramas
```bash
git branch                      # Listar ramas locales. La rama activa aparece en verde con '*'.
git branch nombre-rama          # Crear una nueva rama basada en el commit actual.
git switch nombre-rama          # Moverse (cambiar de HEAD) a otra rama.
git switch -c rama-nueva        # Atajo: Crear la rama y posicionarse en ella inmediatamente.
git branch -d nombre-rama       # Eliminar una rama (no puedes estar posicionado en ella).
git branch -m nombre-nuevo      # Renombrar la rama actual.
git branch -m viejo nuevo       # Renombrar una rama sin estar posicionado en ella.
```

### Fusión (Merge) y Conflictos
Para integrar cambios, primero posicionate en la rama destino (ej. `main`) y luego fusiona la rama externa:
```bash
git switch main
git merge rama-a-fusionar
```
*Si fusionas por error y deseas devolverlo:*
```bash
git reset --hard hash_anterior_al_merge
```

**Merge Conflict:** Ocurre cuando dos ramas modifican la misma línea de código. Git inserta marcadores visuales (`<<<<<<<`, `=======`, `>>>>>>>`). 
En Visual Studio Code se usa la herramienta "Resolve in Merge Editor":
1. **Accept current change:** Aceptar el cambio de tu rama actual.
2. **Accept incoming change:** Aceptar el cambio que viene de la rama nueva.
3. **Accept both changes:** Conservar ambas modificaciones.
4. **Compare changes:** Evaluar diferencias detalladas.
Una vez que el archivo queda correcto (o se combinan manualmente), se confirma:
```bash
git add archivo_resuelto
git merge --continue
```

---

## 7. Archivo de Ignorados (.gitignore)

El `.gitignore` le dice a Git qué archivos no deben rastrearse ni subirse (contraseñas, archivos generados, etc.).
- Comentarios dentro del archivo: se usa `#`.
```text
# Ejemplos de reglas de ignorado:
*.txt                  # Ignora todos los archivos de texto.
!readme.txt            # Excepción: no ignora el readme.txt
nombre_carpeta/        # Ignora una carpeta entera y su contenido.
!carpeta/importante.js # Excepción dentro de carpeta ignorada.
*nombre.txt            # Ignora archivos que terminan en ciertas palabras (ej. copia.txt).
python*.py             # Ignora archivos que comiencen con la palabra 'python'.
*palabra*.ext          # Ignora si contiene 'palabra' en el centro.
```
> Si añades un archivo al `.gitignore` pero ya estaba rastreado previamente, Git no lo ignorará hasta que lo elimines del caché: `git rm --cached archivo`.

**Gitignore Global:**
Evita crear las mismas reglas por proyecto:
```bash
git config --global core.excludesfile C:/Ruta/.gitignore_global
```

---

## 8. El Ecosistema de GitHub (Repositorio Remoto)

GitHub es el lugar donde centralizas el código. 

### Interfaz Web y Configuración
- **README.md:** Archivo descriptivo del proyecto. Usa `#` para el título principal y `##` para subtítulos.
- **Activity:** Muestra la interacción en el repositorio (Stars = likes, Watching = seguidores, Forks = copias ajenas).
- **Settings:** En este apartado puedes desactivar 'releases' o 'packages', añadir 'Topics' (etiquetas de tecnologías), establecer reglas en 'Danger Zone' (volver el repositorio privado/público, transferirlo a otro usuario, archivarlo en modo lectura o eliminarlo).
- **Issues:** Rastreo de tareas pendientes. Puedes crear *Labels* (etiquetas como bug, docs) y agrupar tareas en un *Milestone* (Hito).

### Conexión y Autenticación
Para subir código se requiere autenticación. Existen dos métodos principales:
1. **Token Clásico:** (Vía HTTPS). Se genera desde *Developer Settings* en GitHub.
2. **Llaves SSH:** (Estándar de la industria). Se genera una llave en tu terminal local (`ssh-keygen`), se vincula a tu cuenta de GitHub, y permite interactuar con repositorios remotos sin necesidad de ingresar contraseñas o tokens constantemente.
```bash
# 1. Enlazar repositorio remoto (origin es el nombre estándar de la conexión).
git remote add origin https://github.com/usuario/repo.git

# 2. Renombrar la rama local principal a main (recomendado).
git branch -M main

# 3. Empujar cambios (El -u vincula la rama local y la remota para que futuros empujes solo requieran 'git push').
git push -u origin main

# Verificar conexiones remotas configuradas:
git remote -v

# Para remover la conexión
git remote remove origin
```

### Descargando Código
- **Git Clone:** Descarga un repositorio entero por primera vez (`git clone URL`).
- **Forks:** Desde GitHub, presionas "Fork" para copiar el repositorio ajeno a tu cuenta personal para poder proponer modificaciones.
  - *Sincronización (Upstream):* Al hacer un Fork, tu repositorio no se actualiza mágicamente si el autor original hace cambios. Para sincronizarlo, debes enlazar el repositorio original a tu máquina: `git remote add upstream URL_ORIGINAL`, luego haces `git fetch upstream` y fusionas los cambios en tu rama.
- **Git Fetch:** Descarga todos los commits y cambios del servidor a tu máquina local pero no los fusiona. Es la forma segura de evaluar cambios.
  - *Comando avanzado de limpieza:* `git fetch --prune` o `git fetch -p`. Borra de tu repositorio local las referencias a ramas remotas que ya fueron eliminadas en GitHub. Vital para mantener el entorno limpio.
- **Git Pull:** Descarga los cambios (fetch) e inmediatamente los fusiona (merge) en tu código local.

### Pull Requests (PR)
Mecanismo para contribuir al código ajeno. Tomas el repositorio de alguien, haces un *Fork*, lo clonas, creas tus commits, los subes a tu GitHub y abres un Pull Request solicitándole al propietario original que evalúe y acepte integrar tus mejoras.

---

## 9. Tareas de Profundización y Comandos Avanzados

Esta sección detalla comandos e implementaciones técnicas avanzadas del ecosistema de Git, explicando la ejecución en consola y el impacto interno en el repositorio.

### 1. TAGS (Etiquetas de Versión y SemVer)
- **Concepto:** Son referencias estáticas (marcadores) que apuntan a un commit específico. Se utilizan universalmente para marcar puntos de lanzamiento de versiones de software (ej. `v1.0.0`).
  - *Versionamiento Semántico (SemVer):* El estándar `Mayor.Menor.Parche` (`v1.0.0`). 
    - Parche (`1.0.1`): Arreglo de bugs menores.
    - Menor (`1.1.0`): Nuevas funcionalidades (compatibles hacia atrás).
    - Mayor (`2.0.0`): Cambios drásticos en la arquitectura (rompe compatibilidad).
- **Comando en Terminal:** 
  - Se ejecuta después de haber hecho el commit que quieres marcar.
  ```bash
  git tag -a v1.0.0 -m "Lanzamiento estable de producción"
  ```
- **¿Qué Sucede?:** Git crea un objeto de etiqueta "anotada" (que incluye el nombre del autor, fecha y un mensaje) y lo vincula al commit en el que se encuentra actualmente el HEAD.
- **Subida al servidor:** 
  ```bash
  git push origin v1.0.0      # Sube una etiqueta específica
  git push origin --tags      # Sube todas las etiquetas locales
  ```
  Las etiquetas no se suben automáticamente con un `git push` regular.

### 2. GIT STASH (Almacenamiento Temporal)
- **Concepto:** Es un "cajón" o portapapeles oculto donde puedes guardar cambios inconclusos sin necesidad de ensuciar el historial haciendo un commit.
- **Comando en Terminal:** 
  ```bash
  git stash
  ```
- **¿Qué Sucede?:** Git toma todos los archivos modificados que está rastreando y los empaqueta en una pila temporal (Stash). Luego, limpia tu directorio de trabajo, dejándolo en el estado del último commit, permitiéndote cambiar de rama tranquilamente.
- **Recuperación:** 
  ```bash
  git stash pop
  ```
- **¿Qué Sucede?:** Extrae los últimos cambios guardados en el Stash y los aplica inmediatamente en la rama donde te encuentres, eliminándolos simultáneamente de la pila de guardado temporal.

### 3. GIT CHERRY-PICK (Extracción Quirúrgica de Commits)
- **Concepto:** Estrategia selectiva que permite tomar un único commit de cualquier otra rama e integrarlo a tu rama actual, sin fusionar toda la rama origen.
- **Comando en Terminal:** 
  ```bash
  git cherry-pick hash_del_commit_especifico
  ```
- **¿Qué Sucede?:** Git examina el commit indicado, calcula exactamente qué cambios en código introdujo, y genera un *nuevo commit* en tu rama activa con esos mismos cambios y el mismo mensaje original.

### 4. MILESTONES (Hitos en GitHub)
- **Concepto:** Es una herramienta de gestión de proyectos dentro de GitHub (no es un comando de terminal) que sirve para agrupar *Issues* (tareas) y *Pull Requests* bajo un gran objetivo, como un sprint o una versión (Release).
- **Implementación (Web):** Te diriges a la pestaña "Issues" en tu repositorio, seleccionas "Milestones" y creas uno nuevo (ej. `Beta v2.0`). Luego, entras a cada tarea individual (Issue) y se la asignas a ese Milestone.
- **¿Qué Sucede?:** GitHub generará una barra de progreso porcentual. A medida que vayas cerrando (completando) los Issues y Pull Requests asociados, la barra avanzará hasta llegar al 100%, facilitando el rastreo del avance global del proyecto.

### 5. REBASE y SQUASH (Reescribiendo la Historia)
- **Rebase (Línea de Tiempo Organizada):**
  - **Comando:** 
    ```bash
    git switch feature
    git rebase main
    ```
  - **¿Qué Sucede?:** A diferencia de un Merge (que cruza las ramas con un commit de fusión), Rebase corta tus commits actuales, actualiza la base de tu rama para que empiece desde el punto más reciente de `main`, y reaplica tus commits uno a uno encima. Esto crea un historial de línea recta perfecta (lineal).
  - *Conflictos durante Rebase:* Si hay conflictos, Git se pausará en el commit problemático. Los resuelves, haces `git add` y luego continúas con `git rebase --continue`. Si las cosas salen mal y quieres huir, usas el salvavidas: `git rebase --abort`.
- **Squash (Combinar Múltiples Commits):**
  - **Comando:** 
    ```bash
    git rebase -i HEAD~4
    ```
  - **¿Qué Sucede?:** Abre el editor de código mostrando la lista de los últimos 4 commits (`-i` es modo Interactivo). Si cambias la palabra `pick` por `squash` en los commits inferiores, Git los "aplastará" y fusionará dentro del commit superior. Es sumamente útil para condensar 15 commits de prueba en 1 solo commit sólido antes de enviarlo a producción.

### 6. SUBMÓDULOS (Repositorios Anidados)
- **Concepto:** Permite insertar un repositorio Git completamente funcional dentro de una subcarpeta de otro proyecto Git. Muy usado para bibliotecas de terceros o microservicios.
- **Comando en Terminal:** 
  ```bash
  git submodule add https://github.com/autor/libreria.git
  ```
- **¿Qué Sucede?:** Clona el repositorio destino en una subcarpeta y crea un archivo oculto llamado `.gitmodules`. El repositorio padre no rastreará los archivos individuales del submódulo, sino que guardará un puntero apuntando al hash exacto en el que se encuentra dicho submódulo.

### 7. GIT BISECT (Búsqueda Binaria de Errores)
- **Concepto:** Algoritmo que te ayuda a encontrar ágilmente cuál fue el commit exacto que introdujo un error o bug en un proyecto masivo.
- **Secuencia en Terminal:**
  ```bash
  git bisect start
  git bisect bad                          # El commit actual tiene el error
  git bisect good hash_del_commit_antiguo # Commit del pasado que funcionaba bien
  ```
- **¿Qué Sucede?:** Git calcula el punto medio entre ambos commits y hace un `checkout` automático hacia él. Tú pruebas el código y respondes `git bisect good` (si funciona) o `git bisect bad` (si está roto). Git repite este proceso partiendo la historia a la mitad de forma matemática hasta encontrar exactamente el commit culpable. Para salir usas:
  ```bash
  git bisect reset
  ```

### 8. GIT HOOKS (Gatillos Automáticos)
- **Concepto:** Son scripts personalizados que Git ejecuta automáticamente en segundo plano cuando ocurren ciertos eventos (antes de un commit, antes de un push, etc.).
- **Implementación:** Se configuran editando los archivos ubicados en el directorio oculto `.git/hooks/` de tu repositorio local.
- **¿Qué Sucede?:** Por ejemplo, si configuras un script en el archivo `pre-commit`, cuando ejecutes un `git commit`, Git primero correrá tu script (que podría evaluar que el código no tenga errores de sintaxis). Si el script retorna un código de error, Git aborta el commit obligándote a corregirlo.

### 9. ESTRATEGIAS DE BRANCHING (GitFlow vs GitHub Flow)
- **Concepto:** Son normas y flujos estandarizados por la industria para gestionar las ramas en equipos de desarrollo.
- **GitFlow:** Metodología robusta. Utiliza dos ramas permanentes (`main` y `develop`) y múltiples tipos de ramas temporales (`feature`, `release`, `hotfix`). Es ideal para proyectos gigantescos que tienen fechas de lanzamiento de versión programadas.
- **GitHub Flow:** Metodología moderna y ágil orientada al despliegue continuo. Solo existe la rama `main`, la cual siempre debe estar lista para producción. Todo trabajo nuevo se hace en ramas secundarias (`feature branches`), se abren Pull Requests para discutir el código y, al ser aprobadas, se fusionan e inmediatamente se despliegan.

### 10. ÁRBOLES DE TRABAJO SIMULTÁNEOS (Git Worktree)
- **Concepto:** Te permite tener múltiples ramas abiertas al mismo tiempo en carpetas separadas de tu disco duro, apuntando al mismo repositorio local.
- **Comando en Terminal:**
  ```bash
  git worktree add ../mi-proyecto-hotfix main
  ```
- **¿Qué Sucede?:** Crea una nueva carpeta paralela a tu proyecto original con la rama `main` lista para operar. Te permite arreglar un error urgente sin necesidad de hacer `stash`, ni tocar tu entorno de desarrollo actual, ni volver a clonar todo el repositorio de internet.

### 11. GIT REFLOG (El Registro de Auditoría)
- **Concepto:** Git lleva un registro silencioso y estricto de absolutamente todos los movimientos del puntero `HEAD`, incluyendo eliminaciones destructivas (ej. `reset --hard`).
- **Comando en Terminal:**
  ```bash
  git reflog
  ```
- **¿Qué Sucede?:** Te muestra una lista cronológica de dónde ha estado tu `HEAD`. Si borraste un commit por error o perdiste progreso, buscas el hash antiguo en el reflog y usas `git reset --hard <hash>` para volver exactamente a ese estado. Es la red de seguridad definitiva.

### 12. GIT ALIAS (Atajos Personalizados)
- **Concepto:** Permite configurar comandos cortos para operaciones de terminal que son largas y repetitivas.
- **Comando en Terminal:**
  ```bash
  git config --global alias.colorcito "log --oneline --all --graph --pretty=format:'%C(auto)%h%d %s %C(blue)%C(bold)%cr'"
  ```
- **¿Qué Sucede?:** Guarda toda esa cadena compleja de formato (que genera un árbol visual espectacular de las ramas con colores y fechas relativas) bajo la palabra `colorcito`. A partir de ahora, con solo escribir `git colorcito` invocarás ese registro gráfico.

---

## 10. Buenas Prácticas y Arquitectura Git
1. **Configuración Inicial:** Siempre configurar el usuario/email y añadir el archivo `.gitignore` al inicio del proyecto.
2. **Propósito Único:** Cada rama debe ser creada para resolver un solo problema o característica puntual. Sus nombres deben ser descriptivos usando kebab-case (ej. `fix-error-login`).
3. **La Regla de Oro (NO reescribir la historia pública):** Herramientas poderosas como `git commit --amend`, `rebase` o `squash` modifican el historial y alteran los hashes de los commits. **NUNCA** debes aplicar estas herramientas a commits que ya subiste (`git push`) a una rama remota compartida, ya que destruirías la línea de tiempo de tus compañeros (y te obligaría a usar un destructivo `git push --force`).
4. **No tocar Main:** Nunca programar directamente sobre la rama principal. 
5. **Testing Local:** Antes de hacer Push o abrir un Pull Request, siempre se deben correr pruebas locales para confirmar que el código no está roto.
6. **Commits Significativos (Conventional Commits):** Hacer commits atómicos. Un commit debe representar un avance lógico real. En la industria profesional se usa el estándar `tipo(alcance): descripción`:
   - `feat(auth): añadir botón de login con Google` (Para funciones nuevas)
   - `fix(navbar): resolver botones ocultos en móvil` (Para bugs)
   - `docs(readme): actualizar guía de instalación` (Para documentación)
7. **Sincronización:** Hacer empujes (`git push`) cada cierto bloque de commits para respaldar tu trabajo en el servidor y hacer integraciones constantes.
8. **Higiene del Repositorio:** Una vez un trabajo se fusiona a `main`, las ramas obsoletas deben ser eliminadas para mantener limpio el entorno de desarrollo.

---

## 11. Entorno Integrado: Git en Visual Studio Code
VS Code facilita el flujo visual de Git:
1. Desde el panel lateral de **Control de Código Fuente (Source Control)** se pueden ver los cambios, agregarlos al área de preparación y hacer commits visualmente.
2. Desde la terminal integrada de VS Code puedes abrir una consola **Git Bash**.
3. Se puede publicar directamente un repositorio local vacío hacia GitHub usando la opción **Publish branch**.
4. Puedes activar en la configuración de VS Code la opción **Autofetch**, la cual consulta al servidor silenciosamente en segundo plano y te avisa mediante íconos de sincronización si hay commits ajenos pendientes de descargar.
5. El botón **Sync Changes** es un atajo que ejecuta automáticamente un empuje (push) y una descarga (pull) combinados.
6. Permite clonar repositorios completos a tu equipo de manera guiada a través de las opciones gráficas o la paleta de comandos.

---