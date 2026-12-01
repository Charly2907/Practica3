# Práctica 3: Conflictos de fusión, stash y colaboración

## **Tecnológico Nacional de México**  
### **Instituto Tecnológico de Milpa Alta 2**

* **Carrera:** Ingeniería en Sistemas Computacionales
* **Materia:** Fundamentos en ingenieria de software
* **Alumno:** Basurto García Carlos Yael
* **Número de Control:** 241190029
* **Docente:** Ing. Diego Alberto Bollas Paredes
* **Semestre:** Quinto
* **Fecha:** 01/12/26

---

## Introducción

En el desarrollo colaborativo real con **Git** y **GitHub**, es habitual enfrentar situaciones que van más allá de los *commits* lineales: interrupciones repentinas que obligan a pausar trabajo incompleto, modificaciones simultáneas sobre las mismas líneas de un archivo por distintos integrantes, rechazos al sincronizar con el repositorio remoto y contribuciones a proyectos externos sin permisos de escritura directa.

En la presente práctica se abordan y resuelven estos escenarios sobre el repositorio `practica-git`. A lo largo de cinco partes y un ejercicio final integrador, se practica el guardado temporal de cambios con `git stash`, la provocación y resolución manual de conflictos de fusión (*merge conflicts*), la simulación de trabajo colaborativo entre dos copias locales con `git fetch` y `git pull --no-rebase`, la contribución mediante **Fork + Pull Request** con remoto `upstream` y el versionado de hitos mediante etiquetas anotadas (`git tag`).

---

## Desarrollo

## Parte A. Guardar cambios a medias con `stash`

### Paso 1. Partir de un estado limpio

Se accede al repositorio `practica-git`, se verifica la ubicación en la rama `master` y se sincroniza con el remoto para asegurar un árbol de trabajo limpio.

**Comandos ejecutados:**

```bash
cd practica-git
git switch master
git pull
git status
```

**Resultado obtenido:**  
Git confirmó que el directorio se encontraba limpio mostrando `nothing to commit, working tree clean`.

![Parte A Paso 1 - Estado limpio en master](img/paso1A.png)

---

### Paso 2. Iniciar un cambio sin terminarlo

Se agrega una tarea en borrador a `pendientes.md` sin pasarla al *staging area*.

**Comandos ejecutados:**

```bash
echo "- Tarea a medias (borrador)" >> pendientes.md
git status
```

**Resultado obtenido:**  
El archivo `pendientes.md` apareció en estado *modified*.

![Parte A Paso 2 - Modificación en borrador](img/paso2A.png)

---

### Paso 3. Guardar el trabajo en el `stash`

Ante una supuesta urgencia en otra rama, se resguarda el cambio incompleto en la pila del *stash* con un mensaje descriptivo y se verifica su registro.

**Comandos ejecutados:**

```bash
git stash push -m "borrador de tareas"
git status
git stash list
```

**Resultado obtenido:**  
El directorio de trabajo volvió a quedar limpio y `git stash list` mostró la entrada `stash@{0}: On master: borrador de tareas`.

![Parte A Paso 3 - Guardado en stash](img/paso3A.png)

---

### Paso 4. Atender la urgencia en una rama dedicada

Se crea la rama `corrige-readme`, se agrega el nombre del autor a `README.md`, se confirma el cambio y se fusiona de vuelta en `master`.

**Comandos ejecutados:**

```bash
git switch -c corrige-readme
echo "Autor: Carlos Yael Basurto Garcia" >> README.md
git add README.md
git commit -m "Agrega autor al README"
git switch master
git merge corrige-readme
```

**Resultado obtenido:**  
El cambio urgente quedó integrado en `master` sin mezclarse con el borrador guardado en el *stash*.

![Parte A Paso 4 - Atención de urgencia en corrige-readme](img/paso4A.png)

---

### Paso 5. Recuperar el borrador y confirmar

Se extrae el cambio guardado con `git stash pop`, se verifica que regresó a `pendientes.md`, se confirma definitivamente y se sube a GitHub.

**Comandos ejecutados:**

```bash
git stash pop
git status
cat pendientes.md
git add .
git commit -m "Agrega tarea pendiente"
git push
```

**Resultado obtenido:**  
La tarea en borrador reapareció en `pendientes.md`, la lista de *stash* quedó vacía y el historial (`git log --oneline`) reflejó ambos *commits*.

![Parte A Paso 5 - Recuperación con stash pop y push](img/paso5A.png)

---

## Parte B. Provocar y resolver un conflicto de fusión

### Paso 1. Crear dos ramas que modifican la misma línea

Partiendo desde el mismo punto en `master`, se crean las ramas `version-a` y `version-b`, modificando en ambas la primera línea de `pendientes.md` con títulos distintos.

**Comandos ejecutados:**

