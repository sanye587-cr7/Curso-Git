# Solución Detallada: Reto Máximo de Git y GitHub

A continuación, encontrarás el paso a paso exacto para resolver cada una de las misiones propuestas en las actividades. Cada comando va acompañado de su explicación para que no quede ninguna duda.

---

## Misión 1: Preparando el Terreno (Configuración e Inicialización)

**1. Abrir la terminal:** Abre tu terminal de Git Bash.
**2. Configurar usuario y correo global:**
```bash
git config --global user.name "Tu Nombre"
git config --global user.email "tu_correo@ejemplo.com"
```
**3. Configurar VS Code y colores:**
```bash
git config --global core.editor "code --wait"
git config --global color.ui true
```
**4. Crear carpeta y entrar a ella:**
```bash
mkdir proyecto-ultra-git
cd proyecto-ultra-git
```
**5. Inicializar repositorio:**
```bash
git init
```
**6. Crear .gitignore:**
```bash
echo "*.log" > .gitignore
echo "secretos/" >> .gitignore
```
*(También puedes abrir VS Code creando el archivo `touch .gitignore` y escribiendo estas dos líneas manualmente).*
**7. Crear carpeta vacía rastreable:**
Git no rastrea carpetas vacías por defecto. Para forzarlo, creamos un archivo `.gitkeep` oculto dentro.
```bash
mkdir recursos
touch recursos/.gitkeep
```
**8. Primer commit:**
```bash
git add .
git commit -m "feat(init): configuracion inicial y gitignore"
```

---
## Misión 2: Movimiento de carpetas (Movimientos en la terminal)

**1. Crear la carpeta del álbum:**
```bash
mkdir Album
```

**2. Dentro del álbum, crear la carpeta del cantante:**
```bash
cd Album
mkdir Cantante
```

**3. Crear varias canciones como archivos .txt dentro del cantante:**
```bash
cd Cantante
touch cancion1.txt cancion2.txt cancion3.txt
```

**4. Crear carpeta "Bonus" y mover una canción allí:**
```bash
mkdir Bonus
mv cancion3.txt Bonus/
```

**5. Renombrar una canción:**
```bash
mv cancion1.txt hit_del_verano.txt
```

**6. Crear carpeta "Artistas" y mover allí la carpeta del cantante:**
```bash
cd ..
mkdir Artistas
mv Cantante/ Artistas/
```

**7. Listar el contenido del álbum:**
```bash
ls -la
```

**8. Eliminar carpeta vacía (ejemplo: Bonus si ya movieron todo):**
```bash
# Asumiendo que estamos en la carpeta Album y sacamos la canción antes
mv Artistas/Cantante/Bonus/cancion3.txt Artistas/Cantante/
rmdir Artistas/Cantante/Bonus
```

**9. Crear varios álbumes anidados de una sola vez:**
```bash
mkdir -p Coleccion/Rock/Clasicos
```

**10. Crear un archivo dentro de esa estructura:**
```bash
touch Coleccion/Rock/Clasicos/playlist.txt
```

---
## Misión 3: El Flujo Diario (Commits, Status y Diffs)

**1 y 2. Crear archivos:**
```bash
echo "<h1>Bienvenidos</h1>" > index.html
echo "/* Estilos principales */" > style.css
```
**3 y 4. Añadir solo index.html y hacer commit:**
```bash
git status
git add index.html
git commit -m "feat(core): anadir index.html base"
```
**5. Modificar index.html:**
Abres el archivo en VS Code y lo cambias a `<h1>Bienvenidos a mi Súper Proyecto</h1>`, o por consola:
```bash
echo "<h1>Bienvenidos a mi Súper Proyecto</h1>" > index.html
```
**6. Ver la diferencia exacta:**
```bash
git diff index.html
```
**7. Commit rápido saltando el add:**
Como `index.html` ya estaba siendo rastreado (tracked) por Git, podemos usar el atajo `-a`. `style.css` será ignorado porque es "untracked".
```bash
git commit -a -m "fix(core): actualizar titulo principal"
```

