# 🎵 Software del Daisy Seed

Este documento cubre el código del sintetizador y los efectos de guitarra para el Daisy Seed.

---

## 1. Estructura del Proyecto

```
daisy-synth-firmware/
├── Makefile
├── src/
│   ├── main.cpp           # Punto de entrada
│   ├── synth.h            # Definiciones del sintetizador
│   ├── synth.cpp          # Implementación del sintetizador
│   ├── effects.h          # Definiciones de efectos
│   ├── effects.cpp        # Implementación de efectos
│   ├── midi_handler.h     # Manejo de MIDI
│   ├── midi_handler.cpp   # Implementación MIDI
│   └── config.h           # Configuración global
└── .vscode/
    └── c_cpp_properties.json
```

---

## 2. Archivo de Configuración (config.h)

```cpp
// config.h
// Configuración global del proyecto

#ifndef CONFIG_H
#define CONFIG_H

// ============================================
// CONFIGURACIÓN DE AUDIO
// ============================================
#define SAMPLE_RATE     48000
#define BLOCK_SIZE      48
#define NUM_CHANNELS    2

// ============================================
// CONFIGURACIÓN DEL SINTETIZADOR
// ============================================
#define NUM_VOICES      7
#define NUM_OSCILLATORS 2

// ============================================
// CONFIGURACIÓN DE EFECTOS
// ============================================
#define MAX_DELAY_TIME  1.0f    // segundos
#define REVERB_SIZE     0.85f

// ============================================
// PINES DEL DAISY SEED
// ============================================
// Audio (fijos en el Daisy Seed)
// Pin 18: Audio OUT L
// Pin 19: Audio IN L
// Pin 20: Audio IN R  
// Pin 21: Audio OUT R / AGND

// UART para comunicación con ESP32
#define ESP32_TX_PIN    13  // D13 - TX hacia ESP32
#define ESP32_RX_PIN    14  // D14 - RX desde ESP32

// ============================================
// CONFIGURACIÓN MIDI
// ============================================
#define MIDI_CHANNEL    0   // Canal MIDI (0 = todos)

#endif // CONFIG_H
```

---

## 3. Makefile

```makefile
# Makefile para Daisy Seed Synth

# Nombre del proyecto
TARGET = daisy_synth

# Fuentes
CPP_SOURCES = \
    src/main.cpp \
    src/synth.cpp \
    src/effects.cpp \
    src/midi_handler.cpp

# Ruta a libDaisy (ajustar según tu instalación)
LIBDAISY_DIR = ../../libDaisy

# Incluir el Makefile común de Daisy
include $(LIBDAISY_DIR)/core/Makefile
```

---

## 4. Sintetizador - Cabecera (synth.h)

```cpp
// synth.h
// Sintetizador polifónico de 7 voces

#ifndef SYNTH_H
#define SYNTH_H

#include "daisy_seed.h"
#include "daisysp.h"
#include "config.h"

using namespace daisy;
using namespace daisysp;

// ============================================
// ESTRUCTURA DE UNA VOZ
// ============================================
struct Voice {
    // Osciladores
    Oscillator osc1;
    Oscillator osc2;
    
    // Envolventes
    Adsr ampEnv;
    Adsr filterEnv;
    
    // Filtro
    MoogLadder filter;
    
    // Estado
    bool active;
    uint8_t note;
    uint8_t velocity;
    float frequency;
};

// ============================================
// PARÁMETROS DEL SINTETIZADOR
// ============================================
struct SynthParams {
    // Osciladores
    uint8_t osc1Wave;       // 0=Sin, 1=Saw, 2=Square, 3=Tri
    uint8_t osc2Wave;
    float oscMix;           // 0.0 - 1.0
    float osc2Detune;       // -1.0 - 1.0 (semitonos)
    float osc2Octave;       // -2, -1, 0, 1, 2
    
    // Filtro
    float filterCutoff;     // 20 - 20000 Hz
    float filterRes;        // 0.0 - 1.0
    float filterEnvAmount;  // 0.0 - 1.0
    
    // Envolvente de amplitud
    float ampAttack;        // 0.001 - 5.0 s
    float ampDecay;
    float ampSustain;       // 0.0 - 1.0
    float ampRelease;
    
    // Envolvente de filtro
    float filterAttack;
    float filterDecay;
    float filterSustain;
    float filterRelease;
    
    // LFO
    float lfoRate;          // 0.1 - 20 Hz
    float lfoDepth;         // 0.0 - 1.0
    uint8_t lfoTarget;      // 0=Pitch, 1=Filter, 2=Amp
    
    // Master
    float masterVolume;     // 0.0 - 1.0
};

// ============================================
// CLASE PRINCIPAL DEL SINTETIZADOR
// ============================================
class Synth {
public:
    void Init(float sampleRate);
    void Process(float* outL, float* outR, size_t size);
    
    // Control MIDI
    void NoteOn(uint8_t note, uint8_t velocity);
    void NoteOff(uint8_t note);
    void SetParameter(uint8_t param, float value);
    
    // Acceso a parámetros
    SynthParams& GetParams() { return params; }
    
private:
    Voice voices[NUM_VOICES];
    SynthParams params;
    Oscillator lfo;
    float sampleRate;
    
    int FindFreeVoice();
    int FindVoiceByNote(uint8_t note);
    float NoteToFreq(uint8_t note);
};

#endif // SYNTH_H
```

