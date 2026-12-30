# Underwater VR Helmet — Bill of Materials (BOM)

**Target Budget:** ~$1,000 USD  
**Life-Support Architecture:** Surface-Supplied Breathing Air (21% O₂, certified source)  
**Primary Shell Material:** PPA-CF (Epoxy-Sealed)  

> **Status Legend:** `[x]` Owned / Acquired | `[ ]` To Source | `[~]` Researching / TBD

---

## Summary by Subsystem

| Subsystem | Est. Low (USD) | Est. High (USD) | Notes |
|---|---:|---:|---|
| 1. Display & 3DoF Tracking | $35 | $60 | Assumes owned HTC Vive Pro 2 |
| 2. Optical Anti-Fogging | $45 | $85 | Inserts, desiccant, micro-blower |
| 3. Enclosure, Sealing & Mechanical | $275 | $450 | Assumes owned PPA-CF filament |
| 4. Cabling & Electrical Safety | $80 | $140 | Penetrators + GFCI isolation |
| 5. Underwater sEMG Sensing | $80 | $140 | Battery-powered, isolated |
| 6. Surface-Supplied Life Support | $250 | $400 | Certified dive-grade hardware only |
| **Total Estimated Prototype Cost** | **$765** | **$1,275** | *Adjusts if reusing/renting tank & reg* |

---

## 1. Display & 3DoF Head Tracking

| Status | Part / Component | Spec / Model | Qty | Est. Cost | Supplier / Link | Notes |
|:---:|---|---|---:|---:|---|---|
| `[x]` | VR Headset | HTC Vive Pro 2 | 1 | $0 | Owned | Bypass Lighthouse IR; run 3DoF IMU bridge |
| `[ ]` | 9-DoF IMU Breakout | Adafruit BNO085 (or similar) | 1 | $25 | [Link]() | Magnetometer prevents underwater yaw drift |
| `[ ]` | Microcontroller | ESP32-S3 / Seeed XIAO ESP32 | 1 | $10–$15 | [Link]() | Streams orientation to OpenVR / OpenTrack |
| `[~]` | *Fallback Display* | Compact 3DoF XR Glasses (e.g., XREAL) | 1 | *$250–$450* | [Link]() | *Only if Vive Pro 2 buoyancy/volume is too high* |
| `[ ]` | *(Add item)* | | | | | |

---

## 2. Optical Anti-Fogging & Thermal Management

| Status | Part / Component | Spec / Model | Qty | Est. Cost | Supplier / Link | Notes |
|:---:|---|---|---:|---:|---|---|
| `[ ]` | Sacrificial Plano Lens Inserts | Vive Pro 2 clear plano inserts | 1 pair | $25–$40 | [Link]() | Protects Fresnel lenses from coatings/moisture |
| `[ ]` | AR-Safe Anti-Fog Wipes | Zeiss AntiFOG / dry cloth | 1 pack | $10 | [Link]() | Apply to inserts only, never bare Vive lenses |
| `[ ]` | Micro Blower Fan | 5V 3010 Radial Blower | 1 | $8–$12 | [Link]() | Circulates dry air across eye box |
| `[ ]` | Desiccant Packets | Indicating Silica Gel (5g–10g) | 1 pack | $8 | [Link]() | Mounted in upper dry cavity |
| `[~]` | Polyimide Heater Strip | 5V Low-Wattage Kapton Heater | 1 | $10–$15 | [Link]() | Optional; mount on lens barrel, not optics |
| `[ ]` | *(Add item)* | | | | | |

---

## 3. 3D-Printed Shell, Waterproofing & Mechanical

| Status | Part / Component | Spec / Model | Qty | Est. Cost | Supplier / Link | Notes |
|:---:|---|---|---:|---:|---|---|
| `[x]` | Structural Filament | PPA-CF (Carbon Fiber Polyphthalamide) | 1+ spool | $0 | Owned | Dry thoroughly; print 4–6 walls, 102–105% flow |
| `[ ]` | Penetrating Marine Epoxy | XTC-3D or thinned West System 105/205 | 1 kit | $45–$75 | [Link]() | Seals FDM porosity (acetone will NOT fuse PPA-CF) |
| `[ ]` | Static Seal O-Ring Cord | EPDM or Viton O-ring stock + CA glue | 1 kit | $20–$35 | [Link]() | For clamshell flange & bulkhead grooves |
| `[ ]` | Marine Hinge & Latches | 316 Stainless hinge + over-center toggle latches | 1 set | $40–$70 | [Link]() | Must support single-motion, under-2s blind release |
| `[ ]` | Diving Neck Dam | Silicone or latex neck dam | 1 | $40–$80 | [Link]() | Decoupled comfortable waterproof neck seal |
| `[ ]` | Neck Ring / Lock Assembly | Custom printed/machined bayonet collar | 1 | $60–$100 | [Link]() | Mates neck dam to helmet base |
| `[ ]` | Buoyancy Trim & Harness | Weight belt / shoulder harness + lead trim | 1 set | $70–$90 | [Link]() | Offsets ~1 kg upward lift per liter of helmet air |
| `[ ]` | *(Add item)* | | | | | |

