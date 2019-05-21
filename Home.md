Welcome to the twQ103-coches-benavides-sl wiki!

![](https://github.com/aigora/twQ103-coches-benavides-sl/blob/master/logo.png)

![](https://github.com/aigora/twQ103-coches-benavides-sl/blob/master/Diagramadeflujo.png)

# -OBJETIVOS INICIALES-
La principal función del trabajo seria la asistencia a un empleado del concesionario el cual pudiese llevar un control de el inventario, ventas, ofertas...
Para ello queríamos integrar funciones las cuales nos permitiesen registrar coches, otras que nos permitiesen llevar un orden del inventario el cual pudiésemos clasificar por precios o por kilómetros recorridos.
Finalmente hemos conseguido implementar al trabajo nuestros objetivos iniciales y hemos logrado mejorarlos incluyendo por ejemplo una función la cual nos permite registrar una compra directamente desde el programa.

![](https://github.com/aigora/twQ103-coches-benavides-sl/blob/master/Captura_Registra.PNG)

Acción de registrar coche.

![](https://github.com/aigora/twQ103-coches-benavides-sl/blob/master/Captura_Muestra.PNG)

Acción de mostrar el inventario.

# -USO DEL PROGRAMA- 
Nada mas comenzar el programa nos pedirá que introduzcamos nuestro nombre de usuario y contraseña, de esta manera solo podrán tener acceso los trabajadores del concesionario. Al acceder se nos desplegara un menú por pantalla el cual nos mostrara las aplicaciones del programa las cuales nos mostraran diferente tipos de búsquedas,un listado de los vehículos disponibles en el concesionario, la opción de registrar nuevos vehículos y por ultimo la realización de una compra.

![](https://github.com/aigora/twQ103-coches-benavides-sl/blob/master/Captura_Compra.PNG)
Acción de comprar un coche, después se cerraría la aplicación.

# -ELABORACIÓN-
A la hora de crear el programa lo primero que decidimos fue construir un menú principal con un switch-case en el cual nos apareciesen las aplicaciones principales del programa y crear un fichero donde guardaríamos los vehículos, a partir de este fichero fuimos implementando funciones las cuales nos permitiesen interactuar de diferentes maneras con los elementos del fichero.
Después decidimos introducir como complemento un registro en el cual te pidiesen tus datos para poder acceder al resto del programa.

![](https://github.com/aigora/twQ103-coches-benavides-sl/blob/master/Captura_Buscar.PNG)
Ejemplo de una función para buscar.

# -FICHEROS-
Para realizar el programa hemos necesitado crear dos ficheros. Uno de ellos contiene los nombres de usuario y las contraseñas que te permiten acceder al programa, y en el otro se encuentran todos los vehículos que tiene el concesionario.
Para recoger los datos del vehículo hemos creado una estructura donde guardarlos la cual nos ayuda a organizar el fichero.
En el caso del usuario hemos repetido la misma acción creando una estructura donde guardar el nombre y la contraseña.

En ambos ficheros hemos contado con que cada una de las lineas del fichero correspondía con un vehículo y sus características o con una persona y sus datos. Para ello hemos separado cada unos de los componentes por un punto y coma lo cual nos facilita la lectura del fichero.
![](https://github.com/aigora/twQ103-coches-benavides-sl/blob/master/Captura_Fichero.PNG)