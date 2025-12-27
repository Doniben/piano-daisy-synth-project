# 🎹 Alternativa: Modificar un Donner DDP-80

Esta es una alternativa al proyecto DIY completo. En lugar de construir todo desde cero, puedes modificar un piano digital Donner DDP-80 existente.

---

## 1. ¿Por Qué el DDP-80?

| Característica | DDP-80 | Proyecto DIY |
|----------------|--------|--------------|
| Precio base | ~$7,500 MXN | ~$3,000-5,000 (solo controlador) |
| Teclas | 88 pesadas | 61 semi-pesadas |
| Mueble | Incluido, look profesional | Hay que construir |
| Parlantes | 2x25W integrados | Hay que instalar |
| Pedales | Triple pedal incluido | Hay que construir |
| MIDI | USB-MIDI ✅ | USB-MIDI ✅ |

**Ventaja principal**: Obtienes un instrumento con aspecto profesional, 88 teclas pesadas y amplificación integrada por un precio similar al proyecto completo.

---

## 2. Especificaciones del DDP-80

- **Teclas**: 88 teclas con acción de martillo graduado
- **Polifonía**: 128 notas
- **Parlantes**: 2x25W (50W total)
- **Conectividad**: USB-MIDI, pedal, auriculares
- **Dimensiones**: 126.8 x 35.5 x 74.5 cm
- **Peso**: 21.3 kg

---

## 3. Arquitectura de la Modificación

```
┌─────────────────────────────────────────────────────────────────┐
│                      DONNER DDP-80 MODIFICADO                   │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   ┌─────────────────────────────────────────────────────────┐  │
│   │                  88 TECLAS PESADAS                       │  │
│   └────────────────────────┬────────────────────────────────┘  │
│                            │                                    │
│                            │ USB-MIDI                           │
│                            ▼                                    │
│   ┌─────────────────────────────────────────────────────────┐  │
│   │              MÓDULO ORIGINAL (bypass)                    │  │
│   │         Desconectar salida de audio                      │  │
│   └─────────────────────────────────────────────────────────┘  │
│                            │                                    │
│                            │ USB                                │
│                            ▼                                    │
│   ┌─────────────────────────────────────────────────────────┐  │
│   │                    DAISY SEED                            │  │
│   │                                                          │  │
│   │   USB ◄──── Teclado (MIDI)                              │  │
│   │                                                          │  │
│   │   Audio IN L ◄──── Preamp Guitarra 1 ◄──── Jack nuevo   │  │
│   │   Audio IN R ◄──── Preamp Guitarra 2 ◄──── Jack nuevo   │  │
│   │                                                          │  │
│   │   Audio OUT ────►  Amplificador original                │  │
│   │                    (o reemplazo)                         │  │
│   └─────────────────────────────────────────────────────────┘  │
│                            │                                    │
│                            ▼                                    │
│   ┌─────────────────────────────────────────────────────────┐  │
│   │              AMPLIFICADOR (2x25W original)               │  │
│   └────────────────────────┬────────────────────────────────┘  │
│                            │                                    │
│                            ▼                                    │
│   ┌─────────────────────────────────────────────────────────┐  │
│   │                 PARLANTES ORIGINALES                     │  │
│   └─────────────────────────────────────────────────────────┘  │
│                                                                 │
│   AGREGAR EN PANEL TRASERO:                                    │
│   ○ Jack 1/4" Guitarra 1                                       │
│   ○ Jack 1/4" Guitarra 2                                       │
│   ○ Jack 1/4" Salida externa (opcional)                        │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 4. Componentes Necesarios

Ya no necesitas comprar:
- ❌ Controlador MIDI
- ❌ Amplificador
- ❌ Parlantes
- ❌ Mueble/enclosure

Solo necesitas:

| Componente | Precio MXN |
|------------|------------|
| Donner DDP-80 | ~$7,500 |
| Daisy Seed + envío | ~$1,000 |
| ESP32 | ~$200 |
| Preamps guitarra (x2) | ~$400 |
| Jacks 1/4" (x2-3) | ~$100 |
| Componentes varios | ~$200 |
| **TOTAL** | **~$9,400** |

---

## 5. Pasos de Modificación

### Paso 1: Abrir el DDP-80

1. Desconecta el piano de la corriente
2. Retira los tornillos del panel inferior
3. Documenta con fotos antes de tocar nada

### Paso 2: Identificar Componentes

Busca:
- **Placa principal** con el procesador de sonido
- **Amplificador** (probablemente un módulo separado)
- **Conexión USB** del teclado
- **Cables de los parlantes**

### Paso 3: Interceptar el Audio

```
ANTES:
Módulo de sonido ────► Amplificador ────► Parlantes

