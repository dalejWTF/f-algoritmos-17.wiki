Los constructores de una clase son fragmentos de código que sirven para inicializar un objeto a un estado determinado. Una clase puede carecer de constructor, pero esto no es lo más habitual. Normalmente todas nuestras clases llevarán constructor.

Los constructores tienen el mismo nombre que la clase en la que son definidos y nunca tienen tipo de retorno, ni especificado ni void. Tenemos aquí un aspecto que nos permite diferenciar constructores de métodos: un constructor nunca tiene tipo de retorno mientras que un método siempre lo tiene.

## Caracteristicas del Constructor

1. Un constructor, tiene el mismo nombre de la clase a la cual pertenece.
2. No puede ser Heredado.
3. No retorna ningún valor (Ni void), por lo cual no debe especificarse ningún tipo de dato.
4. Debe declararse como public, sólo en casos realmente extraordinarios será de otro tipo.

## Tipos de Constructores

Hay dos tipos de Constructores, por defecto y sobrecargados


### Constructores por Defecto

Si para una clase no se define ningún método constructor se crea uno automáticamente por defecto.El constructor por defecto es un constructor sin parámetros que no hace nada. Los atributos del objeto son iniciados con los valores predeterminados por el sistema.
Este tipo de constructor se lo llama como constructor no-args, ya que no recibe parámetros.

```java
class Persona{
    String nombre;
    int edad;
    
    public Persona(){
    }
 
}
```

## Constructores Sobrecargados

Los constructores sobrecargados tienen como característica la inicialización de los atributos de la clase con los parámetros que se envíen desde el clase principal. Se llama métodos sobrecargados cuando hay mas de un método en la misma clase.

```java
class Persona{
    String nombre;
    int edad;
    //Constructor por defecto
    public Persona(){
    }
    //Constructor sobrecargado
    public Persona(String nombre, int edad){
       this.nombre=nombre;
       this.edad=edad;
    }
}
```
