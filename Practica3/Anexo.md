# Anexo: Investigación de Términos y Herramientas (Práctica 3 - Git y GitHub)

## **Tecnológico Nacional de México**  
### **Instituto Tecnológico de Milpa Alta 2**

* **Carrera:** Ingeniería en Sistemas Computacionales
* **Materia:** Fundamentos de Ingeniería de Software
* **Alumno:** Basurto García Carlos Yael
* **Número de Control:** 241190029
* **Docente:** Ing. Diego Alberto Bollas Paredes
* **Semestre:** Quinto
* **Fecha:** 01/12/26

---

### `git stash`
Mecanismo de Git que guarda temporalmente las modificaciones locales sin confirmar (tanto en el directorio de trabajo como en el *staging area*) dentro de una pila interna (*stack*), devolviendo el repositorio a un estado limpio (`working tree clean`). Permite cambiar de rama para atender una urgencia sin crear *commits* incompletos.

* **`git stash push -m "mensaje"`:** Guarda los cambios actuales asignándoles una etiqueta descriptiva para identificarlos fácilmente.
* **`git stash list`:** Lista todas las entradas almacenadas en la pila del *stash* (por ejemplo, `stash@{0}`).
* **`git stash pop`:** Reaplica el último cambio guardado sobre la rama actual y lo elimina de la pila del *stash*.
* **`git stash apply`:** Reaplica los cambios guardados, pero a diferencia de `pop`, conserva una copia dentro de la pila del *stash*.

### Fusión *Fast-forward* vs. Fusión de tres vías (*3-way merge*)
* **Fast-forward (avance rápido):** Ocurre cuando la rama destino (`master`) no ha recibido nuevos *commits* desde que se creó la rama secundaria. Git simplemente mueve el puntero de la rama hacia adelante sin crear un *commit* de fusión adicional.
* **3-way merge (fusión de tres vías):** Ocurre cuando ambas ramas han divergido con *commits* independientes. Git compara ambas ramas con su ancestro común y genera un **commit de fusión** con dos padres.

### Conflicto de fusión (*Merge Conflict*) y sus tipos
Sucede cuando dos ramas realizan cambios incompatibles sobre el mismo archivo y Git no puede decidir automáticamente cuál conservar, pausando la operación (el prompt muestra `(rama|MERGING)`):

* **`CONFLICT (content)`:** Ambas ramas modificaron las mismas líneas de un archivo ya existente.
* **`CONFLICT (add/add)`:** Ambas ramas crearon por separado un archivo nuevo con el mismo nombre pero distinto contenido.

### Marcadores de conflicto
Cuando ocurre un conflicto, Git inserta tres delimitadores dentro del archivo afectado:
* `<<<<<<< HEAD`: Inicio de los cambios presentes en la rama actual.
* `=======`: Separador entre ambas versiones en conflicto.
* `>>>>>>> nombre-rama`: Fin de los cambios provenientes de la rama que se intenta fusionar.

Para resolverlo, se edita el archivo dejando el contenido definitivo, se **eliminan los tres marcadores**, se ejecuta `git add <archivo>` y se confirma con `git commit`.

### `git merge --abort`
Comando de seguridad que cancela por completo una fusión detenida por conflictos, restaurando los archivos y el repositorio al estado exacto previo al intento de `git merge`.

### `git log --oneline --graph --decorate`
* **`--graph`:** Dibuja en la terminal mediante caracteres ASCII el árbol de ramificaciones y fusiones.
* **`--decorate`:** Muestra junto a cada *commit* las referencias que apuntan a él, como ramas locales (`master`), remotos (`origin/master`) y etiquetas (`tag: v1.1`).

### `git fetch` y `git pull`
* **`git fetch`:** Descarga los nuevos *commits*, ramas y referencias desde el repositorio remoto hacia las ramas de seguimiento local (`origin/master`), pero **no modifica** el directorio de trabajo ni fusiona nada automáticamente. Permite revisar cambios entrantes con `git log master..origin/master` antes de aplicarlos.
* **`git pull`:** Ejecuta internamente un `git fetch` seguido de una integración inmediata en la rama actual.

### *Rebase* y `--no-rebase`
* **`rebase`:** Estrategia que reescribe los *commits* locales colocándolos uno por uno encima de los cambios remotos para mantener un historial lineal.
* **`git pull --no-rebase`:** Fuerza a integrar los cambios descargados mediante una fusión tradicional (*merge*), conservando intacta la historia de ambas ramas.

### Error `rejected ... (fetch first)`
Mecanismo de protección de Git al ejecutar `git push` cuando el repositorio remoto tiene *commits* más recientes que la copia local. Impide sobrescribir el trabajo de otros colaboradores y exige sincronizar primero con `git pull`.

### Fork y Remoto `upstream`
* **Fork:** Copia independiente de un repositorio ajeno dentro de tu propia cuenta de GitHub, usada habitualmente para contribuir a proyectos donde no tienes permisos de escritura directa.
* **`origin`:** Alias convencional del remoto que apunta a **tu propio repositorio o fork** en GitHub.
* **`upstream`:** Alias convencional del remoto que apunta al **repositorio original** del cual se hizo el *fork*. Permite descargar actualizaciones del proyecto original con `git fetch upstream` y fusionarlas en tu copia.

### `git tag` y *Releases*
Las etiquetas son punteros fijos hacia un *commit* específico que marcan hitos o versiones publicadas (por ejemplo, `v1.0`, `v1.1`).
* **`git tag -a v1.0 -m "mensaje"`:** Crea una **etiqueta anotada**, almacenada como un objeto completo en Git con autor, fecha y mensaje.
* **`git push origin v1.0`:** Publica la etiqueta en GitHub (ya que `git push` normal no sube etiquetas automáticamente), donde aparece en la sección **Releases / Tags**.

### `sed` (*Stream Editor*)
Utilidad de línea de comandos en entornos Unix/Git Bash para editar texto de forma no interactiva. En la práctica se usó `sed -i.bak '1s/.*/.../'` para reemplazar la primera línea de un archivo directamente desde la terminal.

### `grep`
Herramienta para buscar patrones de texto dentro de archivos. Con `grep -r "<<<<<<<" .` se busca de forma recursiva en toda la carpeta para asegurar que no quedaron marcas de conflicto olvidadas.

### *Heredoc* (`cat << 'EOF' > archivo`) y `rm -f`
* **`cat << 'EOF' > archivo`:** Sintaxis de Bash que permite escribir múltiples líneas de texto directamente en un archivo desde la terminal hasta encontrar la palabra de cierre `EOF`.
* **`rm -f`:** Elimina archivos de forma forzada sin pedir confirmación y sin mostrar error si el archivo no existe.

### Aviso `LF will be replaced by CRLF`
Advertencia informativa de Git en Windows que indica la conversión automática de saltos de línea entre el formato Unix (`LF`) y el formato Windows (`CRLF`). No representa un error y permite que el código sea compatible entre distintos sistemas operativos.

---
