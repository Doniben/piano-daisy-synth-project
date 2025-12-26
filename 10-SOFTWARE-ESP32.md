# 📡 Software del ESP32

Este documento cubre el firmware del ESP32 que actúa como hub de comunicaciones entre el Daisy Seed y el iPad.

---

## 1. Funciones del ESP32

```
┌─────────────────────────────────────────────────────────────┐
│                    ESP32 - HUB DE COMUNICACIONES            │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   ┌─────────────┐                      ┌─────────────┐     │
│   │  DAISY SEED │◄────── Serial ──────►│    ESP32    │     │
│   └─────────────┘       (115200)       │             │     │
│                                        │  • Recibe   │     │
│   ┌─────────────┐                      │    estados  │     │
│   │    iPAD     │◄───── BLE MIDI ─────►│  • Envía    │     │
│   └─────────────┘                      │    comandos │     │
│                                        │  • Bridge   │     │
│   ┌─────────────┐                      │    BLE-UART │     │
│   │   FUTURO:   │◄────── WiFi ────────►│             │     │
│   │   Web App   │                      └─────────────┘     │
│   └─────────────┘                                          │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 2. Estructura del Proyecto (PlatformIO)

```
esp32-hub/
├── platformio.ini
├── src/
│   └── main.cpp
├── include/
│   ├── ble_midi.h
│   ├── serial_comm.h
│   └── config.h
└── lib/
    └── (librerías locales)
```

---

## 3. Configuración de PlatformIO (platformio.ini)

```ini
; platformio.ini

[env:esp32dev]
platform = espressif32
board = esp32dev
framework = arduino
monitor_speed = 115200

; Librerías necesarias
lib_deps = 
    h2zero/NimBLE-Arduino@^1.4.0

; Configuración de particiones (más espacio para programa)
board_build.partitions = min_spiffs.csv
```

---

## 4. Archivo de Configuración (config.h)

```cpp
// include/config.h

#ifndef CONFIG_H
#define CONFIG_H

// ============================================
// CONFIGURACIÓN BLE
// ============================================
#define DEVICE_NAME "DaisySynth"

// UUIDs para BLE MIDI (estándar)
#define MIDI_SERVICE_UUID        "03B80E5A-EDE8-4B33-A751-6CE34EC4C700"
#define MIDI_CHARACTERISTIC_UUID "7772E5DB-3868-4112-A1A9-F2669D106BF3"

// ============================================
// CONFIGURACIÓN SERIAL
// ============================================
#define SERIAL_BAUD_RATE 115200
#define DAISY_RX_PIN 16  // GPIO16 = RX2
#define DAISY_TX_PIN 17  // GPIO17 = TX2

// ============================================
// PROTOCOLO DE COMUNICACIÓN CON DAISY
// ============================================
// Formato de mensajes: [START][TYPE][DATA...][END]
#define MSG_START 0xF0
#define MSG_END   0xF7

// Tipos de mensaje
#define MSG_TYPE_PARAM_CHANGE  0x01
#define MSG_TYPE_PARAM_REQUEST 0x02
#define MSG_TYPE_PARAM_VALUE   0x03
#define MSG_TYPE_PRESET_LOAD   0x04
#define MSG_TYPE_PRESET_SAVE   0x05

#endif // CONFIG_H
```

---

## 5. Módulo BLE MIDI (ble_midi.h)

```cpp
// include/ble_midi.h

#ifndef BLE_MIDI_H
#define BLE_MIDI_H

#include <NimBLEDevice.h>
#include "config.h"

class BleMidi {
public:
    void init();
    void sendMidiCC(uint8_t channel, uint8_t cc, uint8_t value);
    void sendMidiNote(uint8_t channel, uint8_t note, uint8_t velocity, bool noteOn);
    bool isConnected();
    
    // Callback para mensajes recibidos
    void setOnMidiReceived(void (*callback)(uint8_t* data, size_t len));
    
private:
    NimBLEServer* pServer;
    NimBLECharacteristic* pCharacteristic;
    bool deviceConnected;
    void (*midiCallback)(uint8_t* data, size_t len);
};

extern BleMidi bleMidi;

