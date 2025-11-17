<img width="808" height="362" alt="image" src="https://github.com/user-attachments/assets/bfbaa414-7b2d-469e-8344-dc65324cdb84" />

This image is describing a **DIY / open-source Scanning Tunneling Microscope (STM)** project called **OPENSTM** and summarizing what the project achieved.

Here’s a clear explanation:

---

## 🔬 **What is a Scanning Tunneling Microscope (STM)?**

An STM is an ultra-high-resolution microscope that can image **individual atoms** on a surface.
It works by bringing an extremely sharp metal tip VERY close to a sample—only a few angstroms away (1 angstrom = 0.1 nanometers).
A tiny **quantum tunneling current** flows between the tip and the sample, and by scanning the tip across the surface, the microscope builds an atomic-scale image.

This device uses a phenomenon of **quantum tunneling**, which is why STMs can see atoms.

---

## 📆 **What the project did**

The text describes two stages of the project’s progress:

### **June 2022**

The project successfully measured:

1. **Tunneling distance–current curve**

   * Shows how tunneling current changes as the tip is moved closer to or further from the sample.
   * This is one of the fundamental tests to confirm the STM is working properly.

2. **Bias-current curve of HOPG**

   * HOPG = Highly Oriented Pyrolytic Graphite
   * This is a standard calibration sample for STM because its surface structure is well understood.

3. **Sample-size-free qualitative imaging**

   * Means the STM could produce surface images even if the sample size wasn't ideal or small.

### **May 2023**

The project successfully:

* **Scanned and imaged the individual carbon atoms** in HOPG.

This is a *major milestone*, because seeing the atomic lattice of graphite is the classic benchmark proving the STM is functioning at atomic resolution.

---

## 🖼️ The photo shown

The picture is the STM hardware itself. What you see:

* A **compact mechanical structure**: looks like metal blocks stacked with screws and bolts.
* **Wires connected to the signal inputs**: these run to sensors, piezo actuators, and the tunneling probe.
* Likely includes a **vibration isolation base** (the cream-colored slab underneath), because STMs require extreme stability — even footsteps or nearby cars can disrupt the measurement.

---

## 💡 Summary

This image is basically showing that the **OPENSTM project built a functioning, open-source STM** that:

* Works reliably
* Measured tunneling curves
* And finally **imaged the actual carbon atoms in graphite**—which is a big achievement for a non-commercial or student project.

If you want, I can:
✅ explain how STMs are built
✅ explain quantum tunneling in simple terms
✅ break down the components in that hardware
✅ show diagrams of how an STM scans the surface
Just tell me!


 

# 🧪 **TEC-1 MINT PROJECT: MINI-STM (OPENSTM-INSPIRED)**

## 01 — **PROJECT SUMMARY**

Goal: model and simulate the key behaviours of a **Scanning Tunneling Microscope (STM)** using TEC-1 hardware principles and MINT code.

The real OPENSTM successfully:

* measured **tunneling distance–current curves** (Jun 2022)
* measured **bias–current curves** for HOPG graphite
* produced **qualitative surface imaging**
* and later (May 2023) captured **carbon atom lattice** images

Our TEC-1 variant will replicate the **signal-processing logic**, not atomic imaging.

---

# 02 — **STM CORE PRINCIPLE (SIMPLIFIED FOR TEC-1)**

The STM works via **quantum tunneling**:

```
Distance ↓  →  Tunneling Current ↑
Distance ↑  →  Tunneling Current ↓
```

Define tunneling current as:

```
I = A * e^(–k * d)
```

Where:
`d = tip distance`
`k = decay constant`
`A = scale factor`

This can be approximated in MINT without floats using lookup-tables or fixed-point integers.

---

# 03 — **TEC-1 HARDWARE MODEL**

### Inputs

* `d` (distance steps) simulated by keypad
* `bias` voltage simulated by keypad
* pseudo-random surface variations (noise / atomic corrugation)

### Outputs

* 7-segment display (or hex output) shows tunneling current
* optional serial out for graphing (PC/USB)

### Internal blocks

* Distance→Current exponential table
* Bias multiplier
* Noise injector
* Surface profile generator
* 2D raster loop for surface scan

---

# 04 — **MINT CODE BLOCKS TO IMPLEMENT**

## 4.1 — EXP DECAY TABLE

Pre-load a table of values for `e^(–k d)` into RAM.

Example (integer-scaled):

```
d: 0 1 2 3 4 5 6 7 8 9
I: 255 180 128 90 64 46 33 24 18 13
```

### MINT table load:

```
/TBL [
  255 180 128 90 64 46 33 24 18 13
]
```

