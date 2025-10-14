# Compildores e interpretes

Hat distintas implementaciones de Python, las mas conocidas son:

- CPython: Implementacion oficial, escrita en C.
- Jython: Implementacion en Java, permite integracion con librerias Java.
- IronPython: Implementacion en .NET, permite integracion con librerias .NET

## Como funciona Python?

Se va compilar el código, a un lenguaje intermedio llamado bytecode. Y luego se va a correr dentro de una maquina virtual (Python Virtual Machine - PVM). Es un programa de de c que lo que hace es ejecutar el bytecode.

Puede haber distintos byteCodes para distintas implementaciones de Python. Uno de ellos puede ser Java bytecode.

Cuando estamos parados sobre C en cambio, el codigo se compila directamente a codigo maquina, que es lo que entiende el procesador. Lo que hace es usar un program(compulador) llamado gcc (GNU Compiler Collection).

## C

Para poder entender esto es el termino de "bootstraping". Que es el proceso de escribir un compilador en el mismo lenguaje que compila. Por ejemplo, el compilador de C esta escrito en C. Entonces para poder compilarlo por primera vez, se uso un compilador de C escrito en otro lenguaje (como assembler). Y luego se puede usar ese compilador para compilar nuevas versiones de si mismo.

## Velocidad de un interprete

Depedne el lenguaje donde escriba el interprete. Por ejemplo, CPython esta escrito en C, y C es un lenguaje compilado, por lo que es rapido. Pero si el interprete estuviera escrito en Python, seria mucho mas lento.

## Compilador en Plox

Pasos para dar dentro de un compilador:

- Source code
- Scanner
- Tokens
-

# Compilador

- Compiler
- Bytecode
- Virtual Machine
