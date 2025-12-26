# 🎸 Circuito de Entrada para Guitarras (Preamp/Buffer)

Este circuito adapta la señal de alta impedancia de una guitarra eléctrica al nivel de línea que espera el Daisy Seed.

---

## 1. ¿Por Qué Necesitas Este Circuito?

### El Problema

| Característica | Guitarra Eléctrica | Daisy Seed Espera |
|----------------|-------------------|-------------------|
| Impedancia | ~500kΩ - 1MΩ | ~10kΩ |
| Nivel de señal | ~100mV - 500mV pico | ~1V pico (línea) |
| Rango de voltaje | Centrado en 0V | 0V a 3.3V |

### La Solución

Un circuito preamp/buffer que:
1. **Alta impedancia de entrada** (1MΩ) - No carga la guitarra
2. **Ganancia** - Amplifica la señal al nivel de línea
3. **Bias de voltaje** - Centra la señal en ~1.65V (mitad de 3.3V)
4. **Baja impedancia de salida** - Puede alimentar el ADC del Daisy

---

## 2. Esquemático del Circuito

```
                        PREAMP PARA GUITARRA (1 canal)
                        ==============================
                        
                                    +9V
                                     │
                                     │
                              ┌──────┴──────┐
                              │             │
                             [R5]         [C5]
                             22kΩ         100µF
                              │             │
                              ├─────────────┤
                              │             │
                              │    +4.5V    │ (Bias)
                              │      │      │
                             [R6]    │    [C6]
                             22kΩ    │    47µF
                              │      │      │
                              │      │      │
                             GND     │     GND
                                     │
                                     │
    GUITARRA                         │
    ════════                         │
                                     │
       ┌──────┐                      │
    ───┤ JACK ├───[C1]───┬───[R1]────┼────────────────────────────────┐
       │ 1/4" │   100nF  │   1MΩ     │                                │
       └──┬───┘          │           │                                │
          │             [R2]         │                                │
         GND            2.2MΩ        │                                │
                         │           │                                │
                        GND          │                                │
                                     │                                │
                                     │      TL072 (1/2)               │
                                     │    ┌─────────────┐             │
                                     │    │             │             │
                                     └────┤2 (-)    1(+)├─────+9V     │
                                          │      U1A    │             │
                              ┌───────────┤3 (+)        ├─────GND     │
                              │           │         OUT1├──┬──────────┘
                              │           └─────────────┘  │
                              │                            │
                              │                           [R3]
                              │                           100kΩ
                              │                            │
                              └────────────────────────────┤
                                                           │
                                                          [R4]
                                                          10kΩ
                                                           │
                                                          GND
                                                          
                                                          
                              OUT1
                               │
                               │
                              [C2]
                              100nF
                               │
                               │      TL072 (2/2)
                               │    ┌─────────────┐
                               │    │             │
                               └────┤5 (-)       8├─────+9V
                                    │      U1B    │
                    +4.5V ──────────┤6 (+)       4├─────GND
                    (Bias)          │         OUT2├──┬──[R7]──┬──► AL DAISY SEED
                                    └─────────────┘  │  470Ω  │    (Audio IN)
                                                     │        │
                                                    [C3]     [C4]
                                                    100nF    100pF
                                                     │        │
                                                    GND      GND
                                                    
                                                    
PROTECCIÓN DE ENTRADA (Opcional pero recomendada):

    Antes de C1, agregar:
    
    GUITARRA ───┬───[D1]───► +9V
                │
                ├───[D2]───► GND
                │
                └───► C1
                
    D1, D2 = 1N4148 (diodos de protección)
```

---

## 3. Lista de Componentes (Por Canal)

| Ref | Componente | Valor | Cantidad | Notas |
|-----|------------|-------|----------|-------|
| R1 | Resistencia | 1MΩ | 1 | Impedancia de entrada |
| R2 | Resistencia | 2.2MΩ | 1 | Bias de entrada |
| R3 | Resistencia | 100kΩ | 1 | Ganancia (feedback) |
| R4 | Resistencia | 10kΩ | 1 | Ganancia (input) |
| R5, R6 | Resistencia | 22kΩ | 2 | Divisor para bias 4.5V |
| R7 | Resistencia | 470Ω | 1 | Protección de salida |
| C1, C2, C3 | Capacitor | 100nF | 3 | Acoplamiento AC |
| C4 | Capacitor | 100pF | 1 | Filtro de alta frecuencia |
| C5 | Capacitor electrolítico | 100µF | 1 | Bypass fuente |
| C6 | Capacitor electrolítico | 47µF | 1 | Bypass bias |
| D1, D2 | Diodo | 1N4148 | 2 | Protección (opcional) |
| U1 | Op-Amp | TL072 | 1 | Dual op-amp (2 canales) |
| J1 | Jack | 1/4" mono | 1 | Entrada guitarra |

