# Laboratorio 11: DMA y Video

**Instituto Tecnológico de Pabellón de Arteaga**
**Materia:** Arquitectura de Computadoras
**Docente:** Omar Francisco Velazquez Juarez
**Alumna:** Jazmin Macias Sabas
**Número de control:** 241050171
**Grupo:** IT5
**Fecha:** 22-11-2026

---

## Introducción y propósito
El presente laboratorio tuvo como finalidad expandir las capacidades de nuestra computadora AGC (Apollo Guidance Computer) simulada en el ESP32. El objetivo principal fue implementar un Framebuffer (memoria de video) y construir un Controlador DMA (Acceso Directo a Memoria) mapeado en los registros de Entrada/Salida. Esto nos permitió copiar bloques de memoria (imágenes) sin que la CPU tuviera que ejecutar instrucción por instrucción, demostrando empíricamente cómo funcionan los modos de Ráfaga y Robo de Ciclo, y midiendo el límite físico (ancho de banda) de nuestra pantalla OLED.

---

## Paso 0: Configuración del Entorno en Wokwi y Carga del Código Base

**¿Qué se realizó?**
El primer paso consistió en armar el hardware simulado en la plataforma Wokwi. Se utilizó un microcontrolador ESP32 Dev Module como cerebro central de la AGC, al cual se le conectaron tres periféricos mediante el protocolo de comunicación I2C y pines digitales:
1. **Pantalla OLED SSD1306 (128x64):** Actúa como el DSKY (consola de visualización) del Apollo. Se conectó a los pines SDA (21) y SCL (22) del ESP32, compartiendo el bus I2C, además de alimentación (VCC a 3V3 y GND a GND).
2. **Sensor MPU6050:** Utilizado para simular los datos de orientación y aceleración. Al igual que la pantalla, se conectó al bus I2C compartido en los pines SDA (21) y SCL (22), con VCC a 3V3 y GND a GND.
3. **Botón Pushbutton (ENTR):** Simula la tecla de "Enter" de la consola original. Se conectó al pin GPIO 32 del ESP32, configurado con resistencia pull-up interna, y su otra terminal a GND.

**Configuración del Software:**
Una vez cableado el circuito, se procedió a configurar el código base (correspondiente a los laboratorios 9 y 10). Se ingresó al editor de código de Wokwi (sketch.ino) y se personalizó una variable crítica: se buscó la instrucción `#define N_SUMA 7` y se cambió por `#define N_SUMA 4`. Esto se debe a la regla del laboratorio: último dígito del número de control "241050171", (1) más 3. Esta variable define el número de iteraciones que hará el programa de suma en la CPU simulada.

**Ejecución y Validación:**
Se inició la simulación presionando el botón "Play" y se abrió el Monitor Serie configurado a 115200 baudios con la opción de Nueva línea activada. El sistema arrancó correctamente, imprimiendo la línea de autenticidad de la sesión:
`ANCLA C40A24-Nov 25 2026-04:12:27-66972`

A partir de ese momento, el monitor comenzó a mostrar la telemetría cada segundo (por ejemplo, `T=11 V=06 N=01 R1=0 R2=10 R3=0`). El valor R2=10 confirmó que la CPU procesó correctamente la suma de 1+2+3+4 (nuestro valor personalizado de N_SUMA), demostrando que el "cerebro" de la computadora estaba funcionando.

---

## Paso 1: Ampliación del Mapa de Memoria
Ampliamos la memoria de Entrada/Salida (`IO_TAM`) a 32 palabras para hacer espacio a los nuevos registros del DMA y creamos el arreglo de la VRAM (memoria de video). Además, se expandió la ROM a 640 palabras para poder "quemar" una imagen de prueba en ella.

Al escribir `W800,FFFF` (escribir en VRAM) y luego `V01N01`, el registro R1 del monitor serial mostró -1 (que en representación octal de 16 bits es 177777), demostrando que la CPU ya reconoce la nueva región de memoria.

**Pregunta: ¿Por qué ampliaste IO_TAM a 32 y no a 19, que alcanzaba?**
Porque en el diseño de hardware, la memoria se organiza en bloques que son potencias de 2 (8, 16, 32, 64). Al usar 32, aseguramos que el bloque de Entrada/Salida termine en una dirección limpia en hexadecimal (0x05F) y no choque con la dirección de inicio de la ROM (0x100). Esto simplifica enormemente la decodificación de direcciones usando lógica de bits.

**Código agregado en este paso:**
```c
// Ampliación de memoria
#define IO_TAM  32
#define ROM_TAM  640

#define IO_DMA_ORIGEN  14
#define IO_DMA_DESTINO  15
#define IO_DMA_CONTADOR  16
#define IO_DMA_CTRL  17
#define IO_DMA_ESTADO  18

#define VRAM_INICIO  0x800
#define VRAM_TAM  512

palabra_t VRAM[VRAM_TAM];
bool modVideo = false;

// se elimina 'const' de la ROM para poder escribir la imagen al arrancar
palabra_t ROM[ROM_TAM] = { ... };

// En leerMem y escribirMem se agregó:
if (dir >= VRAM_INICIO && dir < VRAM_INICIO + VRAM_TAM) return VRAM[dir - VRAM_INICIO]; // en leer
if (dir >= VRAM_INICIO && dir < VRAM_INICIO + VRAM_TAM) { VRAM[dir - VRAM_INICIO] = val; return; } // en escribir
