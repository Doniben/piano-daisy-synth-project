# 🎵 Software del Daisy Seed - Parte 2

Continuación del código del sintetizador y efectos.

---

## 7. Efectos - Implementación (effects.cpp)

```cpp
// effects.cpp
// Implementación de efectos de audio

#include "effects.h"
#include <cmath>

void Effects::Init(float sr) {
    sampleRate = sr;
    
    // Parámetros por defecto
    params.distEnabled = false;
    params.distDrive = 0.5f;
    params.distTone = 0.5f;
    params.distLevel = 0.7f;
    
    params.delayEnabled = false;
    params.delayTime = 0.3f;
    params.delayFeedback = 0.4f;
    params.delayMix = 0.3f;
    
    params.reverbEnabled = false;
    params.reverbSize = 0.6f;
    params.reverbDamp = 0.5f;
    params.reverbMix = 0.3f;
    
    params.chorusEnabled = false;
    params.chorusRate = 1.5f;
    params.chorusDepth = 0.5f;
    params.chorusMix = 0.5f;
    
    params.tremoloEnabled = false;
    params.tremoloRate = 5.0f;
    params.tremoloDepth = 0.5f;
    
    // Inicializar módulos
    distortion.Init();
    distortion.SetDrive(params.distDrive);
    
    delayL.Init();
    delayR.Init();
    delayL.SetDelay(sampleRate * params.delayTime);
    delayR.SetDelay(sampleRate * params.delayTime);
    
    reverb.Init(sampleRate);
    reverb.SetFeedback(params.reverbSize);
    reverb.SetLpFreq(18000.0f * (1.0f - params.reverbDamp));
    
    chorus.Init(sampleRate);
    chorus.SetLfoFreq(params.chorusRate);
    chorus.SetLfoDepth(params.chorusDepth);
    
    tremolo.Init(sampleRate);
    tremolo.SetFreq(params.tremoloRate);
    tremolo.SetDepth(params.tremoloDepth);
    
    distToneFilter.Init(sampleRate);
    distToneFilter.SetFreq(1000.0f + params.distTone * 4000.0f);
}

void Effects::Process(float inL, float inR, float* outL, float* outR) {
    float sigL = inL;
    float sigR = inR;
    
    // === DISTORSIÓN ===
    if(params.distEnabled) {
        distortion.SetDrive(params.distDrive);
        distToneFilter.SetFreq(500.0f + params.distTone * 5000.0f);
        
        sigL = distortion.Process(sigL);
        sigR = distortion.Process(sigR);
        
        sigL = distToneFilter.Process(sigL) * params.distLevel;
        sigR = distToneFilter.Process(sigR) * params.distLevel;
    }
    
    // === CHORUS ===
    if(params.chorusEnabled) {
        chorus.SetLfoFreq(params.chorusRate);
        chorus.SetLfoDepth(params.chorusDepth);
        
        float chorusOut = chorus.Process(sigL);
        sigL = sigL * (1.0f - params.chorusMix) + chorusOut * params.chorusMix;
        
        chorusOut = chorus.Process(sigR);
        sigR = sigR * (1.0f - params.chorusMix) + chorusOut * params.chorusMix;
    }
    
    // === TREMOLO ===
    if(params.tremoloEnabled) {
        tremolo.SetFreq(params.tremoloRate);
        tremolo.SetDepth(params.tremoloDepth);
        
        float trem = tremolo.Process(1.0f);
        sigL *= trem;
        sigR *= trem;
    }
    
    // === DELAY ===
    if(params.delayEnabled) {
        float delayTimeSmpl = sampleRate * params.delayTime;
        delayL.SetDelay(delayTimeSmpl);
        delayR.SetDelay(delayTimeSmpl * 1.02f);  // Slight offset for stereo
        
        float delayOutL = delayL.Read();
        float delayOutR = delayR.Read();
        
        delayL.Write(sigL + delayOutL * params.delayFeedback);
        delayR.Write(sigR + delayOutR * params.delayFeedback);
        
        sigL = sigL * (1.0f - params.delayMix) + delayOutL * params.delayMix;
        sigR = sigR * (1.0f - params.delayMix) + delayOutR * params.delayMix;
    }
    
    // === REVERB ===
    if(params.reverbEnabled) {
        reverb.SetFeedback(params.reverbSize);
        reverb.SetLpFreq(18000.0f * (1.0f - params.reverbDamp));
        
        float revOutL, revOutR;
        reverb.Process(sigL, sigR, &revOutL, &revOutR);
        
        sigL = sigL * (1.0f - params.reverbMix) + revOutL * params.reverbMix;
        sigR = sigR * (1.0f - params.reverbMix) + revOutR * params.reverbMix;
    }
    
    *outL = sigL;
    *outR = sigR;
}

void Effects::SetParameter(uint8_t effect, uint8_t param, float value) {
    switch(effect) {
        case 0: // Distorsión
            switch(param) {
                case 0: params.distEnabled = value > 0.5f; break;
                case 1: params.distDrive = value; break;
                case 2: params.distTone = value; break;
                case 3: params.distLevel = value; break;
            }
            break;
            
        case 1: // Delay
            switch(param) {
                case 0: params.delayEnabled = value > 0.5f; break;
                case 1: params.delayTime = 0.01f + value * 0.99f; break;
                case 2: params.delayFeedback = value * 0.95f; break;
                case 3: params.delayMix = value; break;
            }
            break;
            
        case 2: // Reverb
            switch(param) {
                case 0: params.reverbEnabled = value > 0.5f; break;
                case 1: params.reverbSize = value; break;
                case 2: params.reverbDamp = value; break;
                case 3: params.reverbMix = value; break;
            }
            break;
            
        case 3: // Chorus
            switch(param) {
                case 0: params.chorusEnabled = value > 0.5f; break;
                case 1: params.chorusRate = 0.1f + value * 4.9f; break;
                case 2: params.chorusDepth = value; break;
                case 3: params.chorusMix = value; break;
            }
            break;
            
        case 4: // Tremolo
            switch(param) {
                case 0: params.tremoloEnabled = value > 0.5f; break;
                case 1: params.tremoloRate = 0.5f + value * 14.5f; break;
                case 2: params.tremoloDepth = value; break;
            }
            break;
    }
}
```

