**## INSTALACION DE LA APLICACION**

Se realiza un git Clone [al repositorio de retrobytenodejs](https://github.com/Mig1881/retrobytenodejs). Se accede a la carpeta donde
se ha realizado el gitclone  y se accede a su carpeta: 
`cd retrobytenodejs`

Para poder arrancar hay que tener en cuenta que la aplicación necesita tener creada la Base de Datos.
En esta primera versión la base de datos hay que alojarla físicamente en el Backend de la carpeta del proyecto retrobytenodejs, se tiene que llamar:

`retrocomputers.db`

Recomendamos el uso de **DB Browser for SQLite** SQLite para crear y manipular la base de datos. Las tablas de la aplicación tienen que 
tener esta estructura en SQLite, una vez copiadas se va a la pestaña EjecutarSQL y se ejecuta para generar las tablas.

**## CREACION DE LAS TABLAS **

`CREATE TABLE "users" ( "id_user" INTEGER, "name" TEXT, "username" TEXT NOT NULL UNIQUE, "password" TEXT NOT NULL, "role" TEXT DEFAULT 'user', "tel" TEXT, "address" TEXT, "zip_code" TEXT, "city" TEXT, "country" TEXT, PRIMARY KEY("id_user" AUTOINCREMENT) );`

`CREATE TABLE "suppliers" ( "id_supplier" INTEGER, "name" TEXT NOT NULL UNIQUE, "tel" TEXT, "address" TEXT, "zip_code" TEXT, "city" TEXT, "country" TEXT, "website" TEXT, "email" TEXT, PRIMARY KEY("id_supplier" AUTOINCREMENT) );`

`CREATE TABLE "products" ( "id_product" INTEGER, "product_name" TEXT, "description" TEXT, "sale_price" REAL, "stock_units" INTEGER, "image" TEXT, "release_date" INTEGER, "product_status" TEXT, "id_supplier" INTEGER, PRIMARY KEY("id_product" AUTOINCREMENT), FOREIGN KEY("id_supplier") REFERENCES "suppliers"("id_supplier") );`

Recordar que lo primero que se tiene quedar de alta es la tabla USERS, después SUPPLIERS y por ultimo los PRODUCTS. El orden es OBLIGATORIO y fundamental, tal como esta especificado, para que no haya errores en su definición.

**## REGISTROS INICIALES PARA QUE PUEDA FUNCIONAR LA APLICACION**