**Para 2 guitarras**: Necesitas 2 circuitos completos, o sea 2x TL072 (o 1x TL074 que tiene 4 op-amps).

---

## 4. Cálculos

### Ganancia del Primer Etapa (Inversor)

```
Ganancia = -R3/R4 = -100kΩ/10kΩ = -10

Señal de entrada: 100mV pico (guitarra típica)
Señal de salida: 1V pico (nivel de línea)
```

### Voltaje de Bias

```
Vbias = 9V × R6/(R5+R6) = 9V × 22k/(22k+22k) = 4.5V

Este voltaje centra la señal para que oscile entre ~3.5V y ~5.5V
después del primer op-amp.
```

### Segunda Etapa (Buffer/Seguidor)

```
La segunda etapa es un seguidor de voltaje (ganancia = 1).
Su propósito es:
1. Aislar el primer op-amp de la carga
2. Agregar el bias de 4.5V para centrar en el rango del Daisy
3. Proporcionar baja impedancia de salida
```

---

## 5. Construcción Paso a Paso

### Paso 1: Preparar la PCB

1. Usa una PCB perforada de 5x7 cm
2. Marca las posiciones de los componentes con lápiz
3. El TL072 va en el centro con un socket DIP-8

### Paso 2: Soldar el Socket del Op-Amp

```
Vista superior del TL072:

        ┌───∪───┐
  OUT1  │1     8│  VCC (+9V)
   -IN1 │2     7│  OUT2
   +IN1 │3     6│  -IN2
   VEE  │4     5│  +IN2
        └───────┘
   (GND)
```

1. Coloca el socket DIP-8 en la PCB
2. Suelda los pines 4 (GND) y 8 (VCC) primero
3. Suelda los demás pines

### Paso 3: Soldar el Divisor de Voltaje (Bias)

1. Conecta R5 (22kΩ) entre +9V y un punto común
2. Conecta R6 (22kΩ) entre ese punto y GND
3. Conecta C6 (47µF) en paralelo con R6 (+ hacia el punto común)
4. Este punto común es tu +4.5V de bias

### Paso 4: Soldar la Primera Etapa

1. Conecta el jack de entrada
2. C1 (100nF) del jack al punto de entrada
3. R1 (1MΩ) del punto de entrada al pin 2 del TL072
4. R2 (2.2MΩ) del punto de entrada a GND
5. R3 (100kΩ) entre pin 1 y pin 2 (feedback)
6. R4 (10kΩ) entre el punto de entrada y el bias (+4.5V)

### Paso 5: Soldar la Segunda Etapa

1. C2 (100nF) del pin 1 al pin 5
2. Conecta pin 6 al bias (+4.5V)
3. Conecta pin 5 y pin 7 juntos (seguidor de voltaje)
4. R7 (470Ω) del pin 7 a la salida
5. C3 (100nF) de la salida a GND
6. C4 (100pF) de la salida a GND

### Paso 6: Bypass de Alimentación

1. C5 (100µF) entre +9V y GND, lo más cerca posible del pin 8

### Paso 7: Conectar la Alimentación

1. +9V al pin 8 del TL072
2. GND al pin 4 del TL072

### Paso 8: Insertar el TL072

1. **IMPORTANTE**: Verifica la orientación (muesca hacia arriba)
2. Inserta el chip en el socket

---

## 6. Diagrama de PCB Sugerido

```
PCB PERFORADA 5x7 cm - VISTA SUPERIOR
=====================================

     1   2   3   4   5   6   7   8   9  10  11  12  13  14  15
   ┌───────────────────────────────────────────────────────────┐
 A │ ○   ○   ○   ○   ○   ○   ○   ○   ○   ○   ○   ○   ○   ○   ○ │
   │                                                           │
 B │ ○   ○   ○   ○   ○   ○   ○   ○   ○   ○   ○   ○   ○   ○   ○ │
   │     +9V━━━━━━━━[R5]━━━━┓                                  │
 C │ ○   ●   ○   ○   ○   ○   ●   ○   ○   ○   ○   ○   ○   ○   ○ │
   │                        ┃                                  │
 D │ ○   ○   ○   ○   ○   ○   ●━━[C6]━━●   ○   ○   ○   ○   ○   ○ │
   │                        ┃        GND                       │
 E │ ○   ○   ○   ○   ○   ○   ●━━[R6]━━●   ○   ○   ○   ○   ○   ○ │
   │                     +4.5V       GND                       │
 F │ ○   ○   ○   ○   ○   ○   ○   ○   ○   ○   ○   ○   ○   ○   ○ │
   │                                                           │
 G │ ○   ○   ○   ○   ┌─────────────┐   ○   ○   ○   ○   ○   ○   ○ │
   │                 │   TL072     │                           │
 H │ ○   ○   ○   ○   │ 1  2  3  4  │   ○   ○   ○   ○   ○   ○   ○ │
   │                 │ 8  7  6  5  │                           │
 I │ ○   ○   ○   ○   └─────────────┘   ○   ○   ○   ○   ○   ○   ○ │
   │                                                           │
 J │ ○   ○   ○   ○   ○   ○   ○   ○   ○   ○   ○   ○   ○   ○   ○ │
   │                                                           │
 K │ ○   ○   ○   ○   ○   ○   ○   ○   ○   ○   ○   ○   ○   ○   ○ │
   │ IN━━[C1]━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━OUT │
 L │ ●   ○   ○   ○   ○   ○   ○   ○   ○   ○   ○   ○   ○   ○   ● │
   │                                                           │
   └───────────────────────────────────────────────────────────┘
   
   ● = Punto de conexión importante
   ○ = Agujero disponible
```

