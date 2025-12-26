# 💻 Configuración del Entorno de Desarrollo (Mac)

Esta guía te llevará paso a paso para configurar tu Mac para desarrollar software para el Daisy Seed, ESP32 y la app del iPad.

---

## 1. Herramientas Base

### 1.1 Homebrew (Gestor de Paquetes)

Homebrew es el gestor de paquetes estándar para Mac. Si no lo tienes instalado:

```bash
# Abrir Terminal y ejecutar:
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

Después de instalar, sigue las instrucciones que aparecen para agregar Homebrew al PATH.

**Verificar instalación:**
```bash
brew --version
# Debería mostrar algo como: Homebrew 4.x.x
```

### 1.2 Git

```bash
# Instalar Git
brew install git

# Verificar
git --version
```

### 1.3 Visual Studio Code

```bash
# Instalar VS Code
brew install --cask visual-studio-code

# O descarga desde: https://code.visualstudio.com/
```

---

## 2. Entorno para Daisy Seed (C++)

### 2.1 ARM Toolchain

El Daisy Seed usa un procesador ARM Cortex-M7. Necesitas el compilador ARM:

```bash
# Instalar ARM GCC Toolchain
brew install --cask gcc-arm-embedded

# Verificar instalación
arm-none-eabi-gcc --version
# Debería mostrar: arm-none-eabi-gcc (GNU Arm Embedded Toolchain) 10.x.x o superior
```

### 2.2 Make

```bash
# Make generalmente viene con Xcode Command Line Tools
xcode-select --install

# Verificar
make --version
```

### 2.3 DFU-Util (Para flashear el Daisy)

```bash
# Instalar dfu-util
brew install dfu-util

# Verificar
dfu-util --version
```

### 2.4 Clonar Repositorios de Daisy

```bash
# Crear directorio para el proyecto
mkdir -p ~/Projects/daisy-synth
cd ~/Projects/daisy-synth

# Clonar libDaisy (librería base)
git clone https://github.com/electro-smith/libDaisy.git

# Clonar DaisySP (librería de DSP)
git clone https://github.com/electro-smith/DaisySP.git

# Clonar el sintetizador base
git clone https://github.com/Nettech15/Daisy-Seed-7-Voice-VA-Synthesizer.git
```

### 2.5 Compilar libDaisy y DaisySP

```bash
# Compilar libDaisy
cd ~/Projects/daisy-synth/libDaisy
make

# Compilar DaisySP
cd ~/Projects/daisy-synth/DaisySP
make
```

**Si hay errores:**
- Verifica que arm-none-eabi-gcc esté en el PATH
- Ejecuta `which arm-none-eabi-gcc` para verificar

### 2.6 Configurar VS Code para Daisy

Instala estas extensiones en VS Code:

1. **C/C++** (Microsoft) - Soporte de lenguaje
2. **Cortex-Debug** - Debugging para ARM
3. **Makefile Tools** - Soporte para Makefiles

**Configuración de IntelliSense:**

Crea el archivo `.vscode/c_cpp_properties.json` en tu proyecto:

```json
{
    "configurations": [
        {
            "name": "Daisy",
            "includePath": [
                "${workspaceFolder}/**",
                "~/Projects/daisy-synth/libDaisy/src/**",
                "~/Projects/daisy-synth/DaisySP/Source/**"
            ],
            "defines": [
                "STM32H750xx",
                "USE_HAL_DRIVER"
            ],
            "compilerPath": "/opt/homebrew/bin/arm-none-eabi-gcc",
            "cStandard": "c11",
            "cppStandard": "c++17",
            "intelliSenseMode": "gcc-arm"
        }
    ],
    "version": 4
}
```

---

## 3. Entorno para ESP32 (Arduino/PlatformIO)

### 3.1 Opción A: Arduino IDE (Más Simple)

```bash
# Instalar Arduino IDE
brew install --cask arduino-ide

