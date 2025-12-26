# 🔧 Guía de Soldadura

Esta guía te enseñará las técnicas básicas de soldadura necesarias para construir los circuitos del proyecto.

---

## 1. Conceptos Básicos

### ¿Qué es Soldar?

Soldar es unir dos metales usando un material de aporte (estaño) que se funde a menor temperatura. El estaño crea una conexión eléctrica y mecánica permanente.

### Materiales Involucrados

```
ANATOMÍA DE UNA SOLDADURA
=========================

    Punta del cautín (300-400°C)
           │
           ▼
    ┌──────────────┐
    │   ESTAÑO     │ ← Se funde y fluye
    │   fundido    │
    └──────┬───────┘
           │
    ┌──────┴───────┐
    │    FLUX      │ ← Limpia y ayuda a fluir
    └──────┬───────┘
           │
    ═══════╪═══════ ← Pad de la PCB (cobre)
           │
        ┌──┴──┐
        │COMP.│ ← Pata del componente
        └─────┘
```

---

## 2. Preparación del Área de Trabajo

### Checklist Antes de Empezar

- [ ] Área bien iluminada
- [ ] Superficie resistente al calor (no madera barnizada)
- [ ] Ventilación (ventana abierta o extractor)
- [ ] Esponja húmeda o limpiador de latón
- [ ] Todos los componentes organizados
- [ ] Esquemático impreso o visible
- [ ] Lentes de seguridad (recomendado)

### Organización de Componentes

```
ORGANIZACIÓN SUGERIDA
=====================

┌─────────────────────────────────────────────────────────┐
│                                                         │
│  ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐   │
│  │Resistenc│  │Capacitor│  │ Diodos  │  │  ICs    │   │
│  │   ias   │  │   es    │  │         │  │         │   │
│  └─────────┘  └─────────┘  └─────────┘  └─────────┘   │
│                                                         │
│  ┌─────────────────────────────────────────────────┐   │
│  │              ÁREA DE TRABAJO                     │   │
│  │                                                  │   │
│  │   [Tercera mano]     [PCB]      [Cautín]        │   │
│  │                                                  │   │
│  └─────────────────────────────────────────────────┘   │
│                                                         │
│  [Estaño]  [Flux]  [Malla]  [Multímetro]              │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

---

## 3. Técnica Básica de Soldadura

### Paso a Paso

```
TÉCNICA DE SOLDADURA - 5 PASOS
==============================

PASO 1: Limpiar la punta
────────────────────────
    Punta sucia          Punta limpia
    ┌────────┐           ┌────────┐
    │▓▓▓▓▓▓▓▓│    →     │████████│
    └────────┘           └────────┘
    (oxidada)            (brillante)
    
    Frota en esponja húmeda o limpiador de latón


PASO 2: Estañar la punta
────────────────────────
    Aplica un poco de estaño a la punta limpia
    
         Estaño
           │
           ▼
    ┌────────────┐
    │████████████│ ← Capa delgada brillante
    └────────────┘


PASO 3: Calentar la unión
─────────────────────────
    Toca AMBOS: el pad y la pata del componente
    
              Cautín
                │
                ▼
    ════════════╪════════════  ← Pad
                │
             ┌──┴──┐
             │COMP.│            ← Componente
             └─────┘
    
    Espera 1-2 segundos


PASO 4: Aplicar estaño
──────────────────────
    Aplica estaño al lado OPUESTO del cautín
    
         Estaño              Cautín
           │                    │
           ▼                    ▼
    ════════════════════════════╪════
                │
             ┌──┴──┐
             │COMP.│
             └─────┘
    
    El estaño debe fluir hacia el calor


PASO 5: Retirar y dejar enfriar
───────────────────────────────
    1. Retira el estaño
    2. Retira el cautín
    3. NO muevas el componente por 2-3 segundos
    
    Resultado: Soldadura brillante en forma de cono
    
              ╱╲
             ╱  ╲
    ════════╱    ╲════════
            │    │
         ┌──┴────┴──┐
         │  COMP.   │
         └──────────┘
```

---

## 4. Identificación de Buenas y Malas Soldaduras

```
SOLDADURAS - BUENAS vs MALAS
============================

✅ BUENA SOLDADURA
──────────────────
    - Forma de cono/volcán
    - Superficie brillante
    - Cubre el pad y la pata
    - Lisa, sin grumos
    
         ╱╲
        ╱  ╲
    ═══╱    ╲═══
        │  │
        └──┘


❌ SOLDADURA FRÍA
─────────────────
    - Superficie opaca/granulosa
    - No fluye bien
    - Conexión débil
    
    Causa: Poco calor o movimiento durante enfriado
    Solución: Recalentar y agregar flux
    
        ▓▓▓▓
       ▓▓▓▓▓▓
    ═══▓▓▓▓▓▓═══
        │  │
        └──┘


❌ DEMASIADO ESTAÑO
───────────────────
    - Bola grande
    - Puede hacer puentes
    
    Causa: Exceso de estaño
    Solución: Usar malla desoldadora
    
        ████
       ██████
      ████████
    ═══████████═══
        │    │
        └────┘