---

## 8. Manejador MIDI con Efectos Independientes

```cpp
// midi_handler.h

#ifndef MIDI_HANDLER_H
#define MIDI_HANDLER_H

#include "daisy_seed.h"
#include "synth.h"
#include "effects.h"

using namespace daisy;

class MidiHandler {
public:
    void Init(DaisySeed* hw, Synth* synth, Effects* gtr1fx, Effects* gtr2fx);
    void Process();
    
    // Volúmenes de guitarra (accesibles para ajustar)
    float* guitar1Volume;
    float* guitar2Volume;
    
private:
    DaisySeed* hardware;
    Synth* synthPtr;
    Effects* guitar1Effects;
    Effects* guitar2Effects;
    
    void HandleNoteOn(uint8_t channel, uint8_t note, uint8_t velocity);
    void HandleNoteOff(uint8_t channel, uint8_t note);
    void HandleCC(uint8_t channel, uint8_t cc, uint8_t value);
};

#endif
```

```cpp
// midi_handler.cpp - CON EFECTOS INDEPENDIENTES

#include "midi_handler.h"

void MidiHandler::Init(DaisySeed* hw, Synth* synth, Effects* gtr1fx, Effects* gtr2fx) {
    hardware = hw;
    synthPtr = synth;
    guitar1Effects = gtr1fx;
    guitar2Effects = gtr2fx;
}

void MidiHandler::Process() {
    hardware->usb_handle.Process();
    
    while(hardware->usb_handle.HasEvents()) {
        auto event = hardware->usb_handle.PopEvent();
        
        switch(event.type) {
            case MidiMessageType::NoteOn:
                HandleNoteOn(event.channel, event.data[0], event.data[1]);
                break;
            case MidiMessageType::NoteOff:
                HandleNoteOff(event.channel, event.data[0]);
                break;
            case MidiMessageType::ControlChange:
                HandleCC(event.channel, event.data[0], event.data[1]);
                break;
            default:
                break;
        }
    }
}

void MidiHandler::HandleNoteOn(uint8_t channel, uint8_t note, uint8_t velocity) {
    synthPtr->NoteOn(note, velocity);
}

void MidiHandler::HandleNoteOff(uint8_t channel, uint8_t note) {
    synthPtr->NoteOff(note);
}

void MidiHandler::HandleCC(uint8_t channel, uint8_t cc, uint8_t value) {
    float normalized = value / 127.0f;
    
    // === SINTETIZADOR (CC 1-19) ===
    if(cc < 20) {
        switch(cc) {
            case 1:  synthPtr->SetParameter(0, normalized); break;
            case 7:  synthPtr->SetParameter(11, normalized); break;
            case 71: synthPtr->SetParameter(5, normalized); break;
            case 73: synthPtr->SetParameter(7, normalized); break;
            case 74: synthPtr->SetParameter(4, normalized); break;
            case 75: synthPtr->SetParameter(8, normalized); break;
        }
    }
    // === GUITARRA 1 (CC 20-39) ===
    else if(cc >= 20 && cc < 40) {
        uint8_t localCC = cc - 20;
        uint8_t effect = localCC / 4;  // 0=dist, 1=delay, 2=reverb, 3=chorus
        uint8_t param = localCC % 4;
        
        if(cc == 35) {
            // Volumen guitarra 1
            if(guitar1Volume) *guitar1Volume = normalized;
        } else if(effect < 4) {
            guitar1Effects->SetParameter(effect, param, normalized);
        }
    }
    // === GUITARRA 2 (CC 40-59) ===
    else if(cc >= 40 && cc < 60) {
        uint8_t localCC = cc - 40;
        uint8_t effect = localCC / 4;
        uint8_t param = localCC % 4;
        
        if(cc == 55) {
            // Volumen guitarra 2
            if(guitar2Volume) *guitar2Volume = normalized;
        } else if(effect < 4) {
            guitar2Effects->SetParameter(effect, param, normalized);
        }
    }
}
```

