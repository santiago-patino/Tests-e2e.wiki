# Funcionalidades - Escenarios

### Members:

   1. Crear un member con todos los datos válidos y visualizar el listado de members para verificar que se creó
   2. Crear un member con datos vacíos y verificar que se recibe un error
   3. Crear un member con datos inválidos y verificar que se recibe un error
   4. Crear un member con datos de un member existente y verificar que se recibe un error
   5. Eliminar un member existente y verificar que ya no aparece en la lista de members
### Posts:

   6. Crear un nuevo post, validar que se cree como borrador
   7. Crear un nuevo post, publicarlo y validar que se visualice
   8. Crear un nuevo post, añadir un tag, publicarlo y validar que se visualice
   9. Editar un nuevo post, actualizarlo y validar que se visualice la modificacion
   10. Eliminar post y validar que ya no aparezca en los posts
### Pages:

   11. Crear una page con todos sus datos, publicar y visualizar
   12. Crear y editar una page con todos sus datos, actualizar y visualizar
   13. Crear, eliminar page y validar que no se encuentre page
   14. Crear page draft con todos sus datos e intentar visualizar
   15. Crear page, configurar nav y validar que sea accesible
### Cambio de contraseña:
  
   16. Cambiar contraseña con contraseña vieja invalida y nueva contraseña
   17. Cambiar contraseña con contraseña vieja vacía y nueva contraseña
   18. Cambiar contraseña con contraseña vieja y contraseñas nuevas diferentes
   19. Cambio de contraseña con contraseña vieja y contraseñas nuevas vacías
   20. Cambio de contraseña exitoso

----------------------------

## Funcionalidades - Escenarios Semana 6 (Regresión visual)
### Members:

   1. Crear un member con datos vacíos y verificar que se recibe un error **(Escenario 2)**
   2. Crear un member con datos inválidos y verificar que se recibe un error **(Escenario 3)**
### Posts:

   3. Crear un nuevo post, publicarlo y validar que se visualice **(Escenario 7)**
   4. Eliminar post y validar que ya no aparezca en los posts **(Escenario 10)**
### Page:

   5. Crear una page con todos sus datos, publicar y Validar creación **(Escenario 11)**
   6. Crear, eliminar page y validar que no se encuentre page **(Escenario 13)**
   7. Crear page y validar que sea accesible  **(Escenario 15)**

### Cambio contraseña:

8. Cambiar contraseña con contraseña vieja invalida y nueva contraseña **(Escenario 16)**
9. Cambiar contraseña con contraseña vieja y contraseñas nuevas diferentes **(Escenario 18)**
10. Cambio de contraseña exitoso  **(Escenario 20)**

----------------------------

## Funcionalidades - Escenarios Semana 7 (Estrategias de generación de datos)
  
### 1. Estrategia pool de datos a-priori
Para esta estrategia se utilizó la herramienta de generación de datos Mockaroo.
Se generaron 1000 registros de datos almacenados en el directorio:

cypress escenarios: `cypress\5.14\cypress\integration\data`

kraken escenarios: `kraken\features\web\data`

### 2. Estrategia pool de datos (pseudo) aleatorio dinámico
Para esta estrategia se utilizaron las api's que ofrece Mockaroo:
- Posts: https://my.api.mockaroo.com/posts.json?key=5092dc40
- Pages: https://my.api.mockaroo.com/pages.json?key=adf0ee10
- Members valid data: https://my.api.mockaroo.com/members_api.json?key=8953aa80
- Members invalid data: https://my.api.mockaroo.com/members_invalidad_data.json?key=8953aa80
  
### 3. Estrategia escenario aleatorio.
Para esta estrategia se utilizó la librería faker. La librería contiene diferentes módulos que permiten la generación de datos aleatorios tanto en Cypress como en Kraken. https://fakerjs.dev/

Para el caso de cypress se instaló faker con el siguiente comando: (Recuerde ubicarse en el directorio principal de cypress `cd cypress`)

`npm install --save-dev @faker-js/faker@8.4.1`

Para el caso de kraken, esta librería NPM [@faker-js/faker](https://github.com/faker-js/faker) ya se encuentra instalada por defecto, así que con haber instalado las dependencias principales indicadas en pasos anteriores no tendrá ningún problema en ejecutar los escenarios


 
## Ejecucion Escenarios Semana 7 paso a paso

Los escenarios están divididos: 60 escenarios en cypress y 60 en kraken

### Escenarios en cypress: (60 escenarios)

Para ejecutar los escenarios de cypress recuerde haber realizado todo el proceso de instalación detallado en el Readme. 
Luego de ubicarse en la carpeta cypress/5.14 con `cd cypress` y `cd 5.14`, seleccione los escenarios que desea ejecutar como se explica a continuación.

- A priori: (20)

    Para ejecutar los escenarios tipo a priori ejecute el siguiente comando:

    `npx cypress run --config '{"testFiles":["**/{21..40}-escenario.feature"]}'`

     Este comando ejecutará 20 escenarios del tipo a priori

- Pseudo: (20)

    Para ejecutar los escenarios tipo pseudo ejecute el siguiente comando:

    `npx cypress run --config '{"testFiles":["**/{41..60}-escenario.feature"]}'`

    Este comando ejecutará 20 escenarios del tipo pseudoaleatorio

- Aleatorios: (20)

    Para ejecutar los escenarios tipo aleatorio ejecute el siguiente comando:

    `npx cypress run --config '{"testFiles":["**/{61..80}-escenario.feature"]}'`

    Este comando ejecutará 20 escenarios del tipo aleatorio

O si desea ejecutar un solo escenario puede usar el comando `npx cypress run --spec "cypress/integration/resource/#-escenario.feature"`, por ejemplo, para el escenario 21 el comando sería `npx cypress run --spec "cypress/integration/resource/21-escenario.feature"`

### Escenarios en kraken: (60 escenarios)
Para ejecutar los escenarios recuerde haber realizado todo el proceso de instalación detallado en el Readme. Ubicándose dentro del directorio con `cd kraken`, primero seleccione el escenario que desea ejecutar con los comandos que se mencionan a continuación y luego de eso ejecute `npx kraken-node run`

- A priori: (20)

    (Seleccionar escenarios a priori members)

    `npm run func -- 5`

    (Seleccionar escenarios a priori posts)

    `npm run func -- 6`
    
    (Seleccionar escenarios a priori pages)

    `npm run func -- 7`
    
    (Seleccionar escenarios a priori cambiar contraseña)

    `npm run func -- 8`

- Pseudo: (20)

    (Seleccionar escenarios pseudoaleatorios members)

    `npm run func -- 9`

    (Seleccionar escenarios pseudoaleatorios posts)

    `npm run func -- 10`

    (Seleccionar escenarios pseudoaleatorios pages)

    `npm run func -- 11`

    (Seleccionar escenarios pseudoaleatorios cambiar contraseña)

    `npm run func -- 12`

- Aleatorios: (20)

    (Seleccionar escenarios aleatorios members)

    `npm run func -- 13`

    (Seleccionar escenarios aleatorios posts)

    `npm run func -- 14`

    (Seleccionar escenarios aleatorios pages)

    `npm run func -- 15`

    (Seleccionar escenarios aleatorios cambiar contraseña)

    `npm run func -- 16`

Los 120 escenarios ejecutados, con su respectiva estrategia de generación de datos

| # |Escenario|Ubicación|Funcionalidad|Estrategia|
|---|---------|---------|-------------|----------|
| 6 |26. Crear un nuevo post, validar que se cree como borrador | cypress\5.14\cypress\integration\resource\26-escenario.feature |Posts|a-priori|