# Laboratorio 8 y 9: Interrupciones y Alarma 1202

**Instituto Tecnológico de Pabellón de Arteaga**
**Materia:** Arquitectura de Computadoras
**Docente:** Omar Francisco Velazquez Juarez
**Alumna:** Jazmin Macias Sabas
**Número de control:** 241050171
**Grupo:** IT5

---

# LABORATORIO 8

**Fecha:** 25-10-2026

## Propósito
Al terminar esta sesión serás capaz de:
* Mapear un sensor I2C (MPU6050) a registros de E/S que tu CPU lee sin saber que existe un bus I2C.
* Implementar una interrupción de temporizador y una de pin en el ESP32, y demostrar con evidencia propia qué no puede hacerse dentro de una ISR.
* Dejar tu AGC listo para que, la semana que viene, le provoques la alarma 1202 y la sobrevivas.

**Caso guía:** el 20 de julio de 1969, durante el descenso a la Luna, el AGC mostró la alarma 1202. El radar de encuentro estaba enviando interrupciones a una tasa que consumía cerca del 15 % del tiempo de CPU, y la cola de trabajos se llenó. El software, diseñado por el equipo de Margaret Hamilton, descartó las tareas de baja prioridad y reinició conservando la guía. Para provocar tu propia 1202 necesitas primero lo que el AGC tenía: sensores que avisan solos y un reloj que interrumpe.

## Lectura del sensor MPU6050
El MPU6050 combina un acelerómetro y un giroscopio de tres ejes. Para comunicarse con el ESP32 se utilizó I2C, identificando el dispositivo mediante la dirección 0x68. Primero se debe activar el sensor escribiendo cero en su registro de administración de energía. Después se leen 14 bytes consecutivos desde el registro inicial de aceleración, se separan los valores de aceleración y temperatura, y se obtienen las mediciones del giroscopio. La lectura se planteó utilizando la librería Wire, sin recurrir a una librería especializada del MPU6050.

| Offset | Registro | Dato representado |
| :--- | :--- | :--- |
| 4 | IO_ACC_X | Aceleración del eje X (dato crudo de 16 bits) |
| 5 | IO_ACC_Y | Aceleración del eje Y |
| 6 | IO_ACC_Z | Aceleración del eje Z |
| 7 | IO_GYR_X | Velocidad angular del eje X |
| 8 | IO_GYR_Y | Velocidad angular del eje Y |
| 9 | IO_GYR_Z | Velocidad angular del eje Z |
| 10 | IO_ALARMA | Código de la alarma activa; 0 indica que no hay alarma |
| 11 | IO_COLA | Número de tareas pendientes en la cola |

Con esta distribución, la CPU puede consultar los valores mediante los registros de la AGC, sin realizar por sí misma las operaciones del bus I2C. Esta separación corresponde al concepto de entrada/salida mapeada a memoria.

**Pregunta: ¿Por qué el giroscopio puede registrar valores distintos de cero cuando está quieto y por qué Wokwi puede mostrar cero?**
En un módulo físico es normal que el giroscopio presente pequeñas lecturas aun cuando no se esté moviendo. Esto puede deberse al offset propio del sensor y al ruido electrónico. Por ese motivo, para compensar el error se acostumbra obtener varias muestras en reposo y calcular el promedio de cada eje. En Wokwi, el comportamiento depende del modelo de simulación y de cómo se introduce el movimiento; si el modelo no incorpora ese offset o ruido, puede mostrar valores cercanos a cero.

## Interrupción del temporizador
Se configuró un temporizador del ESP32 para generar un evento cada 100 milisegundos. La rutina de interrupción incrementa un contador llamado ticksISR y activa una bandera que informa al programa principal que hay trabajo pendiente. De esta forma, la ISR realiza únicamente acciones breves.

En el ciclo loop() se revisa la bandera. Cuando está activa, el programa realiza la lectura del MPU6050, actualiza los registros de E/S y después desactiva la bandera. Así, la comunicación I2C permanece fuera de la rutina de interrupción.

La configuración registrada en el documento de trabajo utiliza la API del núcleo Arduino-ESP32 3.x, con las funciones timerBegin(), timerAttachInterrupt() y timerAlarm(). El periodo programado fue de 100 000 microsegundos, equivalente a 100 ms; por lo tanto, se espera aproximadamente diez incrementos por segundo.

## Prueba: lectura I2C dentro de la ISR
Se consideró la prueba de trasladar la lectura I2C a la rutina onTimer() para observar sus efectos. Esta operación no es adecuada dentro de una ISR, ya que Wire realiza una comunicación que puede involucrar esperas y recursos internos que no están pensados para ejecutarse en ese contexto. Una ISR prolongada puede retrasar otras interrupciones y afectar la estabilidad del programa.

**¿Para qué se utiliza IRAM_ATTR y por qué debe evitarse Serial.print() dentro de una ISR?**
IRAM_ATTR indica que una función se coloque en la memoria interna de instrucciones del ESP32. Esto es importante para ciertas rutinas de interrupción que deben ejecutarse aunque el acceso a la memoria flash no esté disponible en ese momento. Por su parte, Serial.print() puede tardar, utilizar buffers y depender de recursos compartidos; por eso no es conveniente ejecutarlo dentro de una ISR.

