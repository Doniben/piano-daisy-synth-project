# 📱 App para iPad

Esta guía cubre la creación de una aplicación React Native para controlar el sintetizador desde el iPad 6.

---

## 1. Arquitectura de la App

```
┌─────────────────────────────────────────────────────────────┐
│                    APP iPAD - REACT NATIVE                  │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   ┌─────────────────────────────────────────────────────┐  │
│   │                    PANTALLA PRINCIPAL               │  │
│   │  ┌─────────┐  ┌─────────┐  ┌─────────┐            │  │
│   │  │  SYNTH  │  │ EFFECTS │  │ PRESETS │            │  │
│   │  │   TAB   │  │   TAB   │  │   TAB   │            │  │
│   │  └─────────┘  └─────────┘  └─────────┘            │  │
│   └─────────────────────────────────────────────────────┘  │
│                                                             │
│   ┌─────────────────────────────────────────────────────┐  │
│   │                    CONTROLES                        │  │
│   │                                                     │  │
│   │   [Slider]  [Slider]  [Slider]  [Slider]           │  │
│   │   Cutoff    Resonance Attack    Release            │  │
│   │                                                     │  │
│   │   [Toggle]  [Toggle]  [Toggle]  [Toggle]           │  │
│   │   Dist      Delay     Reverb    Chorus             │  │
│   │                                                     │  │
│   └─────────────────────────────────────────────────────┘  │
│                                                             │
│   ┌─────────────────────────────────────────────────────┐  │
│   │                 BLE MIDI SERVICE                    │  │
│   │                                                     │  │
│   │   Estado: [Conectado/Desconectado]                 │  │
│   │   Dispositivo: DaisySynth                          │  │
│   │                                                     │  │
│   └─────────────────────────────────────────────────────┘  │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 2. Crear el Proyecto

```bash
# Crear proyecto React Native
npx react-native init DaisySynthController --template react-native-template-typescript

cd DaisySynthController

# Instalar dependencias
npm install react-native-ble-plx
npm install @react-navigation/native @react-navigation/bottom-tabs
npm install react-native-screens react-native-safe-area-context
npm install react-native-gesture-handler react-native-reanimated
npm install @react-native-community/slider

# Para iOS
cd ios && pod install && cd ..
```

---

## 3. Estructura del Proyecto

```
DaisySynthController/
├── src/
│   ├── App.tsx
│   ├── screens/
│   │   ├── SynthScreen.tsx
│   │   ├── EffectsScreen.tsx
│   │   └── PresetsScreen.tsx
│   ├── components/
│   │   ├── Knob.tsx
│   │   ├── Slider.tsx
│   │   ├── Toggle.tsx
│   │   └── ConnectionStatus.tsx
│   ├── services/
│   │   └── BleMidiService.ts
│   ├── hooks/
│   │   └── useBle.ts
│   └── types/
│       └── index.ts
├── ios/
├── android/
└── package.json
```

---

## 4. Servicio BLE MIDI (BleMidiService.ts)

```typescript
// src/services/BleMidiService.ts

import { BleManager, Device, Characteristic } from 'react-native-ble-plx';
import { Buffer } from 'buffer';

// UUIDs estándar BLE MIDI
const MIDI_SERVICE_UUID = '03B80E5A-EDE8-4B33-A751-6CE34EC4C700';
const MIDI_CHARACTERISTIC_UUID = '7772E5DB-3868-4112-A1A9-F2669D106BF3';

class BleMidiService {
  private manager: BleManager;
  private device: Device | null = null;
  private characteristic: Characteristic | null = null;
  private onConnectionChange: ((connected: boolean) => void) | null = null;
  private onMidiReceived: ((data: number[]) => void) | null = null;

  constructor() {
    this.manager = new BleManager();
  }

  // Iniciar escaneo
  async startScan(onDeviceFound: (device: Device) => void): Promise<void> {
    this.manager.startDeviceScan(
      [MIDI_SERVICE_UUID],
      { allowDuplicates: false },
      (error, device) => {
        if (error) {
          console.error('Scan error:', error);
          return;
        }
        if (device && device.name === 'DaisySynth') {
          onDeviceFound(device);
        }
      }
    );
  }

  // Detener escaneo
  stopScan(): void {
    this.manager.stopDeviceScan();
  }