---

## 4. Cabling, Penetrators & Electrical Safety

| Status | Part / Component | Spec / Model | Qty | Est. Cost | Supplier / Link | Notes |
|:---:|---|---|---:|---:|---|---|
| `[ ]` | Bulkhead Cable Penetrators | Blue Robotics WetLink / IP68 Marine Glands | 2–3 | $45–$80 | [Link]() | Match exact OD of Vive tether + sensor cable |
| `[ ]` | Umbilical Sleeve & Strain Relief | Braided cable sleeve + mechanical clamp | 1 | $15–$25 | [Link]() | Bundles Vive tether + air hose into one umbilical |
| `[ ]` | GFCI Power Protection | Inline GFCI outlet / isolated low-voltage DC PSU | 1 | $20–$35 | [Link]() | Mandatory upstream protection for all wet electronics |
| `[ ]` | *(Add item)* | | | | | |

---

## 5. Underwater Nerve / Muscle Sensing (sEMG)

| Status | Part / Component | Spec / Model | Qty | Est. Cost | Supplier / Link | Notes |
|:---:|---|---|---:|---:|---|---|
| `[ ]` | sEMG Front-End Board | Open-source EMG / MyoWare-style amp + MCU | 1 | $35–$60 | [Link]() | Reference open-source ("JLC Jack") architecture |
| `[ ]` | Isolated Power Supply | 3.7V LiPo Battery + charger | 1 | $15–$20 | [Link]() | **Must** be battery-powered & galvanically isolated |
| `[ ]` | Surface Electrodes | Pre-gelled Ag/AgCl snap electrodes | 1 pack | $10–$15 | [Link]() | Apply to dry skin before sealing |
| `[ ]` | Waterproof Electrode Barrier | 3M Tegaderm Film Dressings | 1 box | $15–$25 | [Link]() | Prevents water from shorting differential leads |
| `[ ]` | Waterproof Potting Compound | 2-part silicone or polyurethane potting resin | 1 kit | $15–$25 | [Link]() | Encapsulates active front-end PCB |
| `[ ]` | *(Add item)* | | | | | |

---

## 6. Surface-Supplied Life Support (Safety-Critical)

| Status | Part / Component | Spec / Model | Qty | Est. Cost | Supplier / Link | Notes |
|:---:|---|---|---:|---:|---|---|
| `[ ]` | Surface Breathing Air Source | Certified Scuba Tank (on deck) OR Oil-Free Hookah | 1 | Rent / TBD | Dive Shop | **NEVER** use a garage/shop compressor; 21% air only |
| `[ ]` | Scuba Regulator Set | Certified 1st Stage + 2nd Stage Demand Reg | 1 | $150–$250 | [Link]() | Off-the-shelf dive gear only; no DIY high-pressure parts |
| `[ ]` | Long Low-Pressure Hose | 15–30 ft LP scuba hookah hose | 1 | $40–$65 | [Link]() | Delivers ~140 psi air from deck tank to helmet |
| `[ ]` | Oral-Nasal Mask | Commercial silicone oral-nasal pocket | 1 | $35–$55 | [Link]() | Prevents CO₂ buildup & isolates exhaled moisture |
| `[ ]` | Overpressure Relief Valve (OPV) | Marine/diving dump valve | 1 | $25–$40 | [Link]() | Sized to vent a full 2nd-stage regulator free-flow |
| `[ ]` | *(Add item)* | | | | | |

---

## Safety & Testing Checklist (Pre-Submersion)
- [ ] PPA-CF epoxy-sealed coupon passed hydrostatic dunk test with zero leaks.
- [ ] Vive Pro 2 + 9-DoF IMU 3DoF tracking verified on dry land.
- [ ] Single-motion emergency helmet release verified in under 2 seconds eyes-closed.
- [ ] OPV vents full regulator free-flow without internal pressure spike.
- [ ] Dedicated out-of-VR in-water spotter assigned before any wet test.
