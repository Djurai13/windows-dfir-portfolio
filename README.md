# Windows Persistence & DFIR Analysis Using Sysinternals Autoruns

## Project Overview

This project presents a structured Digital Forensics and Incident Response (DFIR) analysis of a Windows endpoint using a Sysinternals Autoruns snapshot (`.ARN` file). The objective was to identify persistence mechanisms, assess system security posture, and map findings to the MITRE ATT&CK framework.

The analysis simulates a real-world SOC endpoint triage scenario focused on persistence discovery and attack surface evaluation.

---

## Objectives

- Identify all Windows persistence mechanisms from Autoruns data
- Classify startup execution points (registry, services, tasks, drivers, shell extensions)
- Detect potential Indicators of Compromise (IOCs)
- Assess system hygiene and attack surface exposure
- Map persistence techniques to MITRE ATT&CK framework
- Produce SOC-style forensic and incident reports

---

## Tools & Frameworks

### Sysinternals Suite
- Autoruns
- Process Explorer
- Procmon
- Sigcheck

### Security Frameworks
- MITRE ATT&CK (Enterprise Matrix)
- Windows Persistence Taxonomy
- SOC Incident Response Workflow

---

## Dataset

- **Source:** Windows Autoruns Snapshot (`LAPTOP-AVAK313I.arn`)
- **System Type:** Windows workstation environment
- **Scope:** Startup entries, services, drivers, scheduled tasks, shell extensions, codecs

---

## Methodology

### 1. Data Collection
- Loaded and parsed Autoruns `.ARN` snapshot
- Enumerated all persistence categories

### 2. Classification
Entries were grouped into:
- Logon persistence (Run keys, startup folders)
- Services
- Drivers
- Scheduled tasks
- Explorer shell extensions
- Multimedia codecs and filters
- Network capture components

### 3. Security Analysis
- Identified orphaned and missing references
- Reviewed unsigned or legacy components
- Evaluated third-party software footprint
- Assessed persistence attack surface

### 4. Threat Modeling
- Checked for malware-like persistence patterns
- Evaluated execution paths (AppData, Temp, system directories)
- Reviewed registry-based persistence abuse potential

### 5. MITRE ATT&CK Mapping
- Mapped observed persistence to ATT&CK techniques

---

## Key Findings

### Legitimate Persistence Sources
The system contains trusted software components from:

- Microsoft Windows
- Intel hardware drivers
- Lenovo system utilities
- VMware virtualization platform
- Oracle VirtualBox
- Adobe software suite
- Realtek audio drivers
- Samsung device components

---

### Observed System Conditions

- Orphaned startup entries referencing missing files
- Legacy multimedia codec registrations (e.g., XVID, VP8, AC3Filter)
- Third-party shell extensions integrated into Explorer
- Network packet capture drivers (Npcap, USBPcap)
- Virtualization drivers and services

---

### Security Posture Summary

- No active malware persistence detected
- Moderate persistence complexity due to third-party software
- Moderate attack surface exposure due to legacy components
- System appears consistent with IT lab / power-user workstation

---

## MITRE ATT&CK Mapping

| Technique ID | Technique Name | Description | Risk Level |
|--------------|----------------|-------------|------------|
| T1547 | Boot or Logon Autostart Execution | Registry Run keys, Startup folders | Low |
| T1053 | Scheduled Task/Job | Task Scheduler persistence | Low |
| T1543 | Create or Modify System Process | Windows Services | Low |
| T1546 | Event Triggered Execution | Shell/Winlogon-based execution | Low–Medium |
| T1112 | Modify Registry | Registry-based persistence | Medium |
| T1574 | Hijack Execution Flow | DLL/shell extension loading | Medium |

---

## Security Interpretation

### What Was NOT Found
- No malicious PowerShell persistence
- No suspicious AppData executables
- No encoded command execution
- No ransomware startup behavior
- No rootkit-style service manipulation
- No IFEO debugger hijacks

### Key Insight
The system is not compromised, but contains **persistence hygiene issues** that increase attack surface and reduce forensic clarity.

---

## Risk Assessment

| Category | Rating |
|----------|--------|
| Malware Confidence | Low |
| Persistence Complexity | Medium |
| Attack Surface | Medium |
| System Hygiene | Needs Improvement |

---

## Recommendations

### Immediate Actions
- Remove orphaned startup entries
- Clean missing DLL references
- Uninstall unused codec packs

### Hardening Actions
- Reduce third-party shell extensions
- Validate unsigned binaries using Sigcheck
- Establish baseline Autoruns snapshot

### Monitoring Improvements
- Deploy Sysmon for persistence telemetry
- Periodic Autoruns review
- Network traffic monitoring for anomalies

---

## Skills Demonstrated

- Windows persistence analysis
- DFIR investigation workflow
- SOC incident reporting
- MITRE ATT&CK mapping
- Attack surface assessment
- Sysinternals toolchain usage
- Security documentation and reporting

---

## Deliverables

This project includes:

- DFIR forensic analysis report
- SOC-style incident report
- MITRE ATT&CK mapping document
- Portfolio case study (this README)

---

## Conclusion

This project demonstrates practical endpoint forensic analysis using Sysinternals Autoruns and MITRE ATT&CK mapping. It reflects a real-world SOC investigation workflow, focusing on persistence discovery and system hygiene evaluation.

While no evidence of active compromise was identified, the analysis highlights how legacy software and third-party integrations expand endpoint attack surface and complicate forensic baselining.

---

## Future Improvements

- Build automated Autoruns parser (Python)
- Add SIEM integration (Splunk / ELK)
- Create persistence visualization dashboard
- Compare clean vs infected system snapshots
- Expand into full SOC lab simulation environment

---

## Author

DFIR / SOC Analyst Portfolio Project