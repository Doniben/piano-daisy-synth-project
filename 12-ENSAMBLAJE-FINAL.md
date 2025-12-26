# 🔧 Ensamblaje Final

Esta guía te lleva paso a paso por el ensamblaje completo del sistema.

---

## 1. Orden de Ensamblaje Recomendado

```
FASES DEL PROYECTO
==================

FASE 1: Prototipo en Breadboard
├── 1.1 Probar Daisy Seed solo
├── 1.2 Probar ESP32 solo
├── 1.3 Conectar Daisy ↔ ESP32
└── 1.4 Probar comunicación BLE con iPad

FASE 2: Circuitos de Audio
├── 2.1 Construir preamp guitarra 1
├── 2.2 Probar preamp con Daisy
├── 2.3 Construir preamp guitarra 2
└── 2.4 Probar ambas guitarras

FASE 3: Sistema de Amplificación
├── 3.1 Conectar amplificador
├── 3.2 Conectar parlantes
├── 3.3 Probar audio completo
└── 3.4 Agregar salida externa

FASE 4: Integración MIDI
├── 4.1 Conectar controlador MIDI
├── 4.2 Probar sintetizador
└── 4.3 Probar efectos con guitarra

FASE 5: Acabado (Opcional)
├── 5.1 Diseñar enclosure
├── 5.2 Montar componentes
└── 5.3 Cableado final
```

---

## 2. FASE 1: Prototipo en Breadboard

### 1.1 Probar Daisy Seed Solo

```
CONEXIÓN MÍNIMA DAISY SEED
==========================

    Daisy Seed              Auriculares/Amplificador
    ==========              ========================
    
    Pin 18 (OUT L) ─────────► Tip (L)
    Pin 21 (OUT R) ─────────► Ring (R)
    Pin 21 (AGND) ──────────► Sleeve (GND)
    
    USB ────────────────────► Computadora

PRUEBA:
1. Flashea el código del sintetizador
2. Conecta auriculares
3. Conecta un controlador MIDI USB
4. Toca notas - deberías escuchar sonido
```

### 1.2 Probar ESP32 Solo

```
CONEXIÓN MÍNIMA ESP32
=====================

    ESP32                   
    =====                   
    
    USB ────────────────────► Computadora

PRUEBA:
1. Sube el código del ESP32
2. Abre el Monitor Serial
3. Verifica "BLE MIDI listo"
4. Conecta desde iPad
5. Verifica "iPad conectado!"
```

### 1.3 Conectar Daisy ↔ ESP32

```
CONEXIÓN DAISY ↔ ESP32
======================

    Daisy Seed              ESP32
    ==========              =====
    
    Pin 16 (TX) ───────────► GPIO16 (RX2)
    Pin 17 (RX) ◄─────────── GPIO17 (TX2)
    Pin 2 (GND) ────────────► GND

PRUEBA:
1. Ambos encendidos
2. Desde iPad, mueve un slider
3. El Daisy debería recibir el cambio
4. Verifica en Monitor Serial del ESP32
```

---

## 3. FASE 2: Circuitos de Audio

### 2.1 Construir Preamp Guitarra

Sigue las instrucciones de [05-CIRCUITO-GUITARRA.md](./05-CIRCUITO-GUITARRA.md)

```
CHECKLIST PREAMP
================

□ Socket DIP-8 soldado
□ Resistencias soldadas (verificar valores)
□ Capacitores soldados (verificar polaridad en electrolíticos)
□ Diodos soldados (verificar polaridad)
□ Jack de entrada soldado
□ Cables de alimentación conectados
□ TL072 insertado (verificar orientación)

PRUEBA SIN DAISY:
1. Conecta fuente de 9V
2. Mide voltaje en pin 8 del TL072: ~9V
3. Mide voltaje en salida (sin entrada): ~4.5V
4. Conecta guitarra y amplificador
5. Deberías escuchar la guitarra amplificada
```

### 2.2 Conectar Preamp al Daisy

```
CONEXIÓN PREAMP → DAISY
=======================

    Preamp Guitarra 1       Daisy Seed
    =================       ==========
    
    Salida ─────────────────► Pin 19 (Audio IN L)
    GND ────────────────────► Pin 21 (AGND)
    
    
    Preamp Guitarra 2       Daisy Seed
    =================       ==========
    
    Salida ─────────────────► Pin 20 (Audio IN R)
    GND ────────────────────► Pin 21 (AGND)

PRUEBA:
1. Flashea código con efectos habilitados
2. Conecta guitarra al preamp
3. Conecta auriculares al Daisy
4. Toca guitarra - deberías escuchar con efectos
5. Desde iPad, activa/desactiva efectos
```