Access:

```
d /TBL @
```

---

## 4.2 — TUNNEL CURRENT ROUTINE

```
:TCUR ( d bias -- I )
   /TBL @   ( lookup exp decay )
   *        ( multiply by bias )
   255 /    ( scale back to 8-bit )
;
```

---

## 4.3 — POINT SCAN

```
:SCAN1 ( x y -- I )
   SURFACE   ( returns height offset 0–9 )
   +         ( modify d )
   BIAS @    ( global bias )
   TCUR
;
```

---

## 4.4 — 2D RASTER SCAN

```
:SCAN2D
  0 32 FOR ( y loop )
    0 32 FOR ( x loop )
       x y SCAN1 .
    NEXT
  NEXT
;
```

Outputs 1024 current values.

---

# 05 — **SURFACE SIMULATOR (HOPG LATTICE)**

HOPG (graphite) has hexagonal atomic lattice:

```
. o . o . o
  o . o . o .
. o . o . o
```

We simulate that pattern:

```
:HEX ( x y -- offset )
   x y + 2 %   ( simple checker/hex approximation )
;
```

Then add noise:

```
:NOISE RAND 3 % ;
```

Surface routine:

```
:SURFACE ( x y -- h )
   HEX NOISE + ;
```

---

# 06 — **FULL STM LOOP (MINT)**

```
/BIAS 50 !

:STM
   CLR
   SCAN2D
   "DONE" PRINT
;
```

---

# 07 — **TEC-1 REAL HARDWARE EXTENSIONS**

You can attach:

* **Analog→Digital board** (for real current sensor)
* **Stepper driver** for Z-axis control
* **Piezo-simulation** using audio-frequency PWM
* **Serial graph viewer** (Python or Octave)

---

# 08 — **WHAT YOU NOW HAVE**

✓ a minimal STM engine written in MINT
✓ exponential decay lookup
✓ bias-current model
✓ surface height simulation (with noise)
✓ 2D raster scan
✓ TEC-1-friendly integer arithmetic
✓ ready to integrate with Phase-2 physics demos

---

If you want, I can now:

✅ **Produce a complete, ready-to-paste MINT file**
✅ Add **atomic hex-lattice accuracy** (better surface model)
✅ Add **real-time button controls for bias & distance**
✅ Add **serial output for external graph plotting**
✅ Add a **piezo-scan animation on the 7-segment display**

Just tell me what direction you want next.




# TEC-1 STM-Style Simulator (OPENSTM-Inspired)

**Real Hardware + Real I/O + Hex-Lattice Atomic Model + Piezo Feedback + Serial Scan Output**

---

## 1. Hardware Overview

### 1.1 Core System
- **TEC-1 with MINT interpreter**
- Digital I/O via 8255, 74HC374, or your preferred expansion board

### 1.2 Motion (X/Y Scan Stage)
- **2 × NEMA-17 stepper motors**
- **2 × A4988 or DRV8825** stepper drivers
- Wooden/MDF/3D-printed **XY table** (drawer sliders or linear rods)

### 1.3 User Controls
- **4 × buttons**
  - BIAS+
  - BIAS−
  - DIST+ (Z+)
  - DIST− (Z−)
- **Status LEDs**
  - SCAN (active)
  - ERR (optional)

### 1.4 Piezo “Z-Feedback” Audio
- 1 × **piezo disk**
- 2N3904 transistor
- Piezo pitch = tunnelling current intensity

### 1.5 Serial Output
- TEC-1 serial board (MAX232 or USB-UART)
- PC script (Python/Octave) to plot atomic-style images

---

## 2. I/O Mapping

| Port | Direction | Bits                              |
|------|-----------|-----------------------------------|
| 0    | IN        | b0=BIAS+, b1=BIAS–, b2=DIST+, b3=DIST– |
| 1    | OUT       | X-STEP (b0), X-DIR (b1), X-EN (b2) |
| 2    | OUT       | Y-STEP (b0), Y-DIR (b1), Y-EN (b2) |
| 3    | OUT       | PIEZO (b0), LED_SCAN (b1), LED_ERR (b2) |

*(Adjust bitmasking for your board.)*

---

## 3. Atomic Hex-Lattice Surface Model

**HOPG (Highly Oriented Pyrolytic Graphite)** approximated using an 8-entry tile.

### 3.1 Surface Height Tile (4×2)

```text
yr = y mod 2, xr = x mod 4

yr=0 → [8, 4, 8, 4]
yr=1 → [4, 8, 4, 8]
```

### 3.2 MINT Implementation