#endif // BLE_MIDI_H
```

---

## 6. Módulo Comunicación Serial (serial_comm.h)

```cpp
// include/serial_comm.h

#ifndef SERIAL_COMM_H
#define SERIAL_COMM_H

#include <Arduino.h>
#include "config.h"

class SerialComm {
public:
    void init();
    void sendParamChange(uint8_t paramId, float value);
    void sendPresetLoad(uint8_t presetNum);
    void requestParamValue(uint8_t paramId);
    void process();
    
    // Callback para mensajes recibidos del Daisy
    void setOnMessageReceived(void (*callback)(uint8_t type, uint8_t* data, size_t len));
    
private:
    uint8_t rxBuffer[64];
    size_t rxIndex;
    bool inMessage;
    void (*messageCallback)(uint8_t type, uint8_t* data, size_t len);
    
    void parseMessage();
};

extern SerialComm serialComm;

#endif // SERIAL_COMM_H
```

---

## 7. Programa Principal (main.cpp)

```cpp
// src/main.cpp

#include <Arduino.h>
#include <NimBLEDevice.h>
#include "config.h"

// ============================================
// VARIABLES GLOBALES
// ============================================
NimBLEServer* pServer = nullptr;
NimBLECharacteristic* pMidiCharacteristic = nullptr;
bool deviceConnected = false;
bool oldDeviceConnected = false;

// Serial para comunicación con Daisy
HardwareSerial DaisySerial(2);  // UART2

// Buffer para mensajes
uint8_t rxBuffer[64];
size_t rxIndex = 0;
bool inMessage = false;

// ============================================
// CALLBACKS BLE
// ============================================
class ServerCallbacks : public NimBLEServerCallbacks {
    void onConnect(NimBLEServer* pServer) {
        deviceConnected = true;
        Serial.println("iPad conectado!");
    }
    
    void onDisconnect(NimBLEServer* pServer) {
        deviceConnected = false;
        Serial.println("iPad desconectado");
    }
};

class MidiCallbacks : public NimBLECharacteristicCallbacks {
    void onWrite(NimBLECharacteristic* pCharacteristic) {
        std::string value = pCharacteristic->getValue();
        if(value.length() > 0) {
            processMidiFromBLE((uint8_t*)value.data(), value.length());
        }
    }
};

// ============================================
// PROCESAR MIDI DESDE BLE (iPad)
// ============================================
void processMidiFromBLE(uint8_t* data, size_t len) {
    // Formato BLE MIDI: [header][timestamp][status][data1][data2]
    // Mínimo 3 bytes para un mensaje MIDI
    
    if(len < 3) return;
    
    // Buscar el byte de status MIDI
    for(size_t i = 0; i < len; i++) {
        uint8_t byte = data[i];
        
        // Control Change (0xB0-0xBF)
        if((byte & 0xF0) == 0xB0 && i + 2 < len) {
            uint8_t channel = byte & 0x0F;
            uint8_t cc = data[i + 1] & 0x7F;
            uint8_t value = data[i + 2] & 0x7F;
            
            // Reenviar al Daisy
            sendParamToDaisy(cc, value);
            
            Serial.printf("CC: ch=%d cc=%d val=%d\n", channel, cc, value);
            i += 2;
        }
        // Note On (0x90-0x9F)
        else if((byte & 0xF0) == 0x90 && i + 2 < len) {
            uint8_t channel = byte & 0x0F;
            uint8_t note = data[i + 1] & 0x7F;
            uint8_t velocity = data[i + 2] & 0x7F;
            
            // Reenviar al Daisy (si quieres control de notas desde iPad)
            // Por ahora solo log
            Serial.printf("Note: ch=%d note=%d vel=%d\n", channel, note, velocity);
            i += 2;
        }
    }
}

// ============================================
// ENVIAR PARÁMETRO AL DAISY
// ============================================
void sendParamToDaisy(uint8_t paramId, uint8_t value) {
    // Protocolo simple: [0xF0][tipo][param][value][0xF7]
    uint8_t msg[] = {
        MSG_START,
        MSG_TYPE_PARAM_CHANGE,
        paramId,
        value,
        MSG_END
    };
    
    DaisySerial.write(msg, sizeof(msg));
}

