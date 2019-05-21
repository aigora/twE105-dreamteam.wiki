El programa comienza dando la bienvenida al cliente y presentando 2 opciones. 
1.	Opción de registro (en caso de no poseer un usuario)
2.	Opción de inicio de sesión (si el cliente ya está registrado)


-Opción de registro:
El cliente introduce por teclado un usuario y una contraseña. Estos datos son almacenados por el programa en un archivo llamado registro.txt y estarán vinculados a las compras que se realicen. Para ello se utiliza la función denominada “registro”:

void registro(struct registro clientes[]){
	FILE*pf;
	pf =fopen("registro.txt", "a");
	
	if(pf == NULL){
		printf("El fichero no se ha abierto correctamente.\n");
		return -1;
	} 
	else{
		getchar();
		printf("Introduzca su usuario:");
		gets(clientes[0].usuario);
		printf("\nIntroduzca su contasena:");
		gets(clientes[0].contrasena);
		
		fprintf(pf, "%s , %s\n", clientes[0].usuario, clientes[0].contrasena);
		fclose(pf);
		printf("\n\n Muchas gracias por haberse registrado por primera vez en nuestros servidores\n espero que disfrute de su compra...\n");	
	}
}
En esta función lo que hacemos es abrir un fichero en modo añadir para poder guardar los clientes que se registren por primera vez en el programa. Al abrirse el fichero, se le pedirá por pantalla al cliente, un usuario y una contraseña para poder acceder a través de la opción iniciar sesión al menú donde luego podrá interactuar con el programa.
Para que esta función vaya almacenando los usuarios y contraseñas, antes creamos una estructura, la cual luego se convertirá en un vector de estructuras que está declarado dentro de la función registro.
En cuanto se completa el registro exitosamente se inicia la opción de iniciar sesión.


-Opción de inicio de sesión: 
El programa comprueba si el nombre de usuario y la contraseña están almacenados en el fichero registro.txt. Para ello se hace uso de la función “iniciarsesion”:

void iniciarsesion(int *exito){
	struct registro clientes[NUMCLIENTES];
	int i = 0, usuarios = 0, registro = 0;
	char usuario[20], contrasena[20];
	
	FILE*pf;
	pf = fopen("registro.txt", "r");
	
	if(pf == NULL){
		printf("El fichero no se ha abierto correctamente...\n");
		return -1;
	}
	else{
		while(fscanf(pf, "%s , %s", clientes[i].usuario, clientes[i].contrasena) != EOF){
			i++;
			usuarios++;
		}
		fclose(pf);
		getchar();
		printf("Hay registrados %d usuarios\n", usuarios);
		
		printf("Por favor, introduzca un usuario y contrasena menores de 20 caracteres.\n");
		printf("\nUsuario:");
		gets(usuario);
		printf("\nContrasena:");
		gets(contrasena);
		printf("\n Muchas gracias. Comprobaremos si esta registrado...\n");
		//Comprobacion del registro para poder iniciar sesion
		for(i = 0; i < usuarios; i++){
			if(strcmp(usuario, clientes[i].usuario) == 0 && strcmp(contrasena, clientes[i].contrasena) == 0){
				printf("Perfecto acaba de iniciar sesion correctamente, que disfrute de sus compras...\n");
				*exito = 1;
				registro = 1;
			}
		}
		if(registro == 0){
			printf("Lo siento pero no esta registrado en nuestros servidores. Por favor vuelva a intentarlo...\n");
		}
	}
}

En esta función abrimos el fichero de registros en modo lectura y realizamos un bucle para empezar a leer los usuarios y contraseñas que haya dentro del fichero. A continuación, imprimimos un mensaje por pantalla para que el cliente introduzca su usuario y contraseña. 
Por último, realizamos un bucle for de comprobación con la librería string.h y el strcmp, si coinciden la variable éxito recibe el valor de 1 lo que implica que luego el programa salte al siguiente bucle del programa. Esto lo realizamos a través de punteros.
En el caso de que el usuario y la contraseña del mismo ya estén registrados el programa pasa al menú el cual está puesto por una función llamada char menú(), con las siguientes opciones: https://raw.githubusercontent.com/aigora/twE105-dreamteam/master/Men%C3%BA.PNG

En caso de no estar registrado el programa devuelve un mensaje de error y vuelve al bucle inicial donde pide al cliente que se registre o que inicie sesión hasta que sea correcto el inicio de sesión. https://raw.githubusercontent.com/aigora/twE105-dreamteam/master/Inicio%20sesi%C3%B3n.PNG
 
Despues de iniciar sesión entramos en un bucle while infinito en el cual nos muestra por pantalla el menú de opciones de la función char menú(). Para poder interactuar con el menú realizamos un switch con 8 casos.


-Caso 1:
En esta opción se presentan los productos disponibles y sus respectivos precios:
https://raw.githubusercontent.com/aigora/twE105-dreamteam/master/Caso%201.PNG
 
Estos datos son trasladados al programa abriendo el fichero catalogo.txt mediante la función denominada “leerFichero” en la que primero se abre el fichero en modo de lectura y después se realiza un bucle en el cual se lee todo lo que haya dentro del fichero catalogo.txt e imprime lo que lee después:

void leerFichero(char nombreFichero[], struct producto vector[], int *nproductos){
	int i=0;
	FILE*pf;
	pf = fopen(nombreFichero, "r");
	
	if(pf == NULL){
		printf("El fichero no se ha abierto correctamente...\n");
		return -1;
	}
	else{
		while(fscanf(pf,"%d %s %s %f", &vector[i].numero, vector[i].tipo, vector[i].nombre, &vector[i].precio) != EOF){
			printf("\t%d. %s - %s = %.2f \n", vector[i].numero, vector[i].tipo, vector[i].nombre, vector[i].precio);
			i++;
		}
		fclose(pf);
		*nproductos = i;
	}
}

