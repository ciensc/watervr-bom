# Underwater VR Helmet

A first-principles prototype for a tethered, waterproof virtual reality helmet with 3DoF inertial head tracking, underwater surface electromyography (sEMG) input, and surface-supplied breathing air—engineered within a ~$1,000 USD target budget.

> **Status:** Concept & Bench Prototyping  
> **Bill of Materials:** See [`BOM.md`](./BOM.md)

---

## Current Specifications

| Parameter | Current Spec / Selection |
|---|---|
| **Target Budget** | ~$1,000 USD (leveraging owned Vive Pro 2 & PPA-CF) |
| **Display System** | HTC Vive Pro 2 *(Fallback: compact 3DoF XR glasses)* |
| **Head Tracking** | 3DoF orientation via external 9-DoF IMU (BNO085 + ESP32) + OpenVR bridge |
| **Shell Material** | 3D-printed PPA-CF (4–6 walls, 102–105% flow) |
| **Waterproofing** | Penetrating 2-part marine epoxy (XTC-3D / thinned West System) + EPDM/Viton O-ring glands |
| **Neck Seal** | Decoupled silicone/latex diving neck dam + rigid bayonet locking ring |
| **Emergency Release** | Single-motion 316 stainless over-center toggle latches (<2s blind release) |
| **Breathing Gas** | Surface-supplied standard breathing air (21% O₂) via deck scuba tank or oil-free hookah |
| **Regulator & Exhaust** | Certified 1st/2nd-stage scuba demand regulator + oral-nasal mask + shell OPV |
| **Anti-Fogging** | Oral-nasal isolation + dry air sweep / 5V 3010 blower + desiccant + sacrificial plano inserts |
| **Bio-Sensing (Input)** | Waterproofed open-source sEMG (battery-powered, galvanically isolated, Tegaderm-sealed) |
| **Tether & Power** | Bundled umbilical (Vive tether + LP air hose), WetLink/IP68 penetrators, upstream GFCI |

---

## Design Choices & Engineering Rationale

### 1. Display & Underwater Head Tracking
* **Why bypass Lighthouse IR?** SteamVR Lighthouse infrared lasers are heavily attenuated and refracted underwater, causing tracking loss and display blanking.
* **Why an external 9-DoF IMU?** Rather than relying on optical tracking, an external 9-DoF IMU (accelerometer + gyro + magnetometer) injects 3DoF orientation into SteamVR via an OpenVR/OpenTrack bridge. The magnetometer prevents underwater yaw drift.
* **Volume Tradeoff:** Reusing the owned HTC Vive Pro 2 keeps costs down, though its size increases internal air volume and upward buoyancy. Compact 3DoF XR glasses remain the fallback if buoyancy trim becomes unmanageable.

### 2. Shell Fabrication & Waterproofing (PPA-CF)
* **Why Marine Epoxy instead of Acetone?** Acetone only smooths amorphous polymers (ABS/ASA). PPA-CF is a chemically resistant semi-crystalline polyamide, so acetone will not fuse its layer lines. Low-viscosity penetrating marine epoxy is used to wick into FDM porosity and create an impermeable barrier.
* **Static Seals:** Bare 3D-printed mating surfaces will leak under hydrostatic pressure; all clamshell and bulkhead interfaces use dedicated O-ring glands.

### 3. Surface-Supplied Air vs. Back-Mounted Scuba Tank
* **Why Surface-Supplied?** Because the Vive Pro 2 already requires a physical tether to a surface PC, a back-mounted scuba tank adds 30–40 lbs of shifting weight and entanglement hazards without making the user untethered. Keeping a certified scuba tank on the pool deck with a long low-pressure (~140 psi) hose bundled with the Vive cable simplifies buoyancy trim and lets the surface spotter monitor air pressure directly.
* **Why 21% Standard Air Only?** Enriching oxygen above 21% introduces Central Nervous System (CNS) oxygen toxicity risks under water pressure and creates a severe fire/deflagration hazard around live VR electronics.
* **CO₂ Management:** In a sealed helmet, CO₂ buildup (hypercapnia) becomes dangerous far faster than oxygen depletion. A commercial oral-nasal mask mated to a demand regulator vents exhaled breath directly out, eliminating dead air space.

### 4. Layered Optical Anti-Fogging
Because cold water chills the outer helmet shell, condensation is aggressive. Fogging is managed in four layers:
1. **Moisture Isolation:** The oral-nasal mask blocks 80–90% of warm, humid exhaled breath from reaching the optics.
2. **Air Circulation:** Dry incoming breathing air (or a 5V 3010 radial micro-blower) sweeps across the eye box.
3. **Thermal & Humidity Control:** Pre-warming the Vive Pro 2 for 10–15 minutes before sealing, paired with silica gel desiccant packets in the upper cavity (and an optional 5V Kapton heater on the lens barrel).
4. **Sacrificial Optics:** Clear plano lens inserts protect the Vive Pro 2's delicate Fresnel coatings and allow safe use of AR-safe hydrophilic anti-fog wipes.

### 5. Mechanical Design & Ergonomics
* **Decoupled Neck Seal:** Clamping a rigid shell directly onto the neck causes leaks or airway/circulatory restriction. Following commercial diving helmet design (e.g., Kirby Morgan), a flexible silicone/latex neck dam seals comfortably against the skin and locks into the helmet base via a rigid collar ring.
* **Buoyancy Trim:** Every liter of enclosed air produces ~1 kg (2.2 lbs) of upward lift. A torso harness with trim weights counterbalances upward neck tension.

### 6. Underwater Nerve / Muscle Sensing (sEMG)
* **Preventing Signal Shorting:** Water creates a conductive shunt path across surface electrodes. Pre-gelled Ag/AgCl electrodes are applied to dry skin and sealed under medical-grade waterproof polyurethane film (3M Tegaderm), with active front-end electronics potted in silicone/polyurethane resin.
* **Electrical Isolation:** All submerged bio-potential hardware is strictly battery-powered and galvanically/optically isolated from mains-powered surface equipment.

---

## Non-Negotiable Safety Requirements

1. **Certified Breathing Air & Regulators Only:** Never use a garage/shop air compressor (oil mist and carbon monoxide risk) and never DIY high-pressure valves or regulators.
2. **Overpressure Relief Valve (OPV):** The helmet shell must include a diving OPV sized to vent a full 2nd-stage regulator free-flow without pressurizing the helmet.
3. **2-Second Blind Emergency Release:** The helmet must unlatch and clear the head in a single motion in under 2 seconds with eyes closed.
4. **Dedicated In-Water Spotter:** Never test alone. A non-VR safety partner must continuously monitor air supply, depth, and umbilical entanglement.
5. **Barotrauma Awareness:** Even at 4–6 feet of depth on compressed air, holding your breath while ascending can cause fatal lung overexpansion. Early wet tests should remain at the surface.

---

## Roadmap
- [ ] **Dry Bench Test:** Bypass Vive Pro 2 Lighthouse dependency and validate BNO085 + OpenVR 3DoF tracking.
- [ ] **Hydrostatic Coupon Test:** Print and epoxy-seal PPA-CF test cylinders to verify zero-leak waterproofing.
- [ ] **sEMG Wet Bench Test:** Validate isolated, Tegaderm-sealed sEMG signal quality in water.
- [ ] **Helmet CAD & Fabrication:** Integrate oral-nasal mask, OPV, neck ring, and <2s quick-release latches.
- [ ] **Surface Wet Trials:** Conduct supervised shallow/surface pool tests with a dedicated spotter.
