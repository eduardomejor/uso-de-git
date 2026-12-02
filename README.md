# Guía de uso: trabajar con un repositorio de GitHub desde cualquier ordenador
 
Esta guía explica cómo descargar un proyecto de GitHub en un ordenador nuevo, cómo mantenerlo actualizado y cómo subir tus cambios. Sirve para Windows, macOS y Linux: los comandos de Git son los mismos en todos.
 
En los ejemplos se usan nombres genéricos. Sustituye siempre:
 
| Ejemplo | Cámbialo por |
|---------|--------------|
| `TU_USUARIO` | Tu nombre de usuario de GitHub |
| `TU_REPOSITORIO` | El nombre de tu repositorio |
| `E:\mi-proyecto` | La ruta real de tu carpeta |
 
---
 
## Índice
 
1. [Conceptos básicos](#1-conceptos-básicos)
2. [Antes de empezar](#2-antes-de-empezar)
3. [Primera vez en un ordenador nuevo](#3-primera-vez-en-un-ordenador-nuevo)
4. [Flujo de trabajo diario](#4-flujo-de-trabajo-diario)
5. [Trabajar desde un USB](#5-trabajar-desde-un-usb)
6. [Iniciar sesión en GitHub](#6-iniciar-sesión-en-github)
7. [Errores frecuentes y cómo solucionarlos](#7-errores-frecuentes-y-cómo-solucionarlos)
8. [Comandos útiles](#8-comandos-útiles)
9. [Resumen rápido](#9-resumen-rápido)
---
 
## 1. Conceptos básicos
 
| Término | Qué significa |
|---------|---------------|
| **Repositorio** | La carpeta del proyecto con todo su historial de cambios |
| **GitHub** | El sitio web donde se guarda una copia del repositorio en internet |
| **Clonar** (`clone`) | Descargar el repositorio por primera vez a tu ordenador |
| **Commit** | Una "foto" de tus cambios con un mensaje que los describe |
| **Push** | Subir tus commits de tu ordenador a GitHub |
| **Pull** | Bajar de GitHub los cambios que no tienes en tu ordenador |
| **Rama** (`branch`) | Una línea de trabajo del proyecto. La principal suele llamarse `main` (en repositorios antiguos, `master`) |
 
Idea general: GitHub guarda la copia "central". Cada ordenador tiene su copia local. Con `pull` te traes lo nuevo y con `push` envías lo tuyo.
 
---
 
## 2. Antes de empezar
 
### Instalar Git
 
Descárgalo desde [git-scm.com](https://git-scm.com) e instálalo con las opciones por defecto. Para comprobar que funciona, abre una terminal y escribe:
 
```bat
git --version
```
 
Debe mostrar un número de versión.
 
### Configurar tu nombre y correo (una sola vez por ordenador)
 
Git los guarda en cada commit:
 
```bat
git config --global user.name "Tu Nombre"
git config --global user.email "tu_correo@ejemplo.com"
```
 
### Cómo abrir la terminal
 
- **Windows:** busca "CMD" o "PowerShell" en el menú Inicio.
- **macOS:** abre la aplicación "Terminal".
- **Linux:** `Ctrl + Alt + T` en la mayoría de distribuciones.
---
 
## 3. Primera vez en un ordenador nuevo
 
### Paso 1: elegir dónde guardar el proyecto
 
Navega en la terminal hasta la carpeta donde quieras tenerlo. Ejemplo: guardarlo en el escritorio.
 
```bat
cd %USERPROFILE%\Desktop
```
 
En macOS o Linux sería `cd ~/Desktop`.
 
### Paso 2: clonar el repositorio
 
Copia la dirección del repositorio desde GitHub (botón verde **Code**) y ejecuta:
 
```bat
git clone https://github.com/TU_USUARIO/TU_REPOSITORIO.git
```
 
Se crea una carpeta con el nombre del repositorio.
 
### Paso 3: entrar en la carpeta
 
```bat
cd TU_REPOSITORIO
```
 
### Paso 4: comprobar la conexión con GitHub
 
```bat
git remote -v
```
 
Debe aparecer algo así:
 
```text
origin  https://github.com/TU_USUARIO/TU_REPOSITORIO.git (fetch)
origin  https://github.com/TU_USUARIO/TU_REPOSITORIO.git (push)
```
 
Si ves eso, ya está todo listo.
 
> **No ejecutes `git init` ni `git remote add` después de clonar.** Esos comandos solo sirven para conectar una carpeta nueva y vacía con un repositorio. Con `git clone` la conexión ya queda hecha.
 
---
 
## 4. Flujo de trabajo diario
 
### Antes de empezar a trabajar: bajar lo último
 
Abre la terminal dentro de la carpeta del proyecto y ejecuta:
 
```bat
git pull origin main
```
 
Así te aseguras de tener la versión más reciente. Es especialmente importante si trabajas desde varios ordenadores o con más personas.
 
### Al terminar: subir tus cambios
 
Son tres comandos, siempre en este orden:
 
```bat
git add .
git commit -m "Descripción de lo que has cambiado"
git push origin main
```
 
| Comando | Qué hace |
|---------|----------|
| `git add .` | Prepara todos los archivos modificados para el commit |
| `git commit -m "..."` | Guarda los cambios en el historial con un mensaje |
| `git push origin main` | Sube los commits a GitHub |
 
### Cómo escribir buenos mensajes de commit
 
El mensaje debe decir qué has hecho, en pocas palabras:
 
| Mal | Bien |
|-----|------|
| `cambios` | `Añade formulario de contacto` |
| `arreglo` | `Corrige enlace roto en el menú` |
| `asdf` | `Actualiza estilos de la página de inicio` |
 
### Ejemplo completo
 
Has añadido una página nueva y quieres subirla:
 
```bat
cd C:\proyectos\mi-web
git pull origin main
git add .
git commit -m "Añade página de contacto"
git push origin main
```
 
### Si solo usas el repositorio tú, desde un único ordenador
 
Puedes saltarte el `pull` y hacer directamente:
 
```bat
git add .
git commit -m "Mis cambios"
git push
```
 
Aun así, hacer `git pull origin main` al empezar es una buena costumbre.
 
---
 
## 5. Trabajar desde un USB
 
Llevar el proyecto en un USB sirve para tenerlo en cualquier ordenador, pero hay que seguir algunas reglas.
 
### Si el USB todavía no tiene el proyecto
 
Cambia a la unidad del USB (por ejemplo `E:`) y clona allí:
 
```bat
E:
cd \
git clone https://github.com/TU_USUARIO/TU_REPOSITORIO.git
cd TU_REPOSITORIO
```
 
### Si el USB ya tiene el proyecto
 
Si dentro de la carpeta hay una subcarpeta oculta llamada `.git`, **no lo vuelvas a clonar**. Entra directamente y actualiza:
 
```bat
cd E:\TU_REPOSITORIO
git pull origin main
```
 
### Consejos para el USB
 
- **La letra de la unidad cambia.** Hoy es `E:` y en otro ordenador puede ser `F:` o `D:`. Míralo en el Explorador de archivos antes de escribir la ruta.
- **Expúlsalo siempre con la opción "Expulsar".** Si lo sacas sin hacerlo, puedes corromper el repositorio.
- **El USB no sustituye a GitHub.** Haz `push` con regularidad para tener una copia en internet por si el USB se pierde o falla.
---
 
## 6. Iniciar sesión en GitHub
 
La primera vez que hagas `git push` en un ordenador, GitHub te pedirá identificarte.
 
### Si se abre el navegador
 
Inicia sesión en GitHub y acepta los permisos. Lo normal es que no te lo vuelva a pedir en ese ordenador.
 
### Si te pide usuario y contraseña en la terminal
 
- **Usuario:** tu nombre de usuario de GitHub.
- **Contraseña:** **no** vale la contraseña normal de tu cuenta. Debes usar un **token de acceso personal**.
### Cómo crear un token
 
1. Entra en GitHub e inicia sesión.
2. Pulsa tu foto de perfil (arriba a la derecha) y entra en **Settings**.
3. Baja hasta **Developer settings** (al final del menú de la izquierda).
4. Entra en **Personal access tokens** y elige **Tokens (classic)** o **Fine-grained tokens**.
5. Crea un token nuevo, ponle un nombre y marca el permiso de acceso a repositorios (`repo` en los clásicos).
6. Copia el token en cuanto aparezca, porque **no se vuelve a mostrar**.
7. Pégalo cuando Git te pida la contraseña.
> Guarda el token en un lugar seguro, como un gestor de contraseñas. Quien lo tenga puede modificar tus repositorios. **No lo subas nunca a GitHub ni lo compartas.**
 
---
 
## 7. Errores frecuentes y cómo solucionarlos
 
### `fatal: detected dubious ownership in repository`
 
Aparece sobre todo con USBs y carpetas compartidas. Git no se fía de la carpeta porque pertenece a otro usuario del sistema. Se soluciona una sola vez, cambiando la ruta por la tuya:
 
```bat
git config --global --add safe.directory "E:/TU_REPOSITORIO"
```
 
Fíjate en que la ruta lleva barras normales (`/`).
 
### `fatal: not a git repository`
 
Estás en una carpeta que no es un repositorio. Comprueba con `cd` que estás dentro de la carpeta del proyecto (la que contiene la carpeta oculta `.git`).
 
### `error: failed to push some refs` o `rejected ... fetch first`
 
GitHub tiene cambios que tú no tienes, normalmente porque subiste algo desde otro ordenador. Baja primero lo nuevo y vuelve a subir:
 
```bat
git pull origin main
git push origin main
```
 
### Conflicto al hacer `pull` (`CONFLICT (content)`)
 
Has modificado el mismo trozo de un archivo que ya cambió en GitHub. Git no sabe cuál conservar y marca el archivo así:
 
```text
<<<<<<< HEAD
tu versión
=======
la versión de GitHub
>>>>>>> origin/main
```
 
Para resolverlo:
 
1. Abre el archivo y decide qué versión dejar (o combínalas).
2. Borra las líneas `<<<<<<<`, `=======` y `>>>>>>>`.
3. Guarda y termina con:
```bat
git add .
git commit -m "Resuelve conflicto"
git push origin main
```
 
### `error: src refspec main does not match any` o `Everything up-to-date` sin subir nada
 
Puede que tu rama principal se llame `master` y no `main`. Compruébalo:
 
```bat
git branch
```
 
Usa el nombre que salga marcado con `*` en vez de `main`.
 
### `nothing to commit, working tree clean`
 
No es un error: significa que no has cambiado nada desde el último commit. Si esperabas cambios, comprueba que has guardado los archivos en el editor.
 
### `Authentication failed`
 
Estás usando la contraseña normal en vez del token. Revisa la [sección 6](#6-iniciar-sesión-en-github).
 
---
 
## 8. Comandos útiles
 
| Comando | Para qué sirve |
|---------|----------------|
| `git status` | Ver qué archivos has cambiado y cuáles están preparados |
| `git log` | Ver el historial de commits (sal con `q`) |
| `git log --oneline` | Historial resumido en una línea por commit |
| `git remote -v` | Ver a qué repositorio de GitHub está conectada la carpeta |
| `git branch` | Ver las ramas y en cuál estás |
| `git diff` | Ver las líneas exactas que has modificado |
| `git pull origin main` | Descargar cambios de GitHub |
| `git push origin main` | Subir cambios a GitHub |
 
---
 
## 9. Resumen rápido
 
**Primera vez en un ordenador:**
 
```bat
git clone https://github.com/TU_USUARIO/TU_REPOSITORIO.git
cd TU_REPOSITORIO
```
 
**Cada vez que trabajes:**
 
```bat
git pull origin main
git add .
git commit -m "Mensaje claro"
git push origin main
```
 
**Si algo falla:** `git status` te dice en qué estado está tu carpeta, y la [sección 7](#7-errores-frecuentes-y-cómo-solucionarlos) recoge los errores más habituales.
 
