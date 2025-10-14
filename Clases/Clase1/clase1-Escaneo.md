# Compilación, Compiladores e Interpretes

- Hacer un compilador: Se refiere a traducir el código fuente pero no ejecutarlo, un ejemplo puede ser cuando se hace "Gcc" en C y se compila de C a binario. **Partimos de un lenguaje y emitimos código en otro.**
- Hacer un interprete: Se refiere a que el código se ejecuta, como cuando uno levanta un REPL de Python y escribe código y se ejecuta al instante.

<div>
    <image src="image.png" alt="alt text" width="400"/>
</div>

## El camino entero

### La montañita

<div style="display: flex; justify-content: center; padding: 10px;">
    <img src="image-2.png" alt="alt text" width="400"/>
</div>

En la implementación de un lenguaje de programación hay muchísimas maneras de llegar al objetivo final (que la computadora comprenda nuestro programa), por lo que no hay una manera correcta de hacer las cosas.

Empezamos por texto crudo: solamente una secuencia de caracteres.

De a poquito se va transformando, cada vez a más alto nivel, hasta llegar a algo que tenga significado.

Ahora que lo entendemos nosotros, tenemos que empezar a transformarlo en algo de cada vez más bajo nivel para que lo pueda entender la computadora, y ejecutarlo.

#### ----------------------------------------------------------------------------------------------

#### Etapas de implementación

<div style="display: flex; justify-content: center; padding: 10px;">
    <img src="image-1.png" alt="alt text" width="400"/>
</div>

- El FrontEnd: Comprende el lenguaje fuente. Parte el texto crudo del usuario que son caracteres sin sentido.

  - **Escaneo**: Se entiende las palabras que quiso utilizar el programador.
  - **Parseo**: Se ve que estructura forman las palabras.

    Como resultado ya entendemos que quiso programar el usuario.

- MiddleEnd: Aquí se hacen optimizaciones al código, para que el código que se genere sea más eficiente. No depende del lenguaje fuente ni del lenguaje destino.

- BackEnd: Es el que hace la compilación en sí: tomando las representaciones del programa del usuario, las convierte en instrucciones ejecutables por la máquina.

### Ejemplos

Tengo dos resultados finales: o ejecuto el código (casita) o emito código ejecutable en otro lenguaje (documentito)

De derecha a izquierda, 4 caminos pensados sobre la montañita.

- Con gcc, el código en C parte de código fuente, se escanea, parsea, se transforma en una representación intermedia, y después se pasa a un ejecutable en código máquina. No tuve ejecución!

- Con CPython, el código en Python se escanea, parsea, se transforma en una representación intermedia, y termina ejecutándose en una máquina virtual.

- Con tsc(compilador de TypeScript) se puede transpilar un archivo escrito en Typescript a un archivo escrito en JavaScript.

- Lenguajes de dominio específico como Markdown o XML se suelen interpretar en runtime, sin compilación en el medio.

### Algunos conceptos

- Tokenización: Saber cuales son las palabras y que significan
- Árbol de sintaxis: Ver la relación de las palabras
- Transpiladores: Es la transformación de un lenguaje a otro pero ambos de alto nivel. Un ejemplo puede ser TypeScript que se transforma en JavaScript para poder ejecutarlo. Luego con el JavaScript(que hay que volver a entenderlo, se vuelve a pasar por la montañita )
- Lexema: Conjunto de caracteres que tienen un significado
- Identificadores: Nombres de funciones y variables

# Escaneo

- Escanear el stream de caracteres y agruparlo en tokens.

Se esta haciendo un analisis léxico. **Conjunto de palabras que forman nuestro vocabulario**