  // Conectar a dispositivo
  async connect(device: Device): Promise<boolean> {
    try {
      this.stopScan();
      
      // Conectar
      const connectedDevice = await device.connect();
      
      // Descubrir servicios
      await connectedDevice.discoverAllServicesAndCharacteristics();
      
      // Obtener característica MIDI
      const services = await connectedDevice.services();
      for (const service of services) {
        if (service.uuid.toUpperCase() === MIDI_SERVICE_UUID.toUpperCase()) {
          const characteristics = await service.characteristics();
          for (const char of characteristics) {
            if (char.uuid.toUpperCase() === MIDI_CHARACTERISTIC_UUID.toUpperCase()) {
              this.characteristic = char;
              break;
            }
          }
        }
      }

      if (!this.characteristic) {
        throw new Error('MIDI characteristic not found');
      }

      this.device = connectedDevice;

      // Suscribirse a notificaciones
      this.characteristic.monitor((error, char) => {
        if (error) {
          console.error('Monitor error:', error);
          return;
        }
        if (char?.value && this.onMidiReceived) {
          const data = Buffer.from(char.value, 'base64');
          this.onMidiReceived(Array.from(data));
        }
      });

      // Monitorear desconexión
      connectedDevice.onDisconnected(() => {
        this.device = null;
        this.characteristic = null;
        if (this.onConnectionChange) {
          this.onConnectionChange(false);
        }
      });

      if (this.onConnectionChange) {
        this.onConnectionChange(true);
      }

      return true;
    } catch (error) {
      console.error('Connection error:', error);
      return false;
    }
  }

  // Desconectar
  async disconnect(): Promise<void> {
    if (this.device) {
      await this.device.cancelConnection();
      this.device = null;
      this.characteristic = null;
    }
  }

  // Enviar Control Change
  async sendCC(channel: number, cc: number, value: number): Promise<void> {
    if (!this.characteristic) {
      console.warn('Not connected');
      return;
    }

    // Formato BLE MIDI: [header][timestamp][status][data1][data2]
    const packet = Buffer.from([
      0x80,                    // Header
      0x80,                    // Timestamp
      0xB0 | (channel & 0x0F), // Control Change + channel
      cc & 0x7F,               // CC number
      value & 0x7F             // Value
    ]);

    await this.characteristic.writeWithResponse(packet.toString('base64'));
  }

  // Enviar Note On/Off
  async sendNote(channel: number, note: number, velocity: number, noteOn: boolean): Promise<void> {
    if (!this.characteristic) return;

    const status = noteOn ? 0x90 : 0x80;
    const packet = Buffer.from([
      0x80,
      0x80,
      status | (channel & 0x0F),
      note & 0x7F,
      velocity & 0x7F
    ]);

    await this.characteristic.writeWithResponse(packet.toString('base64'));
  }

  // Callbacks
  setOnConnectionChange(callback: (connected: boolean) => void): void {
    this.onConnectionChange = callback;
  }

  setOnMidiReceived(callback: (data: number[]) => void): void {
    this.onMidiReceived = callback;
  }

  // Estado
  isConnected(): boolean {
    return this.device !== null;
  }
}

export const bleMidiService = new BleMidiService();
```

---

## 5. Hook de BLE (useBle.ts)

```typescript
// src/hooks/useBle.ts

import { useState, useEffect, useCallback } from 'react';
import { Device } from 'react-native-ble-plx';
import { bleMidiService } from '../services/BleMidiService';

export function useBle() {
  const [isConnected, setIsConnected] = useState(false);
  const [isScanning, setIsScanning] = useState(false);
  const [devices, setDevices] = useState<Device[]>([]);

  useEffect(() => {
    bleMidiService.setOnConnectionChange(setIsConnected);
    
    return () => {
      bleMidiService.stopScan();
    };
  }, []);

  const startScan = useCallback(() => {
    setDevices([]);
    setIsScanning(true);
    
    bleMidiService.startScan((device) => {
      setDevices(prev => {
        if (prev.find(d => d.id === device.id)) return prev;
        return [...prev, device];
      });
    });

    // Detener después de 10 segundos
    setTimeout(() => {
      bleMidiService.stopScan();
      setIsScanning(false);
    }, 10000);
  }, []);

  const connect = useCallback(async (device: Device) => {
    setIsScanning(false);
    const success = await bleMidiService.connect(device);
    return success;
  }, []);

  const disconnect = useCallback(async () => {
    await bleMidiService.disconnect();
  }, []);

  const sendCC = useCallback((cc: number, value: number) => {
    bleMidiService.sendCC(0, cc, value);
  }, []);

  return {
    isConnected,
    isScanning,
    devices,
    startScan,
    connect,
    disconnect,
    sendCC
  };
}
```

---

## 6. Componente Slider (Slider.tsx)

```typescript
// src/components/Slider.tsx

