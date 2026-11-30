# Proyecto 1: ALU Sumadora-Restadora

**Instituto Tecnológico de Pabellón de Arteaga**
**Materia:** Arquitectura de Computadoras
**Docente:** Omar Francisco Velazquez Juarez
**Alumna:** Jazmin Macias Sabas
**Número de control:** 241050171
**Grupo:** IT5
**Fecha:** 27-09-2026

---

## 1. Tema y propósito
Un procesador no tiene un circuito de resta. Tiene un sumador y una señal de control que, cuando vale 1, invierte el segundo operando y mete un 1 por el acarreo de entrada. Esa señal M es la primera línea de control de la ALU. Cuatro compuertas XOR entre B y M hacen todo el trabajo.

Al terminar deberás poder:
* Convertir tu sumador de la Sesión 2 en sumador/restador sin agregar más que un chip y un cable de control.
* Explicar por qué M se conecta a la vez a las XOR y a C0, y qué falla si solo se conecta a una de las dos.
* Leer un resultado negativo en los LEDs y traducirlo a decimal.

**Caso guía obligatorio:** con M = 1, 0101 – 0011 = 0010 con C4 = 1; y 0011 – 0101 = 1110 con C4 = 0. Los dos casos, no uno.

**Valores personales:**
* A y B: los mismos de la Sesión 2 (dígitos 5-6 y últimos dos del número de control, mod 16). Si A = B, usa B + 3.
* Calcula a mano, en complemento a 2 de 4 bits, A – B y B – A. Anota cuál es negativo.

---

## 2.1 Cálculo en papel

**Para A - B (2 - 7 = -5):**
* B = 0111
* Complemento a 1 de B: C1(B) = 1000
* Complemento a 2 de B: C2(B) = 1001
* Suma con A: 0010 + 1001 = 1011
* No hay acarreo final, C4 = 0
* Interpretación: El bit más significativo es 1 (negativo). Aplico complemento a 2 inverso: 1011 -> 0100 + 1 = 0101 = 5. El resultado es -5. C4=0 indica que A < B.

**Para B - A (7 - 2 = +5):**
* A = 0010
* Complemento a 1 de A: C1(A) = 1101
* Complemento a 2 de A: C2(A) = 1110
* Suma con B: 0111 + 1110 = 10101 (descartamos el bit extra)
* Resultado de 4 bits: 0101
* Acarreo final C4 = 1
* Interpretación: El bit más significativo es 0 (positivo). 0101 = +5. C4 = 1 indica que B >= A.

---

## 2.2 Huecos que cierras tú

**Tabla de verdad de XOR con una entrada fija:**

| M (entrada fija) | B | Salida XOR | Comportamiento |
| :--- | :--- | :--- | :--- |
| 0 | 0 | 0 | Copia B (buffer) |
| 0 | 1 | 1 | Copia B (buffer) |
| 1 | 0 | 1 | Invierte B (NOT) |
| 1 | 1 | 0 | Invierte B (NOT) |

**Explicación:** Cuando M = 0, la XOR se comporta como un buffer (copia B). Cuando M = 1, se comporta como un inversor (NOT). Por eso se llama "inversor controlado".

**Por qué complemento a 2 = complemento a 1 + 1:**
El complemento a 1 (voltear bits) no es suficiente para representar el negativo correcto. Si sumas un número con su complemento a 1, obtienes 1111, no 0000. Falta sumar 1 para que número + negativo = 1 0000 = 0000 en 4 bits. En el circuito, las XOR generan el complemento a 1 (voltean B), y C0 = 1 aporta el +1. Por eso M debe ir conectado a las XOR y a C0.

**Qué significa C4 = 1 en una resta:**
En resta por complemento a 2, C4 = 1 significa que no hubo préstamo (A ≥ B), el resultado es positivo o cero. C4 = 0 significa que sí hubo préstamo (A < B), el resultado es negativo y está en complemento a 2. Es el opuesto del borrow.

**Cómo detectar overflow con signo:**
La fórmula clásica es: Overflow = C4 ⊕ C3, donde C3 es el acarreo que entra al último bit. Pero el 74LS283 no expone C3 (carry lookahead interno). Solo tenemos C0 y C4. Por eso no podemos construir esa señal directamente con este chip.

