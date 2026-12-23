

Click on the **[Detailed Report](./Detailed-Report/report.txt)** for a full reference and workflow analysis 

# Windows custom API Hooking Framework 

## 🔍 Overview
This project is designed to intercept and monitor Windows System Calls in real-time. By hooking low-level APIs, this tool can be used to find the hidden artifacts of a sample such as file system manipulation, process hiding etc.

This framework was built to study **Dynamic Binary Instrumentation** and **Malware Evasion** techniques.


## 🚀 Key Areas
*   **System Call Interception:** Hooking `CreateFileW` to monitor I/O and `NtQuerySystemInformation` to detect potential rootkit behavior.
*   **Memory Manipulation:** Using `VirtualProtect` to modify function prologues for inline hooking.
*   **Stealth Analysis:** Researching how malware detects hooks (e.g., timing attacks or checking for JMP instructions) and how to counter-evade those checks.

## 📖 Analysis
For a comprehensive breakdown of the methodology, memory forensic results, and full workflow:
Click on the **[Detailed Report](./Detailed-Report/report.txt)** for a full reference and workflow analysis 


## 🛡️ Defensive Perspective 
This tool demonstrates techniques used by both advanced malware and EDR solutions. 
1. **Hook Detection:** How to scan the **Import Address Table (IAT)** for discrepancies.
2. **Persistence:** Identifying if hooking engines are being used to maintain a foothold in high-privilege processes.