# O descarga desde: https://www.arduino.cc/en/software
```

**Configurar ESP32 en Arduino IDE:**

1. Abre Arduino IDE
2. Ve a `Arduino IDE > Settings` (o `Preferences`)
3. En "Additional Board Manager URLs", agrega:
   ```
   https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json
   ```
4. Ve a `Tools > Board > Boards Manager`
5. Busca "esp32" e instala "ESP32 by Espressif Systems"

### 3.2 Opción B: PlatformIO (Recomendado)

PlatformIO es más profesional y se integra con VS Code:

1. Abre VS Code
2. Ve a Extensions (Cmd+Shift+X)
3. Busca "PlatformIO IDE" e instala
4. Reinicia VS Code

**Crear proyecto ESP32 con PlatformIO:**

1. Click en el ícono de PlatformIO (alien) en la barra lateral
2. Click en "New Project"
3. Configurar:
   - Name: `daisy-synth-esp32`
   - Board: `Espressif ESP32 Dev Module`
   - Framework: `Arduino`
4. Click "Finish"

---

## 4. Entorno para App iPad (React Native)

### 4.1 Node.js y npm

```bash
# Instalar Node.js (incluye npm)
brew install node

# Verificar
node --version  # Debería ser v18+ o v20+
npm --version
```

### 4.2 Watchman (Requerido por React Native)

```bash
brew install watchman
```

### 4.3 Xcode (Para compilar para iOS)

1. Descarga Xcode desde la App Store (es gratis pero pesa ~12GB)
2. Abre Xcode y acepta la licencia
3. Instala los simuladores de iOS cuando te lo pida

```bash
# Instalar Command Line Tools de Xcode
xcode-select --install

# Verificar
xcode-select -p
# Debería mostrar: /Applications/Xcode.app/Contents/Developer
```

### 4.4 CocoaPods (Gestor de dependencias iOS)

```bash
# Instalar CocoaPods
sudo gem install cocoapods

# Verificar
pod --version
```

### 4.5 React Native CLI

```bash
# Instalar React Native CLI globalmente
npm install -g react-native-cli

# Verificar
npx react-native --version
```

### 4.6 Crear Proyecto React Native

```bash
# Crear nuevo proyecto
cd ~/Projects/daisy-synth
npx react-native init DaisySynthController

# Entrar al proyecto
cd DaisySynthController

# Instalar dependencias iOS
cd ios && pod install && cd ..
```

### 4.7 Ejecutar en Simulador

```bash
# Ejecutar en simulador iOS
npx react-native run-ios

# O especificar dispositivo
npx react-native run-ios --simulator="iPad (10th generation)"
```

---

## 5. Drivers y Permisos

### 5.1 Driver USB para Daisy Seed

En Mac, generalmente no necesitas drivers adicionales. El Daisy Seed aparece como dispositivo DFU automáticamente.

**Verificar conexión:**
```bash
# Con el Daisy conectado en modo DFU (mantén BOOT presionado mientras conectas)
dfu-util -l

# Deberías ver algo como:
# Found DFU: [0483:df11] ...
```

### 5.2 Driver USB para ESP32

El ESP32 usa un chip CH340 o CP2102 para USB-Serial. En Mac moderno generalmente funciona automáticamente.

**Si no funciona:**
```bash
# Para CH340
brew install --cask wch-ch34x-usb-serial-driver

# Reinicia la Mac después de instalar
```

**Verificar conexión:**
```bash
# Lista puertos seriales
ls /dev/tty.*

# Deberías ver algo como:
# /dev/tty.usbserial-0001  (ESP32)
# /dev/tty.SLAB_USBtoUART   (ESP32 con CP2102)
```

---

## 6. Estructura de Directorios Recomendada

```
~/Projects/daisy-synth/
├── libDaisy/                    # Librería base de Daisy (clonada)
├── DaisySP/                     # Librería DSP (clonada)
├── Daisy-Seed-7-Voice.../       # Sintetizador base (clonado)
├── daisy-synth-firmware/        # Tu código para Daisy Seed
│   ├── src/
│   │   ├── main.cpp
│   │   ├── synth.cpp
│   │   ├── effects.cpp
│   │   └── midi.cpp
│   ├── Makefile
│   └── .vscode/
├── esp32-hub/                   # Tu código para ESP32
│   ├── src/
│   │   └── main.cpp
│   ├── platformio.ini
│   └── .vscode/
└── DaisySynthController/        # App React Native para iPad
    ├── src/
    ├── ios/
    ├── android/
    └── package.json
```

---

## 7. Primer Test: Flashear el Daisy Seed

### 7.1 Preparar el Daisy Seed

1. Conecta el Daisy Seed a tu Mac con cable micro USB
2. Mantén presionado el botón **BOOT** en el Daisy
3. Sin soltar BOOT, presiona y suelta **RESET**
4. Suelta BOOT
5. El Daisy ahora está en modo DFU (Device Firmware Update)

### 7.2 Compilar y Flashear un Ejemplo

```bash
# Ir al directorio de ejemplos de libDaisy
cd ~/Projects/daisy-synth/libDaisy/examples/Blink