---

## 5. Sintetizador - Implementación (synth.cpp)

```cpp
// synth.cpp
// Implementación del sintetizador

#include "synth.h"
#include <cmath>

// Tabla de conversión MIDI a frecuencia
static const float MIDI_FREQ_TABLE[128] = {
    8.18f, 8.66f, 9.18f, 9.72f, 10.30f, 10.91f, 11.56f, 12.25f,
    12.98f, 13.75f, 14.57f, 15.43f, 16.35f, 17.32f, 18.35f, 19.45f,
    20.60f, 21.83f, 23.12f, 24.50f, 25.96f, 27.50f, 29.14f, 30.87f,
    32.70f, 34.65f, 36.71f, 38.89f, 41.20f, 43.65f, 46.25f, 49.00f,
    51.91f, 55.00f, 58.27f, 61.74f, 65.41f, 69.30f, 73.42f, 77.78f,
    82.41f, 87.31f, 92.50f, 98.00f, 103.83f, 110.00f, 116.54f, 123.47f,
    130.81f, 138.59f, 146.83f, 155.56f, 164.81f, 174.61f, 185.00f, 196.00f,
    207.65f, 220.00f, 233.08f, 246.94f, 261.63f, 277.18f, 293.66f, 311.13f,
    329.63f, 349.23f, 369.99f, 392.00f, 415.30f, 440.00f, 466.16f, 493.88f,
    523.25f, 554.37f, 587.33f, 622.25f, 659.26f, 698.46f, 739.99f, 783.99f,
    830.61f, 880.00f, 932.33f, 987.77f, 1046.50f, 1108.73f, 1174.66f, 1244.51f,
    1318.51f, 1396.91f, 1479.98f, 1567.98f, 1661.22f, 1760.00f, 1864.66f, 1975.53f,
    2093.00f, 2217.46f, 2349.32f, 2489.02f, 2637.02f, 2793.83f, 2959.96f, 3135.96f,
    3322.44f, 3520.00f, 3729.31f, 3951.07f, 4186.01f, 4434.92f, 4698.64f, 4978.03f,
    5274.04f, 5587.65f, 5919.91f, 6271.93f, 6644.88f, 7040.00f, 7458.62f, 7902.13f,
    8372.02f, 8869.84f, 9397.27f, 9956.06f, 10548.08f, 11175.30f, 11839.82f, 12543.85f
};

void Synth::Init(float sr) {
    sampleRate = sr;
    
    // Inicializar parámetros por defecto
    params.osc1Wave = 1;        // Saw
    params.osc2Wave = 1;        // Saw
    params.oscMix = 0.5f;
    params.osc2Detune = 0.1f;
    params.osc2Octave = 0;
    
    params.filterCutoff = 5000.0f;
    params.filterRes = 0.3f;
    params.filterEnvAmount = 0.5f;
    
    params.ampAttack = 0.01f;
    params.ampDecay = 0.1f;
    params.ampSustain = 0.7f;
    params.ampRelease = 0.3f;
    
    params.filterAttack = 0.01f;
    params.filterDecay = 0.2f;
    params.filterSustain = 0.5f;
    params.filterRelease = 0.3f;
    
    params.lfoRate = 2.0f;
    params.lfoDepth = 0.0f;
    params.lfoTarget = 0;
    
    params.masterVolume = 0.8f;
    
    // Inicializar LFO
    lfo.Init(sampleRate);
    lfo.SetWaveform(Oscillator::WAVE_SIN);
    lfo.SetFreq(params.lfoRate);
    
    // Inicializar voces
    for(int i = 0; i < NUM_VOICES; i++) {
        voices[i].osc1.Init(sampleRate);
        voices[i].osc2.Init(sampleRate);
        voices[i].ampEnv.Init(sampleRate);
        voices[i].filterEnv.Init(sampleRate);
        voices[i].filter.Init(sampleRate);
        
        voices[i].active = false;
        voices[i].note = 0;
        voices[i].velocity = 0;
    }
}

void Synth::NoteOn(uint8_t note, uint8_t velocity) {
    if(velocity == 0) {
        NoteOff(note);
        return;
    }
    
    int voiceIdx = FindFreeVoice();
    if(voiceIdx < 0) return;
    
    Voice& v = voices[voiceIdx];
    
    v.note = note;
    v.velocity = velocity;
    v.active = true;
    v.frequency = NoteToFreq(note);
    
    // Configurar osciladores
    v.osc1.SetWaveform(params.osc1Wave);
    v.osc1.SetFreq(v.frequency);
    
    float osc2Freq = v.frequency * powf(2.0f, params.osc2Octave + params.osc2Detune/12.0f);
    v.osc2.SetWaveform(params.osc2Wave);
    v.osc2.SetFreq(osc2Freq);
    
    // Configurar envolventes
    v.ampEnv.SetAttackTime(params.ampAttack);
    v.ampEnv.SetDecayTime(params.ampDecay);
    v.ampEnv.SetSustainLevel(params.ampSustain);
    v.ampEnv.SetReleaseTime(params.ampRelease);
    
    v.filterEnv.SetAttackTime(params.filterAttack);
    v.filterEnv.SetDecayTime(params.filterDecay);
    v.filterEnv.SetSustainLevel(params.filterSustain);
    v.filterEnv.SetReleaseTime(params.filterRelease);
    
    // Configurar filtro
    v.filter.SetRes(params.filterRes);
    
    // Trigger envolventes
    v.ampEnv.Retrigger(false);
    v.filterEnv.Retrigger(false);
}

void Synth::NoteOff(uint8_t note) {
    int voiceIdx = FindVoiceByNote(note);
    if(voiceIdx >= 0) {
        // No desactivamos inmediatamente, dejamos que el release actúe
        voices[voiceIdx].ampEnv.Retrigger(true);  // Gate off
        voices[voiceIdx].filterEnv.Retrigger(true);
    }
}

void Synth::Process(float* outL, float* outR, size_t size) {
    float lfoVal = lfo.Process();
    
    for(size_t i = 0; i < size; i++) {
        float mixL = 0.0f;
        float mixR = 0.0f;
        
        for(int v = 0; v < NUM_VOICES; v++) {
            if(!voices[v].active) continue;
            
            Voice& voice = voices[v];
            
            // Procesar osciladores
            float osc1Out = voice.osc1.Process();
            float osc2Out = voice.osc2.Process();
            float oscMix = osc1Out * (1.0f - params.oscMix) + osc2Out * params.oscMix;
            
            // Procesar envolventes
            float ampEnvVal = voice.ampEnv.Process(voice.active);
            float filterEnvVal = voice.filterEnv.Process(voice.active);
            
            // Si la envolvente terminó, desactivar voz
            if(ampEnvVal < 0.001f && !voice.active) {
                voice.active = false;
                continue;
            }
            
            // Aplicar filtro
            float cutoff = params.filterCutoff + (filterEnvVal * params.filterEnvAmount * 10000.0f);
            cutoff = fminf(fmaxf(cutoff, 20.0f), 18000.0f);
            voice.filter.SetFreq(cutoff);
            float filtered = voice.filter.Process(oscMix);
            
            // Aplicar envolvente de amplitud y velocity
            float velocityScale = voice.velocity / 127.0f;
            float voiceOut = filtered * ampEnvVal * velocityScale;
            
            // Mezclar (simple stereo spread)
            float pan = (v % 2 == 0) ? 0.4f : 0.6f;
            mixL += voiceOut * (1.0f - pan);
            mixR += voiceOut * pan;
        }
        
        // Aplicar volumen master
        outL[i] = mixL * params.masterVolume;
        outR[i] = mixR * params.masterVolume;
    }
}

int Synth::FindFreeVoice() {
    // Buscar voz inactiva
    for(int i = 0; i < NUM_VOICES; i++) {
        if(!voices[i].active) return i;
    }
    // Si no hay, robar la más antigua (voice stealing simple)
    return 0;
}

int Synth::FindVoiceByNote(uint8_t note) {
    for(int i = 0; i < NUM_VOICES; i++) {
        if(voices[i].note == note && voices[i].active) return i;
    }
    return -1;
}

float Synth::NoteToFreq(uint8_t note) {
    if(note < 128) return MIDI_FREQ_TABLE[note];
    return 440.0f;
}

void Synth::SetParameter(uint8_t param, float value) {
    switch(param) {
        case 0: params.osc1Wave = (uint8_t)(value * 3.99f); break;
        case 1: params.osc2Wave = (uint8_t)(value * 3.99f); break;
        case 2: params.oscMix = value; break;
        case 3: params.osc2Detune = (value - 0.5f) * 2.0f; break;
        case 4: params.filterCutoff = 20.0f + value * 19980.0f; break;
        case 5: params.filterRes = value; break;
        case 6: params.filterEnvAmount = value; break;
        case 7: params.ampAttack = 0.001f + value * 4.999f; break;
        case 8: params.ampDecay = 0.001f + value * 4.999f; break;
        case 9: params.ampSustain = value; break;
        case 10: params.ampRelease = 0.001f + value * 4.999f; break;
        case 11: params.masterVolume = value; break;
        default: break;
    }
}
```

