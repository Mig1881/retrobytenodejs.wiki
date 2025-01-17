Para iniciar la aplicación, una vez creada la BD y rellenada con la muestra de registros, hay que instalar la librerías tanto en el backend como en el frontend. Iniciamos un terminal, como por ejemplo el terminal de Visual Studio Code.
Nos ponemos en el Backend de nuestro proyecto.. 

`cd backend `

Instalamos las librerias.. 

`npm install `

Iniciamos el Backend

`npm start` 

A continuación nos sale un mensaje en el terminal que el puerto 8081 esta escuchando.., todo va bien¡¡

Recomendamos el uso de **nodemon** si se va a seguir desarrollando, para no tener que estar iniciando todo el rato el backend.
Tambien se recomienda el uso de un puerto distinto al 8080, ya que suele ser un puerto muy utilizado por otras aplicaciones, como
por ejemplo ORACLE, yo en mi version he utilizado el 8081.

Para cambiar el puerto, hay que acceder al Backend, despues entrar en la carpeta /src y entrar en el fichero app.js
En las ultimas líneas de este programa especificamos el puerto.

`app.listen(8081, () => {`
    `console.log('El backend ha iniciado en el puerto 8081');`
`});`

**En el lado cliente** nos vamos primero al frontend, para ello nos vamos a su directorio..

`cd.. `
`cd frontend `

Instalamos la librerías necesarias..
 
`npm install` 

E iniciamos.. 

`npm start`

Nos vamos a un navegador y ponemos la dirección.. 

`http://localhost:1234/`

Es aquí donde se visualiza nuestro aplicativo en el frontend, y donde ya podemos empezar a operar. Recordar que ya teneis 4 usuarios dados de alta y una lista minima de proveedores y productos.

**### Muy IMportante**

Las imágenes que suben al servidor se guardan en la carpeta **/IMAGES** en el backend, viene inicialmente creada y viene con la imagen **no_image.jpg** para que se puedan visualizar directamente los registros que acabamos de generar en los registros de muestra.

Hay una colección de HOPPSCOTCH con el CRUD completo de las tres tablas(USERS, SUPPLIERS, PRODUCTS) ESTA EN EL BACKEND Y SE LLAMA **`coleccion_hoppscotch_bd.json`**

Se ha utilizado como base para el servidor NodeJS y Express, luego hemos ido implementado unas librerías muy conocidas como son cors, multer, sqlite3, knex en el backend y axios toastify-js en el frontend. El aplicativo tiene un total de 14 htmls, los cuales vienen referenciadas en el fichero pacjage.json del frontend.