DESPUÉS:
Módulo de sonido ──X── (desconectar)
Daisy Seed ──────────► Amplificador ────► Parlantes
```

1. Desconecta el cable de audio del módulo original al amplificador
2. Conecta la salida del Daisy Seed a la entrada del amplificador
3. El módulo original queda sin uso (pero no lo quites por si quieres revertir)

### Paso 4: Conectar MIDI

El teclado del DDP-80 envía MIDI por USB. Opciones:

**Opción A: USB directo al Daisy**
- Conecta el USB del teclado al Daisy Seed
- El Daisy actúa como USB Host

**Opción B: A través de computadora/hub**
- USB del teclado → Hub USB → Daisy Seed
- Más flexible pero requiere hub con alimentación

### Paso 5: Agregar Entradas de Guitarra

1. Perfora 2-3 agujeros en el panel trasero para jacks 1/4"
2. Monta los jacks
3. Conecta a los preamps
4. Conecta preamps al Daisy Seed

### Paso 6: Montar Electrónica

Dentro del mueble hay espacio. Monta:
- Daisy Seed (en PCB o protoboard)
- ESP32
- Preamps de guitarra
- Conexiones

### Paso 7: Alimentación

El DDP-80 tiene fuente interna. Opciones:
- Derivar 5V de la fuente existente para Daisy/ESP32
- Usar alimentación USB separada (más seguro)

---

## 6. Ventajas de Esta Aproximación

✅ **88 teclas pesadas** - Sensación de piano real
✅ **Mueble profesional** - No parece proyecto DIY
✅ **Amplificación lista** - 50W ya integrados
✅ **Triple pedal** - Sustain, sostenuto, soft
✅ **Reversible** - Puedes volver al estado original
✅ **Menos trabajo** - No construyes enclosure ni instalas parlantes

---

## 7. Desventajas

❌ **Más caro inicialmente** - $7,500 del piano
❌ **Menos portable** - 21kg vs proyecto compacto
❌ **Modificación de garantía** - Pierdes garantía al abrir
❌ **Espacio limitado** - Hay que acomodar todo dentro

---

## 8. Comparativa Final

| Aspecto | DDP-80 Mod | DIY Completo |
|---------|------------|--------------|
| Costo total | ~$9,400 | ~$8,500-11,500 |
| Tiempo de construcción | Menor | Mayor |
| Dificultad | Media | Alta |
| Resultado visual | Profesional | Variable |
| Teclas | 88 pesadas | 61 semi-pesadas |
| Portabilidad | Baja (21kg) | Media-Alta |
| Personalización | Limitada | Total |

---

## 9. Recomendación

**Elige el DDP-80 si:**
- Quieres 88 teclas pesadas
- Prefieres un look profesional
- No quieres construir mueble
- Tienes espacio fijo para el piano

**Elige DIY completo si:**
- Quieres máxima portabilidad
- Prefieres 61 teclas (más compacto)
- Quieres personalización total
- Disfrutas construir desde cero

---

## 10. Referencias

- [Donner DDP-80 Página Oficial](https://www.donnermusic.com/products/ddp80)
- [DDP-80 en Amazon](https://www.amazon.com.mx/dp/B0CDL6SXKT)

---

*Volver al [README.md](./README.md)*