import React, { useState, useCallback } from 'react';
import { View, Text, StyleSheet } from 'react-native';
import RNSlider from '@react-native-community/slider';

interface SliderProps {
  label: string;
  value: number;
  min?: number;
  max?: number;
  cc: number;
  onValueChange: (cc: number, value: number) => void;
}

export function Slider({ label, value, min = 0, max = 127, cc, onValueChange }: SliderProps) {
  const [localValue, setLocalValue] = useState(value);

  const handleChange = useCallback((val: number) => {
    setLocalValue(val);
  }, []);

  const handleComplete = useCallback((val: number) => {
    onValueChange(cc, Math.round(val));
  }, [cc, onValueChange]);

  return (
    <View style={styles.container}>
      <Text style={styles.label}>{label}</Text>
      <RNSlider
        style={styles.slider}
        minimumValue={min}
        maximumValue={max}
        value={localValue}
        onValueChange={handleChange}
        onSlidingComplete={handleComplete}
        minimumTrackTintColor="#4A90D9"
        maximumTrackTintColor="#333"
        thumbTintColor="#4A90D9"
      />
      <Text style={styles.value}>{Math.round(localValue)}</Text>
    </View>
  );
}

const styles = StyleSheet.create({
  container: {
    marginVertical: 10,
    paddingHorizontal: 20,
  },
  label: {
    color: '#FFF',
    fontSize: 14,
    marginBottom: 5,
  },
  slider: {
    width: '100%',
    height: 40,
  },
  value: {
    color: '#888',
    fontSize: 12,
    textAlign: 'right',
  },
});
```

---

## 7. Componente Toggle (Toggle.tsx)

```typescript
// src/components/Toggle.tsx

import React from 'react';
import { View, Text, TouchableOpacity, StyleSheet } from 'react-native';

interface ToggleProps {
  label: string;
  value: boolean;
  cc: number;
  onValueChange: (cc: number, value: number) => void;
}

export function Toggle({ label, value, cc, onValueChange }: ToggleProps) {
  const handlePress = () => {
    onValueChange(cc, value ? 0 : 127);
  };

  return (
    <TouchableOpacity style={styles.container} onPress={handlePress}>
      <View style={[styles.toggle, value && styles.toggleActive]}>
        <View style={[styles.indicator, value && styles.indicatorActive]} />
      </View>
      <Text style={styles.label}>{label}</Text>
    </TouchableOpacity>
  );
}

const styles = StyleSheet.create({
  container: {
    alignItems: 'center',
    margin: 10,
  },
  toggle: {
    width: 60,
    height: 60,
    borderRadius: 30,
    backgroundColor: '#333',
    justifyContent: 'center',
    alignItems: 'center',
    borderWidth: 2,
    borderColor: '#555',
  },
  toggleActive: {
    borderColor: '#4A90D9',
  },
  indicator: {
    width: 20,
    height: 20,
    borderRadius: 10,
    backgroundColor: '#555',
  },
  indicatorActive: {
    backgroundColor: '#4A90D9',
  },
  label: {
    color: '#FFF',
    fontSize: 12,
    marginTop: 5,
  },
});
```

---

## 8. Pantalla del Sintetizador (SynthScreen.tsx)

```typescript
// src/screens/SynthScreen.tsx

import React, { useState } from 'react';
import { View, Text, StyleSheet, ScrollView } from 'react-native';
import { Slider } from '../components/Slider';
import { useBle } from '../hooks/useBle';