❌ POCO ESTAÑO
──────────────
    - No cubre bien
    - Conexión débil
    
    Causa: Poco estaño o poco calor
    Solución: Agregar más estaño
    
         ▪
    ═════▪═════
        │
        └─


❌ PUENTE DE SOLDADURA
──────────────────────
    - Dos pads conectados accidentalmente
    
    Causa: Exceso de estaño
    Solución: Malla desoldadora o flux + recalentar
    
    ═══████████═══
       ████████
    ═══████████═══
```

---

## 5. Orden de Soldadura de Componentes

### Regla General: De Menor a Mayor Altura

```
ORDEN RECOMENDADO
=================

1. PRIMERO: Componentes más bajos
   ─────────────────────────────
   - Resistencias (acostadas)
   - Diodos
   - Puentes de cable
   
2. SEGUNDO: Componentes medianos
   ─────────────────────────────
   - Sockets de IC (NO los ICs todavía)
   - Capacitores cerámicos
   - Transistores
   
3. TERCERO: Componentes altos
   ──────────────────────────
   - Capacitores electrolíticos
   - Conectores
   - Potenciómetros
   
4. ÚLTIMO: ICs en sus sockets
   ──────────────────────────
   - Insertar DESPUÉS de soldar todo
   - Verificar orientación
```

---

## 6. Soldadura de Componentes Específicos

### 6.1 Resistencias

```
SOLDADURA DE RESISTENCIA
========================