---

## 6. Efectos - Cabecera (effects.h)

```cpp
// effects.h
// Efectos de audio para guitarras

#ifndef EFFECTS_H
#define EFFECTS_H

#include "daisy_seed.h"
#include "daisysp.h"
#include "config.h"

using namespace daisy;
using namespace daisysp;

// ============================================
// PARÁMETROS DE EFECTOS
// ============================================
struct EffectParams {
    // Distorsión
    bool distEnabled;
    float distDrive;        // 0.0 - 1.0
    float distTone;         // 0.0 - 1.0
    float distLevel;        // 0.0 - 1.0
    
    // Delay
    bool delayEnabled;
    float delayTime;        // 0.0 - 1.0 (segundos)
    float delayFeedback;    // 0.0 - 0.95
    float delayMix;         // 0.0 - 1.0
    
    // Reverb
    bool reverbEnabled;
    float reverbSize;       // 0.0 - 1.0
    float reverbDamp;       // 0.0 - 1.0
    float reverbMix;        // 0.0 - 1.0
    
    // Chorus
    bool chorusEnabled;
    float chorusRate;       // 0.1 - 5.0 Hz
    float chorusDepth;      // 0.0 - 1.0
    float chorusMix;        // 0.0 - 1.0
    
    // Tremolo
    bool tremoloEnabled;
    float tremoloRate;      // 0.5 - 15.0 Hz
    float tremoloDepth;     // 0.0 - 1.0
};

// ============================================
// CLASE DE EFECTOS
// ============================================
class Effects {
public:
    void Init(float sampleRate);
    void Process(float inL, float inR, float* outL, float* outR);
    
    void SetParameter(uint8_t effect, uint8_t param, float value);
    EffectParams& GetParams() { return params; }
    
private:
    EffectParams params;
    float sampleRate;
    
    // Módulos de efectos
    Overdrive distortion;
    DelayLine<float, 48000> delayL;  // 1 segundo max
    DelayLine<float, 48000> delayR;
    ReverbSc reverb;
    Chorus chorus;
    Tremolo tremolo;
    
    // Filtros auxiliares
    Tone distToneFilter;
};

#endif // EFFECTS_H
```

---

*Continúa en la siguiente parte...*

El archivo es extenso. Voy a crear la segunda parte:
