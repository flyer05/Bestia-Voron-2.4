<p align="center">
  <img src="banner.jpg" alt="Voron 2.4 Beštia Banner" width="100%">
</p>

<p align="center">
  <b><a href="#english">English</a></b> | 
  <b><a href="#slovenská-verzia">Slovenská verzia</a></b>
</p>

<p align="center">
  <a href="./STORY.md">👤 MY JOURNEY</a> •
  <a href="./MODS.md">🛠️ MODS</a> • 
  <a href="./CHRONICLE.md">📖 CHRONICLE</a> • 
  <a href="./GUIDE.md">📘 GUIDE</a> • 
  <a href="https://github.com/flyer05/Bestia-Voron-2.4/tree/main/Configs">📁 CONFIGS</a>
  <a href="./LICENSE.md">⚖️ LICENSE</a>
</p>

---

## English
# Voron 2.4 "Beštia" - 48V High-Performance Edition 🐉

This repository documents my highly modified **Voron 2.4 R2** build, nicknamed **"Beštia"** (The Beast). This machine is engineered for extreme speeds, maximum rigidity, and smart environmental monitoring.

## 🚀 Key Specifications

### Power & Control
* **Controller:** BTT Manta M8P V2 (32-bit)
* **Compute Module:** BTT CB2
* **Voltage:** 48V System for high-speed performance
* **Stepper Drivers:** BTT TMC5160T Pro (High-voltage)
* **Motors:** LDO Motor Kit V7 (High-temp/High-torque)
* **Communication:** BTT SB2240 CAN Bus via Stealthburner

### Motion & Mechanics
* **Gantry:** Funsorr Metal CNC X-Beam (Ultra Light version)
* **Reinforcements:** Titanium Frame Backers for improved resonance management
* **X-Axis:** All-metal CNC idlers and mounts
* **Linear Rails:** Turui Rust-proof 350mm (High durability)
* **Z-Probe:** ~~CNC ChaoticLab Tap Sensor V2~~ -> Cartographer V4

### Smart Features & Sensors
* **UI:** BTT KNOMI 2 (Stealthburner integrated) & BTT 7" HDMI Touchscreen
* **Environmental:** SGP Sensors for VOC/Air quality monitoring
* **Filament:** BTT Smart Filament Sensor
* **Cooling:** 4x high-airflow fans for electronics bay cooling

## 🎨 Aesthetics & Lighting
* **Colorway:** Classic Black & Red (Voron Theme)
* **Enclosure:** BTT CNC ChaoticLab Door Kit
* **Lighting:** 2x 270mm WS2812B-RGB Light Bars (Addressable)

## 🔧 Project Goals
* Utilize **48V** architecture for extreme accelerations.
* Minimize gantry weight using the **Funsorr CNC beam** while maintaining rigidity with **Titanium backers**.
* Implement full VOC monitoring and smart safety macros via the **SGP sensors**.

## 🎯 Target Vision: Where I Want to Take Beštia

The goal of the **Beštia (Voron 2.4 350 mm)** project is to build a fully open-source, self-sourced 3D printer without compromises—combining the **raw speed of 48V kinematics**, the **extreme volumetric flow of the Phaetus Rapido X hotend**, **waste-free multi-material printing (StealthChanger + MMU)**, **top-tier air filtration (Nevermore StealthMax)**, and an **actively heated chamber** for demanding engineering materials (ABS, ASA, PA12, PC).

| Parameter | Beštia (Target State) | Bambu Lab H3C | Bambu Lab P2S |
| :--- | :--- | :--- | :--- |
| **Build Volume** | **350 × 350 × 350 mm** *(slightly reduced Y with SC)* | 330 × 320 × 325 mm | 256 × 256 × 256 mm |
| **Max Toolhead Speed** | **1,300 – 1,500 mm/s** *(depending on tuning)* | 1,400 mm/s | 600 mm/s |
| **Max Acceleration** | **25,000 – 45,000 mm/s²** *(48V X/Y + CNC X-beam)* | 25,000 mm/s² | 20,000 mm/s² |
| **Max Flow (Hotend)** | **~65 mm³/s sustained** *(peak ~103 mm³/s on Rapido X)* | 40 mm³/s | 40 mm³/s |
| **X/Y Motor Voltage** | **48V** (BTT TMC5160T Pro) | 24V / 48V | 24V |
| **Toolchanging / MMU** | **StealthChanger** *(up to 6 toolheads)* + **BoxTurtle / MMU** *(Happy Hare)* | SwapTek™ *(9 toolheads)* + AMS 3H | 1 toolhead *(AMS switching)* |
| **Filtration & Air** | **Nevermore StealthMax (Smart with RPi)** ✅ *(HEPA + 2 L carbon)* | Standard internal filtration | Basic filtration |
| **Chamber Heating** | **Active chamber heater** *(target 65 °C+)* | Active 65 °C | Passive |
| **Firmware & Control** | **Fully open-source (Klipper)** + Zabbix telemetry + AI + Messenger notifications | Closed | Closed |

### 🗺️ Planned Upgrades (Roadmap)
- [x] **Nevermore StealthMax (Smart with RPi)** – recirculation, HEPA filtration, and 2 L of activated carbon with dedicated RPi control based on SGP40/AHT20/BMP280 sensor data.
- [ ] **StealthChanger** – transition to a multi-toolhead system (waste-free multi-color printing and mixing different nozzles/materials).
- [ ] **BoxTurtle / MMU (Happy Hare)** – expansion with an open-source AMS alternative for even more colors and automatic *endless spool* support.
- [ ] **Active Chamber Heater** – controlled heating for stable printing of large ABS/ASA/PA12 parts without warping.
- [x] **AI + Messenger Notifications** – connecting telemetry and print monitoring to AI with automated alerts sent to Messenger.

---
*Built for speed. Engineered for precision. Known as Beštia (Beast).*

--

## Slovenská verzia
# Voron 2.4 350mm "Beštia" 48V Verzia 🐉

Tento repozitár obsahuje konfiguráciu a dokumentáciu pre vysoko modifikovanú 3D tlačiareň **Voron 2.4 R2**. Cieľom tohto buildu je dosiahnutie maximálnej rýchlosti, tuhosti a inteligentného monitorovania tlače pomocou špičkových komponentov a 48V architektúry.

## 🚀 Technická špecifikácia

### Riadenie a Elektronika
* **MCU:** BTT Manta M8P V2 (32-bit control board)
* **Host:** BTT CB2 (Compute Board)
* **Napájanie:** 48V systém pre drivery motorov
* **Drivery:** BigTreeTech TMC5160T Pro (vysokonapäťové drivery pre X/Y)
* **Motory:** LDO Motor Kit V7 (High-temp, high-torque)
* **Displej:** BTT LCD 7" HDMI Touch v1.1
* **Toolhead interface:** BTT SB2240 CAN Bus (integrovaný TMC2240)

### Mechanika a Konštrukcia
* **Gantry:** Funsorr Metal CNC X-Beam Ultra Light
* **Výstuhy:** Titánové výstuhy rámu pre maximálnu tuhosť
* **X-os:** All-metal CNC idlers & držiaky
* **Lineárne vedenie:** Turui Linear Guides (Rust proof 350mm verzia)
* **Dvere:** BTT CNC ChaoticLab Door Kit
* **Senzor podložky:** ~~CNC ChaoticLab Tap Sensor V2~~ -> Nahradený s Cartographer V4

### Toolhead a Senzory
* **Printhead:** Stealthburner s BTT KNOMI 2 (interaktívne UI)
* **Senzory prostredia:** SGP senzory pre monitorovanie kvality vzduchu (VOC)
* **Senzor filamentu:** BTT Smart Filament Sensor
* **Chladenie elektroniky:** 4x silné priemyselné ventilátory pre spodný deck

### Filtrácia a Vzduchotechnika
* **Filter:** Nevermore StealthMax (Smart edícia s dedikovaným RPi) – recirkulácia cez HEPA a 2 l aktívneho uhlia ✅
* **Senzory prostredia:** SGP40 (VOC), AHT20 / BMP280 (teplota, vlhkosť, tlak) napojené na riadenie filtrácie