---

## 7. Pruebas

### Prueba 1: Verificar Alimentación

1. **Sin el TL072 insertado**
2. Conecta la fuente de 9V
3. Mide con multímetro:
   - Entre +9V y GND: debe ser ~9V
   - Entre +4.5V y GND: debe ser ~4.5V
4. Si está bien, desconecta y procede

### Prueba 2: Verificar Op-Amp

1. Inserta el TL072
2. Conecta la fuente de 9V
3. Mide el voltaje en la salida (sin entrada): debe ser ~4.5V
4. Si es muy diferente, revisa las conexiones

### Prueba 3: Prueba de Audio

1. Conecta una guitarra a la entrada
2. Conecta la salida a un amplificador o auriculares (con cuidado del volumen)
3. Toca la guitarra - deberías escuchar el sonido amplificado
4. Si hay ruido excesivo, verifica las tierras

### Prueba 4: Verificar Nivel de Salida

1. Conecta un osciloscopio o multímetro AC a la salida
2. Toca la guitarra fuerte
3. El voltaje pico debería ser ~1-2V
4. El voltaje DC debería ser ~4.5V

---

## 8. Conexión al Daisy Seed

```
PREAMP GUITARRA 1                    DAISY SEED
=================                    ==========

Salida ──────────────────────────► Pin 19 (Audio IN L)
GND ─────────────────────────────► Pin 21 (AGND)


PREAMP GUITARRA 2                    DAISY SEED
=================                    ==========

Salida ──────────────────────────► Pin 20 (Audio IN R)
GND ─────────────────────────────► Pin 21 (AGND)
```

**Nota sobre el nivel de voltaje:**

El Daisy Seed espera señales entre 0V y 3.3V, centradas en ~1.65V.
Nuestro circuito produce señales centradas en ~4.5V.

**Solución**: Agregar un divisor de voltaje en la salida:

```
Salida Preamp ────[10kΩ]────┬────► Daisy Audio IN
                            │
                          [15kΩ]
                            │
                           GND

Esto reduce el voltaje: 4.5V × 15k/(10k+15k) = 2.7V (dentro del rango)
```

---

## 9. Alternativa: Circuito Simplificado

Si quieres algo más simple (menos componentes, menos ganancia):

```
BUFFER SIMPLE (Sin ganancia)
============================

GUITARRA                                      AL DAISY
════════                                      ════════

   ┌──────┐                TL072
───┤ JACK ├───[C1]───┬────┤+ (3)
   │ 1/4" │   100nF  │    │      ├────[R]────► Audio IN
   └──┬───┘         [R1]  │      │    470Ω
      │             1MΩ   ├──────┤
     GND             │    │- (2) │
                    GND   └──────┘
                    
                    +9V al pin 8
                    GND al pin 4
                    
Este circuito solo bufferiza (ganancia = 1).
Útil si tu guitarra tiene pastillas activas o alto output.
```

---

## 10. Troubleshooting

| Problema | Posible Causa | Solución |
|----------|---------------|----------|
| No hay sonido | TL072 mal insertado | Verificar orientación |
| No hay sonido | Soldadura fría | Retocar soldaduras |
| Mucho ruido | Tierra mal conectada | Verificar todas las tierras |
| Mucho ruido | Cable de guitarra malo | Probar otro cable |
| Distorsión | Ganancia muy alta | Reducir R3 o aumentar R4 |
| Sonido débil | Ganancia muy baja | Aumentar R3 o reducir R4 |
| Zumbido 60Hz | Interferencia | Blindar el circuito |
| Op-amp caliente | Cortocircuito | Desconectar y revisar |

---

## Referencias

- [Electro-Smith Forum: Interfacing Guitar to Daisy Seed](https://forum.electro-smith.com/t/interfacing-guitar-to-daisy-seed/333)
- [Electro-Smith Forum: Guitar Pedal Schematic](https://forum.electro-smith.com/t/guitar-pedal-petal-schematic/194)
- [TL072 Datasheet](https://www.ti.com/product/TL072)

---

*Anterior: [04-ESQUEMAS-CONEXION.md](./04-ESQUEMAS-CONEXION.md)*
*Siguiente: [06-CIRCUITO-MIDI.md](./06-CIRCUITO-MIDI.md)*
