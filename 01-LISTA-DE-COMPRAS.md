# 📦 Lista de Compras

Esta lista está organizada por categoría. Los precios son aproximados y pueden variar.
Se incluyen links de referencia a Mercadolibre México y Amazon México cuando están disponibles.

---

## 1. Módulos Principales

### 1.1 Daisy Seed (Cerebro de Audio)

| Componente | Cantidad | Precio USD | Precio MXN (aprox) | Dónde Comprar |
|------------|----------|------------|-------------------|---------------|
| Daisy Seed (con headers) | 1 | $29.00 | ~$600 | [Electro-Smith Oficial](https://www.electro-smith.com/daisy/daisy) |

**Notas importantes:**
- Comprar directamente de Electro-Smith (envían a México)
- El envío internacional cuesta aproximadamente $15-20 USD
- Tiempo de entrega: 2-4 semanas
- **Versión recomendada**: Daisy Seed con 65MB de RAM (la estándar)

**Especificaciones del Daisy Seed:**
- Procesador: ARM Cortex-M7 @ 480MHz
- Audio: 48kHz/24-bit estéreo
- RAM: 64MB SDRAM
- Flash: 8MB QSPI
- GPIO: 31 pines
- ADC: 12 canales de 16-bit
- DAC: 2 canales de 12-bit

---

### 1.2 ESP32 (Hub de Comunicaciones)

| Componente | Cantidad | Precio MXN | Dónde Comprar |
|------------|----------|------------|---------------|
| ESP32 DevKit V1 (30 pines) | 1 | $150-200 | [Mercadolibre - ESP32](https://www.mercadolibre.com.mx/esp32) |

**Alternativas aceptables:**
- ESP32-WROOM-32 DevKit
- NodeMCU ESP32
- ESP32-S3 DevKit (más nuevo, más caro)

**Qué buscar al comprar:**
- Que tenga **30 o 38 pines**
- Que incluya **cable micro USB**
- Que sea **ESP32** (no ESP8266, que es más limitado)

**Especificaciones del ESP32:**
- WiFi 802.11 b/g/n
- Bluetooth 4.2 + BLE
- Dual-core 240MHz
- 520KB SRAM
- 34 GPIO

---

### 1.3 Arduino UNO (Ya lo tienes del kit)

Tu kit de Arduino incluye el Arduino UNO R3. Lo usaremos para:
- Leer la pedalera (footswitches)
- Leer potenciómetros/knobs adicionales
- Enviar comandos MIDI al Daisy Seed

---

## 2. Sistema de Audio

### 2.1 Amplificador Clase D

| Componente | Cantidad | Precio MXN | Dónde Comprar |
|------------|----------|------------|---------------|
| Módulo TPA3116D2 2x50W | 1 | $200-350 | [Mercadolibre - TPA3116](https://www.mercadolibre.com.mx/tpa3116) |

**Especificaciones a buscar:**
- **Potencia**: 2x50W @ 4Ω (o 2x100W si encuentras)
- **Voltaje**: 12-24V DC
- **Entrada**: 3.5mm o RCA
- **Con Bluetooth**: Opcional pero útil como backup

**Opciones recomendadas (buscar en Mercadolibre):**
1. "TPA3116D2 2x50W" - Básico, ~$200-250
2. "TPA3116D2 Bluetooth 5.0" - Con BT integrado, ~$300-400
3. "TPA3255 2x300W" - Más potente para uso exterior, ~$500-700

**Para tu sala de 32m² + uso exterior:**
- Mínimo: 2x50W
- Recomendado: 2x100W
- Ideal para exteriores: 2x150W+

---

### 2.2 Parlantes Coaxiales

| Componente | Cantidad | Precio MXN | Dónde Comprar |
|------------|----------|------------|---------------|
| Parlantes Coaxiales 5" o 6" | 2 | $400-800 c/u | [Mercadolibre - Coaxiales](https://www.mercadolibre.com.mx/parlantes-coaxiales) |

**Especificaciones a buscar:**
- **Tamaño**: 5" (13cm) o 6.5" (16.5cm)
- **Impedancia**: 4Ω u 8Ω (verificar compatibilidad con amplificador)
- **Potencia RMS**: 30-50W mínimo
- **Respuesta de frecuencia**: 60Hz - 20kHz (o mejor)

**Opciones recomendadas:**
1. **Económica**: Parlantes coaxiales de car audio 5.25" - ~$400-600 el par
2. **Media**: Pioneer TS-G1620F 6.5" - ~$600-900 el par
3. **Mejor calidad**: JBL Stage 602 6.5" - ~$1,000-1,500 el par

**Importante:**
- Los parlantes de car audio funcionan perfectamente para este proyecto
- Busca que tengan **tweeter integrado** (eso es lo que los hace coaxiales)
- La impedancia debe coincidir con el amplificador (4Ω es lo más común)

---

### 2.3 Fuente de Alimentación para Amplificador

| Componente | Cantidad | Precio MXN | Dónde Comprar |
|------------|----------|------------|---------------|
| Fuente switching 24V 5A | 1 | $200-350 | [Mercadolibre - Fuente 24V](https://www.mercadolibre.com.mx/fuente-24v-5a) |

**Especificaciones:**
- **Voltaje**: 24V DC (para máxima potencia del TPA3116)
- **Corriente**: 5A mínimo (para 2x50W)
- **Tipo**: Switching (más eficiente y compacta)

**Alternativa para portabilidad:**
- Batería LiPo 6S (22.2V) con BMS - para uso en exteriores sin enchufe

---

## 3. Circuito de Entrada para Guitarras

### 3.1 Componentes para Preamp (x2, una por guitarra)

| Componente | Cantidad | Precio MXN | Notas |
|------------|----------|------------|-------|
| TL072 (op-amp dual) | 2 | $15-25 c/u | O TL082, NE5532 |
| Resistencia 1MΩ 1/4W | 4 | $1 c/u | Impedancia de entrada |
| Resistencia 100kΩ 1/4W | 4 | $1 c/u | Ganancia |
| Resistencia 10kΩ 1/4W | 8 | $1 c/u | Varios usos |
| Resistencia 22kΩ 1/4W | 4 | $1 c/u | Divisor de voltaje |
| Resistencia 470Ω 1/4W | 4 | $1 c/u | Protección salida |
| Capacitor 100nF (104) cerámico | 8 | $2 c/u | Acoplamiento |
| Capacitor 47µF electrolítico | 4 | $3 c/u | Bypass |
| Capacitor 100µF electrolítico | 2 | $4 c/u | Filtro fuente |
| Diodo 1N4148 | 4 | $2 c/u | Protección |
| Jack 1/4" mono (hembra) | 2 | $25-40 c/u | Entrada guitarra |
| Socket DIP-8 | 2 | $5 c/u | Para el TL072 |

**Dónde comprar componentes electrónicos en México:**
- [Steren](https://www.steren.com.mx/) - Tiendas físicas y online
- [AG Electrónica](https://www.agelectronica.com/) - Online, buen surtido
- [Mercadolibre - Componentes electrónicos](https://www.mercadolibre.com.mx/)

---

## 4. Circuito MIDI IN

### 4.1 Componentes para receptor MIDI

| Componente | Cantidad | Precio MXN | Notas |
|------------|----------|------------|-------|
| 6N138 (optoacoplador) | 1 | $25-40 | Aislamiento MIDI |
| Diodo 1N4148 | 1 | $2 | Protección |
| Resistencia 220Ω 1/4W | 1 | $1 | LED interno opto |
| Resistencia 270Ω 1/4W | 1 | $1 | Salida opto |
| Resistencia 10kΩ 1/4W | 1 | $1 | Pull-up |
| Conector DIN 5 pines (hembra) | 1 | $30-50 | Entrada MIDI estándar |
| Socket DIP-8 | 1 | $5 | Para el 6N138 |

**Alternativa más simple:**
Si tu controlador MIDI tiene salida **USB** (la mayoría modernos), puedes conectarlo directamente al Daisy Seed por USB y omitir este circuito.

---

## 5. Conectores y Cables

| Componente | Cantidad | Precio MXN | Notas |
|------------|----------|------------|-------|
| Jack 3.5mm estéreo (hembra) | 2 | $15-25 c/u | Salida audio |
| Jack 1/4" estéreo (hembra) | 1 | $30-50 | Salida monitores externos |
| Conector barrel DC 5.5x2.1mm | 2 | $10-15 c/u | Alimentación |
| Cable dupont hembra-hembra | 20 | Ya en tu kit | Conexiones |
| Cable dupont macho-hembra | 20 | Ya en tu kit | Conexiones |
| Cable de audio 3.5mm a RCA | 1 | $50-80 | Conexión a amplificador |

---

## 6. Protoboard y PCB

| Componente | Cantidad | Precio MXN | Notas |
|------------|----------|------------|-------|
| Protoboard 830 puntos | 1 | Ya en tu kit | Para prototipo |
| PCB perforada 7x9cm | 3 | $20-30 c/u | Para circuitos finales |
| PCB perforada 10x15cm | 1 | $40-60 | Para circuito principal |

---

## 7. Misceláneos

| Componente | Cantidad | Precio MXN | Notas |
|------------|----------|------------|-------|
| Potenciómetro 10kΩ lineal | 4 | $15-25 c/u | Controles adicionales |
| Potenciómetro 10kΩ logarítmico | 2 | $15-25 c/u | Control de volumen |
| Perillas para potenciómetro | 6 | $10-15 c/u | Estética |
| LED 3mm (varios colores) | 10 | Ya en tu kit | Indicadores |
| Pulsadores momentáneos | 5 | Ya en tu kit | Controles |
| Footswitch momentáneo | 4 | $50-100 c/u | Pedalera |
| Caja plástica proyecto | 1 | $100-200 | Enclosure temporal |
| Tornillos M3 + tuercas | 20 | $30-50 | Montaje |
| Separadores plásticos | 10 | $20-30 | Montaje PCB |
| Termofit (varios tamaños) | 1 set | $50-80 | Aislar conexiones |
| Cinta aislante | 1 | $30-50 | Varios usos |

---

## 8. Para la Pedalera (Opcional pero recomendado)

| Componente | Cantidad | Precio MXN | Notas |
|------------|----------|------------|-------|
| Footswitch SPST momentáneo | 4 | $50-100 c/u | Cambio de efectos |
| Caja aluminio 1590BB | 1 | $150-250 | Enclosure pedalera |
| Conector TRS 1/4" | 1 | $30-50 | Conexión a Arduino |
| Cable blindado | 2m | $50-80 | Conexión pedalera |

---

## Resumen de Costos

| Categoría | Costo Estimado (MXN) |
|-----------|---------------------|
| Daisy Seed + envío | $800 - $1,000 |
| ESP32 | $150 - $200 |
| Amplificador TPA3116 | $250 - $400 |
| Parlantes coaxiales (par) | $600 - $1,200 |
| Fuente 24V | $200 - $350 |
| Componentes preamp guitarras | $200 - $300 |
| Componentes MIDI | $80 - $120 |
| Conectores y cables | $150 - $250 |
| PCB y protoboard | $100 - $150 |
| Misceláneos | $200 - $400 |
| Pedalera (opcional) | $300 - $500 |
| **TOTAL (sin pedalera)** | **$2,730 - $4,370** |
| **TOTAL (con pedalera)** | **$3,030 - $4,870** |

---

## Notas de Compra

### Tiendas Recomendadas en México

1. **Electro-Smith** (Daisy Seed)
   - https://www.electro-smith.com/
   - Envío internacional a México
   - Pago con tarjeta de crédito/débito

2. **Mercadolibre México** (Mayoría de componentes)
   - https://www.mercadolibre.com.mx/
   - Buscar vendedores con buena reputación
   - Preferir envío gratis o full

3. **Amazon México** (Alternativa)
   - https://www.amazon.com.mx/
   - A veces más caro pero envío más rápido

4. **Steren** (Componentes electrónicos)
   - https://www.steren.com.mx/
   - Tiendas físicas en todo México
   - Buenos precios en componentes básicos

5. **AG Electrónica** (Componentes especializados)
   - https://www.agelectronica.com/
   - Buen surtido de semiconductores
   - Envío a todo México

### Tips de Compra

1. **Compra de más**: Siempre compra 2-3 unidades extra de componentes pequeños (resistencias, capacitores). Son baratos y se pueden dañar.

2. **Verifica especificaciones**: Antes de comprar, verifica que las especificaciones coincidan con las listadas aquí.

3. **Pregunta al vendedor**: Si tienes dudas sobre un componente, pregunta al vendedor antes de comprar.

4. **Guarda facturas**: Guarda todas las facturas por si necesitas hacer devoluciones.

5. **Compra en lotes**: Muchos componentes son más baratos si compras en lotes (ej: 100 resistencias).

---

## Checklist de Compras

- [ ] Daisy Seed (pedido a Electro-Smith)
- [ ] ESP32 DevKit
- [ ] Amplificador TPA3116D2
- [ ] Parlantes coaxiales 5-6" (par)
- [ ] Fuente 24V 5A
- [ ] Op-amps TL072 (x2)
- [ ] Optoacoplador 6N138
- [ ] Resistencias (kit variado)
- [ ] Capacitores (kit variado)
- [ ] Jacks de audio (1/4" y 3.5mm)
- [ ] Conector MIDI DIN 5 pines
- [ ] PCB perforadas
- [ ] Potenciómetros
- [ ] Conectores y cables
- [ ] Footswitches (para pedalera)

---

*Siguiente: [02-HERRAMIENTAS.md](./02-HERRAMIENTAS.md)*
