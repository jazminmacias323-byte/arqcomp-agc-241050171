# Laboratorio 7: CPU e ISA

**Instituto Tecnológico de Pabellón de Arteaga**
**Materia:** Arquitectura de Computadoras
**Docente:** Omar Francisco Velazquez Juarez
**Alumna:** Jazmin Macias Sabas
**Número de control:** 241050171
**Grupo:** IT5
**Fecha:** 18-10-2026

---

## Propósito
Al terminar este laboratorio serás capaz de:
* Implementar el ciclo fetch-decode-execute de una CPU sencilla sobre el mapa de memoria del Lab 1.
* Codificar y decodificar instrucciones con un formato opcode + dirección.
* Escribir un programa en lenguaje máquina, cargarlo en ROM y ejecutarlo paso a paso observando PC, A e IR en el DSKY.
* Medir el tiempo de ejecución de cada instrucción y explicar por qué difiere.

**Caso guía:** el AGC tenía una sola unidad aritmética, un acumulador A, y ejecutaba una instrucción básica en 11.7 microsegundos. Su ISA de Bloque II tenía apenas 34 instrucciones. Con eso calculó trayectorias translunares. Hoy construyes el corazón de tu AGC: una CPU de 8 instrucciones que corre sobre la memoria que ya definiste.

---

## Antes de empezar

**1. ¿Qué ocurre en fetch, decode y execute?**
En fetch, la CPU lee de memoria la instrucción ubicada en la dirección indicada por PC, la copia al registro IR y avanza el contador de programa. Durante decode se separan el código de operación y el campo de dirección. Finalmente, execute realiza la acción indicada, por ejemplo una suma, una transferencia o un salto. Por ello pueden cambiar IR y PC al obtener la instrucción, y los registros o la memoria de destino durante su ejecución.

**2. ¿Qué almacenaba Q con la instrucción TC del AGC?**
La instrucción TC guardaba en Q la dirección de retorno, calculada como la dirección de la instrucción siguiente. Después cargaba en PC la dirección del salto. Esto permitía conservar el punto al que debía regresar el programa al terminar una subrutina.

**3. Diferencia entre ciclo de máquina y ciclo de reloj**
El ciclo de reloj es un pulso básico que marca el ritmo del procesador. Un ciclo de máquina representa el trabajo necesario para completar una operación de la CPU y puede requerir varios ciclos de reloj, según la arquitectura y la instrucción.

---

## Paso 1. Formato de instrucción
Cada instrucción ocupa 16 bits: los cuatro bits de mayor peso indican el opcode y los doce bits restantes contienen la dirección. Con este diseño se pueden representar 16 códigos de operación y direccionar 4096 posiciones, desde 0x000 hasta 0xFFF.

| Opcode | Mnemónico | Acción | Elemento afectado |
| :--- | :--- | :--- | :--- |
| 0 | TC dir | Q = PC siguiente; PC = dir | PC, Q |
| 1 | CA dir | A = M[dir] | A |
| 2 | CS dir | A = -M[dir] | A |
| 3 | AD dir | A = A + M[dir] | A |
| 4 | TS dir | M[dir] = A | Memoria |
| 5 | XCH dir | Intercambia A y M[dir] | A, memoria |
| 6 | BZF dir | Si A = 0, entonces PC = dir | PC |
| 7 | HALT | Detiene la CPU | Estado de ejecución |

Las funciones de codificación y decodificación construyen la palabra de instrucción y recuperan sus campos. Para codificar se desplaza el opcode doce posiciones a la izquierda y se combina con la dirección. Para decodificar se extraen por separado los cuatro bits altos y los doce bajos.

**¿Qué sucedería si la ROM comenzará en 0x1000?**
Con un campo de dirección de 12 bits, la CPU sólo puede representar directamente direcciones entre 0x000 y 0xFFF. Por eso no podría apuntar a 0x1000. Una posible solución, sin cambiar el tamaño de la instrucción, es agregar un registro de banco que aporte los bits altos de la dirección, como el registro BB usado en el AGC.

---

## Paso 2. Registros y ciclo de ejecución
Se revisó el proyecto anterior y su mapa de memoria antes de incorporar la CPU, para conservar la organización de la memoria, la pantalla y los controles del DSKY.

La estructura de la CPU incluye PC (contador de programa), A (acumulador), Q (dirección de retorno), IR (registro de instrucción), una bandera de detención y un contador de ciclos.

En cada paso, la CPU primero lee la instrucción con la dirección actual de PC y después incrementa PC. Luego decodifica el opcode y la dirección, y finalmente ejecuta la operación correspondiente. El incremento debe ocurrir durante FETCH: si se hace después de ejecutar, instrucciones de salto como TC o BZF podrían quedar sobrescritas por el incremento.

*(Nota: El código de `agc_mem.h`, `agc_mem.cpp`, `agc_cpu.h`, `agc_cpu.cpp` y el sketch principal se encuentran adjuntos en la carpeta `agc` de este repositorio).*

---

## Paso 3. Programa de suma de 1 a N
Se programó una rutina que acumula los valores desde 1 hasta N, utilizando las ocho instrucciones disponibles. En esta configuración N = 4; el resultado esperado es 1 + 2 + 3 + 4 = 10 y se guarda en RAM[10]. El contador se reduce sumando la constante -1, ya que el ISA no dispone de una instrucción de resta dedicada.

La rutina carga el contador, comprueba si llegó a cero y, si todavía quedan valores, suma el contador al acumulado, guarda el resultado, decrementa el contador y regresa al inicio del ciclo. Cuando el contador es cero, BZF dirige la ejecución al HALT.

| Dirección | Código hex. | Ensamblador | Descripción |
| :--- | :--- | :--- | :--- |
| 0x110 | 0x1020 | CA 0x020 | Carga el contador en A |
| 0x111 | 0x6119 | BZF 0x119 | Salta al final si el contador es cero |
| 0x112 | 0x100A | CA 0x00A | Carga la suma acumulada |
| 0x113 | 0x3020 | AD 0x020 | Suma el contador al acumulado |
| 0x114 | 0x400A | TS 0x00A | Guarda la suma en RAM[10] |
| 0x115 | 0x1020 | CA 0x020 | Vuelve a cargar el contador |
| 0x116 | 0x3022 | AD 0x022 | Resta uno sumando -1 |
| 0x117 | 0x4020 | TS 0x020 | Actualiza el contador |
| 0x118 | 0x0110 | TC 0x110 | Regresa al inicio del ciclo |
| 0x119 | 0x7000 | HALT | Termina el programa |

La fórmula de ciclos observada es C(N) = 9N + 3 para este programa: cada iteración ejecuta nueve instrucciones y al terminar se contabilizan las tres instrucciones del cierre. Para N = 4 se esperan 39 ciclos; para N = 3 se esperan 30.

---

## Declaración de uso de Inteligencia Artificial
Usé inteligencia artificial como apoyo para organizar y dar formato a esta entrega. El contenido técnico y las conclusiones son míos.
