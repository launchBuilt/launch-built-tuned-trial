# Launch Built Tuned Trial (Read-Only)

Welcome! This is the free Trial of **Launch Built Tuned**. It opens straight into the app with no login and no card, and it is clearly marked **Trial — Read-Only**.

## What you can do right away (no cable needed)

- Explore the full app screens, gauges and charts.
- Open the 3 built-in demo drive sessions, created automatically the first time you start the Trial:
  - **Baseline** pulls (stock tune)
  - **Knock on cylinder 3 + clutch slip** run
  - **Rev3 verify** log
- Look at knock and boost analysis, diagnosis findings, and preset / diff previews for each demo drive.

## What you can do with an OBD / K-line cable

- Read-only ECU identification (part and software numbers).
- Live logging of boost and vacuum (PSI), knock, ignition timing and RPM.
- Read fault codes (check engine light).

Connect the cable, press **Connect to car**, then open **Live**. Nothing is ever written to the car.

Supported cable drivers:
- **USB-Serial K-Line:** Genuine FTDI FT232R VAG KKL (live-car verified), plus generic CH340/CH341, CP210x, PL2303, and Ross-Tech VCP dumb K-line mode (software-tested; note that CH340 5-baud slow-init timing can be less reliable than genuine FTDI).
- **BMW K+DCAN:** FT232R / INPA K-line (DS2 9600 / KWP2000 10400) and 500 kbps D-CAN at 115200 baud (software-tested).
- **BMW ENET & ISO 13400 DoIP:** HSJZ (UDP 6811 / TCP 6801) and ISO 13400 DoIP (UDP/TCP 13400) Ethernet diagnostics (software-tested).
- **SAE J2534-1 PassThru:** Tactrix OpenPort 2.0, Mongoose Pro, Scanmatik 2 Pro, GoDiag, and generic Windows J2534 DLLs (software-tested).
- **ELM327:** USB, Bluetooth, and Wi-Fi OBD-II adapters for read-only live gauges and fault codes.
- **Not supported:** Proprietary encrypted Ross-Tech HEX-V2 / HEX-NET native protocol is closed and unsupported (standard VCP dumb K-line mode only).

## Full-Vehicle Diagnostics & Service Coverage (9 Dedicated Module Areas)

Alongside ECU & DSG/TCU diagnostics, Launch Built Tuned organizes full-vehicle control modules into **9 separate dedicated workspaces** plus a **Universal ISO-15765-4 / UDS Auto-Discovery Scanner** (11-bit `0x700-0x7EF` & 29-bit `0x18DAxxF1`):

1. **BCM — Body Control Modules:**
   - **VAG (VW / Audi / Seat / Skoda):** Comfort Control `0x46` (J393 KWP1281/KWP2000), Central Electrics / BCM `0x09` (J519 PQ25/PQ35/PQ46 TP 2.0 & UDS, MQB/MLB-Evo UDS long-coding, adaptation & dataset backup).
   - **Ford / Lincoln / Mazda:** BdyCM / GEM / SJB (`0x726/0x72E` HS-CAN/MS-CAN UDS, As-Built `726-xx-xx` checksum encoder/decoder, lighting/Bambi/double-honk/TPMS/BMS presets).
   - **GM (Chevy / GMC / Cadillac / Buick):** GMLAN 11-bit/29-bit & Global A/B UDS BCM (`0x241/0x641`, RPO/DID backup; Global A seed-key & Global B VIP cryptographic locks disclosed).
   - **BMW / MINI:** FRM2/FRM3 (K-CAN/D-CAN with 32 KB D-Flash / 4 KB EEE integrity verification & brick-protection warning), CAS2/3/4, FEM/BDC (ENET DoIP / K+DCAN FA/FDL backup).
   - **Chrysler / Dodge / Jeep / RAM (FCA / Stellantis):** TIPM & BCM (`0x620/0x504`, PROXI configuration & CRC-16 check; 2018+ SGW bypass cable requirement noted).
   - **Asian & European Global Makes:** Toyota/Lexus Main Body (`0x750`), Honda/Acura MICU (29-bit), Nissan/Infiniti BCM (`0x745`), Subaru BIU (`0x752`), Hyundai/Kia/Genesis BCM/IBU (`0x7A0`), Mercedes-Benz SAM/EZS, Volvo CEM, JLR BCM, PSA/Opel BSI, Renault/Dacia UCH, Porsche, Fiat/Alfa, Mitsubishi ETACS, Suzuki, and Isuzu.
