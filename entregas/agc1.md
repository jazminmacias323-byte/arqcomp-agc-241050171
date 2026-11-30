Propósito:
Al terminar este laboratorio serás capaz de:
● Definir un mapa de memoria con regiones de lectura/escritura (RAM), solo
lectura (ROM) y registros de E/S mapeados a memoria
● Leer periféricos analógicos y digitales (joystick) y depositarlos en direcciones
de memoria concretas
● Mostrar el contenido de cualquier dirección de memoria en un display, con el
protocolo Verbo-Sustantivo del Apollo Guidance Computer (AGC)
● Explicar la diferencia entre memoria y registro de E/S con evidencia de tu
propio montaje
Caso guía: En 1969 el AGC del módulo lunar tenía 2048 palabras de memoria
borrable (RAM de núcleos magnéticos) y 36 864 palabras de memoria fija (rope
memory). Los astronautas no tenían pantalla gráfica: consultaban direcciones de
memoria tecleando un Verbo (qué hacer) y un Sustantivo (sobre qué dato). Vas a
construir una versión simplificada de esa máquina en tu ESP32. Hoy: la memoria y
la forma de asomarte a ella.
Antes de empezar:
1 ¿Qué es memoria mapeada a E/S (memory-mapped I/O) y en qué se
diferencia de E/S por puertos?
En la E/S mapeada a memoria, los registros de los periféricos se asignan a
direcciones dentro del mismo espacio lógico utilizado para la memoria. El
procesador o el programa accede a ellos con operaciones de lectura y escritura
similares a las usadas para RAM. En la E/S por puertos, en cambio, los dispositivos
utilizan un espacio separado y pueden requerir instrucciones específicas, como IN y
OUT en algunas arquitecturas.
2 ¿Cuántos bits tenía una palabra del AGC y por qué usaba complemento a
uno en lugar de complemento a dos?
La palabra del AGC tenía 16 bits en total: 15 bits de información y un bit de paridad.
Para representar números con signo utilizaba complemento a uno; la negación se
obtiene invirtiendo los bits y la suma puede realizarse mediante acarreo circular.
Esta técnica simplificaba ciertos aspectos del hardware, aunque tiene dos
representaciones del cero: +0 y −0.
3 Opción B: ¿qué es una resistencia de pull-up, qué valor aproximado tiene la
interna del ESP32 y qué lee un GPIO configurado como INPUT si no se
conecta a nada?
Una resistencia pull-up mantiene un pin en nivel lógico alto cuando el interruptor
está abierto; al presionar el botón conectado a tierra, el pin pasa a nivel bajo. El
ESP32 incorpora resistencias pull-up internas de decenas de kiloohmios
(aproximadamente 45 kΩ como valor típico). Si un GPIO se configura como INPUT y
se deja desconectado, queda flotante y su lectura no es confiable.
Hardware y simulador
Se utiliza la opción B del laboratorio: cuatro pulsadores para CAMPO, MAS, MENOS
y ENTR. El OLED SSD1306 y el MPU6050 comparten el bus I2C.
Montaje en Wokwi.
Componente Señal / Botón Pin ESP32 Nota / Configuración
OLED SSD1306 SDA / SCL GPIO 21 / GPIO 22 Bus I2C compartido
MPU6050 SDA / SCL GPIO 21 / GPIO 22 Bus I2C compartido
Botón 1 CAMPO GPIO 25 INPUT_PULLUP, otro extremo a GND
Botón 2 MAS GPIO 26 INPUT_PULLUP, otro extremo a GND
Botón 3 MENOS GPIO 27 INPUT_PULLUP, otro extremo a GND
Botón 4 ENTR GPIO 32 INPUT_PULLUP, otro extremo a GND
Ancla de sesión
El programa imprime una cadena de identificación que combina parte de la MAC del
ESP32, la fecha y hora de compilación y un valor aleatorio generado al iniciar. En
Wokwi, el identificador MAC simulado suele ser fijo; en una placa física, la MAC
grabada en el chip permite distinguir el dispositivo. En esta práctica no se presenta
una medición de hardware físico, por lo que no se afirma haber comparado ambas
MAC.
Escáner I2C
El escáner recorre las direcciones I2C de 1 a 127 y reporta los dispositivos que
responden. En el montaje base se identificaron las direcciones siguientes:
Si el pin AD0 del MPU6050 se conecta a 3.3 V, la dirección cambia de 0x68 a 0x69.
Este pin permite seleccionar entre dos direcciones y conectar dos sensores del
mismo tipo en el bus sin que tengan la misma dirección.
Dirección I2C
Dispositivo
identificado
Condición
0x3C
Pantalla OLED
SSD1306
Dirección usada para inicializar
el display
0x68 MPU6050 AD0 conectado a GND
Definir el mapa de memoria
La RAM ocupa 64 palabras a partir de 0x000. A continuación se reserva un bloque
de 16 registros para E/S, y la ROM se ubica en 0x100. Los límites se muestran en la
tabla.
Para el número de control 241050171, se guardan cuatro dígitos por palabra en las
tres primeras posiciones de ROM: 0x2410, 0x5017 y 0x0001.
Las direcciones físicas de los arreglos RAM y ROM dependen de la compilación y
del entorno de ejecución. No deben copiarse como si fueran mediciones propias: se
obtienen con Serial.printf("%p", RAM) y Serial.printf("%p", ROM) al ejecutar el sketch
actualizado.
En el ESP32 clásico, las direcciones del rango 0x3F40xxxx suelen corresponder a
flash externa mapeada, mientras que direcciones como 0x3FFxxxxx suelen
encontrarse en regiones de SRAM interna. La interpretación exacta debe verificarse
con el modelo de ESP32 utilizado y su mapa de memoria.
Región
Dirección
inicial
Dirección
final
Capacidad Permisos
RAM 0x000 0x03F 64 palabras Lectura y escritura
E/S 0x040 0x04F 16 registros
Lectura/escritura,
excepto IO_TICKS
ROM 0x100 0x13F 64 palabras Solo lectura
Prueba lógica Resultado esperado Interpretación
escribirMem(0x100, 5)
ROM[0] conserva 0x2410;
alarma activa
No se permite escribir en ROM
leerMem(0x200) Devuelve 0 y activa alarma
Dirección fuera de las regiones
definidas
escribirMem(0x043, 999) IO_TICKS no cambia
El registro de ticks es de solo
lectura
Registro de los botones
Cada 20 ms se leen los cuatro pulsadores y se empaqueta su estado en
IO_BOTONES. Como se usa INPUT_PULLUP, un botón presionado produce una
lectura LOW en el pin y el programa invierte ese valor para representar el botón
activo con un bit en 1.
Estado de los
botones
IO_BOTONES
(binario) Valor hexadecimal
Ninguno 0 0x0
CAMPO 1 0x1
MAS 10 0x2
MENOS 100 0x4
ENTR 1000 0x8
CAMPO + MAS 11 0x3
La afirmación de que un pin sin conexión siempre lee LOW es incorrecta: un GPIO
flotante puede tomar niveles impredecibles por ruido y condiciones eléctricas. Por
eso se configura INPUT_PULLUP y se conecta cada pulsador entre el GPIO y GND.
Las lecturas con INPUT y el conteo de rebote deben anotarse a partir de una
ejecución real del sketch.
Transiciones 0-1 en una pulsacion:
DSKY listo.
BOTONES = 0000
2
ANCLA C40A24-0ct 14 2026-23:58:04-19185
1: 0010
2: 0010
3: 0010
4: 0010
5: 0010
6: 0010
7: 0010
8: 0010
9: 0010
10: 0010
11: 0010
12: 0010
13: 0010
14: 0010
15: 0010
16: 0010
17: 0010
18: 0010
19: 0010
20: 0010
Rebote: presiona MAS UNA vez (tienes 5 s)...
Transiciones 0-1 en una pulsacion: 1
DSKY listo.
BOTONES = 0000
ANCLA C40A24-0ct 14 2026-23:58:04-87332
DSKY mínimo
La pantalla OLED presenta el verbo y el sustantivo en edición, tres registros de
resultado (R1, R2 y R3) y el comando aplicado. Se implementan dos verbos y dos
sustantivos:
Código Función
Verbo 01 Mostrar palabra en octal
Verbo 06 Mostrar palabra decimal con signo
Sustantivo 01
Mostrar el contenido de las
direcciones apuntadas por RAM[0],
RAM[1] y RAM[2]
Sustantivo 60 Mostrar IO_BOTONES, IO_JOY_SW
e IO_TICKS
Una palabra de 16 bits necesita seis dígitos octales para representarse completa.
Cinco dígitos representan 15 bits; el sexto dígito solo puede ser 0 o 1. Para evitar la
extensión de signo, la conversión octal se realiza tratando el valor como uint16_t.
Botón
activo
R1 esperado
en octal R2 (ENTR)
Ninguno 0
=+00001 o el valor actual de
IO_JOY_SW según el montaje
MAS 2
=+00001 mientras ENTR no esté
presionado
ENTR 10 =+00000
GND VCC SCL SDA
PROG 00 V 6 N 60
R1 000010
R2 +00000
R3 +00093
USO VO6 N60
ANCLA C40A24-70771
c
c
GND VCCSCL SDA
PROG 010 4
R1 000002
R2 +00001
R3 +00111
N
60
USO Ve6 N60
ANCLA C40A24-49213
GND VCC SCL SDA
PROG 00 V 26 N 60
R1 000000
R2 +00001
R3 +00071
USO V06 N60
ANCLA C40A24-34068
Entrada de comandos sin teclado
El botón CAMPO mueve el cursor entre las decenas y unidades del verbo y del
sustantivo. MAS y MENOS modifican el dígito activo con envolvente entre 0 y 9.
ENTR aplica el comando. La lógica de edición lee IOREG[IO_BOTONES], de modo
que no depende directamente de los pines físicos.
Para reducir el rebote por software, se aceptan cambios estables y se ejecuta la
acción únicamente en el flanco de activación. Así, mantener presionado un botón no
debe incrementar repetidamente el dígito. Para un filtro físico puede usarse una red
RC; por ejemplo, R = 10 kΩ y C = 1 µF producen una constante de tiempo τ = R·C =
10 ms. La elección final debe considerar el rebote medido y la entrada del circuito.
Al consultar V01 N01, las tres primeras palabras de ROM se muestran en octal.
Registro Dirección Valor hexadecimal Representación octal de 6 dígitos
R1 0x100 0x2410 22020
R2 0x101 0x5017 50027
R3 0x102 0x0001 1
GND VCC SCL SDA
PROG 00 V 16 N 60
R1 000000
R2 +00001
R3 +00127
USO V86 N60
ANCLA C40A24-35884
GND VCC SCL SDA
PROG 00 V 01 N 01
R1 000000
R2 +00001
R3 +00230
USO V06 N90
ANCLA C40A24-33252
GND VCС SCL SDA
PROG 00 V 01 N 0
R1 000000
R2 +00001
R3 +00127
USO V06 N60
ANCLA C40A24-33252
Respuestas de análisis
¿Qué sucede al conectar AD0 a 3.3 V?
La dirección del MPU6050 cambia de 0x68 a 0x69, de manera que el escáner I2C
debe mostrar la nueva dirección. AD0 permite elegir la dirección menos significativa
del dispositivo para que puedan coexistir dos unidades en el mismo bus.
¿Qué direcciones físicas corresponden a ROM y RAM?
En el ESP32 clásico, una dirección como 0x3F400120 se encuentra típicamente en
el espacio de flash mapeada y una dirección como 0x3FFC1E1A en SRAM interna.
Los valores concretos deben medirse en el entorno utilizado, ya que cambian según
la compilación y la distribución de memoria.
¿Por qué se muestran seis dígitos octales?
Porque 16 bits requieren seis posiciones en base ocho. Cinco dígitos cubren 15 bits
y la posición adicional contiene el bit más significativo, por lo que solo puede ser 0 o
1.
¿Cómo se puede reducir el rebote por hardware?
Puede colocarse un condensador entre la entrada y GND junto con una resistencia
pull-up hacia 3.3 V. La constante de tiempo τ = R·C debe ser suficientemente grande
frente al rebote observado. Una entrada Schmitt trigger puede ayudar a evitar
transiciones falsas durante la carga y descarga del condensador.
¿Qué ventaja tiene leer IOREG en lugar del pin directamente?
La lógica del DSKY queda separada del hardware. El programa de visualización
consume registros de E/S, sin importar si los valores provienen de botones,
interrupciones u otro periférico. Esto facilita modificar la fuente de entrada sin
reescribir la lógica de comandos.
Código fuente
Archivo agc_mem.h
#pragma once
#include <stdint.h>
// Palabra de 16 bits para esta versión simplificada del AGC.
typedef int16_t palabra_t;
// Regiones del mapa lógico de memoria.
#define RAM_INICIO 0x000
#define RAM_TAM 64 // 0x000 - 0x03F
#define IO_INICIO (RAM_INICIO + RAM_TAM) // 0x040
#define IO_TAM 16 // 0x040 - 0x04F
#define ROM_INICIO 0x100
#define ROM_TAM 64 // 0x100 - 0x13F
// Evitar traslapes entre regiones.
#if (IO_INICIO < RAM_INICIO + RAM_TAM)
#error "La E/S se traslapa con la RAM"
#endif
#if (IO_INICIO + IO_TAM > ROM_INICIO)
#error "La E/S se traslapa con la ROM"
#endif
// Registros de E/S (offset dentro de IO).
#define IO_JOY_X 0 // Opción A; no se usa en la opción B
#define IO_JOY_Y 1
#define IO_JOY_SW 2 // 0 = presionado (ENTR)
#define IO_TICKS 3 // millis()/100; solo lectura
#define IO_BOTONES 12 // bit0 CAMPO, bit1 MAS, bit2 MENOS, bit3 ENTR
extern palabra_t RAM[RAM_TAM];
extern palabra_t IOREG[IO_TAM];
extern const palabra_t ROM[ROM_TAM];
extern volatile bool alarmaMem;
palabra_t leerMem(uint16_t dir);
void escribirMem(uint16_t dir, palabra_t val);
Archivo agc_mem.cpp
#include "agc_mem.h"
palabra_t RAM[RAM_TAM];
palabra_t IOREG[IO_TAM];
// Tres palabras de la matrícula 241050171, codificada en hexadecimal.
const palabra_t ROM[ROM_TAM] = {
0x2410, 0x5017, 0x0001, // matrícula 241050171
0x1234, 0x0007, (palabra_t)0xFFFE // valores de prueba; 0xFFFE representa -2
};
volatile bool alarmaMem = false;
static bool enRAM(uint16_t d) {
return d >= RAM_INICIO && d < RAM_INICIO + RAM_TAM;
}
static bool enIO(uint16_t d) {
return d >= IO_INICIO && d < IO_INICIO + IO_TAM;
}
static bool enROM(uint16_t d) {
return d >= ROM_INICIO && d < ROM_INICIO + ROM_TAM;
}
palabra_t leerMem(uint16_t dir) {
if (enRAM(dir)) return RAM[dir - RAM_INICIO];
if (enIO(dir)) return IOREG[dir - IO_INICIO];
if (enROM(dir)) return ROM[dir - ROM_INICIO];
alarmaMem = true; // Dirección fuera de las regiones activas.
return 0;
}
void escribirMem(uint16_t dir, palabra_t val) {
if (enRAM(dir)) {
 RAM[dir - RAM_INICIO] = val;
 return;
}
if (enIO(dir)) {
 uint16_t off = dir - IO_INICIO;
 if (off == IO_TICKS) return; // Registro de solo lectura.
 IOREG[off] = val;
 return;
}
// No se permite escribir en ROM ni fuera del mapa.
alarmaMem = true;
}
Sketch
#include <Wire.h>
#include <Adafruit_GFX.h>
#include <Adafruit_SSD1306.h>
#include <esp_system.h>
#include "agc_mem.h"
#define PIN_CAMPO 25
#define PIN_MAS 26
#define PIN_MENOS 27
#define PIN_ENTR 32
#define OLED_DIR 0x3C // Confirmar con el escáner I2C del proyecto.
Adafruit_SSD1306 oled(128, 64, &Wire, -1);
char anclaCorta[24];
// Paso 0: ancla de sesión.
void imprimirAncla() {
static uint32_t sal = esp_random() % 100000; // Una sal por arranque.
uint64_t mac = ESP.getEfuseMac();
Serial.printf("ANCLA %06llX-%s-%s-%05lu\n", mac & 0xFFFFFF,
 __DATE__, __TIME__, (unsigned long)sal);
snprintf(anclaCorta, sizeof anclaCorta, "ANCLA %06llX-%05lu",
 mac & 0xFFFFFF, (unsigned long)sal);
}
// Paso 1: escáner de dispositivos I2C.
void escanerI2C() {
Serial.println("Escaner I2C:");
int n = 0;
for (uint8_t a = 1; a < 128; a++) {
 Wire.beginTransmission(a);
 if (Wire.endTransmission() == 0) {
 Serial.printf(" Dispositivo en 0x%02X\n", a);
 n++;
 }
}
Serial.printf(" Total: %d\n", n);
}
// Paso 2: pruebas del mapa lógico.
void pruebasMemoria() {
Serial.printf("RAM fisica: %p\n", (void*)RAM);
Serial.printf("ROM fisica: %p\n", (void*)ROM);
alarmaMem = false;
palabra_t antes = leerMem(ROM_INICIO);
escribirMem(ROM_INICIO, 5);
Serial.printf("Escribir ROM[0x100]=5 -> antes 0x%04X, despues 0x%04X, alarma %s\n",
 (uint16_t)antes, (uint16_t)leerMem(ROM_INICIO),
 alarmaMem ? "ACTIVA" : "inactiva");
alarmaMem = false;
leerMem(0x200);
Serial.printf("Leer 0x200 (fuera del mapa) -> alarma %s\n",
 alarmaMem ? "ACTIVA" : "inactiva");
alarmaMem = false;
IOREG[IO_TICKS] = 123;
escribirMem(IO_INICIO + IO_TICKS, 999);
Serial.printf("Escribir IO_TICKS=999 -> vale %d (sin efecto), alarma %s\n",
 IOREG[IO_TICKS], alarmaMem ? "ACTIVA" : "inactiva");
alarmaMem = false;
}
// Paso 3: actualizar registros de E/S desde los cuatro botones.
void actualizarES() {
uint16_t b = (!digitalRead(PIN_CAMPO)) |
 ((!digitalRead(PIN_MAS)) << 1) |
 ((!digitalRead(PIN_MENOS)) << 2) |
 ((!digitalRead(PIN_ENTR)) << 3);
IOREG[IO_BOTONES] = b;
IOREG[IO_JOY_SW] = digitalRead(PIN_ENTR);
IOREG[IO_TICKS] = (palabra_t)((millis() / 100) & 0x7FFF);
static uint16_t bAnt = 0xFFFF;
if (b != bAnt) {
 bAnt = b;
 Serial.print("BOTONES = ");
 for (int i = 3; i >= 0; i--) Serial.print((b >> i) & 1);
 Serial.println();
}
}
// Pasos 4 y 5: edición de verbo/sustantivo y DSKY.
uint8_t vEd = 6, nEd = 60;
uint8_t verbo = 6, sust = 60;
uint8_t campo = 0; // 0 V decenas, 1 V unidades, 2 N decenas, 3 N unidades.
bool oprErr = false;
void cambiarDigito(int d) {
uint8_t *p = (campo < 2) ? &vEd : &nEd;
uint8_t dec = *p / 10, uni = *p % 10;
if (campo % 2 == 0) dec = (dec + 10 + d) % 10;
else uni = (uni + 10 + d) % 10;
*p = dec * 10 + uni;
}
void aplicar() {
bool ok = (vEd == 1 || vEd == 6) && (nEd == 1 || nEd == 60);
if (ok) {
 verbo = vEd;
 sust = nEd;
 oprErr = false;
} else {
 oprErr = true; // Conserva el último verbo/sustantivo válido.
}
alarmaMem = false;
Serial.printf("ENTR: VERB=%02u NOUN=%02u %s\n", vEd, nEd, ok ? "" : "OPR ERR");
}
void procesarBotones() {
static uint16_t ultima = 0, estable = 0, previo = 0;
uint16_t lect = IOREG[IO_BOTONES] & 0x0F;
if (lect == ultima) estable = lect;
ultima = lect;
uint16_t flancos = estable & ~previo;
previo = estable;
if (flancos & 0x1) campo = (campo + 1) % 4;
if (flancos & 0x2) cambiarDigito(+1);
if (flancos & 0x4) cambiarDigito(-1);
if (flancos & 0x8) aplicar();
}
void formatear(char *buf, palabra_t v, bool octal) {
if (octal) sprintf(buf, "%06o", (unsigned)(uint16_t)v);
else sprintf(buf, "%c%05d", v < 0 ? '-' : '+', abs((int)v));
}
void textoDigitos(uint8_t valor, uint8_t primerCampo) {
for (int k = 0; k < 2; k++) {
 bool activo = (campo == primerCampo + k);
 oled.setTextColor(activo ? SSD1306_BLACK : SSD1306_WHITE,
 activo ? SSD1306_WHITE : SSD1306_BLACK);
 oled.print(k == 0 ? valor / 10 : valor % 10);
}
oled.setTextColor(SSD1306_WHITE, SSD1306_BLACK);
}
void dibujarDSKY() {
palabra_t r[3] = {0, 0, 0};
bool octal = (verbo == 1);
bool oct[3] = {octal, octal, octal};
if (sust == 1) {
 for (int i = 0; i < 3; i++)
 r[i] = leerMem((uint16_t)leerMem(RAM_INICIO + i));
} else if (sust == 60) {
 r[0] = leerMem(IO_INICIO + IO_BOTONES);
 oct[0] = true;
 r[1] = leerMem(IO_INICIO + IO_JOY_SW);
 r[2] = leerMem(IO_INICIO + IO_TICKS);
}
oled.clearDisplay();
oled.setTextSize(1);
oled.setTextColor(SSD1306_WHITE, SSD1306_BLACK);
oled.setCursor(0, 0);
oled.print("PROG 00 V ");
textoDigitos(vEd, 0);
oled.print(" N ");
textoDigitos(nEd, 2);
char buf[12];
for (int i = 0; i < 3; i++) {
 formatear(buf, r[i], oct[i]);
 oled.setCursor(0, 12 + i * 10);
 oled.printf("R%d %s", i + 1, buf);
}
oled.setCursor(0, 44);
oled.printf("USO V%02u N%02u", verbo, sust);
if (alarmaMem) { oled.setCursor(80, 44); oled.print("MEM"); }
if (oprErr) { oled.setCursor(104, 44); oled.print("OPR"); }
oled.setCursor(0, 55);
oled.print(anclaCorta);
oled.display();
}
// Estas pruebas adicionales se activan solo cuando se necesitan las evidencias
// del experimento INPUT y rebote. No inventar sus resultados: ejecutarlas y
// registrar las lecturas reales del simulador o del hardware.
#define PRUEBAS_EXTRA 0
uint16_t leerBotonesCrudo() {
return (!digitalRead(PIN_CAMPO)) |
 ((!digitalRead(PIN_MAS)) << 1) |
 ((!digitalRead(PIN_MENOS)) << 2) |
 ((!digitalRead(PIN_ENTR)) << 3);
}
void pruebaInput() {
int pines[] = {PIN_CAMPO, PIN_MAS, PIN_MENOS, PIN_ENTR};
for (int p : pines) pinMode(p, INPUT);
Serial.println("20 lecturas con INPUT (botones sueltos):");
for (int i = 0; i < 20; i++) {
 uint16_t b = leerBotonesCrudo();
 Serial.printf(" %2d: ", i + 1);
 for (int k = 3; k >= 0; k--) Serial.print((b >> k) & 1);
 Serial.println();
 delay(20);
}
for (int p : pines) pinMode(p, INPUT_PULLUP);
}
void pruebaRebote() {
Serial.println("Rebote: presiona MAS UNA vez (tienes 5 s)...");
int transiciones = 0, prev = 0;
uint32_t t0 = millis();
while (millis() - t0 < 5000) {
 int bit = !digitalRead(PIN_MAS);
 if (bit && !prev) transiciones++;
 prev = bit;
 delay(1);
}
Serial.printf("Transiciones 0-1 en una pulsacion: %d\n", transiciones);
}
void setup() {
Serial.begin(115200);
delay(200);
imprimirAncla();
pinMode(PIN_CAMPO, INPUT_PULLUP);
pinMode(PIN_MAS, INPUT_PULLUP);
pinMode(PIN_MENOS, INPUT_PULLUP);
pinMode(PIN_ENTR, INPUT_PULLUP);
Wire.begin(21, 22);
Wire.setClock(400000);
escanerI2C();
if (!oled.begin(SSD1306_SWITCHCAPVCC, OLED_DIR, true, false))
 Serial.println("OLED no responde: revisa la direccion del escaner");
pruebasMemoria();
#if PRUEBAS_EXTRA
pruebaInput();
pruebaRebote();
#endif
// Punteros indirectos para V01 N01: matrícula guardada en ROM.
escribirMem(RAM_INICIO + 0, ROM_INICIO + 0);
escribirMem(RAM_INICIO + 1, ROM_INICIO + 1);
escribirMem(RAM_INICIO + 2, ROM_INICIO + 2);
Serial.println("DSKY listo.");
}
void loop() {
static uint32_t tES = 0, tOLED = 0, tAncla = 0;
uint32_t ahora = millis();
if (ahora - tES >= 20) {
 tES = ahora;
 actualizarES();
 procesarBotones();
}
if (ahora - tOLED >= 100) { tOLED = ahora; dibujarDSKY(); }
if (ahora - tAncla >= 10000) { tAncla = ahora; imprimirAncla(); }
}
Autovalidación
Criterio Estado que puede documentarse
La MAC de hardware físico
difiere de la de Wokwi
Pendiente: no se documentó montaje
físico
Escritura en ROM activa
alarma y conserva su valor
Prueba lógica descrita; confirmar con
salida serial propia
La lectura de GPIO sin
pull-up es impredecible
Se explica el comportamiento; adjuntar las
20 lecturas de la ejecución
V01 N01 muestra la
matrícula 241050171
Pendiente de ejecutar y capturar con ROM
actualizada
Mantener un botón
presionado no repite la
acción
Confirmar con prueba de pulsación
sostenida del sketch actualizado
Conclusiones
El ejercicio permite comprender cómo un mapa lógico separa la memoria de trabajo,
los registros de E/S y la memoria de solo lectura. Las funciones de acceso
centralizan la validación de direcciones y evitan que una escritura dirigida a ROM
modifique sus datos. Por otra parte, IO_BOTONES representa el estado de los
pulsadores como bits, mientras que IO_TICKS refleja un valor que cambia con el
tiempo.
El uso de INPUT_PULLUP establece un estado definido para los botones cuando no
se presionan, y el filtrado por software reduce el riesgo de contar una pulsación más
de una vez. El DSKY relaciona los verbos con la operación que se desea realizar y
los sustantivos con los datos consultados.
Declaración del uso de la IA
Para la elaboración de este reporte, se utilizó la Inteligencia Artificial como una
herramienta de apoyo y tutoría académica. Su uso principal fue para entender las
instrucciones del laboratorio y resolver dudas teóricas sobre el funcionamiento del
mapa de memoria en el ESP32, comprender la diferencia entre la memoria
mapeada a E/S y la E/S por puertos.
Referencias
Burkey, R. (s. f.). Virtual AGC Project. https://www.ibiblio.org/apollo/
Espressif Systems. (s. f.). ESP32 Series Datasheet.
https://www.espressif.com/sites/default/files/documentation/esp32_datasheet_en.pdf
Espressif Systems. (s. f.). ESP32 Technical Reference Manual.
https://www.espressif.com/sites/default/files/documentation/esp32_technical_reference_manual_en.p
df
