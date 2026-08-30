# Mitsubishi-MHI-IR-Gateway-Logic-Decoded
Absolute physical &amp; mathematical proof shifting the MHI IR protocol from LSB to native MSB-first. Reveals a dynamic 11/17-byte frame with complementary byte-inversion, Gray code mappings, and a clean Two's Complement 8-bit checksum. Q.E.D.

### The physical and mathematical reality of Mitsubishi Heavy Industries AC infrared frames

[![Language](https://shields.io)](#)
[![Platform](https://shields.io)](#)

---

## 🔎 1. Introduction & Problem Statement
For over a decade, the global open-source community (including libraries such as *IRremoteESP8266*, *Tasmota*, *ESPHome*, and *HeatpumpIR*) has documented the infrared protocol of Mitsubishi Heavy Industries (MHI) air conditioners as an *LSB-first* transmitted system. This project definitively disproves this assumption. 

Chronological analysis of the physical signal timeline proves that this is a **native MSB-first protocol with a dynamic frame length (88 or 136 bits)**. Shifting to the physically correct MSB perspective exposes the elegant hardware-level assembly logic designed by the original manufacturer (Gray code, complementary byte inversion, and Two's Complement checksums) which was previously obscured by software artifacts in the LSB model.

---

---

## 📊 2. Physical Signal Properties (The Timeline Reality)

Direct measurements conducted at the transmitter diode of the remote control deliver absolute physical clarity. While legacy community documentation claims a 36 kHz carrier frequency, hardware-level diagnostics disprove this assumption:

*   **Carrier Frequency:** **38.31 kHz** (Measured pulse period duration of exactly `26.1 µs`).
*   **Signal Asymmetry (Duty Cycle):** The carrier wave is intentionally asymmetric to optimize battery power consumption and minimize thermal stress on the IR diode:
    *   **ON-Time (Pulse):** `9.0 µs`
    *   **OFF-Time (Pause):** `17.1 µs`
    *   
*   **Header (Start Bit):** Mark: `~3200 µs` | Space: `~1580 µs`
*   **Bit Coding (Pulse Distance Modulation):**
    *   Constant base burst (Mark): `~440 µs`
    *   **Logical "0" (short pause):** Space `~360 µs` → Total bit length: `~800 µs`
    *   **Logical "1" (long pause):** Space `~1160 µs` → Total bit length: `~1600 µs`

---


### ⚠️ The LSB Fallacy: Irrefutable Bit Proof of Byte 0
When a button is pressed, a logic analyzer captures the following chronological pattern for the first 8 bits (moving strictly from left to right):
1. Burst + short pause $\rightarrow$ **`0`**
2. Burst + long pause $\rightarrow$ **`1`**
3. Burst + short pause $\rightarrow$ **`0`**
4. Burst + short pause $\rightarrow$ **`0`**
5. Burst + long pause $\rightarrow$ **`1`**
6. Burst + short pause $\rightarrow$ **`0`**
7. Burst + long pause $\rightarrow$ **`1`**
8. Burst + short pause $\rightarrow$ **`0`**

This results in the chronological bit sequence **`0100 1010`**. In the standard binary system (MSB-first), this corresponds exactly to the hex value **`0x4A`**. Standard online documentations declare this byte as `0xAD` simply because legacy microcontroller reading routines forced the bitstream backwards (LSB-first) into the registers.

---

## 📅 3. Dynamic Frame Lengths & Protocol Architecture

MHI utilizes a highly efficient **dynamic frame length protocol** to minimize transmission time and the risk of data corruption during daily operation:

1.  **Standard Mode (11 Bytes / 88 Bits):** Transmitted for all primary control commands (Power, Mode, Temperature, Fan Speed, Airflow). The physical duration on the wire averages **exactly ~110 ms**.
2.  **Extended Mode (17 Bytes / 136 Bits):** Automatically triggered as soon as time-related special functions (**Sleep Timer** or **Absolute Clock Timer** in a 10-minute grid) are active. The packet dynamically expands by 6 bytes (48 bits).

---

## 🗒 4. Bit-Mapping and Mathematical Symmetry

Starting at Byte 5, the protocol follows a strict hardware-level security architecture: **Every functional data byte is immediately followed by its exact bitwise inverted control byte (`Byte XOR ~Byte == 0xFF`).**

*   **Bytes 0 to 4 (Device Signature):** `4A 75 C3 64 9B` (Invariable system fingerprint).
*   **Bytes 5 & 6 (Airflow / Vane Position):** `FF 00` (Swing zones free) / `BF 40` (Fixed lower zones). Bit 1 (`0x40`) controls the primary zone.
*   **Bytes 7 & 8 (Main Control Byte):** Bit 7 controls Power (`1`=ON / `0`=OFF). Bits 0–2 control Fan Speed (`111`=Auto, `110`=High, `001`=Med, `101`=Low). 
*   **Bytes 9 & 10 (Mode & Temperature):** The upper nibble determines the operation mode (`0x6x` = Cool, `0xCx` = Circulate, `0xAx` = Dry, `0xEx` = Ventilate). The lower nibble encodes the temperature using a safe **Gray Code** to prevent radical temperature jumps in case of transmission errors:
    *   `18°C = x7` | `19°C = xB` | `20°C = x3` | `21°C = xD` | `22°C = x5` ... `30°C = x4`.

---

## 📊 5. The Mathematical Checksum Manifest

Validating the packet inside the indoor unit's microcontroller relies on elementary, high-performance mechanisms that only become visible in the MSB representation:

### The Standard Mode (11 Bytes)
The final **Byte 10** functions as a mathematical **Two's Complement** of the total sum of all preceding bytes. The control algorithm inside the receiver is:
$$\sum_{i=0}^{10} \text{Byte}_i \equiv 0 \pmod{256}$$
When an 8-bit register (`uint8_t`) accumulates all 11 bytes of the frame, the automatic arithmetic overflow ensures that the final result of a valid packet is **exactly `0x00`**.

### The Extended Timer Mode (17 Bytes)
When switching to `n=136` (e.g., in Sleep Mode), Bytes 9 and 10 freeze on the control pair `EE 11`. The validation of the trailing data packets (Bytes 11 to 16) is handled purely pairwise via complementary inversion:
$$\text{Byte}_{11} + \text{Byte}_{12} = \text{0xFF}, \quad \text{Byte}_{13} + \text{Byte}_{14} = \text{0xFF}, \quad \text{Byte}_{15} + \text{Byte}_{16} = \text{0xFF}$$

---

## 📈 6. Deconstructing the Timer Architecture (The Offset Model)
Analyzing time-shifted transmissions in Extended Mode (e.g., transmitting at 16:41 vs. 16:51 with an identical target timer window) uncovers the core design philosophy:
*   The indoor unit **does not possess a Real-Time Clock (RTC)**.
*   The remote control acts as the sole timekeeper, calculating the difference and transmitting **relative offsets in a 10-minute grid**.
*   As each 10-minute threshold passes, the remote control decrements the values in Bytes 13 and 15 using Gray Code, which physically translates to **exactly one single bit flipping** on the timeline.

---

## 💡 7. Recommendation for Developers
Documenting the MHI IR protocol as an LSB-first system is a legacy software artifact that stands corrected. For future implementations, it is strongly recommended to switch reading routines to **native MSB-first**. This entirely eliminates arbitrary software offsets, complex look-up tables, or convoluted checksum workarounds, reducing error checking to a highly elegant addition loop against zero.

---
*Q.E.D. – The physical timeline never lies.*

---

## 💻 8. The Decoder Routine (LGT8F328P / Arduino)

Below is the optimized, dynamic sampling routine used to capture the true MSB-first bitstream. It utilizes a `loop()`-driven event timeout to safely terminate packets and filters trailing edge header glitches by forcing `duration = 0`. The console output dynamically replaces empty buffer space with `__` layout masks based on bit counts.

```cpp
// August 2026 by GeorgHelmut
// Tested with LGT8F328P board
// SAMPLING the MHI IR-REMOTE using an IR-detector connected to Pin 2

volatile unsigned long last, duration, timer, event_last;
volatile uint16_t event_old, event;
volatile uint8_t n = 0, header = 0, w[22];

void setup() {
  Serial.begin(115200);
  attachInterrupt(digitalPinToInterrupt(2), rxISR, CHANGE);
}

void loop() {
  if (event != event_old) {
    event_old = event;
    event_last = millis();
  }
  
  // Timeout detection: trigger processing 300ms after the last IR edge
  if (millis() - event_last > 300 && (header & 0x03) == 0x03) {
    noInterrupts();
    for (int k = 0; k < 22; k++) {
      if (k < (n >> 3)) { // Only print filled bytes
        if (w[k] < 0x10) Serial.print("0");
        Serial.print(w[k], HEX);
      } else {
        Serial.print("__"); // Placeholder for empty buffer space
      }
      Serial.print(" ");
    }
    Serial.print("   n=");
    Serial.print(n);
    Serial.println(" bits");
    
    // System reset for the next packet frame
    for (int i = 0; i < 22; i++) w[i] = 0;
    header = 0;
    n = 0;
    interrupts();
  }
}

void rxISR() {
  event++;
  duration = micros() - last;
  if (duration > 200) {  // Short glitches are filtered out
    last = micros();
    
    // HEADER RESETS
    if (header == 1 && (duration < 1400 || duration > 1800)) header = 0;
    
    // HEADER DETECTION
    if (duration > 3100 && duration < 3300 && !header) { header |= 1; }
    if (duration > 1400 && duration < 1800 && header == 1) {
      header |= 0x03;
      duration = 0; // Forced zero clears the trailing edge via the glitch filter
    }
    
    // RECEIVING DATA
    if ((header & 0x03) == 0x03 && duration > 200 && duration < 1800) {
      if (header & 0x10) {  // Skip the signal bursts
        if (duration > 300 && duration < 500)   { bitClear(w[n >> 3], 7 - n % 8); }
        if (duration > 1100 && duration < 1800) { bitSet(w[n >> 3], 7 - n % 8); }
        n++;
      }
      header ^= 0x10;  // Toggle to skip the next burst edge
    }
  }
}
```

