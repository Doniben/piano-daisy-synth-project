# 🔊 Sistema de Amplificación

Este documento cubre la selección, conexión y configuración del sistema de amplificación con parlantes coaxiales integrados y salida para monitores externos.

---

## 1. Arquitectura de Audio

```
                    FLUJO DE AUDIO
                    ==============
                    
    DAISY SEED                      SPLITTER              AMPLIFICADOR
    ==========                      =======               ============
                                    
    Audio OUT L ────────────────────┬──────────────────► INPUT L
                                    │
                                    └──────────────────► JACK EXTERNO L
                                    
    Audio OUT R ────────────────────┬──────────────────► INPUT R
                                    │
                                    └──────────────────► JACK EXTERNO R
                                    
    AGND ───────────────────────────┴──────────────────► GND
    
    
                                    AMPLIFICADOR         PARLANTES
                                    ============         =========
                                    
                                    OUTPUT L+ ──────────► Parlante L (+)
                                    OUTPUT L- ──────────► Parlante L (-)
                                    
                                    OUTPUT R+ ──────────► Parlante R (+)
                                    OUTPUT R- ──────────► Parlante R (-)
```

---

## 2. Selección del Amplificador

### Opción Recomendada: TPA3116D2

| Especificación | Valor |
|----------------|-------|
| Potencia | 2x50W @ 4Ω / 2x30W @ 8Ω |
| Voltaje de operación | 12-24V DC |
| Eficiencia | >90% (Clase D) |
| THD+N | <0.1% @ 1W |
| SNR | >100dB |
| Precio aproximado | $200-400 MXN |

### Alternativas

| Modelo | Potencia | Precio MXN | Notas |
|--------|----------|------------|-------|
| TPA3116D2 2x50W | 2x50W | $200-300 | Básico, suficiente |
| TPA3116D2 2.1 | 2x50W + 100W sub | $300-400 | Si agregas subwoofer |
| TPA3255 | 2x150W | $500-700 | Para uso exterior |
| TDA7498E | 2x160W | $400-600 | Alternativa potente |

### Qué Buscar al Comprar

1. **Entrada de audio**: 3.5mm o RCA (ambos funcionan)
2. **Control de volumen**: Preferible que tenga potenciómetro integrado
3. **Protecciones**: Sobrecorriente, sobrecalentamiento, cortocircuito
4. **Disipador**: Debe tener disipador de aluminio

---

## 3. Selección de Parlantes Coaxiales

### Especificaciones Recomendadas

| Especificación | Valor Recomendado |
|----------------|-------------------|
| Tamaño | 5.25" (13cm) o 6.5" (16.5cm) |
| Impedancia | 4Ω (más común) u 8Ω |
| Potencia RMS | 30-50W mínimo |
| Sensibilidad | >88dB/W/m |
| Respuesta de frecuencia | 60Hz - 20kHz |

### Opciones por Presupuesto

**Económica (~$400-600 MXN el par):**
- Parlantes coaxiales genéricos de car audio
- Buscar: "bocinas coaxiales 6.5 pulgadas"