---

## 4. FASE 3: Sistema de Amplificación

### 3.1 Conectar Amplificador

```
CONEXIÓN AMPLIFICADOR
=====================

    Daisy Seed              Amplificador TPA3116
    ==========              ====================
    
    Pin 18 (OUT L) ─────────► INPUT L
    Pin 21 (OUT R) ─────────► INPUT R
    Pin 21 (AGND) ──────────► INPUT GND
    
    
    Fuente 24V              Amplificador TPA3116
    ==========              ====================
    
    +24V ───────────────────► VCC
    GND ────────────────────► GND

⚠️ IMPORTANTE: Conecta la fuente DESPUÉS de verificar todas las conexiones
```

### 3.2 Conectar Parlantes

```
CONEXIÓN PARLANTES
==================

    Amplificador            Parlante Izquierdo
    ============            ==================
    
    L+ ─────────────────────► Terminal +
    L- ─────────────────────► Terminal -
    
    
    Amplificador            Parlante Derecho
    ============            ================
    
    R+ ─────────────────────► Terminal +
    R- ─────────────────────► Terminal -

⚠️ NO conectes L- o R- a tierra (GND)
   Los parlantes están en configuración "flotante" (BTL)
```

### 3.3 Agregar Salida Externa

```
SPLITTER PARA SALIDA EXTERNA
============================

    Daisy OUT L ────┬────[1kΩ]────► Amplificador IN L
                    │
                    └────[1kΩ]────► Jack Externo TIP
                    
    Daisy OUT R ────┬────[1kΩ]────► Amplificador IN R
                    │
                    └────[1kΩ]────► Jack Externo RING
                    
    Daisy AGND ─────┴─────────────► Jack Externo SLEEVE
                    │
                    └─────────────► Amplificador GND
```

---

## 5. FASE 4: Integración MIDI

### 4.1 Conectar Controlador MIDI

**Opción A: USB-MIDI (Recomendada)**

```
    Controlador MIDI        Daisy Seed
    ================        ==========
    
    USB OUT ────────────────► USB

El Daisy recibe MIDI directamente por USB.
```

**Opción B: MIDI DIN (5 pines)**

Construye el circuito de [06-CIRCUITO-MIDI.md](./06-CIRCUITO-MIDI.md)

```
    Controlador MIDI        Circuito MIDI IN        Daisy Seed
    ================        ================        ==========
    
    MIDI OUT ───────────────► DIN IN
                              OUT ──────────────────► Pin 15 (RX)
                              GND ──────────────────► GND
                              VCC ◄─────────────────── 3.3V
```

---

## 6. Diagrama de Conexión Completo

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         SISTEMA COMPLETO                                     │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│                              ┌─────────────────┐                            │
│                              │  CONTROLADOR    │                            │
│                              │  MIDI 61 KEYS   │                            │
│                              │                 │                            │
│                              │    USB OUT      │                            │
│                              └────────┬────────┘                            │
│                                       │                                      │
│                                       │ USB                                  │
│                                       ▼                                      │
│   ┌─────────────┐            ┌────────────────┐            ┌─────────────┐ │
│   │  GUITARRA 1 │            │                │            │    ESP32    │ │
│   └──────┬──────┘            │   DAISY SEED   │            │             │ │
│          │                   │                │◄───Serial──┤  BLE MIDI   │ │
│          ▼                   │  • Sintetizador│            │             │ │
│   ┌─────────────┐            │  • Efectos     │            └──────┬──────┘ │
│   │  PREAMP 1   │───────────►│  • Mixer       │                   │        │
│   └─────────────┘            │                │                   │ BLE    │
│                              └───────┬────────┘                   │        │
│   ┌─────────────┐                    │                            ▼        │
│   │  GUITARRA 2 │                    │ Audio              ┌─────────────┐ │
│   └──────┬──────┘                    │                    │    iPAD     │ │
│          │                           ▼                    │             │ │
│          ▼                   ┌───────────────┐            │  • Control  │ │
│   ┌─────────────┐            │   SPLITTER    │            │  • Presets  │ │
│   │  PREAMP 2   │───────────►│               │            └─────────────┘ │
│   └─────────────┘            └───────┬───────┘                            │
│                                      │                                     │
│                          ┌───────────┼───────────┐                        │
│                          │           │           │                        │
│                          ▼           ▼           ▼                        │
│                   ┌────────────┐  ┌──────┐  ┌────────────┐               │
│                   │AMPLIFICADOR│  │ JACK │  │  FUENTE    │               │
│                   │  TPA3116   │  │EXTERN│  │   24V      │               │
│                   └─────┬──────┘  └──────┘  └────────────┘               │
│                         │                                                 │
│               ┌─────────┴─────────┐                                      │
│               │                   │                                       │
│               ▼                   ▼                                       │
│        ┌────────────┐      ┌────────────┐                                │
│        │ PARLANTE L │      │ PARLANTE R │                                │
│        └────────────┘      └────────────┘                                │
│                                                                           │
└───────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Lista de Verificación Final

