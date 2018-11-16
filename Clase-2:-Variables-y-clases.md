Nota: Todo lo que vemos aquí, podéis comprobarlo en este repositorio, concretamente en /java/examples-002/src/examples
# Concepto de variable
Es algo que se puede medir y cuyo resultado se puede guardar, por ejemplo en una ficha de rol cualquiera...:
* Nombre
* Edad
* Raza
* Clase
## Tipos básicos de variable en JAVA
Una variable puede ser de distinto tipo, según la información que vaya a guardar en ella. Para un ordenador no es lo mismo guardar un número o un simple carácter que un largo texto, por lo que se definen varios tipos de variables en JAVA. Empezaremos a utilizar las más fáciles, y luego más adelante iremos añadiendo más a medida que las necesitemos:
* String: la usaremos para textos, por ejemplo "Paladin" o "Hunter".
* int: la usaremos para números enteros, por ejemplo "9" o "16".
## Declarar (o definir) una variable en JAVA
Es tan sencillo como poner el tiop de variable que es, y posteriormente el nombre, para poder usarla, por ejemplo el siguiente programa crea la variable numero_1, la variable numero_2, y la variable resultado, les asigna un valor y luego resta una a la otra usando el operador "-" o "resta" y la asigna a resultado:
`
int numero_1;
int numero_2;
int resultado;
numero_1=3;
numero_2=2;
resultado_1 = numero_1 - numero_2;
`
Si imprimimos la variable resultado con:
`
System.out.println(resultado_1);
`
Veremos que es 1.

Es posible en JAVA asignar a la vez que se define una variable ¡incluso metiendo funciones!:
`
int numero_3 = 3;
int numero_4 = 2;
int resultado_2 = numero_3 - numero_4;
System.out.println(resultado_2);
`
## Cambiar el valor de una variable
Además, podemos cambiar el valor de una variable cuando queramos usando el operador "=" también conocido como "asignación". En el siguiente ejemplo primero se escribirá "Klaussius" y luego "Serges". Fácil ¿no?
`
String nombre_2 = "Klaussius";
System.out.println(nombre_2);
nombre_2 = "Serges";
System.out.println(nombre_2);
`
# Concepto de método (o función)
Una función es una operación que se puede realizar y que podemos llamar en cualquier momento. Es una especie de sub-programa que se puede utilizar para manejar variables y obtener resultados. En matemáticas un ejemplo de función x=y+z, sabidos "y" y "z" obtendríamos fácilmente el valor de x. En JAVA hay que definir los métodos (las funciones) que queramos utilizar.
## Comprender la utilidad de los métodos
Generalmente se hace cuando hay que repetir mucho una misma operación, para no tener que estar escribiéndola constantemente. Imaginad la siguiente secuencia de la vida real:
Agenda del día: levantarme de la cama, ir al wc, vestirme, peinarme, abrigarme, ir al trabajo.
Dentro de "peinarme" entraría "coger el peine", "mirarme al espejo", "hacer movimientos con la mano", "comprobar resultado", "repetir hasta estar satisfecho". Imagináos tener que escribir todo esto en una agenda. ¡Vaya tostón! pues lo resumimos en "peinarme" y tan sencillo. En programación también se hace así.
## Concepto de ámbito
El ámbito es el espacio donde se define una cosa. Una variable, un objeto,... sólo va a existir dentro del ámbito donde se haya definido y es todo lo que va entre corchetes. Los vamos a ver mucho, y concretamente ahora cuando hablemos de funciones.
public class clase_1 {todo lo que hay aquí pertenece al ámbito de la clase_1}
public void int funcion_1 {todo lo que hay aquí pertenece al ámbito de la función_1}

## Definir un método en JAVA
Se hace de la siguiente manera:
`
<visibilidad> <salida> <nombre de la función> (<variable 1>, <variable 2>, ...){
 <operaciones>
 <return resultado (opcional)>
}
`
Un ejemplo para verlo mejor teniendo en cuenta que se definen desde dentro del ámbito de la clase que sea. Como no se pueden definir funciones dentro de funciones, la definimos fuera del ámbito de la función "main", que por cierto es el punto de arranque del programa:
`
public int restar(numero_1, numero_2){
 resultado = numero_2 - numero_1;
 return resultado;
}
`
Llama la atención que numero_1 y numero_2 lo habíamos definido al principio ¿verdad? pues ahora son parámetros de la función "restar", y podemos ponerle esos nombres porque están fuera del ámbito de la función "main". Si la variable numero_1 estuviera definida para todo el ámbito de la clase, estaría prohibido para la función usar numero_1 como entrada.
"public" indica que la función puede ser llamada desde cualquier parte del programa (veremos esto más adelante), "int" que devuelve un entero, "restar" el nombre de la función. Luego introducimos las variables numero_1 y numero_2, hacemos la oepración y devolvemos el resultado.

## Llamar a una función
Lo haríamos así:
`
int numero_5=43;
int numero_6=1;
System.out.println(resultado(restar(numero_5, numero_6));
`
# Qué es una clase
Es algo así como un molde que contiene variables y métodos. Por ejemplo: un coche en un juego simple tendría como variables por ejemplo: velocidad actual o lo que esté girado el volante.
Luego tendría el método acelerar, que incrementaría la velocidad, el frenar, que lo pararía, mover el volante a la derecha y mover el volante a la izquierda.

Dentro del juego que hemos descrito no tendrían ningún valor cosas como la marcha que lleváramos o la velocidad punta del coche... pero si quisiéramos que el juego fuera más completo podríamos implementarlo en un parche posterior.

Al proceso de determinar qué cosas nos interesan lo conocemos como "modelar".