export function SynthScreen() {
  const { sendCC, isConnected } = useBle();
  
  const [params, setParams] = useState({
    cutoff: 64,
    resonance: 32,
    attack: 10,
    decay: 30,
    sustain: 80,
    release: 40,
    oscMix: 64,
    volume: 100,
  });

  const handleParamChange = (cc: number, value: number) => {
    sendCC(cc, value);
    
    // Actualizar estado local
    const paramMap: { [key: number]: string } = {
      74: 'cutoff',
      71: 'resonance',
      73: 'attack',
      75: 'decay',
      76: 'sustain',
      72: 'release',
      77: 'oscMix',
      7: 'volume',
    };
    
    const paramName = paramMap[cc];
    if (paramName) {
      setParams(prev => ({ ...prev, [paramName]: value }));
    }
  };

  return (
    <ScrollView style={styles.container}>
      <Text style={styles.title}>Sintetizador</Text>
      
      {!isConnected && (
        <Text style={styles.warning}>⚠️ No conectado</Text>
      )}
      
      <View style={styles.section}>
        <Text style={styles.sectionTitle}>Filtro</Text>
        <Slider
          label="Cutoff"
          value={params.cutoff}
          cc={74}
          onValueChange={handleParamChange}
        />
        <Slider
          label="Resonance"
          value={params.resonance}
          cc={71}
          onValueChange={handleParamChange}
        />
      </View>
      
      <View style={styles.section}>
        <Text style={styles.sectionTitle}>Envolvente</Text>
        <Slider
          label="Attack"
          value={params.attack}
          cc={73}
          onValueChange={handleParamChange}
        />
        <Slider
          label="Decay"
          value={params.decay}
          cc={75}
          onValueChange={handleParamChange}
        />
        <Slider
          label="Sustain"
          value={params.sustain}
          cc={76}
          onValueChange={handleParamChange}
        />
        <Slider
          label="Release"
          value={params.release}
          cc={72}
          onValueChange={handleParamChange}
        />
      </View>
      
      <View style={styles.section}>
        <Text style={styles.sectionTitle}>Osciladores</Text>
        <Slider
          label="Osc Mix"
          value={params.oscMix}
          cc={77}
          onValueChange={handleParamChange}
        />
      </View>
      
      <View style={styles.section}>
        <Text style={styles.sectionTitle}>Master</Text>
        <Slider
          label="Volume"
          value={params.volume}
          cc={7}
          onValueChange={handleParamChange}
        />
      </View>
    </ScrollView>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: '#1a1a1a',
  },
  title: {
    color: '#FFF',
    fontSize: 24,
    fontWeight: 'bold',
    textAlign: 'center',
    marginVertical: 20,
  },
  warning: {
    color: '#FF6B6B',
    textAlign: 'center',
    marginBottom: 10,
  },
  section: {
    marginBottom: 20,
    paddingHorizontal: 10,
  },
  sectionTitle: {
    color: '#4A90D9',
    fontSize: 16,
    fontWeight: 'bold',
    marginBottom: 10,
    paddingHorizontal: 10,
  },
});
```

---

## 9. Pantalla de Efectos - CON GUITARRAS INDEPENDIENTES (EffectsScreen.tsx)

```typescript
// src/screens/EffectsScreen.tsx
// Controles independientes para Guitarra 1 y Guitarra 2

import React, { useState } from 'react';
import { View, Text, StyleSheet, ScrollView, TouchableOpacity } from 'react-native';
import { Slider } from '../components/Slider';
import { Toggle } from '../components/Toggle';
import { useBle } from '../hooks/useBle';