-Caso 2:
Esta elección permite seleccionar productos para añadirlos al carro de la compra los cuales se almacenan en un vector de estructuras que utilizamos para poder jugar con los if-else del programa . Cada vez que el usuario selecciona uno el programa le pregunta si desea añadir un nuevo producto o no. https://raw.githubusercontent.com/aigora/twE105-dreamteam/master/Caso%202.PNG
 
Además, en caso de que el cliente introduzca un número que no esté presente en el catálogo el programa devuelve un mensaje de error: https://raw.githubusercontent.com/aigora/twE105-dreamteam/master/2.1.PNG
 
Esta parte del programa está realizada mediante sentencias condicionales if-else y la utilización de la librería string.h.

-Caso 3:
En este caso al usuario se le permite retirar productos del carro de la compra. El programa comprueba si el carrito se encuentra vacío utilizando un if. Si lo está el cliente recibe el mensaje: “Su carrito está vacío”. 
https://raw.githubusercontent.com/aigora/twE105-dreamteam/master/Caso%203.PNG
 
El programa muestra el carro de la compra actual para que el usuario pueda retirar objetos del mismo. Para ello, se emplea un bucle for para recorrer el vector de elementos del carrito denominado carrito [ i ].
Asimismo, si el cliente introduce por teclado un número distinto a los especificados el programa imprime en pantalla el mensaje: “Opción no válida”. 


-Caso 4:
Visualización de los productos introducidos en el carrito de la compra hasta el momento mediante un bucle for que recorre el vector carrito [ i ]. Para poder llevar a cabo este paso el programa necesita primero saber si el carrito se encuentra vacío con la sentencia condicional if. En caso afirmativo, el usuario recibe el mensaje “Su carrito está vacío”, al igual que en el caso 3. https://raw.githubusercontent.com/aigora/twE105-dreamteam/master/Caso%204.PNG
 


-Caso 5:
Pago con tarjeta de 12 números. Si el cliente introduce un número mayor o menor de 12 dígitos aparece el siguiente mensaje en pantalla: https://raw.githubusercontent.com/aigora/twE105-dreamteam/master/Caso%205.PNG
 
Para la realización de esta comprobación se emplea, mediante la librería <string.h>, la función strlen. De esta forma, a través de un if-else el programa devuelve el error de la imagen anterior o no.
Por el contrario, si el número de tarjeta es de 12 dígitos, se imprime por pantalla el número de tarjeta introducido y se suman las cantidades a pagar para la totalidad del pago. https://raw.githubusercontent.com/aigora/twE105-dreamteam/master/Caso%205.1.PNG

Este proceso se lleva a cabo con un if (para comprobar que se han introducido 12 dígitos) y dentro del mismo se llama a la función “pagoFinal” la cual está diseñada para calcular el precio final. Esta función comprueba primero si el carrito está vacío con una sentencia if. Si tiene objetos dentro, el programa no pide al usuario que añada más artículos, sino que a través de un bucle while se van sumando los precios de los productos seleccionados.
A continuación, se pregunta si se desea aplicar alguno de los descuentos disponibles en la lista. Las opciones son ‘1’ en caso afirmativo y ‘2’ para rechazar esta opción.
Según el valor introducido el programa evalúa con un if. En caso de ser ‘1’ el dígito introducido, se llama a la función “leerDescuentos” para abrir el fichero descuentos.txt.
Una vez abierto, se abre de nuevo una llave de posibilidades realizadas a través de un switch-case: https://raw.githubusercontent.com/aigora/twE105-dreamteam/master/5.2.PNG

-Opción 1:
Se aplica un descuento del 50% al pago total señalado anteriormente. 
https://raw.githubusercontent.com/aigora/twE105-dreamteam/master/5.3.PNG
 
-Opción 2:
Se aplica un descuento del 10% al pago total.
https://raw.githubusercontent.com/aigora/twE105-dreamteam/master/5.4.PNG
  
-Opción 3:
Se aplica un descuento del 35% al pago total.
https://raw.githubusercontent.com/aigora/twE105-dreamteam/master/5.5.PNG
 
Si el usuario rechaza los descuentos (‘2’), el precio final no se ve modificado.

-Caso 6:
Visualización de los descuentos disponibles gracias a la función “leerDescuentos” que abre el fichero descuentos.txt en modo lectura e imprime por pantalla lo que haya dentro del fichero: https://raw.githubusercontent.com/aigora/twE105-dreamteam/master/Caso%206.PNG
 

-Caso 7:
Opción que imprime por pantalla “Esperamos volver a verle…” y sale del bucle infinito saliendo del programa.

-Caso 8:
Posibilidad de añadir elementos al catálogo de la tienda en caso de ser administrador. El administrador introduce su contraseña y el programa compara a través de la función strcmp de <string.h> si coincide con la contraseña “administrador99” (contraseña empleados de la tienda). Si coincide, se entra en la sentencia condicional if la cual emplea la función “leerFichero” para abrir catalogo.txt (catálogo actual). Para que el administrador pueda modificar dicho catálogo, se llama a la función “anadirFichero”. Esta última función pide el tipo de producto, su nombre y su precio por teclado. https://raw.githubusercontent.com/aigora/twE105-dreamteam/master/8.3.png
 
Si no coincide, se imprime un mensaje de error y se vuelve al menú principal de nuevo.
https://raw.githubusercontent.com/aigora/twE105-dreamteam/master/8.2.PNG
 

