# Reto Máximo: Dominando Git y GitHub a Nivel Experto

¡Felicidades por terminar tus apuntes! Ahora es momento de poner a prueba todo lo que has aprendido. Este documento contiene una serie de misiones (actividades) diseñadas para llevarte al límite. Vas a enfrentarte a escenarios del mundo real, resolver conflictos, viajar en el tiempo, reescribir la historia y trabajar con repositorios remotos.

¿El objetivo? Que al terminar, uses Git con los ojos cerrados. 

Si te equivocas, ¡excelente! Git tiene una red de seguridad para todo (recuerda `reflog`). ¡Mucha suerte!

---

## Misión 1: Preparando el Terreno (Configuración e Inicialización)

1. Abre tu terminal (Git Bash recomendado).
2. Asegúrate de que tu nombre y correo estén configurados a nivel **global**.
3. Configura VS Code (`code --wait`) como tu editor por defecto y habilita los colores en la interfaz de usuario.
4. Crea una carpeta llamada `proyecto-ultra-git` y navega dentro de ella usando la terminal.
5. Inicializa un repositorio de Git en esa carpeta.
6. Crea un archivo llamado `.gitignore`. Escribe una regla para ignorar cualquier archivo que termine en `.log` y otra regla para ignorar una carpeta entera llamada `secretos/`.
7. Crea una carpeta vacía llamada `recursos/` y asegúrate de que Git la pueda rastrear (¡Pista: recuerda el truco Pro para carpetas vacías!).
8. Haz tu primer commit con el mensaje: `feat(init): configuración inicial y gitignore`.

---

## Misión 2: Movimiento de carpetas (Movimientos en la terminal)

**Actividad: Organiza tu Álbum Musical**

1. Crear la carpeta del álbum.
2. Dentro del álbum, crear la carpeta del cantante.
3. Crear varias canciones como archivos `.txt` dentro del cantante.
4. Crear carpeta "Bonus" y mover una canción allí.
5. Renombrar una canción.
6. Crear carpeta "Artistas" y mover allí la carpeta del cantante.
7. Listar el contenido del álbum.
8. Eliminar carpeta vacía (ejemplo: Bonus si ya movieron todo).
9. Crear varios álbumes anidados de una sola vez.
10. Crear un archivo dentro de esa estructura.

---

## Misión 3: El Flujo Diario (Commits, Status y Diffs)

1. Crea un archivo llamado `index.html` y añade un título `<h1>Bienvenidos</h1>`.
2. Crea un archivo `style.css` y añade un comentario `/* Estilos principales */`.
3. Revisa el estado de tu repositorio. Añade **sólo** el `index.html` al Staging Area.
4. Haz un commit que diga: `feat(core): añadir index.html base`.
5. Modifica el `index.html` cambiando el título a `<h1>Bienvenidos a mi Súper Proyecto</h1>`.
6. Usa el comando necesario para ver la diferencia exacta de lo que cambiaste en código.
7. Haz un commit rápido (saltando el comando `add`) que incluya tu cambio en `index.html`. Usa el mensaje: `fix(core): actualizar titulo principal`. (Nota: `style.css` aún debería estar como untracked, ¡no lo subas!).

---

## Misión 4: Viajes en el Tiempo (Reset y Amend)

1. Añade ahora sí el archivo `style.css` y haz un commit con el mensaje: `feat(styles): añadir hoja de estilos`.
2. ¡Ups! Te diste cuenta de que el mensaje del commit debió ser más específico. Cambia el mensaje del **último commit** a: `feat(styles): añadir style.css con comentarios base`.
3. Crea un archivo llamado `archivo_basura.txt`, súbelo al Staging Area y haz un commit diciendo: `test: archivo temporal`.
4. Te arrepentiste. Quieres eliminar ese último commit por completo, pero **quieres conservar los cambios en el Staging Area** por si acaso (¡Pista: Usa un tipo de reset específico!).
5. Una vez que el archivo volvió al Staging Area, sácalo de ahí para que vuelva a tu Working Directory.
6. Finalmente, elimina el archivo `archivo_basura.txt` físicamente de tu computadora y verifica con `git status` que el árbol esté limpio.

---

## Misión 5: Multiverso (Ramas y Resolución de Conflictos)

1. Crea una rama llamada `feature-contacto` y muévete a ella en un solo comando.
2. Dentro de esta rama, añade un párrafo a `index.html` que diga `<p>Contacto: email@test.com</p>`. Haz un commit con este cambio.
3. Vuelve a la rama `main`.
4. Estando en `main`, modifica **la misma línea** en `index.html`, pero escribe `<p>Síguenos en redes sociales</p>`. Haz un commit en `main`.
5. Intenta fusionar (`merge`) la rama `feature-contacto` hacia `main`.
6. Abre VS Code, resuelve el conflicto de manera que **ambos textos se conserven**.
7. Completa la fusión haciendo el commit respectivo.
8. Elimina la rama `feature-contacto` (ya no la necesitamos).

