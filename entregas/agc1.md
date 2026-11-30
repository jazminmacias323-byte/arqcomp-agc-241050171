# Laboratorio 6: Memoria y E/S

**Instituto Tecnológico de Pabellón de Arteaga**
**Materia:** Arquitectura de Computadoras
**Docente:** Omar Francisco Velazquez Juarez
**Alumna:** Jazmin Macias Sabas
**Número de control:** 241050171
**Grupo:** IT5
**Fecha:** 11-10-2026

---

## Propósito
Al terminar este laboratorio serás capaz de:
* Definir un mapa de memoria con regiones de lectura/escritura (RAM), solo lectura (ROM) y registros de E/S mapeados a memoria.
* Leer periféricos analógicos y digitales (joystick) y depositarlos en direcciones de memoria concretas.
* Mostrar el contenido de cualquier dirección de memoria en un display, con el protocolo Verbo-Sustantivo del Apollo Guidance Computer (AGC).
* Explicar la diferencia entre memoria y registro de E/S con evidencia de tu propio montaje.

**Caso guía:** En 1969 el AGC del módulo lunar tenía 2048 palabras de memoria borrable (RAM de núcleos magnéticos) y 36,864 palabras de memoria fija (rope memory). Los astronautas no tenían pantalla gráfica: consultaban direcciones de memoria tecleando un Verbo (qué hacer) y un Sustantivo (sobre qué dato). Vas a construir una versión simplificada de esa máquina en tu ESP32.

---

## Antes de empezar

**1. ¿Qué es memoria mapeada a E/S y en qué se diferencia de E/S por puertos?**
En la E/S mapeada a memoria, los registros de los periféricos se asignan a direcciones dentro del mismo espacio lógico utilizado para la memoria. El procesador accede a ellos con operaciones de lectura y escritura similares a las usadas para RAM. En la E/S por puertos, los dispositivos utilizan un espacio separado y pueden requerir instrucciones específicas, como IN y OUT.

**2. ¿Cuántos bits tenía una palabra del AGC y por qué usaba complemento a uno?**
La palabra del AGC tenía 16 bits en total: 15 bits de información y un bit de paridad. Para representar números con signo utilizaba complemento a uno; la negación se obtiene invirtiendo los bits y la suma puede realizarse mediante acarreo circular. Esta técnica simplificaba ciertos aspectos del hardware, aunque tiene dos representaciones del cero: +0 y -0.

**3. Opción B: ¿qué es una resistencia de pull-up?**
Una resistencia pull-up mantiene un pin en nivel lógico alto cuando el interruptor está abierto. El ESP32 incorpora resistencias pull-up internas de aproximadamente 45 kΩ. Si un GPIO se configura como INPUT y se deja desconectado, queda flotante y su lectura no es confiable.

---

## Hardware y simulador
Se utiliza la opción B del laboratorio: cuatro pulsadores para CAMPO, MAS, MENOS y ENTR. El OLED SSD1306 y el MPU6050 comparten el bus I2C.

| Componente | Señal / Botón | Pin ESP32 | Nota / Configuración |
| :--- | :--- | :--- | :--- |
| OLED SSD1306 | SDA / SCL | GPIO 21 / GPIO 22 | Bus I2C compartido |
| MPU6050 | SDA / SCL | GPIO 21 / GPIO 22 | Bus I2C compartido |
| Botón 1 | CAMPO | GPIO 25 | INPUT_PULLUP, otro extremo a GND |
| Botón 2 | MAS | GPIO 26 | INPUT_PULLUP, otro extremo a GND |
| Botón 3 | MENOS | GPIO 27 | INPUT_PULLUP, otro extremo a GND |
| Botón 4 | ENTR | GPIO 32 | INPUT_PULLUP, otro extremo a GND |

---

## Ancla de sesión y Escáner I2C
El programa imprime una cadena de identificación que combina parte de la MAC del ESP32, la fecha y hora de compilación y un valor aleatorio. El escáner recorre las direcciones I2C y reporta los dispositivos conectados.

| Dirección I2C | Dispositivo identificado | Condición |
| :--- | :--- | :--- |
| 0x3C | Pantalla OLED SSD1306 | Dirección usada para inicializar el display |
| 0x68 | MPU6050 | AD0 conectado a GND |