---

## 9. Programa Principal (main.cpp) - CON EFECTOS INDEPENDIENTES

```cpp
// main.cpp
// Programa principal del sintetizador + efectos INDEPENDIENTES por guitarra

#include "daisy_seed.h"
#include "daisysp.h"
#include "config.h"
#include "synth.h"
#include "effects.h"
#include "midi_handler.h"

using namespace daisy;
using namespace daisysp;

// Hardware
DaisySeed hw;

// Módulos
Synth synth;
Effects guitar1Effects;  // Efectos para Guitarra 1 (entrada L)
Effects guitar2Effects;  // Efectos para Guitarra 2 (entrada R)
MidiHandler midiHandler;

// Niveles de mezcla por guitarra
float guitar1Volume = 0.8f;
float guitar2Volume = 0.8f;

// Callback de audio
void AudioCallback(AudioHandle::InputBuffer in,
                   AudioHandle::OutputBuffer out,
                   size_t size) {
    // Procesar MIDI
    midiHandler.Process();
    
    // Procesar sintetizador
    float synthOutL[BLOCK_SIZE];
    float synthOutR[BLOCK_SIZE];
    synth.Process(synthOutL, synthOutR, size);
    
    // Procesar cada guitarra con sus propios efectos
    for(size_t i = 0; i < size; i++) {
        float gtr1L, gtr1R;
        float gtr2L, gtr2R;
        
        // Guitarra 1: entrada L, procesa en estéreo
        guitar1Effects.Process(in[0][i], in[0][i], &gtr1L, &gtr1R);
        
        // Guitarra 2: entrada R, procesa en estéreo
        guitar2Effects.Process(in[1][i], in[1][i], &gtr2L, &gtr2R);
        
        // Mezclar todo: Synth + Guitarra1 + Guitarra2
        float mixL = synthOutL[i] 
                   + gtr1L * guitar1Volume * 0.7f   // Gtr1 más a la izquierda
                   + gtr2L * guitar2Volume * 0.3f;  // Gtr2 menos a la izquierda
                   
        float mixR = synthOutR[i]
                   + gtr1R * guitar1Volume * 0.3f   // Gtr1 menos a la derecha
                   + gtr2R * guitar2Volume * 0.7f;  // Gtr2 más a la derecha
        
        // Limitar para evitar clipping
        out[0][i] = fminf(fmaxf(mixL, -1.0f), 1.0f);
        out[1][i] = fminf(fmaxf(mixR, -1.0f), 1.0f);
    }
}

int main(void) {
    // Inicializar hardware
    hw.Init();
    hw.SetAudioBlockSize(BLOCK_SIZE);
    hw.SetAudioSampleRate(SaiHandle::Config::SampleRate::SAI_48KHZ);
    
    float sampleRate = hw.AudioSampleRate();
    
    // Inicializar USB MIDI
    MidiUsbHandler::Config midi_cfg;
    midi_cfg.transport_config.periph = MidiUsbTransport::Config::INTERNAL;
    hw.usb_handle.Init(midi_cfg);
    
    // Inicializar módulos
    synth.Init(sampleRate);
    guitar1Effects.Init(sampleRate);  // Efectos guitarra 1
    guitar2Effects.Init(sampleRate);  // Efectos guitarra 2
    midiHandler.Init(&hw, &synth, &guitar1Effects, &guitar2Effects);
    
    // Iniciar audio
    hw.StartAudio(AudioCallback);
    
    // Loop principal
    while(1) {
        // El procesamiento ocurre en el callback
    }
}
```