---

## 2.3 Simulación en Tinkercad

1. Parte del circuito de la Sesión 2. Agrega un 74HC86; conecta cada bit de B a una entrada de una XOR y M a la otra entrada de las cuatro. Las salidas de las XOR van a B1..B4 del 283. Desconecta C0 de donde estaba y conéctalo a M.
2. M = 0: prueba 1101 + 0011 (debe seguir dando lo de la Sesión 2).
3. M = 1: prueba 0101 – 0011 y 0011 – 0101.
4. M = 1: tu A – B y tu B – A.
5. Experimento de falla deliberada: conecta M solo a las XOR y deja C0 en 0. Repite 0101 – 0011.

---

## 3. En el laboratorio

**Paso 1 — Reconstruir base:**
Lo primero que hice fue comprobar que el armado de la Sesión 2 todavía sirviera. Puse en los switches A = 1101 y B = 0011, y revisé que las cuatro salidas dieran 0000 con el LED de acarreo encendido. Con el multímetro chequé la alimentación del 74LS283: rojo al pin 16 (VCC), negro al pin 8 (GND). Lectura: 5.00 V.

**Paso 2 — Inversor controlado:**
Monté el 74LS86 y lo primero fue darle corriente (pin 14 a +5 V, pin 7 a GND); verifiqué con el multímetro y dio 5.00 V. Luego quité los cuatro cables que iban del DIP switch B directo al 283 y los mandé, uno por uno, a la primera entrada de cada XOR.

Comprobación del inversor controlado (B = 1010):

| M | B | Salida XOR esperada | Voltaje bit 4 | Voltaje bit 3 | Voltaje bit 2 | Voltaje bit 1 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 0 | 1010 | 1010 | ≈5.00 V | ≈0.00 V | ≈5.00 V | ≈0.00 V |
| 1 | 1010 | 0101 | ≈0.00 V | ≈5.00 V | ≈0.00 V | ≈5.00 V |

**Paso 3 — Control del acarreo:**
Desconecté C0 (pin 7 del 283) de GND y lo conecté al mismo nodo M que controla las XOR.

| M | Qué hacen las XOR | Valor de C0 | Operación que realiza el circuito |
| :--- | :--- | :--- | :--- |
| 0 | Copian B | 0 | A + B (suma) |
| 1 | Invierten B (complemento a 1) | 1 | A + C1(B) + 1 = A - B (resta) |

**Paso 4 — Pruebas:**
Armé la tabla con mis valores y con los del caso guía.

| Prueba | M | A | B | Esperado (4 bits) | C4 esperado | Obtenido | C4 (V) | Interpretación decimal |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Suma de control | 0 | 1101 | 0011 | 0000 | 1 | 0000 | 4.87 V | 0 (13+3=16, no cabe) |
| Caso guía + | 1 | 0101 | 0011 | 0010 | 1 | 0010 | 4.87 V | 2 |
| Caso guía - | 1 | 0011 | 0101 | 1110 | 0 | 1110 | 0.33 V | -2 |
| Personal A - B | 1 | 0010 | 0111 | 1011 | 0 | 1011 | 0.33 V | -5 |
| Personal B - A | 1 | 0111 | 0010 | 0101 | 1 | 0101 | 4.87 V | 5 |
| A - A | 1 | 0010 | 0010 | 0000 | 1 | 0000 | 4.87 V | 0 |

**Paso 5 — Falla deliberada en físico:**
Desconecté C0 del nodo M y lo regresé a GND, dejando M conectada solo a las XOR. Con M = 1 repetí 0101 – 0011.

| Condición | Operación interna | Resultado esperado | Resultado obtenido | C4 |
| :--- | :--- | :--- | :--- | :--- |
| C0 = M (correcto) | 0101 + 1100 + 1 | 0010 (+2) | 0010 | 1 |
| C0 = GND (falla) | 0101 + 1100 + 0 | 0001 (+1) | 0001 | 1 |

---

## Preguntas de reporte

