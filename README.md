# 🎹 Proyecto: Sintetizador + Procesador de Guitarras con Daisy Seed

## Descripción General

Este proyecto consiste en construir un sistema de audio completo que incluye:
- **Sintetizador polifónico de 7 voces** controlado por teclado MIDI
- **Procesador de efectos para 2 guitarras eléctricas**
- **Comunicación inalámbrica** con iPad para control de parámetros
- **Amplificación integrada** con parlantes coaxiales + salida para monitores externos

## Arquitectura del Sistema

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         ARQUITECTURA COMPLETA                               │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  ┌──────────────┐                                                           │
│  │ CONTROLADOR  │         ┌─────────────────────────────────────┐          │
│  │ MIDI 61 keys │──MIDI──▶│                                     │          │
│  └──────────────┘         │          DAISY SEED                 │          │
│                           │       (Cerebro de Audio)            │          │
│  ┌──────────────┐         │                                     │          │
│  │   ARDUINO    │──MIDI──▶│  • Sintetizador 7 voces            │          │
│  │     UNO      │         │  • Efectos guitarra 1              │          │
│  │              │         │  • Efectos guitarra 2              │          │
│  │ • Pedalera   │         │  • Mixer interno                   │          │
│  │ • Knobs      │         │                                     │          │
│  │ • Botones    │         └──────────────┬──────────────────────┘          │
│  └──────────────┘                        │                                  │
│                                          │ Serial                           │
│  ┌──────────────┐                        ▼                                  │
│  │  GUITARRA 1  │──Preamp──▶┌─────────────────────────────────┐            │
│  └──────────────┘           │         DAISY SEED              │            │
│                             │        Audio IN L/R             │            │
│  ┌──────────────┐           └─────────────────────────────────┘            │
│  │  GUITARRA 2  │──Preamp──▶         │                                     │
│  └──────────────┘                    │                                      │
│                                      ▼                                      │
│                           ┌─────────────────┐                               │
│                           │     ESP32       │◀──── Bluetooth ────┐         │
│                           │  (Hub Comms)    │                    │         │
│                           └────────┬────────┘                    │         │
│                                    │                             │         │
│                                    ▼                             │         │
│                           ┌─────────────────┐           ┌───────┴───────┐ │
│                           │  AMPLIFICADOR   │           │     iPAD 6    │ │
│                           │   TPA3116D2     │           │               │ │
│                           │    2x50W        │           │  • UI Control │ │
│                           └────────┬────────┘           │  • Presets    │ │
│                                    │                    │  • Mixer      │ │
│                           ┌────────┴────────┐           └───────────────┘ │
│                           ▼                 ▼                              │
│                    ┌────────────┐    ┌────────────┐                       │
│                    │ PARLANTES  │    │  SALIDA    │                       │
│                    │ COAXIALES  │    │  EXTERNA   │                       │
│                    │  INTERNOS  │    │ (Monitores)│                       │
│                    └────────────┘    └────────────┘                       │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

## Índice del Manual

1. **[01-LISTA-DE-COMPRAS.md](./01-LISTA-DE-COMPRAS.md)** - Lista detallada de componentes con links
2. **[02-HERRAMIENTAS.md](./02-HERRAMIENTAS.md)** - Herramientas necesarias para el ensamblaje
3. **[03-ENTORNO-DESARROLLO.md](./03-ENTORNO-DESARROLLO.md)** - Configuración del entorno en Mac
4. **[04-ESQUEMAS-CONEXION.md](./04-ESQUEMAS-CONEXION.md)** - Diagramas de conexión detallados
5. **[05-CIRCUITO-GUITARRA.md](./05-CIRCUITO-GUITARRA.md)** - Preamp/buffer para guitarras
6. **[06-CIRCUITO-MIDI.md](./06-CIRCUITO-MIDI.md)** - Circuito MIDI IN
7. **[07-AMPLIFICACION.md](./07-AMPLIFICACION.md)** - Sistema de amplificación y parlantes
8. **[08-GUIA-SOLDADURA.md](./08-GUIA-SOLDADURA.md)** - Tutorial de soldadura paso a paso
9. **[09-SOFTWARE-DAISY.md](./09-SOFTWARE-DAISY.md)** - Código del sintetizador + efectos
10. **[10-SOFTWARE-ESP32.md](./10-SOFTWARE-ESP32.md)** - Firmware del ESP32
11. **[11-APP-IPAD.md](./11-APP-IPAD.md)** - Aplicación de control para iPad
12. **[12-ENSAMBLAJE-FINAL.md](./12-ENSAMBLAJE-FINAL.md)** - Integración de todos los componentes
13. **[13-TROUBLESHOOTING.md](./13-TROUBLESHOOTING.md)** - Solución de problemas comunes
14. **[14-ALTERNATIVA-DONNER-DDP80.md](./14-ALTERNATIVA-DONNER-DDP80.md)** - ⭐ Modificar un piano Donner DDP-80

## Especificaciones Técnicas

| Componente | Especificación |
|------------|----------------|
| Sintetizador | 7 voces polifónicas, dual oscillator, filtro ladder 4-pole |
| Efectos Guitarra | Distorsión, Delay, Reverb, Chorus, Tremolo |
| Audio | 48kHz / 24-bit |
| Latencia | ~3ms (imperceptible) |
| Amplificación | 2x50W Clase D |
| Parlantes | Coaxiales 5-6" |
| Conectividad | USB-MIDI, Bluetooth LE, WiFi |
| Control | iPad 6 vía Bluetooth |

## Presupuesto Estimado

| Categoría | Rango (MXN) |
|-----------|-------------|
| Módulos principales (Daisy, ESP32) | $800 - $1,200 |
| Circuitos de audio (preamps, MIDI) | $400 - $600 |
| Amplificación + Parlantes | $1,500 - $2,500 |
| Componentes electrónicos | $500 - $800 |
| **Total** | **$3,200 - $5,100** |

*No incluye: Controlador MIDI, herramientas de soldadura*

## Referencias y Documentación Oficial

- [Daisy Seed - Documentación Oficial](https://daisy.audio/hardware/Seed/)
- [Daisy Seed - Datasheet](https://daisy.nyc3.cdn.digitaloceanspaces.com/products/seed/Daisy_Seed_datasheet_v1-1-5.pdf)
- [Daisy Seed - Pinout PDF](https://daisy.nyc3.cdn.digitaloceanspaces.com/products/seed/Daisy_Seed_pinout-25.pdf)
- [DaisySP - Librería de DSP](https://github.com/electro-smith/DaisySP)
- [Daisy Seed 7-Voice VA Synthesizer](https://github.com/Nettech15/Daisy-Seed-7-Voice-VA-Synthesizer)
- [ESP32 - Documentación](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/)
- [Arduino UNO - Pinout](https://docs.arduino.cc/hardware/uno-rev3)
- [TPA3116D2 - Datasheet](https://www.ti.com/product/TPA3116D2)

## Autor y Licencia

Proyecto personal de síntesis de audio.
Basado en código open source de la comunidad Daisy.

---
*Manual creado: Diciembre 2024*