---

## Misión 4: Viajes en el Tiempo (Reset y Amend)

**1. Commit de estilos:**
```bash
git add style.css
git commit -m "feat(styles): anadir hoja de estilos"
```
**2. Modificar el mensaje del último commit (Amend):**
```bash
git commit --amend -m "feat(styles): anadir style.css con comentarios base"
```
**3. Archivo basura y commit:**
```bash
touch archivo_basura.txt
git add archivo_basura.txt
git commit -m "test: archivo temporal"
```
**4. Deshacer el commit conservando en Staging (Soft Reset):**
El reset `--soft` mueve el cabezal hacia atrás, pero deja los cambios del commit deshecho listos en el área de preparación.
```bash
git reset --soft HEAD~1
```
**5. Sacar del Staging Area (Restore):**
```bash
git restore --staged archivo_basura.txt
```
*(El archivo ahora está en rojo en `git status`, devuelto al Working Directory).*
**6. Eliminar el archivo físicamente:**
```bash
rm archivo_basura.txt
git status
```
*(Debería decir "nothing to commit, working tree clean").*

---

## Misión 5: Multiverso (Ramas y Resolución de Conflictos)

**1. Crear y moverse a rama nueva:**
```bash
git switch -c feature-contacto
```
**2. Modificar index.html en la rama:**
Abre `index.html` en VS Code, añade `<p>Contacto: email@test.com</p>` al final. Luego:
```bash
git commit -a -m "feat(contacto): anadir email de contacto"
```
**3. Volver a main:**
```bash
git switch main
```
**4. Modificar la misma línea en main:**
Abre `index.html` y añade `<p>Síguenos en redes sociales</p>` en el mismo lugar.
```bash
git commit -a -m "feat(redes): anadir texto de redes sociales"
```
**5. Intentar fusionar:**
```bash
git merge feature-contacto
```
*(Git advertirá de un "Merge conflict in index.html").*
**6. Resolver conflicto:**
Abre `index.html` en VS Code. Verás el "Merge Editor" o las marcas de conflicto (`<<<<<<<`, `=======`, `>>>>>>>`). Haz clic en **"Accept both changes"** (Aceptar ambos cambios) y guarda el archivo.
**7. Completar la fusión:**
```bash
git add index.html
git merge --continue
```
*(Si usas el comando tradicional `git commit -m "merge..."` también es válido).*
**8. Eliminar rama:**
```bash
git branch -d feature-contacto
```

---

## Misión 6: Conectando con la Nube (GitHub)

**1. Crear repo en GitHub:** (Se hace en la página web de GitHub).
**2. Conectar repositorio remoto:**
Copia el link que te da GitHub y ejecútalo:
```bash
git remote add origin https://github.com/TU_USUARIO/proyecto-ultra-git.git
```
**3. Asegurar nombre de la rama principal:**
```bash
git branch -M main
```
**4. Subir cambios y vincular (push -u):**
```bash
git push -u origin main
```
**5. Añadir README en GitHub:** (Se hace en la web: Agregar archivo > Crear nuevo archivo `README.md` > Hacer commit).
**6. Descargar y fusionar (Pull):**
```bash
git pull origin main
```

---

## Misión 7: Operaciones Tácticas Avanzadas (Stash, Rebase y Cherry-Pick)

