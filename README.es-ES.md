

# U07AngularMovieApp - Andréas Ny

## Inicio rápido con la terminal

- Consigue tu propia clave API desde [The Movie Database](https://www.themoviedb.org/documentation/api)
- Clona o bifurca el repositorio
  - `git clone https://github.com/andreasnyh/u07-angular-movie-app.git`
- Instala todas las dependencias
  - `npm install`
- Encuentra este archivo `src\app\api-service.ts`
  - ~~Elimina o comenta esta importación si has clonado el proyecto~~
    - ~~`import { environment } from "../environments/environment-api";`~~
  - Reemplaza el valor de la clave con tu propia clave API
    - `private key = '?api_key=YourKey';`
- Para ejecutar la aplicación en el navegador
  - `ng serve --open`

## Requisitos previos

### Node.js

Angular requiere una versión LTS actual, activa o de mantenimiento de Node.js. Consulta la clave engines para los requisitos de versión específicos en nuestro package.json.

Para comprobar tu versión, ejecuta `node -v` en una ventana de terminal/consola.

Para obtener Node.js, ve a nodejs.org.

### Gestor de paquetes npm

Angular, Angular CLI y las aplicaciones Angular dependen de características y funcionalidades proporcionadas por bibliotecas disponibles como paquetes npm. Para descargar e instalar paquetes npm, debes tener un gestor de paquetes npm.

Esta guía de configuración utiliza la interfaz de línea de comandos del cliente npm, que se instala con Node.js de forma predeterminada.

Para verificar que tienes el cliente npm instalado, ejecuta `npm -v` en una ventana de terminal/consola.

### Paso 1: Instalar Angular CLI

Utilizas Angular CLI para crear proyectos, generar código de aplicaciones y bibliotecas, y realizar una variedad de tareas de desarrollo continuas como pruebas, empaquetado y despliegue.

Instala Angular CLI globalmente.

Para instalar la CLI usando npm, abre una ventana de terminal/consola e introduce el siguiente comando:

`npm install -g @angular/cli`

___

## Servidor de desarrollo

Ejecuta `ng serve` para un servidor de desarrollo. Navega a `http://localhost:4200/`. La aplicación se recargará automáticamente si cambias algún archivo de origen.

## Andamiaje de código

Ejecuta `ng generate component component-name` para generar un nuevo componente. También puedes usar `ng generate directive|pipe|service|class|guard|interface|enum|module`.

## Compilación

Ejecuta `ng build` para compilar el proyecto. Los artefactos de compilación se almacenarán en el directorio `dist/`. Usa la bandera `--prod` para una compilación de producción.

## Ejecución de pruebas unitarias

Ejecuta `ng test` para ejecutar las pruebas unitarias a través de [Karma](https://karma-runner.github.io).

## Ejecución de pruebas de extremo a extremo

Ejecuta `ng e2e` para ejecutar las pruebas de extremo a extremo a través de [Protractor](http://www.protractortest.org/).

## Más ayuda

Para obtener más ayuda sobre Angular CLI, usa `ng help` o consulta el [README de Angular CLI](https://github.com/angular/angular-cli/blob/master/README.md).

___

Este proyecto fue generado con [Angular CLI](https://github.com/angular/angular-cli) versión 9.0.3.