### Antes de Encender

```
CHECKLIST PRE-ENCENDIDO
=======================

CONEXIONES ELÉCTRICAS:
□ Todas las tierras (GND) conectadas entre sí
□ Polaridad de fuentes verificada
□ Capacitores electrolíticos con polaridad correcta
□ Diodos con polaridad correcta
□ ICs insertados con orientación correcta

CONEXIONES DE AUDIO:
□ Preamps conectados a entradas del Daisy
□ Salidas del Daisy conectadas al amplificador
□ Parlantes conectados al amplificador (L+/L-, R+/R-)
□ Jack externo conectado (si aplica)

CONEXIONES DE DATOS:
□ Daisy ↔ ESP32 (TX/RX cruzados)
□ Controlador MIDI conectado
□ iPad emparejado por Bluetooth

ALIMENTACIÓN:
□ Fuente 24V para amplificador
□ USB para Daisy Seed
□ USB para ESP32
□ 9V para preamps
```

### Secuencia de Encendido

```
ORDEN DE ENCENDIDO
==================

1. Encender fuente de 9V (preamps)
2. Encender Daisy Seed (USB)
3. Encender ESP32 (USB)
4. Encender amplificador (fuente 24V)
5. Conectar controlador MIDI
6. Conectar iPad por Bluetooth
7. ¡Listo para tocar!

ORDEN DE APAGADO (inverso):
1. Desconectar iPad
2. Desconectar controlador MIDI
3. Apagar amplificador
4. Apagar ESP32
5. Apagar Daisy Seed
6. Apagar preamps
```

---

## 8. Pruebas del Sistema Completo

### Prueba 1: Sintetizador

```
□ Conectar controlador MIDI
□ Tocar notas → escuchar sonido
□ Mover pitch bend → cambio de tono
□ Mover mod wheel → modulación
□ Desde iPad: mover cutoff → cambio de timbre
```

### Prueba 2: Efectos de Guitarra

```
□ Conectar guitarra 1
□ Tocar → escuchar sonido limpio
□ Desde iPad: activar distorsión → sonido distorsionado
□ Desde iPad: activar delay → eco
□ Desde iPad: activar reverb → ambiente
□ Repetir con guitarra 2
```

### Prueba 3: Mezcla

```
□ Tocar sintetizador + guitarra simultáneamente
□ Verificar que ambos se escuchan
□ Ajustar volúmenes desde iPad
□ Verificar balance estéreo
```

### Prueba 4: Salida Externa

```
□ Conectar monitores externos al jack
□ Verificar que suena en parlantes internos Y externos
□ Ajustar volumen del amplificador
□ Verificar que no hay ruido/zumbido
```

---

## 9. Ajustes Finales

### Calibración de Niveles

```
NIVELES RECOMENDADOS
====================

Preamp guitarra:
- Ajustar ganancia para que no sature con pastillas activas
- Nivel de salida: ~1V pico máximo

Sintetizador:
- Volumen master al 80%
- Ajustar para balance con guitarras

Amplificador:
- Empezar con volumen bajo
- Subir gradualmente hasta nivel deseado
- No pasar del 80% para evitar distorsión
```

### Reducción de Ruido

```
SI HAY RUIDO/ZUMBIDO:
=====================

1. Verificar todas las conexiones de tierra
2. Usar cables blindados para audio
3. Separar cables de audio de cables de alimentación
4. Agregar capacitor de 100nF entre VCC y GND cerca de cada IC
5. Verificar que la fuente de 24V no introduce ruido
```

---

## 10. Próximos Pasos (Mejoras Futuras)

```
MEJORAS SUGERIDAS
=================

CORTO PLAZO:
□ Agregar más presets guardables
□ Mejorar UI del iPad
□ Agregar visualizador de espectro

MEDIANO PLAZO:
□ Diseñar PCB personalizada
□ Construir enclosure de madera
□ Agregar pantalla OLED al hardware

LARGO PLAZO:
□ Agregar más efectos (wah, phaser, flanger)
□ Implementar looper
□ Agregar secuenciador
□ Conectividad WiFi para actualizaciones OTA
```

---

*Anterior: [11-APP-IPAD.md](./11-APP-IPAD.md)*
*Siguiente: [13-TROUBLESHOOTING.md](./13-TROUBLESHOOTING.md)*