1. Dobla las patas a 90°
   
   ┌─[###]─┐
   │       │
   ▼       ▼

2. Inserta en la PCB
   
   ═══○═══════○═══
      │       │
   ┌──┴─[###]─┴──┐

3. Dobla las patas por debajo para sujetar
   
   ═══○═══════○═══
      │       │
      └───────┘

4. Suelda ambos lados

5. Corta el exceso de pata
   
   ═══●═══════●═══  ← Soldaduras
```

### 6.2 Capacitores Electrolíticos (Polarizados)

```
CAPACITOR ELECTROLÍTICO
=======================

⚠️ IMPORTANTE: Tienen polaridad

    ┌─────────┐
    │ ─  ─  ─ │ ← Banda indica NEGATIVO (-)
    │    +    │
    │         │
    └────┬────┘
         │ │
         │ └── Pata corta = NEGATIVO
         └──── Pata larga = POSITIVO

En la PCB:
    ○ ← Marcado + o pad cuadrado = POSITIVO
    ○ ← Pad redondo = NEGATIVO
```

### 6.3 Diodos

```
DIODOS
======

⚠️ IMPORTANTE: Tienen polaridad

    Ánodo (+)              Cátodo (-)
        │      ┌───┐          │
        ├──────┤ ▶ ├──────────┤
        │      └───┘          │
                  ↑
              Banda = Cátodo

La corriente fluye: Ánodo → Cátodo
```

### 6.4 Circuitos Integrados (ICs)

```
CIRCUITOS INTEGRADOS
====================

⚠️ NUNCA soldes el IC directamente. Usa socket.

1. Suelda el socket primero
   
        ┌───∪───┐
        │○     ○│
        │○     ○│
        │○     ○│
        │○     ○│
        └───────┘
        ↑
    Muesca indica Pin 1

2. Verifica orientación del IC
   
        ┌───∪───┐
    Pin1│●     ○│Pin 8
        │○     ○│
        │○     ○│
    Pin4│○     ○│Pin 5
        └───────┘

3. Inserta el IC DESPUÉS de soldar todo
   - Verifica que la muesca coincida
   - Presiona firmemente pero con cuidado
```

---

## 7. Técnicas de Corrección

### 7.1 Usar Malla Desoldadora

```
MALLA DESOLDADORA
=================

1. Coloca la malla sobre la soldadura
   
   ════[malla]════
       ████████
   ════════════════

2. Presiona con el cautín caliente
   
        Cautín
          │
          ▼
   ════[malla]════
       ████████
   ════════════════

3. El estaño es absorbido por la malla
   
   ════[██████]════  ← Estaño en la malla
       
   ════════════════  ← Pad limpio

4. Retira malla y cautín juntos
```

### 7.2 Usar Bomba Desoldadora

```
BOMBA DESOLDADORA
=================

1. Carga la bomba (presiona el émbolo)

2. Calienta la soldadura con el cautín

3. Cuando el estaño esté líquido, acerca la bomba

4. Presiona el botón - la bomba succiona el estaño

5. Limpia la boquilla y repite si es necesario
```

### 7.3 Agregar Flux

```
FLUX PARA CORRECCIONES
======================

El flux ayuda cuando:
- La soldadura no fluye bien
- Hay soldadura fría
- Necesitas retrabajar una unión

Aplicación:
1. Aplica una pequeña cantidad de flux en pasta
2. Calienta con el cautín
3. El flux limpia y ayuda a fluir el estaño
```

---

## 8. Soldadura del Circuito Preamp (Ejemplo Práctico)

### Paso 1: Preparar Componentes

```
Lista para el preamp:
- [ ] 1x Socket DIP-8
- [ ] 1x TL072 (NO insertar todavía)
- [ ] 6x Resistencias (R1-R6)
- [ ] 4x Capacitores cerámicos
- [ ] 2x Capacitores electrolíticos
- [ ] 2x Diodos 1N4148
- [ ] 1x Jack 1/4"
```

### Paso 2: Soldar en Orden

```
ORDEN DE SOLDADURA - PREAMP
===========================

1. Socket DIP-8 (más bajo)
   ┌───∪───┐
   │○     ○│  Suelda los 8 pines
   │○     ○│
   │○     ○│
   │○     ○│
   └───────┘

2. Resistencias
   Suelda R1, R2, R3, R4, R5, R6
   Verifica valores con multímetro antes

3. Diodos (verificar polaridad)
   D1, D2 - banda hacia el cátodo

4. Capacitores cerámicos
   C1, C2, C3, C4 - no tienen polaridad

5. Capacitores electrolíticos (verificar polaridad)
   C5, C6 - pata larga = positivo

6. Jack 1/4"
   Suelda las 2-3 terminales

7. Cables de conexión
   VCC, GND, Salida

8. ÚLTIMO: Insertar TL072
   Verificar muesca/orientación
```

### Paso 3: Verificación

```
CHECKLIST POST-SOLDADURA
========================

□ Inspección visual
  - ¿Todas las soldaduras brillantes?
  - ¿No hay puentes entre pads?
  - ¿Componentes bien asentados?

□ Prueba de continuidad
  - VCC no debe tener continuidad con GND
  - Verificar conexiones según esquemático

□ Prueba de alimentación (sin IC)
  - Conectar fuente
  - Medir voltajes en pines del socket
  - Pin 8: debe ser +9V
  - Pin 4: debe ser 0V (GND)

□ Insertar IC y probar
```

---

## 9. Seguridad

### Precauciones Importantes

```
⚠️ SEGURIDAD AL SOLDAR
======================

🔥 QUEMADURAS
   - El cautín está a 300-400°C
   - Nunca toques la punta
   - Usa soporte cuando no uses el cautín
   - Cuidado con el estaño fundido (puede salpicar)

💨 HUMOS
   - El flux produce humo irritante
   - Trabaja en área ventilada
   - No inhales directamente el humo
   - Considera usar extractor de humos

👁️ OJOS
   - Usa lentes de seguridad
   - El estaño puede salpicar
   - Los recortes de patas pueden saltar

🧴 HIGIENE
   - El estaño con plomo es tóxico
   - Lávate las manos después de soldar
   - No comas ni bebas mientras sueldas
   - Mantén el área limpia

🔌 ELECTRICIDAD
   - Desconecta circuitos antes de soldar
   - Descarga capacitores grandes
   - Verifica que no haya voltaje
```

---

## 10. Práctica Recomendada

### Antes de Soldar el Proyecto Real

```
EJERCICIOS DE PRÁCTICA
======================

1. EJERCICIO BÁSICO
   - Consigue una PCB vieja o de práctica
   - Suelda y desuelda resistencias
   - Practica hasta que las soldaduras sean consistentes

2. EJERCICIO DE PRECISIÓN
   - Suelda un socket DIP-8
   - Intenta que todas las soldaduras sean iguales
   - Practica no hacer puentes

3. EJERCICIO DE CORRECCIÓN
   - Haz soldaduras malas a propósito
   - Practica corregirlas con malla/bomba
   - Aprende a reconocer problemas

4. PROYECTO DE PRÁCTICA
   - Arma un kit sencillo (LED + resistencia)
   - Verifica que funcione
   - Gana confianza antes del proyecto real
```

---

## 11. Troubleshooting de Soldadura

| Problema | Causa | Solución |
|----------|-------|----------|
| Estaño no se pega | Superficie sucia/oxidada | Limpiar con flux |
| Estaño hace bolas | Poco calor | Aumentar temperatura o tiempo |
| Soldadura opaca | Soldadura fría | Recalentar con flux |
| Punta no transfiere calor | Punta oxidada | Limpiar y re-estañar |
| Componente se mueve | No esperaste enfriado | Volver a soldar, no mover |
| Pad se despegó | Demasiado calor/tiempo | Más cuidado, pad perdido |
| Puentes entre pines | Exceso de estaño | Malla desoldadora |

---

## 12. Mantenimiento del Cautín

```
MANTENIMIENTO DEL CAUTÍN
========================

ANTES DE USAR:
1. Limpia la punta
2. Aplica estaño fresco (estañar)
3. Verifica temperatura

DURANTE EL USO:
1. Limpia frecuentemente
2. Re-estaña si se ve seca
3. No dejes encendido sin usar >10 min

AL TERMINAR:
1. Limpia la punta
2. Aplica capa gruesa de estaño
3. Apaga y deja enfriar en soporte
4. Guarda protegido

CADA MES:
1. Revisa el cable
2. Limpia profundamente la punta
3. Reemplaza punta si está muy dañada
```

---

*Anterior: [07-AMPLIFICACION.md](./07-AMPLIFICACION.md)*
*Siguiente: [09-SOFTWARE-DAISY.md](./09-SOFTWARE-DAISY.md)*