---

## Definir el mapa de memoria
La RAM ocupa 64 palabras a partir de 0x000. Se reserva un bloque de 16 registros para E/S, y la ROM se ubica en 0x100.

| Región | Dirección inicial | Dirección final | Capacidad | Permisos |
| :--- | :--- | :--- | :--- | :--- |
| RAM | 0x000 | 0x03F | 64 palabras | Lectura y escritura |
| E/S | 0x040 | 0x04F | 16 registros | Lectura/escritura, excepto IO_TICKS |
| ROM | 0x100 | 0x13F | 64 palabras | Solo lectura |

Para el número de control 241050171, se guardan cuatro dígitos por palabra en las tres primeras posiciones de ROM: 0x2410, 0x5017 y 0x0001.

| Prueba lógica | Resultado esperado | Interpretación |
| :--- | :--- | :--- |
| escribirMem(0x100, 5) | ROM[0] conserva 0x2410; alarma activa | No se permite escribir en ROM |
| leerMem(0x200) | Devuelve 0 y activa alarma | Dirección fuera de las regiones definidas |
| escribirMem(0x043, 999) | IO_TICKS no cambia | El registro de ticks es de solo lectura |

---

## Registro de los botones
Cada 20 ms se leen los cuatro pulsadores y se empaqueta su estado en IO_BOTONES. Como se usa INPUT_PULLUP, un botón presionado produce una lectura LOW.

| Estado de los botones | IO_BOTONES (binario) | Valor hexadecimal |
| :--- | :--- | :--- |
| Ninguno | 0 | 0x0 |
| CAMPO | 1 | 0x1 |
| MAS | 10 | 0x2 |
| MENOS | 100 | 0x4 |
| ENTR | 1000 | 0x8 |
| CAMPO + MAS | 11 | 0x3 |

---

## DSKY mínimo
La pantalla OLED presenta el verbo y el sustantivo en edición, tres registros de resultado (R1, R2 y R3) y el comando aplicado.

| Código | Función |
| :--- | :--- |
| Verbo 01 | Mostrar palabra en octal |
| Verbo 06 | Mostrar palabra decimal con signo |
| Sustantivo 01 | Mostrar el contenido de las direcciones apuntadas por RAM[0], RAM[1] y RAM[2] |
| Sustantivo 60 | Mostrar IO_BOTONES, IO_JOY_SW e IO_TICKS |

---

## Entrada de comandos sin teclado
El botón CAMPO mueve el cursor entre las decenas y unidades del verbo y del sustantivo. MAS y MENOS modifican el dígito activo. ENTR aplica el comando. La lógica de edición lee IOREG[IO_BOTONES], de modo que no depende directamente de los pines físicos.

| Registro | Dirección | Valor hexadecimal | Representación octal de 6 dígitos |
| :--- | :--- | :--- | :--- |
| R1 | 0x100 | 0x2410 | 22020 |
| R2 | 0x101 | 0x5017 | 50027 |
| R3 | 0x102 | 0x0001 | 1 |

---

## Respuestas de análisis
**¿Qué sucede al conectar AD0 a 3.3 V?**
La dirección del MPU6050 cambia de 0x68 a 0x69. AD0 permite elegir la dirección menos significativa del dispositivo para que puedan coexistir dos unidades en el mismo bus.

**¿Qué direcciones físicas corresponden a ROM y RAM?**
En el ESP32 clásico, una dirección como 0x3F400120 se encuentra típicamente en el espacio de flash mapeada y una dirección como 0x3FFC1E1A en SRAM interna. Los valores concretos deben medirse en el entorno utilizado.

**¿Por qué se muestran seis dígitos octales?**
Porque 16 bits requieren seis posiciones en base ocho. Cinco dígitos cubren 15 bits y la posición adicional contiene el bit más significativo.

**¿Cómo se puede reducir el rebote por hardware?**
Puede colocarse un condensador entre la entrada y GND junto con una resistencia pull-up hacia 3.3 V. Una entrada Schmitt trigger puede ayudar a evitar transiciones falsas.

**¿Qué ventaja tiene leer IOREG en lugar del pin directamente?**
La lógica del DSKY queda separada del hardware. El programa de visualización consume registros de E/S, sin importar si los valores provienen de botones, interrupciones u otro periférico.
