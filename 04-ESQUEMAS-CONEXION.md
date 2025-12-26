# 🔌 Esquemas de Conexión

Este documento contiene todos los diagramas de conexión del proyecto.
Los diagramas usan ASCII art para que puedas verlos en cualquier editor de texto.

---

## 1. Pinout del Daisy Seed

```
                    DAISY SEED - VISTA SUPERIOR
                    ===========================
                    
                         USB Micro
                           ┌─┐
                    ┌──────┴─┴──────┐
            3V3 Dig │ 1          40 │ 3V3 Analog
               GND  │ 2          39 │ VIN (5V)
           D0 (A0)  │ 3          38 │ GND
           D1 (A1)  │ 4          37 │ USB D+
           D2 (A2)  │ 5          36 │ USB D-
           D3 (A3)  │ 6          35 │ D29
           D4 (A4)  │ 7          34 │ D28
           D5 (A5)  │ 8          33 │ D27
           D6 (A6)  │ 9          32 │ D26
           D7 (A7)  │10          31 │ D25
           D8 (A8)  │11          30 │ D24
           D9 (A9)  │12          29 │ D23
          D10 (A10) │13          28 │ D22
          D11 (A11) │14          27 │ D21
               D12  │15          26 │ D20
               D13  │16          25 │ D19
               D14  │17          24 │ D18
               D15  │18          23 │ D17
         AUDIO IN L │19          22 │ D16
         AUDIO IN R │20          21 │ AGND
                    └───────────────┘
                    
                    [BOOT]    [RESET]
                    
Notas:
- Pines 3-14: ADC (entrada analógica) + GPIO digital
- Pines 15-18, 22-35: GPIO digital solamente
- Pin 19: Audio IN Left (entrada de línea)
- Pin 20: Audio IN Right (entrada de línea)
- Pin 21: Audio Ground (tierra de audio)
- Pines 16-17: UART1 TX/RX (para MIDI)
- Pines 11-12: I2C (SDA/SCL)
```

---

## 2. Pinout del Arduino UNO

```
                    ARDUINO UNO R3 - VISTA SUPERIOR
                    ================================
                    
                              USB-B
                               ┌─┐
                    ┌──────────┴─┴──────────┐
                    │ [RESET]               │
                    │                       │
              IOREF │○                     ○│ SCL (A5)
              RESET │○                     ○│ SDA (A4)
                3V3 │○                     ○│ AREF
                 5V │○                     ○│ GND
                GND │○                     ○│ D13 (SCK)
                GND │○                     ○│ D12 (MISO)
                VIN │○                     ○│ D11 (MOSI/PWM)
                    │                      ○│ D10 (SS/PWM)
                 A0 │○                     ○│ D9 (PWM)
                 A1 │○                     ○│ D8
                 A2 │○                     ○│
                 A3 │○                     ○│ D7
                 A4 │○                     ○│ D6 (PWM)
                 A5 │○                     ○│ D5 (PWM)
                    │                      ○│ D4
                    │                      ○│ D3 (PWM/INT1)
                    │                      ○│ D2 (INT0)
                    │                      ○│ D1 (TX)
                    │                      ○│ D0 (RX)
                    │    [POWER]  [ANALOG] │
                    └──────────────────────┘
                    
Uso en este proyecto:
- D0 (RX): Recibir datos del ESP32
- D1 (TX): Enviar MIDI al Daisy Seed
- D2-D5: Footswitches de la pedalera
- D6-D9: LEDs indicadores
- A0-A3: Potenciómetros adicionales
- A4-A5: I2C (reservado para expansión)
```

---

## 3. Pinout del ESP32 DevKit

```
                    ESP32 DEVKIT V1 (30 pines)
                    ==========================
                    
                         USB Micro
                           ┌─┐
                    ┌──────┴─┴──────┐
                3V3 │○             ○│ VIN (5V)
                GND │○             ○│ GND
               D15  │○             ○│ D13
                D2  │○             ○│ D12
                D4  │○             ○│ D14
           RX2 D16  │○             ○│ D27
           TX2 D17  │○             ○│ D26
                D5  │○             ○│ D25
               D18  │○             ○│ D33
               D19  │○             ○│ D32
               D21  │○             ○│ D35 (input only)
           RX0 D3   │○             ○│ D34 (input only)
           TX0 D1   │○             ○│ VN (D39, input only)
               D22  │○             ○│ VP (D36, input only)
               D23  │○             ○│ EN (Enable)
                    └───────────────┘
                    
                    [BOOT]    [EN]
                    
Uso en este proyecto:
- D16 (RX2): Recibir datos del Daisy Seed
- D17 (TX2): Enviar datos al Daisy Seed
- D21 (SDA): I2C para expansión
- D22 (SCL): I2C para expansión
- Bluetooth LE: Comunicación con iPad
- WiFi: Futuras expansiones
```