// Componente de efectos reutilizable para cada guitarra
function GuitarEffects({ 
  title, 
  color, 
  ccOffset,  // 20 para Gtr1, 40 para Gtr2
  sendCC 
}: { 
  title: string; 
  color: string; 
  ccOffset: number;
  sendCC: (cc: number, value: number) => void;
}) {
  const [fx, setFx] = useState({
    distOn: false, distDrive: 64, distTone: 64, distLevel: 80,
    delayOn: false, delayTime: 40, delayFb: 50, delayMix: 40,
    reverbOn: false, reverbSize: 60, reverbDamp: 50, reverbMix: 40,
    chorusOn: false, chorusRate: 64, chorusDepth: 64,
    volume: 100,
  });

  const handleChange = (cc: number, value: number) => {
    sendCC(cc, value);
  };

  return (
    <View style={[styles.guitarSection, { borderColor: color }]}>
      <Text style={[styles.guitarTitle, { color }]}>{title}</Text>
      
      {/* Volumen */}
      <Slider 
        label="🔊 Volumen" 
        value={fx.volume} 
        cc={ccOffset + 15}  // CC 35 o 55
        onValueChange={handleChange} 
      />
      
      {/* Distorsión */}
      <View style={styles.effectRow}>
        <Toggle
          label="🔥 Dist"
          value={fx.distOn}
          cc={ccOffset + 0}
          onValueChange={(cc, val) => {
            setFx(prev => ({ ...prev, distOn: val > 64 }));
            handleChange(cc, val);
          }}
        />
        {fx.distOn && (
          <View style={styles.effectParams}>
            <Slider label="Drive" value={fx.distDrive} cc={ccOffset + 1} onValueChange={handleChange} />
            <Slider label="Tone" value={fx.distTone} cc={ccOffset + 2} onValueChange={handleChange} />
          </View>
        )}
      </View>
      
      {/* Delay */}
      <View style={styles.effectRow}>
        <Toggle
          label="🔄 Delay"
          value={fx.delayOn}
          cc={ccOffset + 4}
          onValueChange={(cc, val) => {
            setFx(prev => ({ ...prev, delayOn: val > 64 }));
            handleChange(cc, val);
          }}
        />
        {fx.delayOn && (
          <View style={styles.effectParams}>
            <Slider label="Time" value={fx.delayTime} cc={ccOffset + 5} onValueChange={handleChange} />
            <Slider label="Feedback" value={fx.delayFb} cc={ccOffset + 6} onValueChange={handleChange} />
            <Slider label="Mix" value={fx.delayMix} cc={ccOffset + 7} onValueChange={handleChange} />
          </View>
        )}
      </View>
      
      {/* Reverb */}
      <View style={styles.effectRow}>
        <Toggle
          label="🌊 Reverb"
          value={fx.reverbOn}
          cc={ccOffset + 8}
          onValueChange={(cc, val) => {
            setFx(prev => ({ ...prev, reverbOn: val > 64 }));
            handleChange(cc, val);
          }}
        />
        {fx.reverbOn && (
          <View style={styles.effectParams}>
            <Slider label="Size" value={fx.reverbSize} cc={ccOffset + 9} onValueChange={handleChange} />
            <Slider label="Mix" value={fx.reverbMix} cc={ccOffset + 11} onValueChange={handleChange} />
          </View>
        )}
      </View>
      
      {/* Chorus */}
      <View style={styles.effectRow}>
        <Toggle
          label="✨ Chorus"
          value={fx.chorusOn}
          cc={ccOffset + 12}
          onValueChange={(cc, val) => {
            setFx(prev => ({ ...prev, chorusOn: val > 64 }));
            handleChange(cc, val);
          }}
        />
        {fx.chorusOn && (
          <View style={styles.effectParams}>
            <Slider label="Rate" value={fx.chorusRate} cc={ccOffset + 13} onValueChange={handleChange} />
            <Slider label="Depth" value={fx.chorusDepth} cc={ccOffset + 14} onValueChange={handleChange} />
          </View>
        )}
      </View>
    </View>
  );
}

// Presets rápidos
const PRESETS = {
  acoustic: { name: '🎸 Acústica', dist: 0, delay: 0, reverb: 80, chorus: 0 },
  clean: { name: '✨ Clean', dist: 0, delay: 40, reverb: 50, chorus: 60 },
  crunch: { name: '🔥 Crunch', dist: 60, delay: 0, reverb: 30, chorus: 0 },
  lead: { name: '🎵 Lead', dist: 80, delay: 50, reverb: 40, chorus: 0 },
  ambient: { name: '🌊 Ambient', dist: 0, delay: 70, reverb: 90, chorus: 40 },
};

