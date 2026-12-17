# Lab 03: Enterprise PC Boot Failure Triage & OS System Hardening

**Category:** IT Hardware Diagnostics & System Administration  
**Skills Demonstrated:** POST/BIOS Troubleshooting, Hardware Component Isolation, OS Deployment, Local Security Policy Hardening

## 1. Objective
Diagnose a workstation experiencing intermittent boot failures and thermal shutdowns, isolate the faulty hardware component, restore a clean operating system environment, and apply baseline security hardening.

## 2. Tools & Equipment Used
* **Hardware & Diagnostics:** Workstation Desktop/Laptop, PSU Tester, Thermal Paste, Compressed Air, Bootable USB Diagnostic Drive (MemTest86 / CrystalDiskInfo)
* **Software / OS:** Windows 10/11 Pro & Ubuntu Linux, Windows Event Viewer, Local Group Policy Editor (`gpedit.msc`)

## 3. Diagnostic & Remediation Steps
1. **Hardware Triage:** Inspected internal cooling fans, re-seated RAM modules, and cleared dust buildup from the CPU heatsink; applied fresh thermal paste to resolve thermal throttling.
2. **Component Testing:** Ran `MemTest86` to verify RAM integrity and checked SSD S.M.A.R.T. health status to rule out storage sector corruption.
3. **BIOS & OS Configuration:** Updated BIOS/UEFI firmware, enabled Secure Boot and TPM 2.0, and deployed a clean OS installation.
4. **Baseline Security Hardening:** Created separate administrator and standard user accounts, enabled host firewall rules, configured automatic security updates, and disabled unnecessary startup services.

## 4. Key Lesson & Security Takeaway
Physical hardware reliability and baseline OS configuration are the first line of defense in cybersecurity—enabling Secure Boot, TPM, and least-privilege user accounts prevents unauthorized local tampering before network defenses even come into play.