---

## 10. Compilar y Flashear

### Compilar

```bash
cd ~/Projects/daisy-synth/daisy-synth-firmware
make clean
make
```

### Flashear

```bash
# Poner Daisy en modo DFU:
# 1. Mantén presionado BOOT
# 2. Presiona y suelta RESET
# 3. Suelta BOOT

make program-dfu
```

### Verificar

1. Conecta un controlador MIDI USB
2. Conecta auriculares o amplificador a la salida
3. Toca notas - deberías escuchar el sintetizador
4. Conecta una guitarra a la entrada - deberías escucharla procesada

---

## 11. Mapeo de Controles MIDI - EFECTOS INDEPENDIENTES

### Sintetizador (CC 1-19)

| CC | Parámetro |
|----|-----------|
| 1 | Forma de onda Osc1 |
| 7 | Volumen master |
| 71 | Resonancia del filtro |
| 73 | Attack |
| 74 | Cutoff del filtro |
| 75 | Decay |

### Guitarra 1 (CC 20-39)

| CC | Parámetro |
|----|-----------|
| 20 | Distorsión ON/OFF |
| 21 | Distorsión Drive |
| 22 | Distorsión Tone |
| 23 | Distorsión Level |
| 24 | Delay ON/OFF |
| 25 | Delay Time |
| 26 | Delay Feedback |
| 27 | Delay Mix |
| 28 | Reverb ON/OFF |
| 29 | Reverb Size |
| 30 | Reverb Damp |
| 31 | Reverb Mix |
| 32 | Chorus ON/OFF |
| 33 | Chorus Rate |
| 34 | Chorus Depth |
| 35 | Volumen Guitarra 1 |

### Guitarra 2 (CC 40-59)

| CC | Parámetro |
|----|-----------|
| 40 | Distorsión ON/OFF |
| 41 | Distorsión Drive |
| 42 | Distorsión Tone |
| 43 | Distorsión Level |
| 44 | Delay ON/OFF |
| 45 | Delay Time |
| 46 | Delay Feedback |
| 47 | Delay Mix |
| 48 | Reverb ON/OFF |
| 49 | Reverb Size |
| 50 | Reverb Damp |
| 51 | Reverb Mix |
| 52 | Chorus ON/OFF |
| 53 | Chorus Rate |
| 54 | Chorus Depth |
| 55 | Volumen Guitarra 2 |

### Ejemplo de uso

```
Guitarra 1 (Acústica/Clean):
- CC 20 = 0   (Distorsión OFF)
- CC 28 = 127 (Reverb ON)
- CC 29 = 80  (Reverb Size medio-grande)

Guitarra 2 (Eléctrica/Distorsión):
- CC 40 = 127 (Distorsión ON)
- CC 41 = 100 (Drive alto)
- CC 44 = 127 (Delay ON)
- CC 45 = 60  (Delay medio)
```

---

## 12. Referencias

- [DaisySP Documentation](https://electro-smith.github.io/DaisySP/)
- [libDaisy Documentation](https://electro-smith.github.io/libDaisy/)
- [Daisy Seed 7-Voice VA Synthesizer](https://github.com/Nettech15/Daisy-Seed-7-Voice-VA-Synthesizer)

---

*Anterior: [08-GUIA-SOLDADURA.md](./08-GUIA-SOLDADURA.md)*
*Siguiente: [10-SOFTWARE-ESP32.md](./10-SOFTWARE-ESP32.md)*