export function EffectsScreen() {
  const { sendCC, isConnected } = useBle();

  // Aplicar preset a una guitarra
  const applyPreset = (guitarOffset: number, preset: typeof PRESETS.acoustic) => {
    sendCC(guitarOffset + 0, preset.dist > 0 ? 127 : 0);  // Dist on/off
    sendCC(guitarOffset + 1, preset.dist);                 // Dist drive
    sendCC(guitarOffset + 4, preset.delay > 0 ? 127 : 0); // Delay on/off
    sendCC(guitarOffset + 7, preset.delay);                // Delay mix
    sendCC(guitarOffset + 8, preset.reverb > 0 ? 127 : 0);// Reverb on/off
    sendCC(guitarOffset + 11, preset.reverb);              // Reverb mix
    sendCC(guitarOffset + 12, preset.chorus > 0 ? 127 : 0);// Chorus on/off
    sendCC(guitarOffset + 14, preset.chorus);              // Chorus depth
  };

  return (
    <ScrollView style={styles.container}>
      <Text style={styles.title}>Efectos de Guitarra</Text>
      
      {!isConnected && (
        <Text style={styles.warning}>⚠️ No conectado al sintetizador</Text>
      )}
      
      {/* Presets rápidos */}
      <View style={styles.presetsContainer}>
        <Text style={styles.presetsTitle}>Presets Rápidos:</Text>
        <View style={styles.presetsRow}>
          {Object.entries(PRESETS).map(([key, preset]) => (
            <View key={key} style={styles.presetGroup}>
              <Text style={styles.presetLabel}>{preset.name}</Text>
              <View style={styles.presetButtons}>
                <TouchableOpacity 
                  style={[styles.presetBtn, { backgroundColor: '#E91E63' }]}
                  onPress={() => applyPreset(20, preset)}
                >
                  <Text style={styles.presetBtnText}>G1</Text>
                </TouchableOpacity>
                <TouchableOpacity 
                  style={[styles.presetBtn, { backgroundColor: '#2196F3' }]}
                  onPress={() => applyPreset(40, preset)}
                >
                  <Text style={styles.presetBtnText}>G2</Text>
                </TouchableOpacity>
              </View>
            </View>
          ))}
        </View>
      </View>
      
      {/* Controles detallados lado a lado en iPad */}
      <View style={styles.guitarsContainer}>
        <GuitarEffects 
          title="🎸 Guitarra 1" 
          color="#E91E63" 
          ccOffset={20}
          sendCC={sendCC}
        />
        <GuitarEffects 
          title="🎸 Guitarra 2" 
          color="#2196F3" 
          ccOffset={40}
          sendCC={sendCC}
        />
      </View>
    </ScrollView>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: '#1a1a1a',
  },
  title: {
    color: '#FFF',
    fontSize: 24,
    fontWeight: 'bold',
    textAlign: 'center',
    marginVertical: 15,
  },
  warning: {
    color: '#FF6B6B',
    textAlign: 'center',
    marginBottom: 10,
  },
  presetsContainer: {
    backgroundColor: '#252525',
    margin: 10,
    padding: 15,
    borderRadius: 10,
  },
  presetsTitle: {
    color: '#888',
    fontSize: 14,
    marginBottom: 10,
  },
  presetsRow: {
    flexDirection: 'row',
    flexWrap: 'wrap',
    justifyContent: 'space-around',
  },
  presetGroup: {
    alignItems: 'center',
    margin: 5,
  },
  presetLabel: {
    color: '#FFF',
    fontSize: 12,
    marginBottom: 5,
  },
  presetButtons: {
    flexDirection: 'row',
  },
  presetBtn: {
    paddingHorizontal: 12,
    paddingVertical: 8,
    borderRadius: 5,
    marginHorizontal: 2,
  },
  presetBtnText: {
    color: '#FFF',
    fontWeight: 'bold',
    fontSize: 12,
  },
  guitarsContainer: {
    flexDirection: 'row',
    flexWrap: 'wrap',
    justifyContent: 'space-around',
  },
  guitarSection: {
    backgroundColor: '#252525',
    margin: 10,
    padding: 15,
    borderRadius: 10,
    borderWidth: 2,
    minWidth: 300,
    flex: 1,
  },
  guitarTitle: {
    fontSize: 20,
    fontWeight: 'bold',
    marginBottom: 15,
    textAlign: 'center',
  },
  effectRow: {
    marginVertical: 5,
  },
  effectParams: {
    marginLeft: 20,
    marginTop: 5,
  },
});
```

---

## 10. App Principal (App.tsx)

```typescript
// src/App.tsx

import React from 'react';
import { NavigationContainer } from '@react-navigation/native';
import { createBottomTabNavigator } from '@react-navigation/bottom-tabs';
import { View, Text, TouchableOpacity, StyleSheet } from 'react-native';
import { SynthScreen } from './screens/SynthScreen';
import { EffectsScreen } from './screens/EffectsScreen';
import { useBle } from './hooks/useBle';