---

## 4. Diagrama de Conexión Principal

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                           CONEXIONES PRINCIPALES                                 │
├─────────────────────────────────────────────────────────────────────────────────┤
│                                                                                  │
│   ┌─────────────────┐                                                           │
│   │  CONTROLADOR    │                                                           │
│   │  MIDI 61 KEYS   │                                                           │
│   │                 │                                                           │
│   │   USB OUT ──────┼──────────────────────────────┐                           │
│   │                 │                              │                            │
│   │   MIDI OUT ─────┼───────────┐                  │                           │
│   └─────────────────┘           │                  │                            │
│                                 │                  │                            │
│                                 │                  │                            │
│   ┌─────────────────┐           │                  │                            │
│   │   ARDUINO UNO   │           │                  │                            │
│   │                 │           │                  │                            │
│   │ D2 ◄────────────┼───────────┼──────────────────┼─── Footswitch 1           │
│   │ D3 ◄────────────┼───────────┼──────────────────┼─── Footswitch 2           │
│   │ D4 ◄────────────┼───────────┼──────────────────┼─── Footswitch 3           │
│   │ D5 ◄────────────┼───────────┼──────────────────┼─── Footswitch 4           │
│   │                 │           │                  │                            │
│   │ A0 ◄────────────┼───────────┼──────────────────┼─── Pot 1 (Volumen)        │
│   │ A1 ◄────────────┼───────────┼──────────────────┼─── Pot 2 (Efecto)         │
│   │ A2 ◄────────────┼───────────┼──────────────────┼─── Pot 3 (Parámetro)      │
│   │                 │           │                  │                            │
│   │ TX (D1) ────────┼───────────┼──┐               │                            │
│   └─────────────────┘           │  │               │                            │
│                                 │  │               │                            │
│                                 │  │               │                            │
│   ┌─────────────────────────────┼──┼───────────────┼─────────────────┐          │
│   │                DAISY SEED   │  │               │                 │          │
│   │                             │  │               │                 │          │
│   │  Pin 15 (D14/RX) ◄──────────┘  │               │                 │          │
│   │                                │               │                 │          │
│   │  USB ◄─────────────────────────┼───────────────┘                 │          │
│   │                                │                                 │          │
│   │  Pin 16 (TX) ──────────────────┼─────────────────────────┐       │          │
│   │  Pin 17 (RX) ◄─────────────────┼─────────────────────────┼───┐   │          │
│   │                                │                         │   │   │          │
│   │  Pin 19 (Audio IN L) ◄─────────┼─────── Preamp Guitarra 1│   │   │          │
│   │  Pin 20 (Audio IN R) ◄─────────┼─────── Preamp Guitarra 2│   │   │          │
│   │                                │                         │   │   │          │
│   │  Pin 18 (Audio OUT L) ─────────┼─────────────────────────┼───┼───┼──┐       │
│   │  Pin 21 (Audio OUT R) ─────────┼─────────────────────────┼───┼───┼──┼──┐    │
│   │  Pin 21 (AGND) ────────────────┼─────────────────────────┼───┼───┼──┼──┼─┐  │
│   │                                │                         │   │   │  │  │ │  │
│   └────────────────────────────────┘                         │   │   │  │  │ │  │
│                                                              │   │   │  │  │ │  │
│                                                              │   │   │  │  │ │  │
│   ┌──────────────────────────────────────────────────────────┼───┼───┘  │  │ │  │
│   │                ESP32                                     │   │      │  │ │  │
│   │                                                          │   │      │  │ │  │
│   │  D17 (TX2) ──────────────────────────────────────────────┘   │      │  │ │  │
│   │  D16 (RX2) ◄─────────────────────────────────────────────────┘      │  │ │  │
│   │                                                                     │  │ │  │
│   │  Bluetooth LE ◄────────────────────────────────── iPad 6            │  │ │  │
│   │                                                                     │  │ │  │
│   └─────────────────────────────────────────────────────────────────────┘  │ │  │
│                                                                            │ │  │
│                                                                            │ │  │
│   ┌────────────────────────────────────────────────────────────────────────┼─┼──┘
│   │                AMPLIFICADOR TPA3116D2                                  │ │
│   │                                                                        │ │
│   │  INPUT L ◄─────────────────────────────────────────────────────────────┘ │
│   │  INPUT R ◄───────────────────────────────────────────────────────────────┘
│   │  GND ◄───────────────────────────────────────────────────────────────────
│   │                                                                        │
│   │  OUTPUT L+ ────────────────────────────────────── Parlante Izquierdo + │
│   │  OUTPUT L- ────────────────────────────────────── Parlante Izquierdo - │
│   │  OUTPUT R+ ────────────────────────────────────── Parlante Derecho +   │
│   │  OUTPUT R- ────────────────────────────────────── Parlante Derecho -   │
│   │                                                                        │
│   │  VCC ◄───────────────────────────────────────────── Fuente 24V +       │
│   │  GND ◄───────────────────────────────────────────── Fuente 24V -       │
│   │                                                                        │
│   └────────────────────────────────────────────────────────────────────────┘
│                                                                              │
└──────────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Conexión Detallada: Daisy Seed ↔ ESP32