// ============================================
// PROCESAR MENSAJES DEL DAISY
// ============================================
void processDaisySerial() {
    while(DaisySerial.available()) {
        uint8_t byte = DaisySerial.read();
        
        if(byte == MSG_START) {
            inMessage = true;
            rxIndex = 0;
        }
        else if(byte == MSG_END && inMessage) {
            inMessage = false;
            handleDaisyMessage(rxBuffer, rxIndex);
        }
        else if(inMessage && rxIndex < sizeof(rxBuffer)) {
            rxBuffer[rxIndex++] = byte;
        }
    }
}

void handleDaisyMessage(uint8_t* data, size_t len) {
    if(len < 1) return;
    
    uint8_t type = data[0];
    
    switch(type) {
        case MSG_TYPE_PARAM_VALUE:
            // El Daisy envía el valor actual de un parámetro
            if(len >= 3) {
                uint8_t paramId = data[1];
                uint8_t value = data[2];
                
                // Reenviar al iPad via BLE
                sendParamToiPad(paramId, value);
            }
            break;
            
        default:
            break;
    }
}

// ============================================
// ENVIAR PARÁMETRO AL iPAD (BLE MIDI CC)
// ============================================
void sendParamToiPad(uint8_t paramId, uint8_t value) {
    if(!deviceConnected) return;
    
    // Formato BLE MIDI
    uint8_t midiPacket[] = {
        0x80,           // Header + timestamp high
        0x80,           // Timestamp low
        0xB0,           // Control Change, channel 0
        paramId,        // CC number
        value           // Value
    };
    
    pMidiCharacteristic->setValue(midiPacket, sizeof(midiPacket));
    pMidiCharacteristic->notify();
}

// ============================================
// SETUP
// ============================================
void setup() {
    // Serial para debug
    Serial.begin(115200);
    Serial.println("ESP32 Hub iniciando...");
    
    // Serial para Daisy
    DaisySerial.begin(SERIAL_BAUD_RATE, SERIAL_8N1, DAISY_RX_PIN, DAISY_TX_PIN);
    Serial.println("Serial Daisy iniciado");
    
    // Inicializar BLE
    NimBLEDevice::init(DEVICE_NAME);
    NimBLEDevice::setPower(ESP_PWR_LVL_P9);  // Máxima potencia
    
    // Crear servidor BLE
    pServer = NimBLEDevice::createServer();
    pServer->setCallbacks(new ServerCallbacks());
    
    // Crear servicio MIDI
    NimBLEService* pService = pServer->createService(MIDI_SERVICE_UUID);
    
    // Crear característica MIDI
    pMidiCharacteristic = pService->createCharacteristic(
        MIDI_CHARACTERISTIC_UUID,
        NIMBLE_PROPERTY::READ |
        NIMBLE_PROPERTY::WRITE |
        NIMBLE_PROPERTY::WRITE_NR |
        NIMBLE_PROPERTY::NOTIFY
    );
    
    pMidiCharacteristic->setCallbacks(new MidiCallbacks());
    
    // Iniciar servicio
    pService->start();
    
    // Iniciar advertising
    NimBLEAdvertising* pAdvertising = NimBLEDevice::getAdvertising();
    pAdvertising->addServiceUUID(MIDI_SERVICE_UUID);
    pAdvertising->setScanResponse(true);
    pAdvertising->start();
    
    Serial.println("BLE MIDI listo - Busca 'DaisySynth' en tu iPad");
}