const Tab = createBottomTabNavigator();

function ConnectionHeader() {
  const { isConnected, isScanning, devices, startScan, connect, disconnect } = useBle();

  return (
    <View style={styles.header}>
      <View style={styles.statusRow}>
        <View style={[styles.statusDot, isConnected && styles.statusConnected]} />
        <Text style={styles.statusText}>
          {isConnected ? 'Conectado' : 'Desconectado'}
        </Text>
      </View>
      
      {!isConnected && (
        <TouchableOpacity
          style={styles.scanButton}
          onPress={isScanning ? undefined : startScan}
        >
          <Text style={styles.scanButtonText}>
            {isScanning ? 'Buscando...' : 'Buscar'}
          </Text>
        </TouchableOpacity>
      )}
      
      {!isConnected && devices.map(device => (
        <TouchableOpacity
          key={device.id}
          style={styles.deviceButton}
          onPress={() => connect(device)}
        >
          <Text style={styles.deviceText}>{device.name}</Text>
        </TouchableOpacity>
      ))}
      
      {isConnected && (
        <TouchableOpacity style={styles.disconnectButton} onPress={disconnect}>
          <Text style={styles.disconnectText}>Desconectar</Text>
        </TouchableOpacity>
      )}
    </View>
  );
}

export default function App() {
  return (
    <NavigationContainer>
      <View style={styles.container}>
        <ConnectionHeader />
        <Tab.Navigator
          screenOptions={{
            tabBarStyle: { backgroundColor: '#1a1a1a', borderTopColor: '#333' },
            tabBarActiveTintColor: '#4A90D9',
            tabBarInactiveTintColor: '#888',
            headerShown: false,
          }}
        >
          <Tab.Screen name="Synth" component={SynthScreen} />
          <Tab.Screen name="Effects" component={EffectsScreen} />
        </Tab.Navigator>
      </View>
    </NavigationContainer>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: '#1a1a1a',
  },
  header: {
    backgroundColor: '#252525',
    padding: 15,
    paddingTop: 50,
    flexDirection: 'row',
    alignItems: 'center',
    flexWrap: 'wrap',
  },
  statusRow: {
    flexDirection: 'row',
    alignItems: 'center',
    marginRight: 15,
  },
  statusDot: {
    width: 10,
    height: 10,
    borderRadius: 5,
    backgroundColor: '#FF6B6B',
    marginRight: 8,
  },
  statusConnected: {
    backgroundColor: '#4CAF50',
  },
  statusText: {
    color: '#FFF',
    fontSize: 14,
  },
  scanButton: {
    backgroundColor: '#4A90D9',
    paddingHorizontal: 15,
    paddingVertical: 8,
    borderRadius: 5,
  },
  scanButtonText: {
    color: '#FFF',
    fontWeight: 'bold',
  },
  deviceButton: {
    backgroundColor: '#333',
    paddingHorizontal: 15,
    paddingVertical: 8,
    borderRadius: 5,
    marginLeft: 10,
  },
  deviceText: {
    color: '#FFF',
  },
  disconnectButton: {
    backgroundColor: '#FF6B6B',
    paddingHorizontal: 15,
    paddingVertical: 8,
    borderRadius: 5,
  },
  disconnectText: {
    color: '#FFF',
  },
});
```

---

## 11. Ejecutar en iPad

```bash
# Ejecutar en simulador
npx react-native run-ios --simulator="iPad (10th generation)"

# Para dispositivo real:
# 1. Conecta el iPad por USB
# 2. Abre el proyecto en Xcode (ios/DaisySynthController.xcworkspace)
# 3. Selecciona tu iPad como destino
# 4. Click en Run
```

---

## 12. Permisos de Bluetooth (Info.plist)

Agrega a `ios/DaisySynthController/Info.plist`:

```xml
<key>NSBluetoothAlwaysUsageDescription</key>
<string>Esta app necesita Bluetooth para conectarse al sintetizador</string>
<key>NSBluetoothPeripheralUsageDescription</key>
<string>Esta app necesita Bluetooth para conectarse al sintetizador</string>
```

---

*Anterior: [10-SOFTWARE-ESP32.md](./10-SOFTWARE-ESP32.md)*
*Siguiente: [12-ENSAMBLAJE-FINAL.md](./12-ENSAMBLAJE-FINAL.md)*
