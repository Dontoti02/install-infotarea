# install-infotarea
# Guía para instalar Visual Studio Code, Node.js y abrir un proyecto Next.js + TypeScript ya creado

## Objetivo

Esta guía explica paso a paso cómo descargar e instalar Visual Studio Code, instalar Node.js y **abrir y usar un proyecto web de Next.js con TypeScript ya creado** en tu computadora.[web:10][web:32][web:13]

---

## Enlaces oficiales de descarga

Usa siempre los sitios oficiales para descargar las herramientas:[web:10][web:32]

- **Visual Studio Code**: https://code.visualstudio.com/download [web:10]  
- **Node.js (LTS recomendado)**: https://nodejs.org/en/download [web:32]

---

## Requisitos previos

- Conexión a internet.  
- Permisos para instalar programas en tu equipo.  
- Algo de espacio libre en disco (al menos unos 2–3 GB para herramientas y dependencias).  
- Un proyecto Next.js + TypeScript que ya tengas en una carpeta (por ejemplo, en `C:\proyectos\mi-app` o similar).

---

## Instalación de Visual Studio Code

### 1. Ingresar al sitio oficial

1. Abre tu navegador (Chrome, Edge, etc.).  
2. Ve a: https://code.visualstudio.com/download [web:10]  
3. La página muestra descargas para **Windows, macOS y Linux**.[web:10]

### 2. Descargar el instalador

1. Haz clic en el botón de descarga correspondiente a tu sistema operativo (por ejemplo, **Windows**).  
2. Se descargará un archivo instalador (por ejemplo, `VSCodeUserSetup-x64-...exe` en Windows).[web:6]

### 3. Instalar Visual Studio Code

1. Busca el archivo descargado y haz doble clic para abrirlo.  
2. El asistente te pedirá aceptar los términos y elegir algunas opciones básicas.  
3. Deja la configuración por defecto y haz clic en **Next** hasta llegar a **Install**.[web:6]  
4. Espera a que termine la instalación y luego haz clic en **Finish**.

### 4. Abrir Visual Studio Code

- Abre VS Code desde el acceso directo del escritorio o desde el menú de inicio.  
- Visual Studio Code es un editor gratuito, con soporte para extensiones, Git y depuración, ideal para proyectos web.[web:10]

---

## Instalación de Node.js

### 1. Comprobar si ya tienes Node.js

1. Abre una terminal (en Windows puede ser **Símbolo del sistema**, **PowerShell** o **Terminal**).  
2. Escribe:

   ```bash
   node --version
   ```

3. Si te muestra un número de versión (por ejemplo, `v22.x.x`), ya tienes Node.js instalado.[web:32]  
4. Si da error o no se reconoce el comando, sigue con la descarga e instalación.

### 2. Descargar Node.js (LTS)

1. Ve a: https://nodejs.org/en/download [web:32]  
2. Descarga la versión **LTS** recomendada para tu sistema operativo.  
3. Se descargará un instalador (por ejemplo, `node-v22.x.x-x64.msi` en Windows).[web:32]

### 3. Instalar Node.js

1. Ejecuta el instalador descargado.  
2. Acepta la licencia y deja las opciones por defecto (es importante dejar activada la opción de agregar Node al PATH).[web:7]  
3. Completa el asistente hasta que termine la instalación.  
4. Node.js instala también **npm**, el gestor de paquetes que usaremos para las dependencias del proyecto.[web:7][web:48]

### 4. Verificar la instalación

1. Abre una terminal nueva.  
2. Ejecuta:

   ```bash
   node -v
   npm -v
   ```

3. Si ambos comandos muestran una versión (por ejemplo, `v22.x.x` y `10.x.x`), Node.js y npm están instalados correctamente.[web:32][web:48]

---

## Abrir un proyecto Next.js + TypeScript ya creado en VS Code

Supongamos que ya tienes un proyecto Next.js con TypeScript en una carpeta, por ejemplo:

- En Windows: `C:\proyectos\mi-next-app`  
- En Linux/macOS: `/home/usuario/mi-next-app`

### 1. Abrir la carpeta del proyecto en VS Code

1. Abre **Visual Studio Code**.  
2. Ve al menú **File > Open Folder...**.  
3. Navega hasta la carpeta de tu proyecto (la que contiene `package.json`, `next.config`, etc.) y selecciónala.[web:18]  
4. Haz clic en **Select Folder** (o equivalente).  
5. VS Code cargará la carpeta como un **workspace** y verás todos los archivos en la barra lateral.[web:18]

> Abrir la carpeta del proyecto como workspace es la forma recomendada de trabajar con proyectos en VS Code.[web:18]

---

## Preparar la terminal dentro de VS Code

### 1. Abrir la terminal integrada

1. En VS Code, ve a **Terminal > New Terminal**.  
2. Se abrirá una terminal en la parte inferior de la ventana.  
3. Verifica que estás en la carpeta raíz del proyecto (ruta donde está `package.json`).  
   - Si no lo estás, puedes moverte con `cd`:

   ```bash
   cd ruta/de/tu/proyecto
   ```

