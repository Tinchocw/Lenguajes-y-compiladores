# Preguntas de parcial

- Explicar la montañita en tus palabras
- Comparar y explicar diferencias entre
  - Un compilador y un intérprete
  - Statements y expresiones
  - El AST y Bytecode
- ¿Qué es…
  - El léxico, la sintaxis, la semántica y la gramática de un lenguaje, y en qué fase se lidia con cada una
  - El scope, los bindings, los closures y el entorno
- ¿Cómo…
  - Resolvimos las ambigüedades de la gramática
  - Resolvimos el bug del scoping

# Respuestas

- Entorno: Conjunto de bindings. No es más que una tabla glorificada. Es mutable y dinámica, se crea y destruye en tiempo de ejecución. Cada entorno tiene un puntero a su enclosing (entorno padre).
- Binding: Asociaciones entre variables y valores.
- Scope: Es la región donde residen los bindings. Es un atributo léxico. Son los bloques que se arman con { }. También puede llegar a haber scope dinámico, este se tiene que determinar en tiempo de ejecución, un claro ejemplo se puede dar en el caso de los objetos y los llamados a métodos.
- Closure: Es una función junto con su entorno léxico. Es decir, una función que "recuerda" el entorno en el que fue creada. Al llamar a una función se instancia un nuevo entorno, cuyo enclosing es el entorno de la función.

# Explicación de scopes, bindings, closures y entornos

Declaro una función y me guardo el scope donde fue declarada, entonces cuando llamo a esa función lo que hago es instanciar un nuevo entorno cuyo enclosing (scope padre) es el closure, que es el entorno donde fue declarada la función.

Por cada **scope** que voy a crear un **entorno**. El entorno es un conjunto de **bindings**. Un binding es una asociación entre una variable y un valor.

Puedo definir scopes independientes entre si. Cada scope tiene una referencia a quien lo incluyo, su **enclosing**.

Tenemos que tener en cuenta que el entorno es una herramnienta dinamica, es decir, se crea y destruye en tiempo de ejecución. No es algo estático. En cambio, el scope es algo estático, es un atributo léxico.

Entonces un problema que hay es cuando creamos una función dentro un un scope determinado que esta usando una variable de su enclosing. Si no hay shadowing funciona de la forma correcta, pero en el caso de que lo haya lo que va a pasar es que se va a modificar el entorno actual, creando un nuevo binding. Entonces cuando la función intente acceder a esa variable va a encontrar el binding del entorno actual y no el del entorno padre. Esto no es correcto, ya que la función debería acceder al binding de su closure.

```
var a = "global";
{
  fun showA() {
    print a;
  }

  showA();
  var a = "block";
  showA();
}
```

En este caso, la primera vez que llamamos a showA, va a imprimir "global", ya que no hay shadowing. Pero la segunda vez que la llamamos, va a imprimir "block", ya que se creó un nuevo binding en el entorno actual. Entonces lo que hay que hacer para solucionar este problema lo que hacemos es contar la cantidad de saltos que tenemos que hacer para llegar al entorno donde fueron declaradas las variables que estamos usando. En este caso, showA tiene que hacer un salto para encontrar a "a".