```
DAISY SEED                              ESP32
==========                              =====

Pin 16 (D13/TX) ─────────────────────► D16 (RX2)
Pin 17 (D14/RX) ◄───────────────────── D17 (TX2)
Pin 2 (GND) ─────────────────────────── GND

Protocolo: Serial @ 115200 baud
Formato de mensajes: Ver sección de software
```

---

## 6. Conexión Detallada: Arduino UNO → Daisy Seed (MIDI)

```
ARDUINO UNO                             DAISY SEED
===========                             ==========

D1 (TX) ────────[220Ω]──────────────► Pin 15 (D14/RX)
GND ─────────────────────────────────── Pin 2 (GND)

Protocolo: Serial @ 31250 baud (MIDI estándar)

Nota: El Arduino envía mensajes MIDI al Daisy.
      No hay comunicación de regreso (unidireccional).
```

---

## 7. Conexión Detallada: Controlador MIDI → Daisy Seed

### Opción A: USB-MIDI (Recomendada)

```
CONTROLADOR MIDI                        DAISY SEED
================                        ==========

USB OUT ─────────────────────────────► USB (directo)

El Daisy Seed actúa como USB Host.
El controlador MIDI aparece como dispositivo USB-MIDI.
```

### Opción B: MIDI DIN (5 pines)

```
CONTROLADOR MIDI                        CIRCUITO MIDI IN
================                        ================

MIDI OUT Pin 4 ──────────────────────► Pin 4 del conector DIN
MIDI OUT Pin 5 ──────────────────────► Pin 5 del conector DIN

Ver diagrama del circuito MIDI IN en la siguiente sección.
```

---

## 8. Conexión de Alimentación

```
┌─────────────────────────────────────────────────────────────────────┐
│                    DISTRIBUCIÓN DE ALIMENTACIÓN                      │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│   FUENTE 24V 5A                                                      │
│   ┌─────────┐                                                        │
│   │  + 24V  │────────────────────────────► Amplificador VCC          │
│   │         │                                                        │
│   │  - GND  │────────────────────────────► Amplificador GND          │
│   └─────────┘                                                        │
│                                                                      │
│                                                                      │
│   FUENTE USB (5V) - Computadora o cargador                          │
│   ┌─────────┐                                                        │
│   │  USB    │────────────────────────────► Daisy Seed USB            │
│   └─────────┘                                                        │
│                                                                      │
│                                                                      │
│   FUENTE USB (5V) - Separada                                        │
│   ┌─────────┐                                                        │
│   │  USB    │────────────────────────────► ESP32 USB                 │
│   └─────────┘                                                        │
│                                                                      │
│                                                                      │
│   FUENTE USB (5V) - Separada o desde Daisy                          │
│   ┌─────────┐                                                        │
│   │  5V     │────────────────────────────► Arduino VIN               │
│   │  GND    │────────────────────────────► Arduino GND               │
│   └─────────┘                                                        │
│                                                                      │
│                                                                      │
│   REGULADOR 9V (para preamps de guitarra)                           │
│   ┌─────────┐                                                        │
│   │  + 9V   │────────────────────────────► Preamp VCC                │
│   │  - GND  │────────────────────────────► Preamp GND                │
│   └─────────┘                                                        │
│                                                                      │
│   Nota: Puedes usar una batería de 9V o un regulador 7809            │
│         alimentado desde los 24V de la fuente principal.             │
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 9. Conexión de Audio: Salida con Splitter

Para tener parlantes internos + salida externa simultánea:

```
                                    ┌──────────────────┐
                                    │   AMPLIFICADOR   │
                                    │    TPA3116D2     │
DAISY SEED                          │                  │
==========                          │  INPUT L ◄──────┼────┐
                                    │  INPUT R ◄──────┼────┼──┐
Pin 18 (OUT L) ────┬────────────────┼──────────────────    │  │
                   │                │  OUT L+ ─────────────┼──┼──► Parlante L
                   │                │  OUT L- ─────────────┼──┼──► Parlante L