---

## Misión 6: Conectando con la Nube (GitHub)

1. Ve a tu cuenta de GitHub y crea un repositorio vacío (sin README, ni .gitignore) llamado `proyecto-ultra-git`.
2. Conecta tu repositorio local con el repositorio remoto de GitHub.
3. Asegúrate de que tu rama local principal se llame `main`.
4. Sube todos tus commits a GitHub y vincula la rama local con la remota.
5. Ve a GitHub, añade un archivo `README.md` directamente desde la interfaz web explicando qué es el proyecto y haz commit ahí mismo.
6. Vuelve a tu terminal local. Descarga ese nuevo `README.md` y fusiónalo en tu código local en un solo comando.

---

## Misión 7: Operaciones Tácticas Avanzadas (Stash, Rebase y Cherry-Pick)

1. Estando en `main`, empieza a modificar `style.css` (añade un `body { background: black; }`). 
2. De repente, tu jefe te pide arreglar un bug urgente en otra rama, pero no quieres hacer commit de ese estilo incompleto. Guarda este cambio temporalmente usando el "cajón" de Git (`stash`).
3. Crea una rama `hotfix-urgente`, muévete a ella, crea un archivo `bugfix.txt`, haz commit y vuelve a `main`.
4. Estando en `main`, fusiona el `hotfix-urgente` y elimina la rama del hotfix.
5. Saca los estilos incompletos del "cajón" y aplícalos en `main`. Ahora sí, haz un commit con esos estilos.
6. **Cherry-Pick:** Crea una rama llamada `feature-experimento`, muévete a ella. Haz dos commits distintos (añadiendo dos archivos diferentes: `exp1.txt` y `exp2.txt`). 
7. Vuelve a `main`. Toma **exclusivamente el commit** de `exp2.txt` y aplícalo en `main` sin fusionar toda la rama `feature-experimento`.
8. **Rebase y Squash:** Vuelve a `feature-experimento`. Tienes dos commits ahí. Haz un rebase interactivo para aplastar ("squash") esos dos commits en uno solo que diga: `feat(exp): añadir experimentos 1 y 2`.

---

## Misión 8: Trabajo de Detective (Bisect y Reflog)

1. Vuelve a `main`. Crea un tag anotado llamado `v1.0.0` con el mensaje "Primera versión estable". Súbelo a GitHub.
2. Vamos a simular un problema. Haz 4 commits rápidos consecutivos modificando `index.html`:
   - Commit 1: Añade `<!-- linea 1 -->`
   - Commit 2: Añade `<!-- linea 2 BUG FATAL -->`
   - Commit 3: Añade `<!-- linea 3 -->`
   - Commit 4: Añade `<!-- linea 4 -->`
3. Alguien reporta que el proyecto se rompió en el Commit 2, pero tú estás en el Commit 4 y no sabes cuál fue el culpable. Usa **Git Bisect**:
   - Inicia el bisect.
   - Marca el commit actual (Commit 4) como "bad".
   - Busca en el historial el hash del commit donde pusiste el Tag `v1.0.0` y márcalo como "good" (porque ahí funcionaba).
   - Git te moverá entre los commits. Revisa `index.html` en cada paso y dile a Git si está `good` o `bad` hasta que encuentre al culpable.
   - Una vez Git encuentre que el Commit 2 es el culpable, termina la sesión de bisect para volver a la normalidad.
4. Escribe el comando para ver el historial de auditoría de todos los movimientos de `HEAD` (por si hubieras destruido algo y necesitaras recuperarlo).

---

## Misión 9: Nivel Dios (Colaboración, Aliases y Limpieza)

1. **Ignorar por error:** Crea un archivo llamado `api_key.txt`. Súbelo al *Staging Area* (hazle un `git add`). De repente te das cuenta que **nunca** debió ser rastreado. Añade `api_key.txt` a tu archivo `.gitignore` y usa el comando necesario para sacar el archivo del caché de Git sin borrarlo físicamente de tu computadora.
2. **Git Aliases:** Tu equipo te pide que revises el historial constantemente. Crea un atajo global (alias) llamado `arbol` que ejecute `log --oneline --graph --all`. Luego pruébalo ejecutando `git arbol`.
3. **Pull Requests (Colaborativo):** Ve a GitHub y busca un repositorio público pequeño que te interese (o simplemente simula los pasos). Enumera los pasos lógicos que harías para proponer un cambio en ese repositorio (¡Pista: Empieza con un *Fork*!).