# LaboratorioAssembly
LABORATORIO III: DE C/C++ A ASSEMBLY (INTRODUCCION)

==================================================



Este repositorio contiene el desarrollo y analisis de los ejercicios correspondientes al Laboratorio III de la asignatura Fundamentos de Informatica. El objetivo principal de esta practica es comprender como un compilador traduce codigo de alto nivel (C) a instrucciones de bajo nivel (Assembly x86-64) y analizar su ejecucion sobre la arquitectura del procesador.





OBJETIVOS DE LA PRACTICA

------------------------

- Tener una primera aproximacion al lenguaje Assembly y a los modos de direccionamiento en arquitecturas Intel/AMD (x86-64).

- Visualizar y comprender la correspondencia directa entre instrucciones en C y sus equivalentes en Assembly.

- Aprender a compilar programas anadiendo simbolos de depuracion (gcc -g).

- Utilizar el depurador GNU Debugger (gdb) a traves de su interfaz grafica ddd para ejecutar programas paso a paso, inspeccionar el estado de los registros de la CPU y observar la distribucion de variables en la memoria (pila).





ENTORNO DE TRABAJO Y REQUISITOS

-------------------------------

Para reproducir y analizar los programas de este repositorio se requiere un entorno Linux (nativo o mediante WSL en Windows con servidor X-Windows como MobaXterm) con las siguientes herramientas instaladas:

- Compilador: gcc

- Depurador: gdb

- Interfaz grafica de depuracion: ddd



Instalacion de herramientas (Ubuntu / Debian / WSL):

sudo apt-get update

sudo apt-get install build-essential gdb ddd





METODOLOGIA DE COMPILACION Y DEPURACION

---------------------------------------

Para analizar el codigo ensamblador generado por cada ejercicio, se sigue el siguiente flujo de trabajo:



1. Compilacion con informacion de depuracion:

   gcc -g -o ejecutable archivo_fuente.c

   (El flag -g es indispensable para que gdb/ddd pueda vincular las lineas de codigo C con las direcciones de memoria del codigo maquina).



2. Ejecucion en DDD:

   ddd ejecutable &



3. Inspeccion en la interfaz:

   - Codigo Assembly: View -> Machine Code Window (Nota: ddd utiliza sintaxis AT&T, donde el primer operando es el origen y el segundo es el destino).

   - Registros: Status -> Registers.

   - Variables y Memoria: Data -> Local Variables o Data -> Memory (ej. examinando bytes desde $rbp-20).





ESTRUCTURA DE LOS EJERCICIOS

----------------------------

El repositorio esta organizado segun los ejercicios propuestos en el guion de la practica:



- Ejercicio 1 (pract3.c): Analisis base de operaciones aritmeticas simples con enteros (int), uso del registro auxiliar %eax y direccionamiento relativo a %rbp.

- Ejercicio 2: Modificacion de tipos de datos de int (4 bytes) a short (2 bytes). Analisis de subregistros (%eax vs %ax) y extension de ceros (movzwl).

- Ejercicio 3: Precedencia de operadores aritmeticos (a = b + c * d frente a a = (b + c) * d) y diferencias en la secuencia de instrucciones generadas.

- Ejercicio 4: Operaciones mixtas entre tipos de datos (int por char), analisis de la instruccion de multiplicacion y truncamiento/desbordamiento al almacenar el resultado en un char.

- Ejercicio 5: Distribucion en memoria de arrays unidimensionales (short a[3] vs char a[3]) mediante inspeccion directa de bytes en la pila ($rbp).

- Ejercicio 6: Multiplicacion de vectores de 4 enteros mediante un bucle while, calculo de desplazamientos (offsets) y reserva de memoria contigua.

- Ejercicio 7: Analisis de estructuras iterativas (for) e indexacion escalada de arrays (int a[20]).





AUTORES

-------

- Integrante 1: Andres Quintero

- Integrante 2: Omar Rizki



Practica realizada para la asignatura Fundamentos de Informatica.