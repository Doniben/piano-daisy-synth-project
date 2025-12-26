# 🎹 Circuito MIDI IN

Este circuito permite recibir señales MIDI desde un controlador con salida MIDI DIN de 5 pines.

**Nota**: Si tu controlador MIDI tiene salida USB, puedes conectarlo directamente al Daisy Seed por USB y omitir este circuito.

---

## 1. ¿Por Qué un Optoacoplador?

El estándar MIDI usa un **optoacoplador** para:
1. **Aislamiento eléctrico** - Evita ground loops y ruido
2. **Protección** - Protege el receptor de voltajes incorrectos
3. **Estándar** - Es parte de la especificación MIDI oficial

---

## 2. Esquemático del Circuito

```
                    CIRCUITO MIDI IN
                    ================
                    
    CONECTOR DIN 5 PINES                           AL DAISY SEED
    (Vista desde atrás)                            Pin 15 (RX)
                                                        │
         ┌─────────┐                                    │
         │    2    │ (blindaje/tierra)                  │
         │  5   4  │                                    │
         │ 1     3 │                                    │
         └─────────┘                                    │
              │ │                                       │
              │ │                                       │
    Pin 5 ────┘ └──── Pin 4                            │
      │              │                                  │
      │              │                                  │
     [D1]           [R1]                               │
    1N4148          220Ω                               │
      │              │                                  │
      │              │                                  │
      └──────┬───────┘                                 │
             │                                         │
             │    6N138                                │
             │   ┌─────────┐                           │
             │   │ 1     8 │─── NC                     │
             └───┤ 2     7 │─── VCC (+3.3V)            │
                 │         │      │                    │
            NC ──┤ 3     6 │──────┼────────────────────┘
                 │         │      │
           GND ──┤ 4     5 │──[R2]┘
                 └─────────┘  10kΩ
                 
                 
DIAGRAMA DETALLADO:
==================

                                    +3.3V (del Daisy Seed)
                                       │
                                       │
                                      [R2]
                                      10kΩ
                                       │
    MIDI IN                            │
    Pin 4 ────[R1]────┐                │
              220Ω    │                │
                      │    6N138       │
                      │   ┌──∪──┐      │
    MIDI IN           └───┤2   7├──────┤
    Pin 5 ────[D1]────────┤     │      │
             1N4148       │     │      │
                     NC ──┤3   6├──────┼────────► AL DAISY SEED
                          │     │      │          Pin 15 (D14/RX)
                    GND ──┤4   5├──────┘
                          └─────┘
                          
                          
PINOUT DEL 6N138:
================

        ┌───∪───┐
   NC   │1     8│  NC
  ANODE │2     7│  VCC
   NC   │3     6│  OUTPUT
  CATH  │4     5│  GND/VE
        └───────┘
        
Pin 2: Ánodo del LED interno (entrada +)
Pin 4: Cátodo del LED interno (entrada -)
Pin 5: Ground / Emisor
Pin 6: Salida (colector)
Pin 7: VCC
```

---

## 3. Lista de Componentes

| Ref | Componente | Valor | Cantidad | Notas |
|-----|------------|-------|----------|-------|
| U1 | Optoacoplador | 6N138 | 1 | También sirve 6N139, H11L1 |
| R1 | Resistencia | 220Ω | 1 | Limita corriente al LED |
| R2 | Resistencia | 10kΩ | 1 | Pull-up de salida |
| D1 | Diodo | 1N4148 | 1 | Protección de polaridad inversa |
| J1 | Conector DIN | 5 pines hembra | 1 | Entrada MIDI estándar |
| - | Socket DIP-8 | - | 1 | Para el 6N138 |

---

## 4. Conector MIDI DIN - Pinout

```
VISTA DESDE ATRÁS DEL CONECTOR (donde soldas)
=============================================

            ┌─────────┐
            │    2    │  ← Pin 2: Blindaje (a veces conectado a GND)
            │         │
            │  5   4  │  ← Pin 4: Corriente MIDI (+)
            │         │     Pin 5: Corriente MIDI (-)
            │ 1     3 │  ← Pin 1 y 3: No usados en MIDI IN
            └─────────┘


VISTA DESDE EL FRENTE (donde entra el cable)
============================================

            ┌─────────┐
            │    2    │
            │         │
            │  4   5  │  ← Nota: 4 y 5 están invertidos
            │         │
            │ 3     1 │
            └─────────┘
```