## Interrupción del botón ENTR
El botón ENTR se conectó al GPIO 32 y se configuró para generar una interrupción al detectar un flanco descendente (FALLING). Esto ocurre cuando la señal cambia de nivel alto a nivel bajo al presionar el botón. La variable entrPresionado funciona como bandera para que el programa principal atienda el evento. Para evitar que una sola pulsación se cuente varias veces por el rebote mecánico de los contactos, se aplicó un intervalo de antirrebote de 200 ms.

| Condición de prueba | Pulsaciones realizadas | Eventos detectados |
| :--- | :--- | :--- |
| Antirrebote configurado en 200 ms | 10 | 10 |

**Pregunta: ¿Por qué Wokwi puede registrar diez eventos exactos y un botón físico podría producir otro resultado?**
En un pulsador real, los contactos metálicos pueden hacer varios contactos y separaciones muy rápidas al presionarse o liberarse. Ese fenómeno se conoce como rebote y puede generar más de una interrupción por una sola acción. En el simulador, la pulsación suele representarse de manera más limpia y controlada, por lo que no necesariamente se reproduce el rebote eléctrico real de los contactos mecánicos.

## PREGUNTAS DE INVESTIGACIÓN PREVIAS

**¿En qué se diferencian el sondeo (polling) y las interrupciones?**
En el sondeo, el programa consulta repetidamente el estado de un dispositivo para saber si ocurrió algún evento. Con las interrupciones, el hardware avisa al procesador cuando sucede un evento que requiere atención.

**¿Qué indican las alarmas 1201 y 1202 en la AGC?**
Las alarmas 1201 y 1202 se relacionan con problemas de sobrecarga del sistema ejecutivo de la computadora de guía Apollo: el procesador no podía completar todas las tareas dentro del tiempo disponible. La alarma 1202 se presentó durante el descenso del Apollo 11 y estuvo asociada con una carga elevada de trabajo.

## PRUEBAS COMPLEMENTARIAS: ALARMA 1202 Y RECUPERACIÓN
En el documento de evidencias también se incluyeron pruebas complementarias relacionadas con la cola de tareas y la alarma 1202. Se modificó el periodo del temporizador para incrementar la frecuencia de generación de eventos. Según el registro entregado, al utilizar un periodo de 2 ms apareció la alarma 1202, lo que se relaciona con una mayor carga de trabajo y la saturación de la cola.

## RESULTADOS OBTENIDOS
* Se identificó el MPU6050 y se revisó la lectura de sus mediciones mediante comunicación I2C.
* Se organizaron los datos de aceleración y velocidad angular en registros de entrada y salida de la AGC.
* Se configuró un temporizador periódico del ESP32 con un intervalo de 100 ms y un contador de interrupciones.
* Se reconoció la importancia de mantener las ISR breves y de ejecutar la lectura I2C desde loop().
* Se configuró el botón ENTR en el GPIO 32 mediante una interrupción por flanco descendente.
* En la evidencia de simulación se reportaron diez pulsaciones y diez eventos con antirrebote de 200 ms.
* Se analizaron las diferencias entre el comportamiento simulado y el rebote que puede presentarse en un pulsador físico.
* Como prueba complementaria documentada, se observó la alarma 1202 al reducir el periodo del temporizador a 2 ms y se incluyeron capturas de recuperación.

**Uso de IA:** La IA fue utilizada como una herramienta de apoyo para resolver dudas sobre la realización de este laboratorio y para corregir errores.

---

# LABORATORIO 9

**Fecha:** 08-11-2026

## Introducción
El 20 de julio de 1969, durante el descenso del Apollo 11, la computadora de a bordo (AGC) sufrió múltiples alarmas 1202. Lejos de congelarse, el software del AGC demostró una resiliencia extraordinaria: descartó tareas no esenciales, reinició sus procesos y priorizó la navegación, permitiendo que Neil Armstrong alunizara con éxito. El presente documento detalla la simulación de este histórico mecanismo de saturación y recuperación, implementado en un microcontrolador ESP32 mediante el uso de interrupciones, colas circulares de tareas y el entorno de simulación Wokwi.

## Propósito
El objetivo de esta práctica es comprender y experimentar con los límites operativos de un sistema embebido. Específicamente, se busca:
* Reproducir el mecanismo de desbordamiento de tareas (alarma 1202) saturando la cola mediante interrupciones rápidas.
* Medir el porcentaje de tiempo de CPU consumido por las tareas y contrastarlo con el 15 % que consumía el radar del Apollo 11.
* Diseñar e implementar una política de recuperación que permita al sistema sobrevivir al colapso sin reiniciarse por completo, conservando la información vital de actitud.

## 1. Funciona
El laboratorio inició con el armado del circuito en Wokwi, interconectando el ESP32 con el sensor MPU6050, la pantalla OLED y un botón pulsador mediante el bus I2C y GPIO.

Posteriormente, se implementó el código base para verificar el ancla y el temporizador. En el monitor serial se confirmó que el sistema imprimía el número de control 241050171, que el temporizador corría a 100 ms y que las interrupciones (ENTR) respondían correctamente, mientras la actitud (V06 N20) se mantenía viva.

Finalmente, para cumplir con la política de recuperación, se forzó la saturación del sistema y se programó la función recuperarDe1202(). Al detectar el desbordamiento, el sistema vacía la cola, reinicia el contador de ticks conservando la memoria de la actitud (simulando la RAM[10] del AGC) y vuelve a encolar únicamente la tarea 1 (IMU). El contador de alarmas se registra en RAM[20].

## 2. Midió
Se instrumentó el código con la función micros() para medir el tiempo de ejecución de cada tarea (promedio de 20 muestras).
