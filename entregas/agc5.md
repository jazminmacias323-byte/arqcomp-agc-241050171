# Laboratorio 10: Interconexión con la PC y adquisición de datos

**Instituto Tecnológico de Pabellón de Arteaga**
**Materia:** Arquitectura de Computadoras
**Docente:** Omar Francisco Velazquez Juarez
**Alumna:** Jazmin Macias Sabas
**Número de control:** 241050171
**Grupo:** IT5
**Fecha:** 15-11-2026

---

## Introducción
El presente reporte documenta la realización del Laboratorio 10 de la materia de Arquitectura de Computadoras, titulado "AGC 5: Interconexión con la PC y adquisición de datos". Inspirado en el enlace de telemetría que el Apolo Guidance Computer (AGC) mantenía con Houston, esta práctica tiene como objetivo principal establecer un protocolo de comunicación bidireccional entre un microcontrolador ESP32 y una computadora personal. A través de este enlace serie, la PC no solo es capaz de enviar comandos y escribir en la memoria del sistema, sino también de recibir telemetría en tiempo real. Adicionalmente, se aborda el procesamiento de señales al convertir los datos crudos del sensor MPU6050 en ángulos de inclinación medibles, evaluando el compromiso técnico entre la reducción del ruido mediante filtros de promedio móvil y el aumento del tiempo de respuesta (retardo) que esto conlleva.

## Preparación del entorno en Wokwi
Para la realización de esta práctica se utilizó el simulador Wokwi. Se siguió utilizando el proyecto de ESP32 del laboratorio 9 que contiene los siguientes elementos y conexiones:
* **ESP32 Dev Module:** Placa central.
* **OLED SSD1306 (128x64 I2C):** Conectado a VCC (3V3), GND (GND), SDA (Pin 21), SCL (Pin 22).
* **MPU6050 (Sensor de movimiento):** Conectado a VCC (3V3), GND (GND), SDA (Pin 21), SCL (Pin 22). Comparte el bus I2C con el OLED.
* **Pushbutton:** Un extremo al Pin 32 y el otro a GND.

---

## Investigación Previa

**1. ¿Qué significa 115200 8N1 en un enlace serie? ¿Cuántos bits viajan por el cable por cada byte de datos?**
La configuración 115200 8N1 significa que la velocidad es de 115,200 baudios (bits por segundo), se envían 8 bits de datos, N significa que no hay bit de paridad y 1 significa que hay un bit de parada. Para enviar un solo byte de datos (que son 8 bits), el protocolo serie añade un bit de inicio y un bit de parada. Por lo tanto, viajan 10 bits en el cable por cada byte de datos (1 de inicio + 8 de datos + 1 de parada).

**2. En la hoja de datos del MPU6050, ¿cuántos LSB equivalen a 1 g en su escala de ±2 g?**
Según la hoja de datos del fabricante InvenSense, en la escala de ±2 g, la sensibilidad del acelerómetro es de 16,384 LSB/g. Esto significa que cuando la gravedad de la Tierra (1 g) actúa sobre un eje, el sensor entrega un valor crudo de 16,384.

---

## Paso 0: Carga del código base

**¿Qué se hizo?** Se cargó el código base. Debido a que el número de control (241050171) termina en 1, la instrucción N_SUMA se configuró como 1 + 3 = 4. Por lo tanto, la suma de la RAM (1+2+3+4) debe dar 10.

**¿Qué se observó?** El monitor serie mostró el ancla de sesión, el mensaje de que el AGC está listo y la telemetría básica mostrando RAM[10]=10. El OLED mostró los valores iniciales.

---

## Paso 1: Houston, el enlace con la PC

**¿Qué se hizo?** Se añadieron comandos para que la PC pudiera escribir en la memoria del AGC (W), cambiar lo que se muestra en pantalla (V) y medir el ancho de banda del puerto serie (B).

**¿Qué se observó?**
1. Al enviar V06N21, la telemetría y el OLED confirmaron el cambio al sustantivo 21.
2. Al enviar W000,0100, el AGC respondió OK 000 = 0100, demostrando que la PC puede escribir en su memoria.

---

## Declaración de uso de Inteligencia Artificial
Usé inteligencia artificial como apoyo para organizar y dar formato a esta entrega. El contenido técnico y las conclusiones son míos.