**Importante**: Los pines 4 y 5 están invertidos dependiendo de si miras el conector desde el frente o desde atrás. Siempre verifica con un multímetro.

---

## 5. Construcción Paso a Paso

### Paso 1: Preparar la PCB

1. Usa una PCB perforada pequeña (3x5 cm es suficiente)
2. Marca las posiciones del socket y el conector DIN

### Paso 2: Soldar el Socket del 6N138

```
Vista superior del socket:

        ┌───∪───┐
   NC   │1     8│  NC
 ANODE  │2     7│  VCC
   NC   │3     6│  OUT
  CATH  │4     5│  GND
        └───────┘
```

1. Coloca el socket DIP-8 en la PCB
2. Suelda primero los pines de las esquinas (1, 4, 5, 8)
3. Suelda los demás pines

### Paso 3: Soldar las Resistencias

1. **R1 (220Ω)**: Un extremo al pin 4 del conector DIN, otro al pin 2 del socket
2. **R2 (10kΩ)**: Un extremo al pin 5 del socket, otro al pin 7 del socket

### Paso 4: Soldar el Diodo

1. **D1 (1N4148)**: 
   - Cátodo (banda) hacia el pin 2 del socket
   - Ánodo hacia el pin 5 del conector DIN

**⚠️ IMPORTANTE**: La orientación del diodo es crítica. La banda marca el cátodo.

```
1N4148:
═══════

    Ánodo          Cátodo
      │    ┌───┐     │
      ├────┤ ▶ ├─────┤
      │    └───┘     │
            ↑
          Banda
```

### Paso 5: Soldar el Conector DIN

1. Identifica los pines 4 y 5 del conector
2. Pin 4 → a través de R1 → pin 2 del socket
3. Pin 5 → a través de D1 → pin 4 del socket (cátodo del opto)

### Paso 6: Conexiones de Alimentación

1. Pin 7 del socket → +3.3V (del Daisy Seed)
2. Pin 5 del socket → GND

### Paso 7: Conexión de Salida

1. Pin 6 del socket → Pin 15 del Daisy Seed (D14/RX)

### Paso 8: Insertar el 6N138

1. Verifica la orientación (muesca hacia arriba)
2. Inserta el chip en el socket

---

## 6. Diagrama de PCB Sugerido

```
PCB PERFORADA 3x5 cm - VISTA SUPERIOR
=====================================

     1   2   3   4   5   6   7   8   9  10
   ┌───────────────────────────────────────┐
 A │ ○   ○   ○   ○   ○   ○   ○   ○   ○   ○ │
   │                                       │
 B │ ○   ○   ○   ○   ○   ○   ○   ○   ○   ○ │
   │         +3.3V                         │
 C │ ○   ○   ●━━━━━━━━━━━━━━━━━━━━━●   ○   │
   │         ┃                    ┃        │
 D │ ○   ○   ┃   ┌─────────┐      ┃   ○   ○ │
   │         ┃   │  6N138  │      ┃        │
 E │ ○   ○   ┃   │ 1 2 3 4 │      ┃   ○   ○ │
   │         ┃   │ 8 7 6 5 │      ┃        │
 F │ ○   ○   ┃   └─────────┘      ┃   ○   ○ │
   │         ┃         ┃          ┃        │
 G │ ○   ○   ┗━━━━━━━━━╋━━━━━━━━━━┛   ○   ○ │
   │                   ┃                   │
 H │ ○   ○   ○   ○   ○ ┃   ○   ○   ○   ○   │
   │                   ┃                   │
 I │ ○   ○   ○   ○   ○ ●━━━━━━━━━━━━━━► OUT│
   │                   ┃          (al Daisy)│
 J │ ○   ○   ○   ○   ○ ┃   ○   ○   ○   ○   │
   │                  GND                  │
   └───────────────────────────────────────┘
   
   DIN CONNECTOR (lado izquierdo de la PCB)
```

---

## 7. Pruebas

### Prueba 1: Verificar Alimentación

1. **Sin el 6N138 insertado**
2. Conecta +3.3V y GND
3. Mide con multímetro:
   - Entre pin 7 del socket y GND: debe ser ~3.3V
