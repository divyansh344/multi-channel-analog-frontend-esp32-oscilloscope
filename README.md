# Multi-Channel Analog Front-End (AFE) & ESP32 Data Acquisition System

A 3-channel hardware signal conditioning Analog Front-End (AFE) and wireless Data Acquisition (DAQ) prototype built around the **ESP32 DevKit V1**. It interfaces logic-level, high-voltage DC (up to 15 V), and bipolar AC signals with a unipolar 3.3 V microcontroller ADC. The system was validated against a Rigol DHO924S oscilloscope.

![Hardware Prototype](media/hardware_prototype.jpeg)

---

## 1. System Architecture

The system separates high-impedance analog signal conditioning from digital acquisition and telemetry:

```text
Input Signals (CH1 / CH2 / CH3)
       |
       v
+-----------------------------------------+
|        Analog Front-End (AFE)           |
|  - Voltage Divider / AC Coupling & Bias |
|  - MCP6002 Rail-to-Rail Op-Amp Buffers  |
|  - 1N5819 Schottky Overvoltage Clamps   |
|  - 1st-Order RC Anti-Aliasing Filters   |
+-----------------------------------------+
       |  (0 - 3.3 V Conditioned Analog)
       v
+-----------------------------------------+
|          ESP32 DevKit V1 (MCU)          |
|  - 12-bit SAR ADC (GPIO 34, 35, 32)     |
|  - 8-bit Internal DAC (GPIO 25 Self-Test)|
|  - Raw Sample Acquisition & WebSocket   |
+-----------------------------------------+
       |  (Real-Time Telemetry)
       v
  Browser-Based Oscilloscope Interface
```

## 2. Analog Front-End (AFE) Design

The AFE overcomes the ESP32 ADC's unipolar 0-3.3 V input constraint while preventing source loading, aliasing, and overvoltage damage.

<p align="center">
  <img src="hardware/analog_schematic.png" alt="Analog front-end circuit schematic" width="1000">
</p>
<p align="center"><em>Three-channel AFE schematic showing signal conditioning, protection, and ESP32 ADC connections.</em></p>

### Channel Specifications

| Channel | Target Signal | Coupling | Input Range | Conditioning Topology | Key Cutoff / Ratio |
| --- | --- | --- | --- | --- | --- |
| CH1 | Logic / Digital | DC | 0 V to 3.3 V | Unity-gain buffer + clamp + RC LPF | $f_{c,\text{LP}} \approx 159$ Hz |
| CH2 | High Voltage | DC | 0 V to 15 V | 100 kOhm / 22 kOhm divider + buffer + clamp + RC LPF | Attenuation $\approx 0.18\times$ (5.55:1) |
| CH3 | AC / Audio | AC | -1.65 V to +1.65 V | 1 uF series capacitor + 100 kOhm / 100 kOhm bias + buffer + clamp + RC LPF | $f_{c,\text{HP}} \approx 3.18$ Hz, $V_{\text{bias}} = 1.65$ V |

### Key Hardware Design Choices

- **High-Impedance Buffering (MCP6002-E/MS):** Dual rail-to-rail I/O operational amplifiers powered from the 3.3 V rail and configured as unity-gain voltage followers on all three channels. This isolates the signal source and resistive dividers from the ESP32 SAR ADC's sample-and-hold switching capacitance.
- **Overvoltage and Reverse-Polarity Protection (1N5819):** Dual Schottky clamping diodes (low forward drop $V_f \approx 0.2$-0.3 V) tied to the 3.3 V and GND rails on every channel output to clamp transients within the ESP32 GPIO absolute maximum ratings.
- **Anti-Aliasing and Noise Filtering:** Each channel feeds a passive first-order RC low-pass filter ($R = 10$ kOhm, $C = 100$ nF, $f_c = \frac{1}{2\pi RC} \approx 159.2$ Hz) before the ADC pin to suppress high-frequency switching noise.
- **AC Coupling and Level Shifting (CH3):** A 1 uF series capacitor blocks external DC offsets while a 100 kOhm / 100 kOhm divider ($R_{\text{eq}} = 50$ kOhm) biases the signal at 1.65 V. This forms a high-pass filter with $f_c = \frac{1}{2\pi (50\text{ k}\Omega)(1\,\mu\text{F})} \approx 3.18$ Hz.

## 3. Embedded Firmware & Pin Mapping

The firmware is written in Embedded C++ using the Arduino framework and prioritizes raw waveform fidelity and deterministic loop timing.

| Function | ESP32 Pin | ADC / Peripheral | Notes |
| --- | --- | --- | --- |
| CH1 Input (Logic) | GPIO 34 | ADC1_CH6 | Input-only pin, 12-bit SAR ADC |
| CH2 Input (High-V) | GPIO 35 | ADC1_CH7 | Input-only pin, software-reconstructed |
| CH3 Input (AC/Audio) | GPIO 32 | ADC1_CH4 | Bias-subtracted in software |
| Self-Test Output | GPIO 25 | DAC1 (8-bit) | Generates 2 Hz, 0-3.0 V test waves |
| TX Status Indicator | GPIO 2 | LED | Toggles during active telemetry transmission |

### Firmware and Telemetry Details

- **Unfiltered Raw Acquisition:** Digital EMA/low-pass smoothing is intentionally bypassed in firmware so high-frequency harmonics of square and ramp waveforms are preserved without software-induced edge rounding.
- **Built-In Calibration Source:** Uses the ESP32's internal 8-bit DAC (GPIO 25), capped at approximately 3.0 V (DAC code 232), to prevent op-amp rail clipping during standalone loopback testing.
- **Telemetry:** Streams synchronized 3-channel millivolt readings over Wi-Fi WebSockets (port 81) at 50 samples per second (one sample every 20 ms using a non-blocking `millis()` loop) to an embedded HTML5/Canvas oscilloscope dashboard served from `PROGMEM`.

## 4. Hardware Verification & Results

Validated using a Rigol DHO924S Arbitrary Function Generator (AFG) and standalone ESP32 DAC loopback tests:

<p align="center">
  <img src="media/sine_capture.png" alt="Live oscilloscope dashboard displaying a captured sine waveform" width="1000">
</p>
<p align="center"><em>Live browser oscilloscope capture with waveform measurements and timing statistics.</em></p>

- **CH1 (DC-Coupled):** Verified sharp 2 Hz square, ramp, and 0-3.0 V sine waves with zero AC droop or op-amp clipping.
- **CH2 (High-Voltage):** Verified safe attenuation and accurate peak reconstruction for 0-10 V DC-offset signals.
- **CH3 (AC-Coupled):** Verified bipolar pure-AC sine waves (5 Hz, 2 Vpp, 0 V offset) centered cleanly around 0 V after DC bias removal, and confirmed expected high-pass droop behavior on sub-cutoff square waves.

## 5. How to Run

1. Open `firmware/ESP32_Oscilloscope/ESP32_Oscilloscope.ino` in the Arduino IDE. Ensure `index.h` is in the same folder.
2. Install the **WebSockets** library by Markus Sattler and select **ESP32 Dev Module** as the board.
3. Update `ssid` and `password` with your local Wi-Fi credentials, then flash the board.
4. Open the Serial Monitor at **115200 baud** to get the ESP32's IP address, then open that address in a browser.