```bash
git switch master
git switch -c version-a
sed -i.bak '1s/.*/# Lista de pendientes (versión A)/' pendientes.md && rm pendientes.md.bak
git add pendientes.md
git commit -m "Cambia título a versión A"

git switch master
git switch -c version-b
sed -i.bak '1s/.*/# Pendientes del proyecto (versión B)/' pendientes.md && rm pendientes.md.bak
git add pendientes.md
git commit -m "Cambia título a versión B"
```

**Resultado obtenido:**  
Ambas ramas quedaron confirmadas con versiones divergentes de la línea 1 de `pendientes.md`.

![Parte B Paso 1 - Creación de ramas version-a y version-b](img/paso1B.png)

---

### Paso 2. Fusionar la primera rama (`version-a`)

Se regresa a `master` y se fusiona `version-a`, lo cual se resuelve sin inconvenientes mediante un avance rápido (*Fast-forward*).

**Comandos ejecutados:**

```bash
git switch master
git merge version-a
```

**Resultado obtenido:**  
Fusión limpia (*Fast-forward*) aplicada correctamente sobre `master`.

![Parte B Paso 2 - Fusión Fast-forward de version-a](img/paso2B.png)

---

### Paso 3 y Paso 4. Provocar el conflicto e inspeccionar sus marcas

Al intentar fusionar `version-b`, Git detecta que la primera línea de `pendientes.md` fue modificada en ambas ramas y detiene la fusión marcando el conflicto.

**Comandos ejecutados:**

```bash
git merge version-b
git status
cat pendientes.md
```

**Resultado obtenido:**  
Git reportó `CONFLICT (content): Merge conflict in pendientes.md` e insertó las marcas `<<<<<<< HEAD`, `=======` y `>>>>>>> version-b` delimitando ambas versiones del título.

![Parte B Pasos 3 y 4 - Conflicto de fusión y marcas](img/paso34B.png)

---

### Paso 5 y Paso 6. Resolver el conflicto y finalizar la fusión

Se edita manualmente `pendientes.md` dejando el título definitivo `# Lista de pendientes del proyecto` y eliminando por completo las tres marcas de conflicto. Luego se marca como resuelto con `git add`, se confirma la fusión, se inspecciona el gráfico de ramas, se eliminan las ramas temporales y se sube el resultado.

**Comandos ejecutados:**

```bash
git add pendientes.md
git commit -m "Resuelve conflicto de título en pendientes"
git log --oneline --graph
grep -r "<<<<<<<" .
git branch -d version-a version-b
git push
```

**Resultado obtenido:**  
El gráfico de `git log --oneline --graph` mostró la unión de `version-a` y `version-b` en el *commit* de fusión, `grep` confirmó la ausencia de marcas residuales y las ramas fueron eliminadas y sincronizadas con GitHub.

![Parte B Pasos 5 y 6 - Resolución de conflicto y gráfico de ramas](img/paso56B.png)

---

## Parte C. Simular colaboración: dos copias del mismo repositorio

### Paso 1 y Paso 2. Clonar una segunda copia y subir un cambio remoto

Se sale de `practica-git` y se clona una segunda copia llamada `practica-git-companera` para simular a otro integrante del equipo que agrega una tarea y hace `git push`.

**Comandos ejecutados:**

```bash
cd ..
git clone https://github.com/Charly2907/practica-git.git practica-git-companera
cd practica-git-companera
echo "- Revisar documentación de GitHub" >> pendientes.md
git add .
git commit -m "Compañera: agrega tarea de documentación"
git push
```

**Resultado obtenido:**  
El nuevo *commit* de la copia simulada se publicó correctamente en GitHub.

![Parte C Pasos 1 y 2 - Clonación y push desde segunda copia](img/paso12C.png)

---

### Paso 3, Paso 4 y Paso 5. Inspeccionar cambios remotos con `fetch` y traerlos con `pull`

De vuelta en la copia original (`practica-git`), se verifica que el cambio aún no existe localmente, se descarga la referencia remota sin alterar los archivos usando `git fetch`, se inspecciona la diferencia con `master..origin/master` y finalmente se integra con `git pull`.

**Comandos ejecutados:**

```bash
cd ../practica-git
git log --oneline -3
git fetch
git log --oneline master..origin/master
git pull
cat pendientes.md
```

**Resultado obtenido:**  
`git fetch` permitió ver el *commit* remoto antes de aplicarlo, y tras `git pull` la tarea de la compañera apareció en `pendientes.md`.

![Parte C Pasos 3 al 5 - Uso de fetch y pull](img/paso35C.png)

---

### Paso 6. Provocar y resolver un `push` rechazado (`fetch first`)

Se sube un segundo cambio desde `practica-git-companera` y, sin hacer `pull` previo, se realiza otro *commit* en `practica-git` intentando hacer `git push`. Ante el rechazo de Git, se sincroniza con `git pull --no-rebase`, se resuelve el conflicto conservando ambas tareas y se sube la fusión.

**Comandos ejecutados:**

