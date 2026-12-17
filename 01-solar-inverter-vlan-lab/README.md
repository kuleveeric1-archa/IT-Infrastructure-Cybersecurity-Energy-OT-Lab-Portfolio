# Lab 01: Isolating Smart Solar Inverter Telemetry on a Dedicated IoT VLAN

**Category:** Energy OT Security & Network Segmentation  
**Skills Demonstrated:** VLAN Configuration, Firewall Rule Design, Hybrid Inverter Telemetry, IoT Hardening

## 1. Objective
Configure a segmented local network to monitor hybrid solar inverter telemetry (battery voltage, PV input, load) while preventing the inverter's Wi-Fi/RS485 logger from accessing personal computers or office devices.

## 2. Equipment & Software Used
* **Power Hardware:** Hybrid Solar Inverter + Wi-Fi/RS485 Data Logger
* **Network & Lab Tools:** Router with VLAN support / pfSense Firewall, VirtualBox
* **OS:** Linux (Ubuntu) / Windows 10

## 3. Implementation Steps
1. Created a dedicated IoT subnet (`192.168.50.0/24`) isolated from the main user LAN (`192.168.1.0/24`).
2. Connected the inverter's Wi-Fi data logger exclusively to the restricted IoT SSID.
3. Configured firewall rules allowing outbound telemetry to the monitoring server while blocking all traffic initiated from `192.168.50.0/24` to the main LAN.
4. Verified connectivity and isolation using `ping` and active firewall state logs.

## 4. Troubleshooting & Fixes
* **Issue:** The inverter logger initially dropped cloud connection when strict client isolation was enabled.
* **Fix:** Explicitly allowed DNS (Port 53) and NTP (Port 123) on the IoT subnet so the logger could sync system time and resolve the telemetry server properly.

## 5. Key Lesson & Security Takeaway
Smart inverters and energy dongles rarely receive regular firmware security updates. Placing them on an isolated VLAN protects the rest of the network from lateral movement if the inverter's cloud module is ever compromised.