Trabajar desde la terminal integrada hace más cómodo ejecutar comandos del proyecto sin salir de VS Code.[web:18][web:42]

---

## Instalar las dependencias del proyecto

Cuando abres un proyecto por primera vez en tu máquina, necesitas instalar todas las dependencias que están definidas en `package.json`.

1. En la terminal (dentro de VS Code, parada en la carpeta del proyecto), ejecuta:

   ```bash
   npm install
   ```

2. Este comando lee `package.json` y descarga todas las dependencias necesarias en la carpeta `node_modules`.[web:44][web:48]  
3. La primera vez puede tardar varios minutos dependiendo de tu conexión e instalación.

> npm es el gestor de paquetes oficial que se instala junto con Node.js y se encarga de manejar dependencias de proyectos JavaScript/TypeScript.[web:48]

---

## Ejecutar el proyecto Next.js en modo desarrollo

Una vez instaladas las dependencias, puedes levantar el servidor de desarrollo de Next.js.

1. En la misma terminal (dentro del proyecto), ejecuta:

   ```bash
   npm run dev
   ```

2. Next.js iniciará el servidor de desarrollo, normalmente en el puerto **3000**.[web:13][web:33]  
3. Cuando el servidor arranca correctamente, verás en la terminal un mensaje indicando algo como:

   - `ready - started server on http://localhost:3000`.[web:13][web:33]

---

## Ver el proyecto en el navegador

1. Abre tu navegador (Chrome, Edge, Firefox, etc.).  
2. Ve a la dirección:

   ```text
   http://localhost:3000
   ```

3. Deberías ver la página principal de tu proyecto Next.js.  
4. Cada vez que guardes cambios en los archivos del proyecto (por ejemplo, en `app/page.tsx`), la página se actualizará automáticamente al recargar.[web:13]

> La documentación oficial de Next.js indica que `npm run dev` levanta el servidor de desarrollo y que puedes ver la app en `http://localhost:3000` por defecto.[web:13]

---

## Extensiones recomendadas en Visual Studio Code

Para trabajar más cómodo con Next.js y TypeScript, es recomendable instalar algunas extensiones desde la sección **Extensions** de VS Code:

- **ESLint**: ayuda a encontrar errores y mejorar el estilo del código.  
- **Prettier - Code formatter**: formatea el código automáticamente.  
- **TypeScript ESLint** (o soporte adicional de TS): para un mejor soporte de TypeScript.  
- **Path Intellisense**: autocompletado de rutas de archivos.

VS Code está pensado para extenderse con este tipo de extensiones para mejorar la experiencia de desarrollo.[web:10]

---

## Errores comunes y cómo resolverlos

### 1. La terminal dice que `node` o `npm` no se reconoce

- Causa posible:
  - Node.js no está instalado correctamente o no se agregó al PATH.  
- Solución:
  - Cierra todas las terminales.
  - Reinicia el equipo.
  - Vuelve a probar `node -v` y `npm -v`.  
  - Si sigue fallando, reinstala Node.js desde el instalador oficial (versión LTS).[web:32][web:38]

### 2. `npm install` falla o se queda colgado

- Causas posibles:
  - Problemas de red.
  - Cache de npm dañada.
- Soluciones típicas:
  - Volver a ejecutar `npm install`.  
  - Borrar la carpeta `node_modules` y después ejecutar de nuevo:

    ```bash
    npm install
    ```

  - Opcionalmente, actualizar npm y repetir el proceso.[web:46][web:23]

### 3. `npm run dev` no arranca o no abre `http://localhost:3000`

- Revisa lo siguiente:
  - Que estés dentro de la carpeta raíz del proyecto cuando ejecutas `npm run dev`.  
  - Que no haya errores en la terminal al iniciar el servidor.  
- Pasos que suelen ayudar:
  1. Detener el servidor (Ctrl + C en la terminal).  
  2. Borrar las carpetas `node_modules` y `.next`.  
  3. Ejecutar de nuevo:

     ```bash
     npm install
     npm run dev
     ```

  Esto es una solución común cuando el servidor de Next.js no inicia correctamente.[web:46][web:23]

### 4. Cambios en el código no se reflejan en el navegador

- Asegúrate de:
  - Guardar el archivo (Ctrl + S).  
  - Que el servidor de desarrollo siga corriendo en la terminal.  
  - Recargar la página en el navegador.  
- Next.js, según su documentación, vuelve a compilar los cambios y recarga la página en modo desarrollo.[web:13]

---

## Orden recomendado de pasos

1. Instalar **Visual Studio Code** desde su sitio oficial.[web:10]  
2. Instalar **Node.js (LTS)** desde su sitio oficial y verificar `node -v` y `npm -v`.[web:32][web:38]  
3. Abrir la carpeta del proyecto Next.js + TypeScript en VS Code con **File > Open Folder...**.[web:18]  
4. Abrir la terminal integrada de VS Code y ejecutar `npm install`.  
5. Ejecutar `npm run dev` y abrir `http://localhost:3000` en el navegador para usar el proyecto.[web:13][web:33]