2. **ABS / Brake & EPB / IEB:**
   - Hyundai/Kia/Genesis Mando & Mobis ABS/ESC, EPB & Integrated Electronic Brake (IEB `0x7D1/0x7D9`, `0x7D5/0x7DD`), Ford/Lincoln/Mazda ABS/EPB (`0x760/0x768` As-Built & maintenance mode), VAG ABS `0x03` (Bosch 5.7/8.0/8.1/9.0, MK60/MK60EC1/MK100) & EPB `0x53`, GM EBCM/EPB/eBoost, BMW DSC/EMF, FCA ABS/EPB, Toyota/Lexus Skid Control/ECB/EPB, Honda VSA/EPB, Nissan/Subaru VDC/EPB, plus global Euro/Asian ABS/EPB.
   - Built-in safety interlocks require Ignition ON, vehicle stationary (0 km/h), battery voltage >= 11.8 V, and brake pedal released before EPB caliper retraction or ABS service bleed.
3. **Airbag / SRS Restraints:**
   - VAG J234 (`0x15`), Ford/Lincoln/Mazda RCM (`0x737/0x73F` As-Built & OCSM zeroing), GM SDM (`0x247` PPS rezero), BMW ACSM/MRS (BST & seat-mat diagnostics), FCA ORC (`0x612`), Hyundai/Kia/Genesis ACU/SRSCM (`0x7D2/0x7DA` WCS calibration), plus Toyota, Honda, Nissan, Subaru, Mercedes, Volvo, JLR, PSA, Renault, Porsche, Mitsubishi, Suzuki, and Isuzu.
   - Requires empty passenger seat confirmation for OCS/PODS/PPS/WCS zeroing; transparently discloses OEM hard-coded crash-data locks (never blindly wiped over OBD).
4. **EPS & Steering Angle Sensor (SAS):** VAG/Porsche (`0x44/0x04`), Ford PSCM (`0x730`), Hyundai/Kia MDPS (`0x7D4`), GM, BMW, FCA, Toyota, Honda, Subaru, Nissan, and Euro makes.
5. **BMS — 12V AGM/EFB Registration & EV/Hybrid HV Battery Pack Reads:** BMW IBS/DME, VAG/Porsche `0x19/0x61` BEM, Ford/GM/Mercedes/Hyundai-Kia/Volvo/JLR 12V BMS resets, plus read-only EV/Hybrid HV pack cell-voltage, SOH, temperature, and isolation resistance monitoring (`0x7E4/0x7EC`).
6. **Instrument Cluster, CAN Gateway & TPMS:** VAG `0x19` Gateway installation list & `0x17` service reset, Ford IPC `0x720`, GM/BMW KOMBI/FCA IPC & multi-make TPMS sensor ID registration / placard pressure thresholds.
7. **AWD / Transfer Case & Active / Air Suspension:** Haldex Gen 2-5 (`0x22`) pump prime & clutch calibration, BMW xDrive VTG wear reset, and air/active suspension calibration (VAG `0x34`, Mercedes Airmatic, JLR, Jeep Quadra-Lift, GM MagneRide).
8. **HVAC & ADAS Calibration:** HVAC blend-door/flap learning & A/C compressor run-in; ADAS static forward camera, front ACC/AEB radar, and blind-spot radar alignment routines.
9. **Shop Service (EPA-Compliant Only):** Injector IMA/flow coding, electronic throttle/idle-air relearn, crank/cam variation relearn, AFS/matrix headlight leveling, sunroof/window anti-pinch initialization, and IMMO/steering-lock read-only status (strictly EPA-compliant — zero emissions/EVAP deletes or fault suppression).

*Status transparency: All new multi-module diagnostic, coding, and service profiles are marked `PROTOCOL-IMPLEMENTED / NEEDS-BENCH-TEST` until verified on live vehicle/bench hardware. In this Trial build, module identification, auto-scan, live reads, and checksum verification are enabled read-only; active writes, coding, and service actuations require the full build.*

## What is not in the Trial

**ECU flashing and writing are physically left out of this Trial build.** The flash and write code is not included at all, so there is zero risk of bricking your ECU. If you press Apply, Flash or Write, the app simply says:

> Read-only Trial — ECU flashing is not included in this build

Want the full version with tuning and flashing? Check the Launch Built profile/bio for how to get it. Launch Built Tuned is 100% community-backed and open-source. If you want to help push it over the finish line, check the profile/bio.

Upgrade link: see the Launch Built profile/bio (link to be added).

## Quick start

**Windows**

1. Install Python 3.10 or newer from python.org (tick "Add Python to PATH").
2. Double-click `Start Launch Built Tuned Trial.bat`.
3. The first start installs the small Python packages it needs, then opens the Trial in your browser.

**Any system (Terminal)**

```
python -m pip install -r requirements.txt
python -m lbtuned ui
```

Then open http://127.0.0.1:8795/ if the browser does not open by itself.

Simple mode is on by default, with plain-language labels. Switch to Advanced mode with the button in the top bar if you want more detail.




























































