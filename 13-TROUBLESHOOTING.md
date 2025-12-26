# 🔍 Troubleshooting

Guía de solución de problemas comunes.

---

## 1. Problemas de Audio

### No hay sonido

| Síntoma | Posibles Causas | Solución |
|---------|-----------------|----------|
| Silencio total | Amplificador apagado | Verificar fuente 24V |
| Silencio total | Parlantes desconectados | Verificar conexiones L+/L-, R+/R- |
| Silencio total | Daisy no está corriendo | Verificar LED de usuario |
| Silencio total | Volumen en cero | Subir volumen en iPad/amplificador |
| Solo un canal | Cable suelto | Verificar conexiones L y R |
| Solo un canal | Parlante dañado | Probar con otro parlante |

### Ruido/Zumbido

| Síntoma | Posibles Causas | Solución |
|---------|-----------------|----------|
| Zumbido 60Hz constante | Ground loop | Conectar todas las tierras a un punto común |
| Zumbido 60Hz constante | Fuente ruidosa | Usar fuente de mejor calidad |
| Ruido al tocar controles | Interferencia | Blindar cables de señal |
| Ruido de alta frecuencia | Switching noise | Agregar capacitores de filtro |
| Ruido solo con guitarra | Cable de guitarra malo | Cambiar cable |
| Ruido solo con guitarra | Preamp mal construido | Revisar soldaduras |

### Distorsión no deseada

| Síntoma | Posibles Causas | Solución |
|---------|-----------------|----------|
| Distorsión en todo | Ganancia muy alta | Reducir volumen master |
| Distorsión en todo | Clipping en Daisy | Reducir nivel de salida en código |
| Distorsión en picos | Amplificador saturado | Reducir volumen o usar amp más potente |
| Distorsión solo guitarra | Preamp saturando | Reducir ganancia del preamp |

---

## 2. Problemas de Conexión BLE

### iPad no encuentra el dispositivo

```
CHECKLIST BLE
=============

□ ESP32 encendido y corriendo
□ Monitor Serial muestra "BLE MIDI listo"
□ Bluetooth del iPad activado
□ iPad no está conectado a otro dispositivo BLE MIDI
□ Distancia < 10 metros
□ No hay obstáculos metálicos entre dispositivos
```

**Soluciones:**
1. Reiniciar ESP32
2. Reiniciar Bluetooth del iPad
3. Olvidar dispositivo en iPad y volver a emparejar
4. Verificar que el nombre "DaisySynth" aparece en el código

### Se desconecta frecuentemente

| Causa | Solución |
|-------|----------|
| Distancia muy grande | Acercar dispositivos |
| Interferencia WiFi | Cambiar canal WiFi del router |
| ESP32 sobrecargado | Optimizar código, reducir frecuencia de envío |
| Batería baja del iPad | Cargar iPad |

### Latencia alta

| Causa | Solución |
|-------|----------|
| Muchos mensajes BLE | Reducir frecuencia de actualización |
| Conexión inestable | Mejorar posición de antena |
| Código ineficiente | Optimizar procesamiento |

---

## 3. Problemas MIDI

### Controlador MIDI no responde

```
CHECKLIST MIDI USB
==================

□ Controlador encendido
□ Cable USB funcional (probar con otro)
□ Daisy detecta el dispositivo (verificar en código)
□ Canal MIDI correcto (0 = omni)
```

### Notas se quedan pegadas

| Causa | Solución |
|-------|----------|
| Note Off no recibido | Verificar cable MIDI |
| Bug en código | Revisar manejo de NoteOff |
| Buffer overflow | Aumentar tamaño de buffer MIDI |

### Parámetros no cambian

| Causa | Solución |
|-------|----------|
| CC incorrecto | Verificar mapeo de CC en código |
| Valor fuera de rango | Normalizar valores (0-127) |
| Parámetro no implementado | Agregar case en switch |

---

## 4. Problemas del Daisy Seed

### No se puede flashear

```
CHECKLIST FLASHEO
=================

□ Daisy en modo DFU (BOOT + RESET)
□ Cable USB de datos (no solo carga)
□ dfu-util instalado correctamente
□ Driver correcto (Zadig en Windows)
```

**Comandos de diagnóstico:**
```bash
# Verificar que dfu-util detecta el Daisy
dfu-util -l

# Debería mostrar:
# Found DFU: [0483:df11] ...
```

### Daisy se reinicia constantemente

| Causa | Solución |
|-------|----------|
| Código con crash | Revisar logs, simplificar código |
| Alimentación insuficiente | Usar fuente USB de calidad |
| Sobrecalentamiento | Mejorar ventilación |

### Audio con glitches/clicks

| Causa | Solución |
|-------|----------|
| Buffer muy pequeño | Aumentar BLOCK_SIZE |
| Procesamiento muy pesado | Optimizar código, reducir voces |
| Interrupciones | Revisar prioridades de interrupts |

---

## 5. Problemas del Preamp

### No amplifica

| Síntoma | Causa | Solución |
|---------|-------|----------|
| Sin señal | TL072 mal insertado | Verificar orientación |
| Sin señal | Alimentación incorrecta | Medir 9V en pin 8 |
| Sin señal | Soldadura fría | Retocar soldaduras |
| Señal muy baja | Ganancia incorrecta | Verificar valores de R3/R4 |

### Oscila/Silba