# Compilar
make

# Flashear (con Daisy en modo DFU)
make program-dfu
```

**Si funciona:**
- El LED del Daisy Seed debería parpadear
- ¡Felicidades! Tu entorno está configurado correctamente

### 7.3 Alternativa: Web Programmer

Si tienes problemas con dfu-util, puedes usar el programador web:

1. Ve a https://flash.daisy.audio/
2. Pon el Daisy en modo DFU
3. Selecciona el archivo `.bin` compilado
4. Click en "Flash"

---

## 8. Primer Test: ESP32

### 8.1 Con Arduino IDE

1. Conecta el ESP32 a tu Mac
2. Abre Arduino IDE
3. Ve a `Tools > Board` y selecciona "ESP32 Dev Module"
4. Ve a `Tools > Port` y selecciona el puerto del ESP32
5. Abre `File > Examples > 01.Basics > Blink`
6. Modifica el pin LED si es necesario (generalmente pin 2)
7. Click en "Upload"

### 8.2 Con PlatformIO

1. Abre el proyecto ESP32 en VS Code
2. Edita `src/main.cpp`:

```cpp
#include <Arduino.h>

#define LED_PIN 2

void setup() {
    pinMode(LED_PIN, OUTPUT);
    Serial.begin(115200);
    Serial.println("ESP32 iniciado!");
}

void loop() {
    digitalWrite(LED_PIN, HIGH);
    delay(500);
    digitalWrite(LED_PIN, LOW);
    delay(500);
}
```

3. Click en el botón "Upload" (flecha) en la barra inferior de VS Code

---

## 9. Troubleshooting

### Problema: arm-none-eabi-gcc no encontrado

```bash
# Verificar instalación
brew list gcc-arm-embedded

# Si no está, reinstalar
brew reinstall gcc-arm-embedded

# Agregar al PATH (en ~/.zshrc o ~/.bash_profile)
export PATH="/opt/homebrew/bin:$PATH"
```

### Problema: dfu-util no detecta el Daisy

1. Verifica que el Daisy esté en modo DFU (LED apagado)
2. Prueba otro cable USB (algunos solo cargan, no transmiten datos)
3. Prueba otro puerto USB

### Problema: ESP32 no aparece en puertos

1. Instala el driver CH340 (ver sección 5.2)
2. Reinicia la Mac
3. Prueba otro cable USB

### Problema: React Native no compila para iOS

```bash
# Limpiar caché
cd ios && pod deintegrate && pod install && cd ..

# Limpiar build
npx react-native start --reset-cache
```

### Problema: Xcode no encuentra simuladores

```bash
# Abrir Xcode > Settings > Platforms
# Descargar los simuladores de iOS necesarios
```

---

## 10. Referencias

- [Daisy Wiki - Getting Started](https://daisy.audio/tutorials/cpp-dev-env/)
- [Daisy Wiki - Mac Toolchain](https://daisy.audio/tutorials/toolchain-mac/)
- [ESP32 Arduino Core](https://docs.espressif.com/projects/arduino-esp32/en/latest/)
- [PlatformIO Documentation](https://docs.platformio.org/)
- [React Native Environment Setup](https://reactnative.dev/docs/environment-setup)

---

## Checklist de Configuración

### Herramientas Base
- [ ] Homebrew instalado
- [ ] Git instalado
- [ ] VS Code instalado

### Daisy Seed
- [ ] ARM Toolchain instalado
- [ ] dfu-util instalado
- [ ] libDaisy clonado y compilado
- [ ] DaisySP clonado y compilado
- [ ] Test de Blink exitoso

### ESP32
- [ ] Arduino IDE o PlatformIO instalado
- [ ] ESP32 board package instalado
- [ ] Driver USB funcionando
- [ ] Test de Blink exitoso

### React Native (iPad)
- [ ] Node.js instalado
- [ ] Xcode instalado
- [ ] CocoaPods instalado
- [ ] Proyecto creado
- [ ] Simulador funcionando

---

*Anterior: [02-HERRAMIENTAS.md](./02-HERRAMIENTAS.md)*
*Siguiente: [04-ESQUEMAS-CONEXION.md](./04-ESQUEMAS-CONEXION.md)*