## 🎨 Vizuálny štýl a Osvetlenie
* **Farebná schéma:** Červeno-čierna klasika (Red/Black Voron theme)
* **Osvetlenie:** 2x 270mm WS2812B-RGB Light Bar (adresovateľné LED pásiky)
* **Status monitor:** KNOMI 2 animácie integrované v Stealthburneri

## 🔧 Klipper Konfigurácia (Hlavné črty)
* Využitie **48V** pre extrémne zrýchlenia bez straty krútiaceho momentu.
* **Input Shaper** optimalizovaný pre ultra-ľahkú CNC gantry a titánové výstuhy.
* Makrá pre **SGP senzory** – automatická regulácia filtrácie pri detekcii výparov.
* Dynamické RGB podsvietenie pre vizuálnu diagnostiku stavu tlačiarne.

## 🎯 Cieľová vízia: Kam chcem Beštiu dostať

Cieľom projektu **Beštia (Voron 2.4 350 mm)** je postaviť plne otvorenú, samo-zostavenú 3D tlačiareň bez kompromisov, ktorá kombinuje **surovú rýchlosť 48 V kinematiky**, **extrémny objemový prietok hotendu Phaetus Rapido X**, **bezodpadovú multimateriálovú tlač (StealthChanger + MMU)**, **špičkovú filtráciu vzduchu (Nevermore StealthMax)** a **aktívne vyhrievanú komoru** pre náročné technické materiály (ABS, ASA, PA12, PC).

| Parameter | Beštia (Cieľový stav) | Bambu Lab H3C | Bambu Lab P2S |
| :--- | :--- | :--- | :--- |
| **Tlačový objem** | **350 × 350 × 350 mm** *(mierne upravený Y pri SC)* | 330 × 320 × 325 mm | 256 × 256 × 256 mm |
| **Max. rýchlosť hlavy** | **1 300 – 1 500 mm/s** *(podľa ladenia)* | 1 400 mm/s | 600 mm/s |
| **Max. zrýchlenie** | **25 000 – 45 000 mm/s²** *(48 V X/Y + CNC X-os)* | 25 000 mm/s² | 20 000 mm/s² |
| **Max. prietok (hotend)** | **~65 mm³/s stabilne** *(špička ~103 mm³/s na Rapido X)* | 40 mm³/s | 40 mm³/s |
| **Napájanie X/Y motorov** | **48 V** (BTT TMC5160T Pro) | 24 V / 48 V | 24 V |
| **Výmena nástrojov / MMU** | **StealthChanger** *(až 6 hláv)* + **BoxTurtle / MMU** *(Happy Hare)* | SwapTek™ *(9 hláv)* + AMS 3H | 1 hlava *(AMS prepínanie)* |
| **Filtrácia a vzduch** | **Nevermore StealthMax (Smart s RPi)** ✅ *(HEPA + 2 l uhlia)* | Štandardná interná filtrácia | Základná filtrácia |
| **Vyhrievanie komory** | **Aktívny ohrev komory** *(cieľ 65 °C+)* | Aktívna 65 °C | Pasívna |
| **Firmvér a kontrola** | **Plne otvorený (Klipper)** + Zabbix telemetria + AI + notifikácie cez Messenger | Uzavretý | Uzavretý |

### 🗺️ Plánované vylepšenia (Roadmap)
- [x] **Nevermore StealthMax (Smart s RPi)** – recirkulácia, HEPA filtrácia a 2 l uhlia s vlastným RPi riadením na základe dát zo senzorov SGP40/AHT20/BMP280.
- [ ] **StealthChanger** – prechod na multi-toolhead systém (bezodpadová viacfarebná tlač a kombinácia rôznych trysiek/materiálov).
- [ ] **BoxTurtle / MMU (Happy Hare)** – rozšírenie o open-source AMS alternatívu pre ešte väčší počet farieb a automatický *endless spool*.
- [ ] **Aktívny ohrev komory** – riadený ohrev pre stabilnú tlač veľkých dielov z ABS/ASA/PA12 bez warpingu.
- [x] **AI + notifikácie cez Messenger** – napojenie telemetrie a kontroly tlače na AI a automatické upozornenia do Messengera.

---
*„Beštia nie je len tlačiareň, je to demonštrácia sily a precíznosti.“*