**Media (~$600-1,000 MXN el par):**
- Pioneer TS-G1620F (6.5")
- JBL Stage 602 (6.5")
- Kenwood KFC-1666S (6.5")

**Alta (~$1,000-1,500 MXN el par):**
- JBL GTO629 (6.5")
- Pioneer TS-A1680F (6.5")
- Focal RCX-165 (6.5")

### Consideraciones para tu Sala (32m²)

Para una sala de 4x8 metros:
- **Potencia mínima**: 2x30W es suficiente para escucha normal
- **Potencia recomendada**: 2x50W para tener headroom
- **Para uso exterior**: 2x100W+ es mejor

---

## 4. Fuente de Alimentación

### Para TPA3116D2 2x50W

| Especificación | Valor |
|----------------|-------|
| Voltaje | 24V DC |
| Corriente | 5A mínimo |
| Potencia | 120W mínimo |
| Tipo | Switching (más eficiente) |

### Opciones

1. **Fuente switching 24V 5A** (~$200-350 MXN)
   - Buscar: "fuente switching 24v 5a"
   - Verificar que tenga certificación de seguridad

2. **Adaptador de laptop reciclado**
   - Muchos laptops usan 19V, que funciona (menos potencia)
   - Verificar corriente suficiente (3A+)

3. **Para portabilidad: Batería**
   - Batería LiPo 6S (22.2V nominal)
   - Necesita BMS y cargador
   - Más complejo pero permite uso sin enchufe

---

## 5. Esquema de Conexión Completo

```
                    SISTEMA DE AMPLIFICACIÓN COMPLETO
                    ==================================

    ┌─────────────────────────────────────────────────────────────────────┐
    │                                                                     │
    │   DAISY SEED                                                        │
    │   ==========                                                        │
    │                                                                     │
    │   Pin 18 (OUT L) ────┬────────────────────────────────────────┐    │
    │                      │                                        │    │
    │   Pin 21 (OUT R) ────┼──┬─────────────────────────────────────┼──┐ │
    │                      │  │                                     │  │ │
    │   Pin 21 (AGND) ─────┼──┼──┬──────────────────────────────────┼──┼─┤
    │                      │  │  │                                  │  │ │
    │                      │  │  │                                  │  │ │
    │   ┌──────────────────┼──┼──┼──────────────────────────────────┼──┼─┼───┐
    │   │  SPLITTER        │  │  │                                  │  │ │   │
    │   │  (Opcional)      │  │  │                                  │  │ │   │
    │   │                  │  │  │                                  │  │ │   │
    │   │  IN L ◄──────────┘  │  │                                  │  │ │   │
    │   │  IN R ◄─────────────┘  │                                  │  │ │   │
    │   │  GND ◄─────────────────┘                                  │  │ │   │
    │   │                                                           │  │ │   │
    │   │  OUT1 L ──────────────────────────────────────────────────┘  │ │   │
    │   │  OUT1 R ─────────────────────────────────────────────────────┘ │   │
    │   │  OUT1 GND ─────────────────────────────────────────────────────┘   │
    │   │                                                                    │
    │   │  OUT2 L ──────────────────────────────────────► JACK EXTERNO TIP   │
    │   │  OUT2 R ──────────────────────────────────────► JACK EXTERNO RING  │
    │   │  OUT2 GND ────────────────────────────────────► JACK EXTERNO SLEEVE│
    │   │                                                                    │
    │   └────────────────────────────────────────────────────────────────────┘
    │                                                                     │
    │                                                                     │
    │   ┌─────────────────────────────────────────────────────────────┐  │
    │   │  AMPLIFICADOR TPA3116D2                                     │  │
    │   │                                                             │  │
    │   │  INPUT L ◄───────────────────────────────────────────────── │  │
    │   │  INPUT R ◄───────────────────────────────────────────────── │  │
    │   │  INPUT GND ◄─────────────────────────────────────────────── │  │
    │   │                                                             │  │
    │   │  VCC (+24V) ◄──────────────────────── FUENTE 24V (+)        │  │
    │   │  GND ◄─────────────────────────────── FUENTE 24V (-)        │  │
    │   │                                                             │  │
    │   │  OUT L+ ─────────────────────────────► PARLANTE L (+)       │  │
    │   │  OUT L- ─────────────────────────────► PARLANTE L (-)       │  │
    │   │  OUT R+ ─────────────────────────────► PARLANTE R (+)       │  │
    │   │  OUT R- ─────────────────────────────► PARLANTE R (-)       │  │
    │   │                                                             │  │
    │   └─────────────────────────────────────────────────────────────┘  │
    │                                                                     │
    └─────────────────────────────────────────────────────────────────────┘
```

---

## 6. Circuito Splitter de Audio

Para tener salida a parlantes internos Y salida externa simultánea:

```
SPLITTER DE AUDIO PASIVO
========================

                    Desde Daisy OUT L
                           │
                           │
                    ┌──────┴──────┐
                    │             │
                   [R1]          [R2]
                   1kΩ           1kΩ
                    │             │
                    │             │
                    ▼             ▼
              Al Amplificador   Al Jack Externo
              (parlantes)       (monitores)


VERSIÓN COMPLETA (Estéreo):

    Daisy OUT L ────┬────[1kΩ]────► Amplificador IN L
                    │
                    └────[1kΩ]────► Jack Externo TIP
                    
    Daisy OUT R ────┬────[1kΩ]────► Amplificador IN R
                    │
                    └────[1kΩ]────► Jack Externo RING
                    
    Daisy AGND ─────┴─────────────► Amplificador GND
                    │
                    └─────────────► Jack Externo SLEEVE
```

**Nota**: Las resistencias de 1kΩ evitan que una salida afecte a la otra. Si no usas el splitter, conecta directamente.

---

## 7. Conexión del Amplificador TPA3116D2

### Pinout Típico del Módulo

```
MÓDULO TPA3116D2 - VISTA SUPERIOR
=================================

    ┌─────────────────────────────────────┐
    │                                     │
    │   [DISIPADOR DE ALUMINIO]           │
    │                                     │
    │   ┌─────────────────────────────┐   │
    │   │                             │   │
    │   │      TPA3116D2 CHIP         │   │
    │   │                             │   │
    │   └─────────────────────────────┘   │
    │                                     │
    │   ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○   │
    │   │ │ │ │ │ │ │ │ │ │ │ │ │ │ │   │
    └───┼─┼─┼─┼─┼─┼─┼─┼─┼─┼─┼─┼─┼─┼─┼───┘
        │ │ │ │ │ │ │ │ │ │ │ │ │ │ │
        │ │ │ │ │ │ │ │ │ │ │ │ │ │ │
        │ │ │ │ │ │ │ │ │ │ │ │ │ │ └── R- (Parlante R -)
        │ │ │ │ │ │ │ │ │ │ │ │ │ └──── R+ (Parlante R +)
        │ │ │ │ │ │ │ │ │ │ │ │ └────── L- (Parlante L -)
        │ │ │ │ │ │ │ │ │ │ │ └──────── L+ (Parlante L +)
        │ │ │ │ │ │ │ │ │ │ └────────── GND (Alimentación -)
        │ │ │ │ │ │ │ │ │ └──────────── VCC (Alimentación +)
        │ │ │ │ │ │ │ │ └────────────── GND (Audio)
        │ │ │ │ │ │ │ └──────────────── IN R (Entrada R)
        │ │ │ │ │ │ └────────────────── IN L (Entrada L)
        │ │ │ │ │ └──────────────────── (Varía según modelo)
        │ │ │ │ └────────────────────── (Varía según modelo)
        │ │ │ └──────────────────────── (Varía según modelo)
        │ │ └────────────────────────── (Varía según modelo)
        │ └──────────────────────────── (Varía según modelo)
        └────────────────────────────── (Varía según modelo)

NOTA: El pinout exacto varía según el fabricante del módulo.
      SIEMPRE verifica con la documentación de tu módulo específico.
```

### Conexiones Típicas

| Terminal | Conectar a |
|----------|------------|
| VCC / V+ | Fuente 24V (+) |
| GND (power) | Fuente 24V (-) |
| IN L | Daisy Audio OUT L (o splitter) |
| IN R | Daisy Audio OUT R (o splitter) |
| GND (audio) | Daisy AGND |
| L+ | Parlante izquierdo (+) |
| L- | Parlante izquierdo (-) |
| R+ | Parlante derecho (+) |
| R- | Parlante derecho (-) |

---

## 8. Conexión de los Parlantes

### Parlantes Coaxiales - Identificación de Terminales

```
PARLANTE COAXIAL - VISTA TRASERA
================================

         ┌─────────────────┐
         │                 │
         │    IMÁN         │
         │                 │
         │   ┌───────┐     │
         │   │       │     │
         │   │ (+)   │     │  ← Terminal positivo (a veces rojo o marcado +)
         │   │       │     │
         │   │ (-)   │     │  ← Terminal negativo (a veces negro)
         │   │       │     │
         │   └───────┘     │
         │                 │
         └─────────────────┘
```

### Conexión en Puente (BTL) - Configuración Estándar

```
AMPLIFICADOR                         PARLANTES
============                         =========

    L+ ──────────────────────────────► Parlante L (+)
    L- ──────────────────────────────► Parlante L (-)
    
    R+ ──────────────────────────────► Parlante R (+)
    R- ──────────────────────────────► Parlante R (-)

⚠️ IMPORTANTE: 
- NO conectes L- o R- a tierra (GND)
- Cada parlante tiene su propio circuito (flotante)
- Esta es la configuración BTL (Bridge-Tied Load) estándar
```

### Verificar Polaridad

1. Conecta una batería de 1.5V momentáneamente al parlante
2. Si el cono se mueve hacia afuera → polaridad correcta
3. Si el cono se mueve hacia adentro → invierte los cables

---

## 9. Jack de Salida Externa

### Conexión del Jack 1/4" Estéreo (TRS)

```
JACK TRS 1/4" - VISTA LATERAL
=============================

                    ┌─────────────────────────────┐
                    │                             │
    SLEEVE (GND) ───┤                             │
                    │     ┌───────────────────────┤
    RING (R) ───────┤     │                       │
                    │     │     ┌─────────────────┤
    TIP (L) ────────┤     │     │                 │
                    │     │     │                 │
                    └─────┴─────┴─────────────────┘
                    
                    
CONEXIONES:
===========

    Splitter OUT2 L ────────────────► TIP
    Splitter OUT2 R ────────────────► RING
    Splitter GND ───────────────────► SLEEVE
```

---

## 10. Montaje Físico

### Consideraciones de Montaje

1. **Ventilación**: El amplificador genera calor. Asegura buena ventilación.
2. **Separación**: Mantén el amplificador alejado de los circuitos de audio sensibles.
3. **Cables de parlante**: Usa cable de calibre 16-18 AWG para parlantes.
4. **Cables de señal**: Usa cable blindado para las conexiones de audio.

### Sugerencia de Layout

```
LAYOUT SUGERIDO EN ENCLOSURE
============================

    ┌─────────────────────────────────────────────────────────────┐
    │                                                             │
    │   ┌─────────┐                              ┌─────────┐     │
    │   │PARLANTE │                              │PARLANTE │     │
    │   │   L     │                              │    R    │     │
    │   │         │                              │         │     │
    │   └─────────┘                              └─────────┘     │
    │                                                             │
    │   ┌─────────────────────────────────────────────────────┐   │
    │   │                                                     │   │
    │   │                    ESPACIO PARA                     │   │
    │   │                    CONTROLADOR MIDI                 │   │
    │   │                    (61 TECLAS)                      │   │
    │   │                                                     │   │
    │   └─────────────────────────────────────────────────────┘   │
    │                                                             │
    │   ┌───────────┐  ┌───────────┐  ┌───────────┐              │
    │   │  DAISY    │  │   ESP32   │  │AMPLIFICADOR│              │
    │   │  SEED     │  │           │  │ TPA3116   │              │
    │   └───────────┘  └───────────┘  └───────────┘              │
    │                                                             │
    │   ┌───────────┐  ┌───────────┐                             │
    │   │ PREAMP    │  │ PREAMP    │     [FUENTE 24V]            │
    │   │ GUIT 1    │  │ GUIT 2    │                             │
    │   └───────────┘  └───────────┘                             │
    │                                                             │
    │   ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○   │
    │   │ │ │ │ │ │ │ │ │ │ │ │ │ │ │ │ │ │ │ │ │ │ │ │ │ │ │   │
    │   JACKS: Guit1, Guit2, MIDI, Ext Out, Power               │
    │                                                             │
    └─────────────────────────────────────────────────────────────┘
```

---

## 11. Pruebas del Sistema de Audio

### Prueba 1: Amplificador Solo

1. Conecta la fuente de 24V al amplificador
2. Conecta los parlantes
3. Conecta un celular a la entrada de audio
4. Reproduce música a bajo volumen
5. Verifica que ambos parlantes suenen

### Prueba 2: Con Daisy Seed

1. Carga un programa de prueba en el Daisy (ej: generador de tono)
2. Conecta Daisy → Amplificador → Parlantes
3. Verifica que el sonido salga por ambos canales

### Prueba 3: Salida Externa

1. Conecta monitores externos al jack de salida
2. Verifica que suenen simultáneamente con los parlantes internos
3. Ajusta niveles si es necesario

---

## 12. Ajustes y Calibración

### Nivel de Salida del Daisy Seed

El Daisy Seed tiene salida de línea (~1Vrms). Si el volumen es muy bajo o muy alto:

```cpp
// En el código del Daisy, ajusta el nivel de salida
void AudioCallback(AudioHandle::InputBuffer in, 
                   AudioHandle::OutputBuffer out, 
                   size_t size) {
    float output_gain = 0.8f;  // Ajusta este valor (0.0 a 1.0)
    
    for(size_t i = 0; i < size; i++) {
        out[0][i] = synth_output_l * output_gain;
        out[1][i] = synth_output_r * output_gain;
    }
}
```

### Balance de Canales

Si un parlante suena más fuerte que el otro:
1. Verifica que los parlantes sean idénticos
2. Verifica las conexiones
3. Ajusta en software si es necesario

---

## 13. Troubleshooting

| Problema | Posible Causa | Solución |
|----------|---------------|----------|
| No hay sonido | Amplificador sin alimentación | Verificar fuente 24V |
| No hay sonido | Parlantes desconectados | Verificar conexiones |
| Sonido distorsionado | Volumen muy alto | Reducir ganancia |
| Sonido distorsionado | Fuente insuficiente | Usar fuente de más corriente |
| Zumbido 60Hz | Ground loop | Conectar todas las tierras |
| Un canal no suena | Cable suelto | Verificar conexiones |
| Amplificador caliente | Normal si <60°C | Mejorar ventilación si >60°C |
| Ruido al tocar controles | Interferencia | Blindar cables de señal |

---

## 14. Especificaciones Finales del Sistema

| Parámetro | Valor |
|-----------|-------|
| Potencia de salida | 2x50W @ 4Ω |
| Respuesta de frecuencia | 60Hz - 20kHz |
| THD+N | <0.5% @ 1W |
| SNR | >90dB |
| Impedancia de entrada | ~10kΩ |
| Voltaje de alimentación | 24V DC |
| Consumo máximo | ~100W |

---

*Anterior: [06-CIRCUITO-MIDI.md](./06-CIRCUITO-MIDI.md)*
*Siguiente: [08-GUIA-SOLDADURA.md](./08-GUIA-SOLDADURA.md)*