// ============================================
// LOOP
// ============================================
void loop() {
    // Procesar mensajes del Daisy
    processDaisySerial();
    
    // Manejar reconexión BLE
    if(!deviceConnected && oldDeviceConnected) {
        delay(500);
        pServer->startAdvertising();
        Serial.println("Reiniciando advertising...");
        oldDeviceConnected = deviceConnected;
    }
    
    if(deviceConnected && !oldDeviceConnected) {
        oldDeviceConnected = deviceConnected;
    }
    
    // Pequeño delay para no saturar
    delay(1);
}
```

---

## 8. Compilar y Subir

### Con PlatformIO en VS Code

1. Abre el proyecto en VS Code
2. Conecta el ESP32 por USB
3. Click en el botón "Upload" (flecha →) en la barra inferior

### Con PlatformIO CLI

```bash
cd esp32-hub
pio run --target upload
```

### Monitor Serial

```bash
pio device monitor
```

---

## 9. Probar la Conexión BLE

1. Sube el código al ESP32
2. Abre el Monitor Serial - deberías ver "BLE MIDI listo"
3. En tu iPad:
   - Ve a Configuración > Bluetooth
   - Busca "DaisySynth"
   - Conéctate
4. El Monitor Serial debería mostrar "iPad conectado!"

---

## 10. Protocolo de Comunicación ESP32 ↔ Daisy

```
FORMATO DE MENSAJE
==================

[START][TYPE][DATA...][END]

START = 0xF0
END   = 0xF7

TIPOS DE MENSAJE:

0x01 - PARAM_CHANGE (ESP32 → Daisy)
       [0xF0][0x01][param_id][value][0xF7]
       
0x02 - PARAM_REQUEST (ESP32 → Daisy)
       [0xF0][0x02][param_id][0xF7]
       
0x03 - PARAM_VALUE (Daisy → ESP32)
       [0xF0][0x03][param_id][value][0xF7]
       
0x04 - PRESET_LOAD (ESP32 → Daisy)
       [0xF0][0x04][preset_num][0xF7]
       
0x05 - PRESET_SAVE (ESP32 → Daisy)
       [0xF0][0x05][preset_num][0xF7]
```

---

## 11. Agregar Código al Daisy para Recibir del ESP32

Agrega esto al `main.cpp` del Daisy:

```cpp
// En main.cpp del Daisy, agregar:

// UART para ESP32
UartHandler esp32Uart;
uint8_t esp32RxBuffer[64];
size_t esp32RxIndex = 0;
bool esp32InMessage = false;

void InitESP32Comm() {
    UartHandler::Config config;
    config.baudrate = 115200;
    config.periph = UartHandler::Config::Peripheral::USART_1;
    config.pin_config.tx = {DSY_GPIOB, 6};  // D13
    config.pin_config.rx = {DSY_GPIOB, 7};  // D14
    esp32Uart.Init(config);
}

void ProcessESP32() {
    while(esp32Uart.Readable()) {
        uint8_t byte = esp32Uart.PopRx();
        
        if(byte == 0xF0) {
            esp32InMessage = true;
            esp32RxIndex = 0;
        }
        else if(byte == 0xF7 && esp32InMessage) {
            esp32InMessage = false;
            HandleESP32Message(esp32RxBuffer, esp32RxIndex);
        }
        else if(esp32InMessage && esp32RxIndex < 64) {
            esp32RxBuffer[esp32RxIndex++] = byte;
        }
    }
}

void HandleESP32Message(uint8_t* data, size_t len) {
    if(len < 2) return;
    
    uint8_t type = data[0];
    
    if(type == 0x01 && len >= 3) {  // PARAM_CHANGE
        uint8_t paramId = data[1];
        uint8_t value = data[2];
        float normalized = value / 127.0f;
        
        // Aplicar al sintetizador o efectos según paramId
        if(paramId < 20) {
            synth.SetParameter(paramId, normalized);
        } else {
            uint8_t effect = (paramId - 20) / 4;
            uint8_t param = (paramId - 20) % 4;
            guitarEffects.SetParameter(effect, param, normalized);
        }
    }
}

// En el loop principal, agregar:
// ProcessESP32();
```

---

## 12. Troubleshooting

| Problema | Causa | Solución |
|----------|-------|----------|
| iPad no ve el dispositivo | BLE no iniciado | Verificar que no haya errores en setup() |
| Se desconecta frecuentemente | Interferencia | Acercar dispositivos |
| No recibe mensajes del Daisy | Pines incorrectos | Verificar GPIO16/17 |
| No envía al Daisy | Baudrate diferente | Verificar 115200 en ambos |

---

*Anterior: [09-SOFTWARE-DAISY.md](./09-SOFTWARE-DAISY.md)*
*Siguiente: [11-APP-IPAD.md](./11-APP-IPAD.md)*