**1. En tu resta negativa, ¿qué patrón mostraron los LEDs y cómo lo convertiste a decimal?**
En mi resta negativa A – B = 0010 – 0111 = –5, los LEDs mostraron el patrón 1011. El primer indicio de que el resultado es negativo es que el bit más significativo (Σ4) está encendido. Para leerlo apliqué el proceso inverso del complemento a 2: primero invertí los cuatro bits (complemento a 1): 1011 → 0100. Luego le sumé 1: 0100 + 1 = 0101, que es 5 en decimal. Entonces ese patrón representa –5. C4 = 0 confirmó que hubo préstamo.

**2. En esa misma resta negativa, ¿qué valor tuvo C4? ¿Qué indica C4 en este circuito?**
En mi resta negativa C4 marcó 0. En mi resta positiva C4 marcó 1. C4 no indica directamente el signo del resultado, sino si hubo préstamo: C4 = 1 significa que el minuendo era mayor o igual que el sustraendo (A ≥ B). C4 = 0 significa que el minuendo era menor que el sustraendo (A < B), así que sí hubo préstamo y el resultado es negativo en complemento a 2.

**3. El resultado de tu Paso 5 frente al correcto: ¿cuál fue la diferencia numérica exacta?**
La diferencia fue exactamente 1 unidad. Con C0 forzado a GND, el circuito calcula A + complemento a 1 de B, sin sumar el +1 que completa el complemento a 2. Por eso el resultado siempre es una unidad menor que la resta correcta.

**4. Tu prueba A – A: ¿qué mostró Σ y qué mostró C4?**
En A – A = 0010 – 0010, Σ mostró 0000 y C4 mostró 1. Es coherente con la respuesta anterior: como A = A, se cumple A ≥ B (no hubo préstamo), por lo que C4 = 1.

**5. Tus pruebas 0111 – 1000 y 1000 – 0001: interpreta A, B y resultado con signo.**
* 0111 – 1000: A = +7 y B = –8. Matemáticamente 7 – (–8) = 15, que no cabe en el rango de –8 a +7: hay overflow. El circuito entrega 1111 (–1), que es incorrecto.
* 1000 – 0001: A = –8 y B = +1. Matemáticamente –8 – 1 = –9, que no cabe. El circuito da 0111 (+7), incorrecto.
La fórmula clásica de overflow es C4 ⊕ C3, pero el 74LS283 no expone C3. Por eso no se puede construir la señal de overflow con este chip sin lógica extra.

**6. Si M se conectara solo a C0 y no a las XOR, ¿qué operación estaría haciendo el circuito?**
El circuito estaría sumando A + B + M. Con M = 1, suma A + B + 1; con M = 0, suma A + B normal. Nunca restaría porque B no se invertiría: solo se le sumaría un acarreo extra de entrada. La ecuación sería: Σ = A + B + M.

**7. Nombra una operación más que podrías agregar con los chips que ya tienes.**
Con el 74LS32 (OR) podría agregar la operación A OR B bit a bit, controlada por una nueva señal S independiente de M. Necesitaría un multiplexor para elegir entre la salida del sumador/restador y la salida de las compuertas OR. La ecuación sería: Y_i = S'·Σ_i + S·(A_i + B_i).

---

## VI. Checklist de autovalidación

| Criterio | ¿Cumple? |
| :--- | :--- |
| Con M = 0 el circuito sigue sumando igual que en la Sesión 2. | ✓ |
| 0101 - 0011 = 0010 con C4 = 1; 0011 - 0101 = 1110 con C4 = 0. | ✓ |
| Mis A - B y B - A coinciden con mi cálculo a mano y uno es negativo. | ✓ |
| Tengo el resultado de la falla deliberada y sé cuánto se desvía. | ✓ |
| Tengo voltajes de las salidas XOR con M = 0 y M = 1. | ✓ |
| Puedo explicar qué significa C4 en resta con mis propias lecturas. | ✓ |
| Contesté las 7 preguntas con mis valores. | ✓ |

---

## Declaración de uso de Inteligencia Artificial
Usé inteligencia artificial como apoyo para resolver las dudas que me surgieron durante la elaboración del laboratorio, principalmente para entender mejor cómo funciona el complemento a 2. También me ayudó a ubicar qué switch correspondía a A, B y M dentro del circuito en Tinkercad, y a calcular con mi número de control (241050171) qué resultados debía esperar en cada prueba antes de correrlas.
