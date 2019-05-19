El programa comienza dando la bienvenida al cliente y presentando 2 opciones. 
1.	Opción de registro (en caso de no poseer un usuario)
2.	Opción de inicio de sesión (si el cliente ya está registrado)
-Opción de registro:
El cliente introduce por teclado un usuario y una contraseña. Estos datos son almacenados por el programa en un archivo llamado registro.txt y estarán vinculados a las compras que se realicen. Para ello se utiliza la función denominada “registro” que guardará los datos en la estructura “registro”.
-Opción de inicio de sesión: 
El programa comprueba si el nombre de usuario y la contraseña están almacenados en el fichero registro.txt. Para ello se hace uso de la función “iniciarsesion”. En caso de no estar registrado el programa devuelve un mensaje de error:

![](Inicio sesión.PNG)

Tras este mensaje, el programa vuelve al paso anterior mediante un bucle while volviendo a pedir al usuario que inicie sesión o que se registre.
En el caso de que el usuario y la contraseña del mismo ya estén registrados el programa pasa al menú con las siguientes opciones:

![](Menú.PNG)

Esta parte está realizada mediante un switch en el cual cada “case” es cada una de las opciones presentadas en la imagen anterior (de la 1 a la 8).
-Caso 1:
En esta opción se presentan los productos disponibles y sus respectivos precios:

![](Caso 1.PNG)

Estos datos son trasladados al programa abriendo el fichero catalogo.txt mediante la función denominada “leerFichero”.
-Caso 2:
Esta elección permite seleccionar productos para añadirlos al carro de la compra. Cada vez que el usuario selecciona uno el programa le pregunta si desea añadir más: 

![](Caso 2.PNG)

Además, en caso de que el cliente introduzca un número que no esté presente en el catálogo el programa devuelve un mensaje de error:

![](2.1.PNG)

Esta parte del programa está realizada mediante un bucle while (1), el cual se trata de un bucle infinito (para que el programa nos muestre el catálogo constantemente) y sentencias condicionales if-else.
-Caso 3:
En este caso al usuario se le permite retirar productos del carro de la compra. El programa comprueba si el carrito se encuentra vacío utilizando un if. Si lo está el cliente recibe el mensaje: “Su carrito está vacío”. 

![](Caso 3.PNG)

El programa muestra el carro de la compra actual para que el usuario pueda retirar objetos del mismo. Para ello, se emplea un bucle for para recorrer el vector de elementos del carrito denominado carrito [ i ].
Asimismo, si el cliente introduce por teclado un número distinto a los especificados el programa imprime en pantalla el mensaje: “Opción no válida”. 
-Caso 4:
Visualización de los productos introducidos en el carrito de la compra hasta el momento mediante un bucle for que recorre el vector carrito [ i ]. Para poder llevar a cabo este paso el programa necesita primero saber si el carrito se encuentra vacío con la sentencia condicional if. En caso afirmativo, el usuario recibe el mensaje “Su carrito está vacío” , al igual que en el caso 3.

![](Caso 4.PNG)

-Caso 5:
Pago con tarjeta de 12 números. Si el cliente introduce un número mayor o menor de 12 dígitos aparece el siguiente mensaje en pantalla:

![](Caso 5.PNG)

Para la realización de esta comprobación se emplea, mediante la librería <string.h>, la función strlen. De esta forma, a través de un if-else el programa devuelve el error de la imagen anterior o no.
Por el contrario, si el número de tarjeta es de 12 dígitos, se imprime por pantalla el número de tarjeta introducido y se suman las cantidades a pagar para la totalidad del pago. 

![](Caso 5.1.PNG)

Este proceso se lleva a cabo con un if (para comprobar que se han introducido 12 dígitos) y dentro del mismo se llama a la función “pagoFinal” la cual está diseñada para calcular el precio final. Esta función comprueba primero si el carrito está vacío con una sentencia if. Si tiene objetos dentro, el programa no pide al usuario que añada más artículos, sino que a través de un bucle while se van sumando los precios de los productos seleccionados.
A continuación, se pregunta si se desea aplicar alguno de los descuentos disponibles en la lista. Las opciones son ‘1’ en caso afirmativo y ‘2’ para rechazar esta opción.
Según el valor introducido el programa evalúa con un if. En caso de ser ‘1’ el dígito introducido, se llama a la función “leerDescuentos” para abrir el fichero descuentos.txt.
Una vez abierto, se abre de nuevo una llave de posibilidades realizadas a través de un switch-case:

![](5.2.PNG)

-Opción 1:
Se aplica un descuento del 50% al pago total señalado anteriormente. 

![](5.3.PNG)

-Opción 2:
Se aplica un descuento del 10% al pago total.

![](5.4.PNG)

-Opción 3:
Se aplica un descuento del 35% al pago total.

![](5.5.PNG)

Si el usuario rechaza los descuentos (‘2’), el precio final no se ve modificado.
-Caso 6:
Visualización de los descuentos disponibles gracias a la función “leerDescuentos” que abre el fichero descuentos.txt:

![](Caso 6.PNG)

-Caso 7:
Opción que imprime por pantalla “Esperamos volver a verle…” y sale del programa.

-Caso 8:
Posibilidad de añadir elementos al catálogo de la tienda en caso de ser administrador. El administrador introduce su contraseña y el programa compara a través de la función strcmp de <string.h> si coincide con la contraseña “administrador99” (contraseña empleados de la tienda). Si coincide, se entra en la sentencia condicional if la cual emplea la función “leerFichero” para abrir catalogo.txt (catálogo actual). Para que el administrador pueda modificar dicho catálogo, se llama a la función “anadirFichero”. Esta última función pide el tipo de producto, su nombre y su precio por teclado. 

![](8.3.png)

Si no coincide, se imprime un mensaje de error y se vuelve al menú principal de nuevo.

![](8.2.PNG)