| Causa | Solución |
|-------|----------|
| Feedback por layout | Separar entrada de salida |
| Capacitor de bypass faltante | Agregar 100nF entre pin 8 y 4 |
| Cables muy largos | Acortar cables, usar blindados |

---

## 6. Problemas del Amplificador

### No enciende

| Causa | Solución |
|-------|----------|
| Fuente desconectada | Verificar conexión 24V |
| Fusible quemado | Reemplazar fusible |
| Polaridad invertida | Verificar +/- de la fuente |

### Se apaga solo

| Causa | Solución |
|-------|----------|
| Protección térmica | Mejorar ventilación |
| Cortocircuito en parlantes | Verificar conexiones |
| Fuente insuficiente | Usar fuente de más corriente |

### Un canal más bajo que otro

| Causa | Solución |
|-------|----------|
| Parlantes diferentes | Usar parlantes idénticos |
| Conexión floja | Verificar terminales |
| Amplificador dañado | Probar con otro amplificador |

---

## 7. Problemas de Software

### Código no compila (Daisy)

```bash
# Errores comunes y soluciones:

# "arm-none-eabi-gcc not found"
export PATH="/opt/homebrew/bin:$PATH"

# "libDaisy not found"
# Verificar ruta en Makefile:
LIBDAISY_DIR = /ruta/correcta/a/libDaisy

# "undefined reference to..."
# Falta incluir archivo .cpp en Makefile
```

### Código no compila (ESP32)

```bash
# "ESP32 board not found"
# Instalar ESP32 en Arduino IDE o PlatformIO

# "NimBLE not found"
# Instalar librería: pio lib install "h2zero/NimBLE-Arduino"
```

### App no compila (React Native)

```bash
# Limpiar caché
cd ios && pod deintegrate && pod install && cd ..
npx react-native start --reset-cache

# "No bundle URL present"
# Reiniciar Metro bundler
```

---

## 8. Herramientas de Diagnóstico

### Multímetro - Mediciones Clave

```
VOLTAJES A VERIFICAR
====================

Daisy Seed:
- Pin 1 (3V3): 3.3V
- Pin 39 (VIN): 5V (desde USB)

Preamp:
- TL072 Pin 8: 9V
- TL072 Pin 4: 0V (GND)
- Punto de bias: 4.5V
- Salida (sin señal): ~4.5V

Amplificador:
- VCC: 24V
- Salida (sin señal): ~0V
```

### Osciloscopio (si tienes)

```
SEÑALES A VERIFICAR
===================

Entrada guitarra: ~100-500mV pico
Salida preamp: ~1-2V pico
Salida Daisy: ~1V pico
Entrada amplificador: ~1V pico
```

### Monitor Serial

```cpp
// Agregar debug al código del Daisy:
void DebugPrint(const char* msg) {
    hw.PrintLine(msg);
}

// En el loop:
DebugPrint("Audio callback running");
```

---

## 9. Preguntas Frecuentes

**P: ¿Puedo usar otro op-amp en lugar del TL072?**
R: Sí, TL082, NE5532, o OPA2134 funcionan. Verifica el pinout.

**P: ¿Puedo usar parlantes de 8Ω en lugar de 4Ω?**
R: Sí, pero tendrás menos potencia (~30W en lugar de 50W).

**P: ¿El iPad Mini 1ra gen funciona?**
R: Muy limitado. iOS 9.3.5 no soporta bien BLE MIDI. Usa el iPad 6.

**P: ¿Puedo agregar más voces al sintetizador?**
R: Sí, pero cada voz consume CPU. Con 7 voces ya estás cerca del límite.

**P: ¿Por qué hay latencia?**
R: La latencia mínima es ~3ms (buffer de audio). Si es mayor, revisa el código.

---

## 10. Recursos de Ayuda

### Comunidades

- [Daisy Forum](https://forum.electro-smith.com/) - Preguntas sobre Daisy
- [ESP32 Forum](https://esp32.com/) - Preguntas sobre ESP32
- [Reddit r/synthdiy](https://reddit.com/r/synthdiy) - DIY de sintetizadores

### Documentación

- [Daisy Documentation](https://daisy.audio/)
- [DaisySP Reference](https://electro-smith.github.io/DaisySP/)
- [ESP32 Arduino Core](https://docs.espressif.com/projects/arduino-esp32/)
- [React Native BLE PLX](https://github.com/dotintent/react-native-ble-plx)

### Videos Útiles

- Buscar en YouTube: "Daisy Seed tutorial"
- Buscar en YouTube: "ESP32 BLE MIDI"
- Buscar en YouTube: "DIY guitar preamp"

---

## 11. Contacto y Soporte

Si después de seguir esta guía sigues teniendo problemas:

1. **Documenta el problema**: Fotos, código, mensajes de error
2. **Busca en los foros**: Probablemente alguien tuvo el mismo problema
3. **Pregunta en la comunidad**: Con toda la información documentada

---

*Anterior: [12-ENSAMBLAJE-FINAL.md](./12-ENSAMBLAJE-FINAL.md)*

---

## Fin del Manual

¡Felicidades por llegar hasta aquí! 🎉

Este manual cubre todo lo necesario para construir tu sintetizador + procesador de guitarras. Recuerda:

1. **Empieza simple**: Prototipo en breadboard primero
2. **Prueba cada parte**: Antes de integrar
3. **Documenta tus cambios**: Para poder replicar o debuggear
4. **Diviértete**: Este es un proyecto para aprender y crear música

¡Buena suerte con tu proyecto!