Pin 21 (OUT R) ────┼──┬─────────────┼──────────────────    │  │
                   │  │             │  OUT R+ ─────────────┼──┼──► Parlante R
                   │  │             │  OUT R- ─────────────┼──┼──► Parlante R
Pin 21 (AGND) ─────┼──┼──┬──────────┼──────────────────    │  │
                   │  │  │          └──────────────────┘   │  │
                   │  │  │                                 │  │
                   │  │  │          ┌──────────────────┐   │  │
                   │  │  │          │  JACK SALIDA     │   │  │
                   │  │  │          │  EXTERNA 1/4"    │   │  │
                   │  │  │          │                  │   │  │
                   └──┼──┼──────────┼──► TIP (L) ──────┼───┘  │
                      └──┼──────────┼──► RING (R) ─────┼──────┘
                         └──────────┼──► SLEEVE (GND)  │
                                    │                  │
                                    └──────────────────┘

Nota: Esta configuración conecta la misma señal a ambas salidas.
      El volumen de los parlantes internos se controla con el amplificador.
      El volumen de la salida externa se controla en el equipo receptor.
```

---

## 10. Tabla de Conexiones Resumida

### Daisy Seed

| Pin Daisy | Función | Conecta a |
|-----------|---------|-----------|
| 1 | 3V3 Digital | - |
| 2 | GND | GND común |
| 15 | D14/RX (UART1) | Arduino TX (MIDI) |
| 16 | D13/TX (UART2) | ESP32 RX2 |
| 17 | D14/RX (UART2) | ESP32 TX2 |
| 18 | Audio OUT L | Amplificador IN L |
| 19 | Audio IN L | Preamp Guitarra 1 OUT |
| 20 | Audio IN R | Preamp Guitarra 2 OUT |
| 21 | AGND | Audio GND común |
| 39 | VIN (5V) | USB 5V |
| 40 | 3V3 Analog | - |
| USB | USB-MIDI | Controlador MIDI |

### Arduino UNO

| Pin Arduino | Función | Conecta a |
|-------------|---------|-----------|
| D0 (RX) | Serial RX | (Reservado) |
| D1 (TX) | Serial TX / MIDI OUT | Daisy Pin 15 |
| D2 | Digital IN | Footswitch 1 |
| D3 | Digital IN | Footswitch 2 |
| D4 | Digital IN | Footswitch 3 |
| D5 | Digital IN | Footswitch 4 |
| D6-D9 | Digital OUT | LEDs indicadores |
| A0 | Analog IN | Potenciómetro 1 |
| A1 | Analog IN | Potenciómetro 2 |
| A2 | Analog IN | Potenciómetro 3 |
| 5V | Power OUT | - |
| GND | Ground | GND común |

### ESP32

| Pin ESP32 | Función | Conecta a |
|-----------|---------|-----------|
| D16 (RX2) | UART2 RX | Daisy Pin 16 (TX) |
| D17 (TX2) | UART2 TX | Daisy Pin 17 (RX) |
| 3V3 | Power | - |
| GND | Ground | GND común |
| Bluetooth | BLE | iPad |

---

## 11. Notas Importantes

### Niveles de Voltaje

| Dispositivo | Voltaje Lógico | Tolerancia |
|-------------|----------------|------------|
| Daisy Seed | 3.3V | 5V tolerante en algunos pines |
| ESP32 | 3.3V | **NO** es 5V tolerante |
| Arduino UNO | 5V | - |

**⚠️ IMPORTANTE**: La comunicación Arduino → Daisy es segura (5V → 3.3V tolerante).
Pero si conectas Arduino directamente al ESP32, necesitas un divisor de voltaje.

### Divisor de Voltaje (si es necesario)

```
Arduino 5V ────[1kΩ]────┬────► ESP32 (3.3V)
                        │
                      [2kΩ]
                        │
                       GND

Fórmula: Vout = Vin × R2/(R1+R2) = 5V × 2k/(1k+2k) = 3.33V
```

### Tierras Comunes

**CRÍTICO**: Todas las tierras (GND) deben estar conectadas entre sí:
- Daisy Seed GND
- ESP32 GND
- Arduino GND
- Amplificador GND (señal, no potencia)
- Preamps GND

La tierra de potencia del amplificador (24V) puede estar separada pero debe tener un punto común.

---

*Anterior: [03-ENTORNO-DESARROLLO.md](./03-ENTORNO-DESARROLLO.md)*
*Siguiente: [05-CIRCUITO-GUITARRA.md](./05-CIRCUITO-GUITARRA.md)*
