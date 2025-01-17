En su primera versión esta muy limitada la funcionalidad y todavía no esta implementado la realización 
de las compras ni ninguna medida de seguridad, es simplemente una prueba/test de lo que se puede hacer
con nodejs/espress a nivel básico.

 
Tiene **tres formatos** de presentación **en función** del tipo de usuario que acceda a la aplicación.
Si es un usuario anónimo, que no se ha registrado, solo tiene acceso a ver la lista de productos y el detalle de los mismos sin datos
de proveedores ni de unidades en stock.




![image](https://github.com/user-attachments/assets/1a00567e-d35d-4ad9-b7e9-b4f52a0f237b)




**Sin embargo, si es un usuario registrado,** dicho usuario podrá acceder a la lista de producto, a su detalle y , cuando este implementado realizar su compra. También tiene acceso a sus datos como usuario y a la posibilidad de cambiarlos. En una versión futura, podrá realizar compras,
por lo que también se le implementara una acceso a su lista de pedidos realizados.




![image](https://github.com/user-attachments/assets/8d67c58e-b40c-410f-bc88-474f5dd86ca1)




Por ultimo el Administrador, puede hacer de todo. Puede dar de alta, baja, modificar y eliminar usuarios, proveedores y productos, sin ningún tipo
de restricción. Lo único que no puede ver es la contraseña de un usuario, esos si, lo puede eliminar. Además se han incorporado restricciones en la
creacion de usuarios administradores, solo un admin puede crear a otro admin. su vista de detalle del producto tambien esta ampliada, puesto
que puede ver el numero de unidades en stock y el proveedor que le suministra el producto.
************



![image](https://github.com/user-attachments/assets/5ffdffe4-1376-44d6-8e9b-2d102e57d26d)