**1. Modificar estilos incompleto:**
Abre `style.css` y añade `body { background: black; }` sin hacer add ni commit.
**2. Guardar en el Stash:**
```bash
git stash
```
*(Tu directorio de trabajo vuelve a estar limpio).*
**3. Hotfix urgente:**
```bash
git switch -c hotfix-urgente
touch bugfix.txt
git add bugfix.txt
git commit -m "fix: solucionar bug urgente"
git switch main
```
**4. Fusionar y eliminar hotfix:**
```bash
git merge hotfix-urgente
git branch -d hotfix-urgente
```
**5. Recuperar stash y confirmar:**
```bash
git stash pop
git commit -a -m "feat(styles): anadir fondo negro"
```
**6. Experimento y Cherry-Pick:**
```bash
git switch -c feature-experimento
touch exp1.txt
git add exp1.txt
git commit -m "feat: experimento 1"

touch exp2.txt
git add exp2.txt
git commit -m "feat: experimento 2"
```
**7. Traer un solo commit con Cherry-Pick:**
Averigua el hash del segundo commit (`git log --oneline`). Supongamos que es `abc1234`.
```bash
git switch main
git cherry-pick abc1234
```
**8. Rebase y Squash interactivo:**
```bash
git switch feature-experimento
git rebase -i HEAD~2
```
Se abrirá VS Code. Verás algo así:
```text
pick abc1233 feat: experimento 1
pick abc1234 feat: experimento 2
```
Cambia la segunda palabra `pick` por `squash` (o `s`):
```text
pick abc1233 feat: experimento 1
squash abc1234 feat: experimento 2
```
Guarda y cierra el archivo. Se abrirá otro archivo para editar el mensaje final del commit. Borra los textos anteriores y escribe: `feat(exp): anadir experimentos 1 y 2`. Guarda y cierra.

---

## Misión 8: Trabajo de Detective (Bisect y Reflog)

**1. Crear y subir TAG:**
```bash
git switch main
git tag -a v1.0.0 -m "Primera version estable"
git push origin v1.0.0
```
**2. Simular 4 commits rápidos:**
```bash
echo "<!-- linea 1 -->" >> index.html
git commit -a -m "test 1"

echo "<!-- linea 2 BUG FATAL -->" >> index.html
git commit -a -m "test 2"

echo "<!-- linea 3 -->" >> index.html
git commit -a -m "test 3"

echo "<!-- linea 4 -->" >> index.html
git commit -a -m "test 4"
```
**3. Encontrar el error con Bisect:**
Primero buscamos el hash del tag v1.0.0 con `git log --oneline` (supongamos que es `xyz9876`).
```bash
git bisect start
git bisect bad                 # El estado actual (test 4) está roto
git bisect good xyz9876        # El commit del tag funcionaba
```
Git hará un checkout a un commit intermedio (ej. "test 2"). Revisas `index.html` usando `cat index.html` o en VS Code. 
- Si ves "BUG FATAL", escribes en la consola: `git bisect bad`.
- Si NO lo ves (ej. estás en "test 1"), escribes: `git bisect good`.
Repites el proceso hasta que Git imprima: `<hash> is the first bad commit`.
Para terminar y volver a la normalidad:
```bash
git bisect reset
```
**4. Ver historial de movimientos (Auditoría):**
```bash
git reflog
```

---

## Misión 9: Nivel Dios (Colaboración, Aliases y Limpieza)

**1. Ignorar por error (limpiar caché):**
```bash
touch api_key.txt
git add api_key.txt
# Lo agregamos al .gitignore
echo "api_key.txt" >> .gitignore
# Lo eliminamos del rastreo de Git sin borrar el archivo físico
git rm --cached api_key.txt
```

**2. Git Aliases:**
```bash
git config --global alias.arbol "log --oneline --graph --all"
# Para probarlo:
git arbol
```

**3. Pull Requests (Colaborativo):**
*No hay comandos obligatorios para esta parte, pero la secuencia lógica correcta es:*
1. Hacer **Fork** del repositorio original en GitHub hacia tu propia cuenta.
2. Clonar tu **Fork** a tu computadora local (`git clone <url-de-tu-fork>`).
3. Crear una nueva **rama** local para tu mejora (`git switch -c mejora-xyz`).
4. Hacer los cambios, guardarlos con `git add` y `git commit`.
5. Subir tu rama a tu Fork en GitHub (`git push origin mejora-xyz`).
6. Ir a la interfaz web de GitHub y hacer clic en **"Compare & pull request"** para enviar tus cambios al dueño original.