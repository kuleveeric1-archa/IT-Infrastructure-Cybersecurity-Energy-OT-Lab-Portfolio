# Lab 02: Component-Level Mobile Board Diagnostics & Power Rail Repair

**Category:** Hardware Diagnostics & Mobile Forensics  
**Skills Demonstrated:** Circuit Tracing, Micro-Soldering, Power Management Troubleshooting, Data Preservation

## 1. Objective
Diagnose and repair a dead mobile motherboard experiencing a short circuit on the primary power rail, restoring full device functionality without wiping or compromising encrypted user data.

## 2. Diagnostic Tools & Equipment Used
* **Testing & Measurement:** Digital Multimeter (Diode & Continuity Mode), DC Bench Power Supply
* **Rework & Soldering:** Hot Air Rework Station, Micro-Soldering Iron, Stereo Microscope, Flux & Leaded Solder Paste
* **Software / Firmware:** Android/iOS Flashing & Diagnostic Utilities

## 3. Diagnostic & Repair Process
1. **Initial Triage:** Connected the motherboard to a DC bench power supply to monitor current draw before pressing the power button, confirming an immediate pre-boot short circuit.
2. **Fault Isolation:** Used diode-mode readings around the Power Management IC (PMIC) and charging circuit to narrow down the shorted line, then applied thermal/rosin inspection under low-voltage injection to pinpoint the exact overheating capacitor.
3. **Component Replacement:** Desoldered the faulty SMD capacitor using controlled hot air rework, cleaned the pads, and soldered a matching replacement component under the microscope.
4. **Verification:** Re-tested the power rail with the multimeter to confirm the short was cleared, reassembled the device, and verified normal boot, battery charging, and peripheral operation.

## 4. Key Lesson & Security Takeaway
* **Hardware-Level Data Preservation:** Performing component-level board repair rather than replacing the entire motherboard keeps the device's paired storage chip and hardware encryption keys intact—a critical principle in **mobile device forensics** and incident recovery.
