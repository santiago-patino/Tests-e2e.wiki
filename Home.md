# Tests-e2e - Ghost
-------

## Participantes:
| Nombre    | Correo Electrónico     |
|-------------|-------------------------|
| Edna Katherine Conde Vega    | e.condev@uniandes.edu.co             |
| Jhon Fernando Ávila Uribe    | jf.avila@uniandes.edu.co             |
| Manuel Guillermo Sánchez Ballén | mg.sanchezb1@uniandes.edu.co       |
| Santiago Patiño Hernandez    | s.patino@uniandes.edu.co             |


## Url del sitio:

- Ghost version: 5.14
  
  https://ghost-xefe.onrender.com/
  
- Ghost version: 3.42
  
  http://jfautest.online/

## Instrucciones de ejecucion
- Clonar el repositorio git:
  `git clone https://github.com/santiago-patino/Tests-e2e.git`
- Instalar node
  Recomendamos instalar la version de node `v16.20.0`

  Puede obtenerla en este enlace:
  https://nodejs.org/en/blog/release/v16.20.0

### Cypress

Asegurar que tiene instalado:
- Android SDK (definiendo las variables de entorno de Sdk, platform-tools y build-tools)
- Java (definiendo la variable de entorno del Jdk)

En la raiz del proyecto por medio de la terminal, ejecutar los siguientes commandos:

1. Ir a la carpeta de cypress con `cd cypress`. Aqui encontrara dos directorios `3.42` y `5.14` correspondientes a las versiones de ghost utilizadas
2. Acceda a la version que desea ejecutar con `cd 3.42` ó `cd 5.14`
3. Una vez aquí con el comando `npm i` instalará las dependencias necesarias:
   - cypress@^9.6.0
   - cypress-cucumber-preprocessor@^4.3.1
     
Comentario:

     En caso de presentarse algún error en la instalación de las dependencias puede instalar cada una de forma independiente:
     
     npm install cypress@^9.6.0 --save-dev
     npm install cypress-cucumber-preprocessor@^4.3.1 --save-dev
       
5. Una vez se instalen las dependencias Ejecutar `npx cypress run`. Este comando empezará a ejecutar los escenarios
   
### Kraken

En la raiz del proyecto por medio de la terminal, ejecutar los siguientes commandos:

1. Ir a la carpeta de kraken con `cd kraken`.
2. Con el comando `npm i` podra instalar las dependencias necesarias:
   - chai@^4.3.6
   - kraken-node@^1.0.24
   - cucumber@^6.0.7
  
  Comentario:

     En caso de presentarse algún error en la instalación de las dependencias puede instalar cada una de forma independiente:
     
     npm install chai@^4.3.6 
     npm install kraken-node@^1.0.24
     npm install cucumber@^6.0.7 --save-dev
     
3. Despues de haber realizo la instalacion de las depencias se debe escoger el numero de la funcionalidad para ejecutar los escenarios asociados (Revisar lista de escenarios y su funcionalidad asociada).
   
   (Seleccionar funcionalidad 1 Members)

   `npm run func -- 1`

   (Seleccionar funcionalidad 2 Posts)

   `npm run func -- 2`

   (Seleccionar funcionalidad 3 Pages)

   `npm run func -- 3`

   (Seleccionar funcionalidad 4 Cambiar contraseña)

   `npm run func -- 4`

5. Despues de seleccionar la funcionalidad ejecute el comando `npx kraken-node run`.

Comentario:

     En caso de presentarse algún error en la ejecucion de las pruebas kraken. Dirijase al esta ubicacion: kraken\features
     Y asegurese que solo el archivo de la funcionalidad seleccionada sea el unico con el tipo .feature 
     (Ya que kraken, no permite ejecutar varios archivos de este tipo a la vez)

### Funcionalidades - Escenarios
[Funcionalidades - Escenarios](Funcionalidades-‐-Escenarios)

### Análisis de herramientas Semana 5 
[Análisis de herramientas E2E](Análisis-de-herramientas-E2E)

### Análisis de herramientas Semana 6
[Análisis de herramientas VRT](Análisis-de-herramientas-VRT)

Video analisis Semana 6: https://youtu.be/Bq1CLC7RrVA

### Estrategias de pruebas
[Estrategias de pruebas](Estrategias-de-pruebas)