4. Si está bien, desconecta

### Prueba 2: Verificar Continuidad

1. Con multímetro en modo continuidad:
   - Pin 4 DIN → R1 → Pin 2 socket: debe haber continuidad
   - Pin 5 DIN → D1 → Pin 4 socket: debe haber continuidad (en una dirección)
   - Pin 6 socket → salida: debe haber continuidad

### Prueba 3: Prueba con MIDI

1. Inserta el 6N138
2. Conecta alimentación
3. Conecta un controlador MIDI
4. Conecta la salida al Daisy Seed
5. Envía notas MIDI - el Daisy debería recibirlas

---

## 8. Conexión al Daisy Seed

```
CIRCUITO MIDI IN                     DAISY SEED
================                     ==========

Pin 6 (OUT) ─────────────────────► Pin 15 (D14/RX UART1)
+3.3V ◄──────────────────────────── Pin 1 (3V3 Digital)
GND ─────────────────────────────── Pin 2 (GND)
```

---

## 9. Configuración de Software

En el código del Daisy Seed, configura UART1 para recibir MIDI:

```cpp
// En tu código de Daisy
#include "daisy_seed.h"

DaisySeed hw;

// Configurar UART para MIDI (31250 baud)
void InitMidi() {
    // UART1 está en pines D13 (TX) y D14 (RX)
    UartHandler::Config uart_config;
    uart_config.baudrate = 31250;  // MIDI estándar
    uart_config.periph = UartHandler::Config::Peripheral::USART_1;
    uart_config.pin_config.tx = {DSY_GPIOB, 6};  // Pin D13
    uart_config.pin_config.rx = {DSY_GPIOB, 7};  // Pin D14
    
    hw.uart.Init(uart_config);
}

// Leer bytes MIDI
void ProcessMidi() {
    while(hw.uart.Readable()) {
        uint8_t byte = hw.uart.PopRx();
        // Procesar byte MIDI...
    }
}
```

---

## 10. Alternativa: USB-MIDI (Sin Circuito)

Si tu controlador MIDI tiene salida USB, es mucho más simple:

```
CONTROLADOR MIDI                     DAISY SEED
================                     ==========

USB OUT ─────────────────────────► USB (directo)
```

El Daisy Seed puede actuar como USB Host y recibir MIDI directamente.

**Ventajas de USB-MIDI:**
- No necesitas construir circuito
- Más confiable
- Soporta más funciones MIDI

**Desventajas:**
- Ocupa el puerto USB del Daisy
- No puedes programar el Daisy mientras está conectado el controlador

---

## 11. Circuito MIDI THRU (Opcional)

Si quieres pasar la señal MIDI a otro dispositivo:

```
                                    +5V
                                     │
                                    [R3]
                                    220Ω
                                     │
    MIDI IN                          │
    ────────────────────────────────┬┴──────► MIDI THRU Pin 4
                                    │
                                   [R4]
                                   220Ω
                                    │
                                   GND ─────► MIDI THRU Pin 5
```

---

## 12. Troubleshooting

| Problema | Posible Causa | Solución |
|----------|---------------|----------|
| No recibe MIDI | 6N138 mal orientado | Verificar muesca |
| No recibe MIDI | Pines DIN invertidos | Verificar con multímetro |
| No recibe MIDI | Diodo al revés | Verificar banda del 1N4148 |
| Notas perdidas | Baudrate incorrecto | Verificar 31250 baud |
| Ruido/datos basura | Mala conexión GND | Verificar tierras |
| Funciona intermitente | Soldadura fría | Retocar soldaduras |

---

## 13. Referencias

- [MIDI Electrical Specification](https://www.midi.org/specifications/midi1-specifications/midi-1-0-electrical-specification)
- [6N138 Datasheet](https://www.vishay.com/docs/83606/6n138.pdf)
- [Electro-Smith Forum: MIDI Input Circuit](https://forum.electro-smith.com/t/midi-input-circuit-for-daisy-seed-what-am-i-missing/8778)

---

*Anterior: [05-CIRCUITO-GUITARRA.md](./05-CIRCUITO-GUITARRA.md)*
*Siguiente: [07-AMPLIFICACION.md](./07-AMPLIFICACION.md)*