```bash
cd ../practica-git-companera
echo "- Tarea de la compañera 2" >> pendientes.md
git add . && git commit -m "Compañera: tarea 2" && git push

cd ../practica-git
echo "- Tarea mía 2" >> pendientes.md
git add . && git commit -m "Agrega mi tarea 2"
git push
git pull --no-rebase
```
![Parte C Paso 6 - Push rechazado](img/paso6C.png)

*(Tras resolver el conflicto en `pendientes.md` conservando ambas líneas y borrando las marcas)*

```bash
git add pendientes.md
git commit -m "Fusiona tareas de ambos"
git push
```

**Resultado obtenido:**  
Git rechazó inicialmente el envío con `rejected ... fetch first` para proteger el trabajo remoto. Tras ejecutar `git pull --no-rebase` y resolver el conflicto, ambas tareas quedaron integradas en `pendientes.md` y sincronizadas en GitHub.

![Parte C Paso 6.1 - Resolución con pull --no-rebase](img/paso61C.png)


---

## Parte D. Fork + Pull Request (contribuir a un proyecto ajeno)

### Paso 1, Paso 2 y Paso 3. Crear Fork, clonar y configurar `upstream`

Se crea un **Fork** del repositorio oficial de práctica `octocat/Spoon-Knife` en GitHub, se clona la copia propia localmente y se vincula el repositorio original bajo el remoto `upstream`.

**Comandos ejecutados:**

```bash
cd ..
git clone https://github.com/Charly2907/Spoon-Knife.git
cd Spoon-Knife
git remote add upstream https://github.com/octocat/Spoon-Knife.git
git remote -v
```

**Resultado obtenido:**  
`git remote -v` mostró ambos remotos configurados: `origin` (el fork propio) y `upstream` (el repositorio original `octocat/Spoon-Knife`).

![Parte D Pasos 1 al 3 - Fork, clonación y remoto upstream](img/paso13D.png)

---

### Paso 4, Paso 5 y Paso 6. Crear rama, abrir Pull Request y sincronizar el fork

Se crea la rama `mi-primera-contribucion`, se agrega `saludo.txt`, se sube al fork y se abre un Pull Request hacia el repositorio original en GitHub. Finalmente, se sincroniza la rama principal local con `upstream`.

**Comandos ejecutados:**

```bash
git switch -c mi-primera-contribucion
echo "Hola, soy Carlos Yael y estoy practicando Git" > saludo.txt
git add saludo.txt
git commit -m "Agrega saludo de práctica"
git push -u origin mi-primera-contribucion
```

Sincronización del fork con el repositorio original:

```bash
git switch main
git fetch upstream
git merge upstream/main
git push
```

*(Nota: si la rama principal del repositorio se llama `master`, se utiliza `master` en lugar de `main`.)*

**Resultado obtenido:**  
El Pull Request quedó registrado en `octocat/Spoon-Knife` y el fork local quedó actualizado respecto a `upstream`.

![Parte D Pasos 4 al 6 - Contribución, Pull Request y sincronización](img/paso46D.png)

---

## Parte E. Etiquetas (`tags`) para marcar versiones

De regreso en `practica-git`, se crea una etiqueta anotada `v1.0` para señalar la primera versión estable del proyecto y se publica en GitHub.

**Comandos ejecutados:**

```bash
cd ../practica-git
git tag -a v1.0 -m "Primera versión estable"
git tag
git push origin v1.0
```

**Resultado obtenido:**  
La etiqueta `v1.0` apareció en el listado local y en la sección *Tags / Releases* del repositorio en GitHub.

![Parte E - Creación y publicación de etiqueta v1.0](img/parteE.png)

---

## Ejercicio Final Integrador

Para integrar todas las habilidades de la práctica, se ejecutó un flujo completo sobre `practica-git`:

1. Se creó la rama `final` y se editaron tres archivos distintos con un *commit* independiente cada uno.
2. En mitad del proceso se guardó un cambio incompleto con `git stash` para atender una modificación urgente directamente en `master`, recuperando después el borrador con `git stash pop`.
3. Se provocó y resolvió manualmente un conflicto de fusión entre ramas.
4. Se publicó la rama `final`, se abrió un Pull Request en GitHub y se fusionó hacia `master`.
5. Se sincronizó `master` localmente y se etiquetó la versión final como `v1.1`, subiéndola con `git push origin v1.1`.

![Ejercicio Final - Flujo integrador y etiqueta v1.1](img/final_integrador.png)

---

## Conclusiones

La realización de esta tercera práctica permitió dominar los mecanismos de Git orientados al trabajo en equipo y a la gestión de imprevistos. El uso de `git stash` demostró ser una herramienta indispensable para cambiar de contexto sin ensuciar el historial con *commits* incompletos, mientras que la provocación controlada de conflictos de fusión y rechazos de `push` permitió perder el temor a los mensajes de error y comprender cómo Git protege la integridad del código compartido.

Finalmente, la práctica con *forks*, remotos `upstream`, Pull Requests hacia proyectos externos y etiquetas anotadas (`git tag`) completó el panorama del flujo de trabajo profesional utilizado en proyectos reales y comunidades de código abierto.