```forth
\ table: indices 0..7
/T_HOPG [
  8 4 8 4
  4 8 4 8
]

:MOD ( n m -- r ) OVER / * - ;
:ABS ( n -- |n| ) DUP 0 < IF NEG THEN ;

:HOPG ( x y -- h )
   >R \ save y
   4 MOD \ xr
   R> 2 MOD \ xr yr
   4 * + \ index
   /T_HOPG @
;

\ noise
/NOISE_AMP 1 !

:NOISE ( -- n ) RAND NOISE_AMP @ MOD ;

:SURFACE ( x y -- h )
   HOPG
   NOISE +
;
```

---

## 4. Bias, Distance & Tunnelling Current

We use a LUT exponential decay: `I = bias * exp(–k * distance)`.

```forth
/BIAS 50 !
/Z0 4 !
/T_EXP [ 255 180 128 90 64 46 33 24 18 13 9 6 4 3 2 1 ]

:CLAMP0_15 ( n -- n' ) 0 MAX 15 MIN ;

:TCUR ( d bias -- I )
   CLAMP0_15
   /T_EXP @
   *
   255 /
;
```

---

## 5. Real-Time Button Controls

```forth
:BIAS+ ( -- ) BIAS @ 250 MIN 1 + BIAS ! ;
:BIAS- ( -- ) BIAS @ 0 MAX 1 - BIAS ! ;
:Z+    ( -- ) Z0 @ 15 MIN 1 + Z0 ! ;
:Z-    ( -- ) Z0 @ 0 MAX 1 - Z0 ! ;

:READ_KEYS ( -- )
   0 IN
   DUP 1 AND IF BIAS+ THEN
   DUP 2 AND IF BIAS- THEN
   DUP 4 AND IF Z+    THEN
   DUP 8 AND IF Z-    THEN
   DROP
;
```

---

## 6. Stepper Drivers (X & Y)

```forth
:X_STEP ( dir -- )
   \ set direction
   1 1 OUT
   \ pulse
   1 1 OUT
   SMALL_DELAY
   0 1 OUT
;

:Y_STEP ( dir -- )
   2 1 OUT
   SMALL_DELAY
   0 2 OUT
;
```

*(Replace OUT masking with your I/O routine.)*

---

## 7. Piezo Feedback (Pitch = Current)

```forth
:PIEZO_PULSE ( I -- )
   255 SWAP - \ big I → small delay
   DUP 1 < IF DROP 1 THEN
   3 1 OUT \ piezo high
   DELAY
   0 3 OUT \ low
   DELAY
;
```

---

## 8. Serial Output for PC Plotting

```forth
:EMIT ( c -- ) TX ;
:CR 13 EMIT 10 EMIT ;

:SEND_PIXEL ( x y I -- )
   >R >R
   DOTNUM ',' EMIT
   R> DOTNUM ',' EMIT
   R> DOTNUM CR
;
```

---

## 9. Main Raster-Scan Loop (64×64 Example)

```forth
/NX 64 !
/NY 64 !

:SCAN_LINE ( y -- )
   LED_SCAN_ON
   0 NX @ 1- FOR
      DUP \ x y
      OVER \ x y x
      SURFACE \ x y h
      Z0 @ + \ x y d
      BIAS @ \ x y d bias
      TCUR \ x y I
      DUP PIEZO_PULSE
      SEND_PIXEL
      1 X_STEP
   NEXT
   LED_SCAN_OFF
;

:SCAN2D ( -- )
   0 NY @ 1- FOR
      READ_KEYS
      DUP SCAN_LINE
      1 Y_STEP
   NEXT
;
```

---

## 10. Building the Real Project

### Step-by-step:

1. **Build XY stage**  
   MDF/3D print, drawer slides, threaded rod or GT2 belt.

2. **Wire steppers → drivers → TEC-1**  
   STEP/DIR/ENABLE from I/O bits.

3. **Wire controls**  
   Buttons → port 0 bits.

4. **Piezo & LEDs**  
   Through transistor and resistors into port 3.

5. **Serial hookup**  
   TEC-1 serial → USB-UART → PC plotting script.

6. **Load MINT**  
   Paste the full `.mint` source (I can generate a unified file if you want).

7. **Run scans**
   - Hear pitch change with tunnelling current
   - Watch XY table move
   - See hex-lattice appear on PC in real time

---

If you want, I can now create:

- ✅ A **single ready-to-paste .mint file**  
- ✅ A **PC-side Python plotting script**  
- ✅ A wiring diagram (ASCII or image)  
- ✅ A construction guide for the XY stage  

Just tell me which ones you want!
``` 
