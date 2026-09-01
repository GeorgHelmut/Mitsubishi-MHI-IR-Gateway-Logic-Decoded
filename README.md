# Mitsubishi MHI-IR-Gateway: Logic Decoded
### The physical and mathematical reality of Mitsubishi Heavy Industries AC infrared frames

[![Language](https://shields.io)](#)
[![Platform](https://shields.io)](#)
[![Source Code](https://shields.io)](./MHI_Decoder.ino)

---

## 🇬🇧 Abstract

For over a decade, open-source infrared libraries (including *IRremoteESP8266*, *Tasmota*, and *ESPHome*) have documented the MHI air conditioner IR protocol as an LSB-first system with a fixed 19-byte frame. This documentation provides absolute physical and mathematical proof that corrects this long-standing misconception. 

Direct chronological analysis of the demodulated signal timeline reveals a **native MSB-first protocol with a dynamic frame length (88 or 136 bits)**. Standard operation utilizes a compact 11-byte frame (~110ms total transmit duration), while advanced time-critical operations (Sleep/Timer offsets in 10-minute intervals) dynamically expand the frame to 17 bytes. 

By abandoning forced LSB bit-reversal software artifacts, the elegant, hardware-level architecture designed by the original manufacturer becomes fully visible. This includes complementary byte-inversion pairs (`Byte XOR ~Byte == 0xFF`), Gray-coded temperature/timer nibbles to mitigate transmission errors, and a simple 8-bit Two's Complement checksum loop that safely zeroes out valid packets (`sum % 256 == 0`). 

---

## 📊 1. Physical Signal Properties (The Timeline Reality)

Signal capturing conducted directly behind the demodulation stage of the IR receiver using a rigorous **1 MHz sampling rate (1 µs resolution)** to ensure flawless edge-detection accuracy yields the following precise timings:

*   **Carrier Frequency:** **38.31 kHz** (Measured pulse period duration of exactly `26.1 µs` directly at the transmitter diode).
*   **Signal Asymmetry (Duty Cycle):** The carrier wave utilizes a highly optimized `9.0 µs` ON-time and `17.1 µs` OFF-time to maximize brightness while protecting the hardware.
*   **Header (Start Bit):** Mark: `3186 µs` | Space: `1610 µs`
*   **Bit Coding (Pulse Distance Modulation):**
    *   Constant base burst (Mark): `405 µs`
    *   **Logical "0" (short pause):** Space `395 µs` → Total bit window: `800 µs`
    *   **Logical "1" (long pause):** Space `1195 µs` → Total bit window: `1600 µs`

### ⚠️ The LSB Fallacy: Irrefutable Bit Proof of Byte 0
When a button is pressed, the logic analyzer captures the following chronological pattern for the first 8 bits (moving strictly from left to right):
`Burst + short (0) -> Burst + long (1) -> Burst + short (0) -> Burst + short (0) -> Burst + long (1) -> Burst + short (0) -> Burst + long (1) -> Burst + short (0)`

This results in the chronological bit sequence **`0100 1010`**. In the standard binary system (MSB-first), this corresponds exactly to the hex value **`0x4A`**. Legacy online documentations declare this byte as `0xAD` simply because legacy microcontroller reading routines forced the bitstream backwards (LSB-first) into the registers.

---

## 📅 2. Core Protocol: The 11-Byte Standard Frame

Under all normal operating conditions (modifying Power, Mode, Temperature, Fan Speed, or Airflow), the remote control transmits a compact **11-Byte (88 Bits)** payload lasting **exactly ~110 ms**. 

### 🗒 Bit-Mapping and Hardware Functions (MSB Representation)
Starting at Byte 5, every functional data byte is immediately followed by its exact bitwise inverted control byte (`Byte XOR ~Byte == 0xFF`) for hardware-level transmission security.

#### Byte 0 to 4 (Device Signature)
*   `4A 75 C3 64 9B` (Invariable system fingerprint).

#### Byte 5 & 6 (Zone & Direction Selection)
*   **Bits 0, 1, 4, 5:** Dual-Zone Horizontal Direction (`Direction H-Pos`) – Controls the left and right split-vane motors. This complex 4-bit matrix maps all symmetrical and asymmetrical combinations for the left and right halves of the room.
*   **Bit 6:** Vertical Vane Position Base (`Vane V-Pos`) – Toggles between the upper and lower primary airflow zones.
*   *Bits 2, 3, 7: Reserved / Model-specific Hardware Flags (Statically unmapped).*
*   **Byte 6** is the exact bitwise inversion of Byte 5 (`~Byte 5`).

#### Byte 7 & 8 (Power-State Dependents & Fan Speed)
*   **Bits 0, 1, 2:** Fan Speed Selection (`111`=Auto, `110`=High, `001`=Med, `101`=Low, `100`=High-Power, `000`=Eco).
*   **Bits 3, 4:** Vertical Vane Fine Adjustment (`Vane V-Pos`) – Steers precise louver angles and vertical swing modes.
*   *Bits 5, 6, 7: Hardware status flags.*
*   **Byte 8** is the exact bitwise inversion of Byte 7 (`~Byte 7`).

#### Byte 9 & 10 (Core System Logic)
*   **Bits 0, 1, 2, 3 (Lower Nibble):** Target Temperature encoded in a highly reliable 4-bit Gray Code:
    `18°C=x7`, `19°C=xB`, `20°C=x3`, `21°C=xD`, `22°C=x5`, `23°C=x9`, `24°C=x1`, `25°C=xE`, `26°C=x6`, `27°C=xA`, `28°C=x2`, `29°C=xC`, `30°C=x4`
*   **Bit 4:** Master Power Trigger (`1` = AC OFF, `0` = AC ON). *Note: Power state structural changes are mirrored into Byte 7 flags by the MCU.*
*   **Bits 5, 6, 7 (Upper Bits):** Operation Mode (`0x6x` = COOL, `0xCx` = CIRCULATE, `0xAx` = DRY, `0xEx` = VENTILATE).
*   **Byte 10** is the exact bitwise inversion of Byte 9 (`~Byte 9`).

---

## 📊 3. Core Checksum Validation
The validation of the 11-byte standard packet inside the indoor unit relies on an elementary 8-bit addition check. The final **Byte 10** functions as a mathematical **Two's Complement** of the total sum of all preceding bytes. The control algorithm inside the receiver is:
$$\sum_{i=0}^{10} \text{Byte}_i \equiv 0 \pmod{256}$$
When an 8-bit register (`uint8_t`) accumulates all 11 bytes of the frame, the automatic arithmetic overflow ensures that the final result of a valid packet is **exactly `0x00`**.

---

## 💻 4. Firmware Implementation
The full production-ready decoder software for LGT8F328P / Arduino AVR is attached. 


---

## 🔀 5. The 17-Byte Extended Mode (Timer & Sleep)

When time-critical automation features (such as Sleep modes or Absolute 10-minute clock grids) are deployed on the remote control, the protocol automatically enters an **Extended Frame Mode**. 

The packet dynamically appends **6 extra bytes (48 bits)** to the tail of the standard transmission, expanding the total bit count to **136 Bits (17 Bytes)**.

### 📈 The Relative Offset Architecture
Diagnostic observation of time-shifted transmissions (e.g., executing a command at 16:41 vs. 16:51 with an identical target activation window) proves that **the indoor unit does not keep real-time track of absolute hours**. 

Instead, the remote control acts as the sole timekeeper, calculating the field delta and transmitting **relative offsets in a 10-minute grid**. As every 10-minute interval expires on the remote's internal clock, it automatically decrements the payload arrays within Bytes 13 and 15 using a sub-matrix of the Gray Code, which physically registers on the timeline as a single bit-flip.

### 🗒 Extended Byte-Mapping Structure
The 6 extra trailing bytes continue the strict structural rule of complementary inverted pairs:

*   **Bytes 0 to 10:** Standard Core Data Block (contains current target values for fallback synchronization).
*   **Bytes 11 & 12 (Timer Header Pair):** Transmits `FF 00` during any active timer state, signalling the upcoming time array to the receiver.
*   **Bytes 13 & 14 (ON-Timer Offset):** Encodes the calculated relative turn-on time window. Byte 14 is the exact bitwise inversion of Byte 13 (`~Byte 13`).
*   **Bytes 15 & 16 (OFF-Timer / Sleep Offset):** Encodes the remaining runtime execution window. Byte 16 is the exact bitwise inversion of Byte 15 (`~Byte 15`).

---
---

## 💻 6. Firmware Implementation (LGT8F328P / Arduino)

Below is the complete production-ready analyzer and decoder sketch. It deploys an event-driven loop timeout to slice transmission frames, validates signatures and inversion checksums, and filters out extended 17-byte blocks before parsing standard 11-byte climate controls into readable terminal definitions.

Decoding the extended 17-byte blocks is subject to further analysis.

```cpp
// August 2026 by GeorgHelmut
// Tested with LGT8F328P board (IR detector connected to Pin 2)
// Full MHI IR-Remote protocol decoder with real-time MSB-first logic mapping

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
  if (millis() - event_last > 300 && (header & 0x03) == 0x03) {
    noInterrupts();
    for (int k = 0; k < 22; k++) {
      if (k < (n >> 3)) {
        if (w[k] < 0x10) Serial.print("0");
        Serial.print(w[k], HEX);
      } else Serial.print("__");
      Serial.print(" ");
    }
    Serial.print("   n=");
    Serial.print(n);
    Serial.println(" bits");
    
    ANALYZE(); // Decodes the captured buffer immediately into readable text
    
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
    // HEADER COUNT_UP
    if (duration > 3100 && duration < 3300 && !header) { header |= 1; }
    if (duration > 1400 && duration < 1800 && header == 1) {
      header |= 0x03;
      duration = 0; // Forced zero to clear header trailing edge
    }
    // RECEIVING DATA
    if ((header & 0x03) == 0x03 && duration > 200 && duration < 1800) {
      if (header & 0x10) {  // Skip the signal bursts
        if (duration > 300 && duration < 500)   { bitClear(w[n >> 3], 7 - n % 8); }
        if (duration > 1100 && duration < 1800) { bitSet(w[n >> 3], 7 - n % 8); }
        n++;
      }
      header ^= 0x10;  // Skip the signal bursts
    }
  }
}

void ANALYZE() {
  // Lookup-Table: Index = Low-Nibble of Byte 9, Value = Actual Temperature in Celsius
  const uint8_t temp_matrix[15] = {
    0, 24, 28, 20, 30, 22, 26, 18, 0, 23, 27, 19, 29, 21, 25
  };

  // 1. DEVICE SIGNATURE VERIFICATION
  if (w[0] != 0x4A || w[1] != 0x75 || w[2] != 0xC3 || w[3] != 0x64 || w[4] != 0x9B) {
    Serial.println(F("ERROR: UNKNOWN DEVICE SIGNATURE - ABORTING"));
    Serial.println(F("----------------------------------------------------"));
    return; // Stop processing immediately
  }

  // 2. INVERSION PAIR VALIDATION (Bytes 5/6, 7/8, 9/10)
  if (((w[5] + w[6]) & 0xFF) != 0xFF || ((w[7] + w[8]) & 0xFF) != 0xFF || ((w[9] + w[10]) & 0xFF) != 0xFF) {
    Serial.println(F("ERROR: CHECKSUM FAIL (INVERSION PAIR MISMATCH) - ABORTING"));
    Serial.println(F("----------------------------------------------------"));
    return; // Stop processing immediately
  }

  // 3. EXTENDED FRAME FILTER (17-Byte/136-Bit Detection)
  if (n > 88) {
    Serial.println(F("INFO: EXTENDED CODE DETECTED (TIMER/SLEEP) - ABORTING"));
    Serial.println(F("----------------------------------------------------"));
    return; // Stop processing immediately
  }

  // --- DATA PARSING (Only reached if Signature, Checksum & Length are valid) ---
  Serial.println(F("MITSUBISHI MHI AC"));

  // MASTER POWER STATE
  Serial.print(F("AC:         "));
  if (w[9] & 0x10) Serial.println(F("OFF")); else Serial.println(F("ON"));

  // OPERATION MODE
  Serial.print(F("MODE:       "));
  uint8_t mode = w[9] & 0xE0;
  if (mode == 0x60)      Serial.println(F("COOL"));
  else if (mode == 0xC0) Serial.println(F("CIRCULATE"));
  else if (mode == 0xA0) Serial.println(F("DRY"));
  else if (mode == 0xE0) Serial.println(F("VENTILATE"));
  else                   Serial.println(F("UNKNOWN"));

  // TARGET TEMPERATURE
  Serial.print(F("TEMPERATURE:"));
  Serial.print(temp_matrix[w[9] & 0x0F]);
  Serial.println(F(" C"));

  // VERTICAL VANE POSITION (VANE)
  Serial.print(F("VANE-POS:   "));
  uint8_t vane_fine = w[7] & 0x18;
  if (w[5] & 0x40) {
    if (vane_fine == 0x10)      Serial.println(F("FULL-SWING"));
    else if (vane_fine == 0x18) Serial.println(F("CENTER-SWING"));
    else if (vane_fine == 0x00) Serial.println(F("UP-UP"));
  } else {
    if (vane_fine == 0x18)      Serial.println(F("UP"));
    else if (vane_fine == 0x08) Serial.println(F("MIDDLE"));
    else if (vane_fine == 0x10) Serial.println(F("DOWN"));
    else if (vane_fine == 0x00) Serial.println(F("DOWN-DOWN"));
  }

  // HORIZONTAL AIRFLOW DIRECTION (H-DIRECT)
  Serial.print(F("H-DIRECT:   "));
  uint8_t h_dir = w[5] & 0x33;
  if (h_dir == 0x13)      Serial.println(F("LEFT LEFT"));
  else if (h_dir == 0x11) Serial.println(F("LEFT CENTER"));
  else if (h_dir == 0x12) Serial.println(F("CENTER CENTER"));
  else if (h_dir == 0x10) Serial.println(F("CENTER RIGHT"));
  else if (h_dir == 0x23) Serial.println(F("RIGHT RIGHT"));
  else if (h_dir == 0x21) Serial.println(F("LEFT RIGHT"));
  else if (h_dir == 0x22) Serial.println(F("RIGHT LEFT"));
  else if (h_dir == 0x32) Serial.println(F("SWING"));
  else if (h_dir == 0x33) Serial.println(F("NOT AVAILABLE"));
  else if (h_dir == 0x20) Serial.println(F("3D-AUTO"));
  else                    Serial.println(F("UNKNOWN"));

  // FAN SPEED AND SPECIAL MACROS
  Serial.print(F("FAN_SPEED:  "));
  uint8_t fan = w[7] & 0x07;
  if (fan == 0x07)      Serial.println(F("AUTO"));
  else if (fan == 0x06) Serial.println(F("HIGH"));
  else if (fan == 0x01) Serial.println(F("MEDIUM"));
  else if (fan == 0x05) Serial.println(F("LOW"));
  else if (fan == 0x04) Serial.println(F("HIGH-POWER"));
  else if (fan == 0x00) Serial.println(F("ECO"));

  Serial.println(F("----------------------------------------------------"));
}
```



```
