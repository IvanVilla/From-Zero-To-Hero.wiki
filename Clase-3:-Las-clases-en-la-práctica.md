Ya hemos visto en la [clase 2](https://github.com/IvanVilla/From-Zero-To-Hero/wiki/Clase-2:-Variables-y-clases) lo que es una "clase". Ahora profundizaremos sobre esto, analizando: https://github.com/IvanVilla/From-Zero-To-Hero/blob/master/Java/003-MyFirstClass/src/myfirstclass/Character.java

Clase:
class Character {}
Aquí modelaremos un personaje.

Variables:
    private String faction; //Almacena la facción: horda o alianza
    private String race; //Almacena la raza
    private String charClass; //Almacena la clase
    private String name; //Almacena el nombre
    private int age; //Almacena la edad
    private int gold; //Almacena el oro

private quiere decir que esa variable sólo se puede utilizar por métodos dentro de la propia clase, esto es, desde el principal no pueden accederse a ellos en principio. public quiere decir que sería accesible desde fuera. No es conveniente poner variables "public" para acceder, sino crear getters para coger el valor y setters para cambiarlo. También podemos crear métodos diferentes, y en la siguiente sección hay un ejemplo.

Métodos:
    public void increaseAge(){
        this.age = this.age + 1;
    }
Este método incrementa la edad en 1, al ser public sería accesible desde la clase principal.

    public int getGold() {
        return this.gold;
    }

    public void setGold(int gold) {
        this.gold = gold;
    }

Como todos los getters y setters son iguales, paso a explicar estos dos. Con el primero sabríamos cuánto oro tiene el personaje. ¨Y con el segundo podríamos introducir un entero que tomará el nombre de variable "gold". Y el gold de la clase se sobreescribirá con el valor que hemos introducido.

Vemos que hay una palabra clave "this". Esto sirve para diferenciar, y se ve claramente en:
this.gold = gold
El motivo es sencillo: this.gold se refiere unívocamente al gold que hay definido en la clase, y gold al de la función. Esto sirve para evitar confusiones, así que cada vez que hagamos referencia dentro de una clase a una variable es conveniente usar this.<nombre de variable>.

Esto va en consonancia, si miramos en https://github.com/IvanVilla/From-Zero-To-Hero/blob/master/Java/003-MyFirstClass/src/myfirstclass/MyFirstClass.java, con:

        Character klaussius = new Character();
        klaussius.setName("Klaussius");

Creamos un objeto de la clase personaje y lo llamamos klaussius. Como lo llamamos desde la clase principal y no desde la misma clase para establecer su nombre hacemos klaussius.setName("Klaussius"), esto se lee "dentro del objeto klaussius, ponle como nombre de personaje "Klaussius".t