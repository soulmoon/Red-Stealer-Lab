# CyberDefender CTF Lab — Threat Intel Investigation

## 📌 Category
- **Threat Intel**

## 🎯 Tactics (MITRE ATT&CK)
- Execution
- Persistence
- Privilege Escalation
- Defense Evasion
- Discovery
- Collection
- Impact

## 🛠 Tools Used
- Whois
- VirusTotal
- MalwareBazaar

---

## 📖 Scenario
You are part of the **Threat Intelligence** team in the SOC (Security Operations Center).  
An executable file was found on a colleague's computer, suspected to be linked to a **Command and Control (C2)** server, indicating a potential malware infection.

**Objective:**  
You are part of the Threat Intelligence team in the SOC (Security Operations Center). An executable file has been discovered on a colleague's computer, and it's suspected to be linked to a Command and Control (C2) server, indicating a potential malware infection.
Your task is to investigate this executable by analyzing its hash. The goal is to gather and analyze data beneficial to other SOC members, including the Incident Response team, to respond to this suspicious behavior efficiently

---

## 🧩 Questions & Answers

### **Q1.** Categorizing malware enables a quicker and clearer understanding of its unique behaviors and attack vectors. What category has Microsoft identified for that malware in VirusTotal?
> **Answer:** `Trojan`
<img width="940" height="195" alt="image" src="https://github.com/user-attachments/assets/c1d86e44-87c8-4931-803f-f905d7c2fe42" />
<img width="940" height="131" alt="image" src="https://github.com/user-attachments/assets/d28f0c57-c622-4758-85b5-906ba7596267" />


---

### **Q2.** Clearly identifying the name of the malware file improves communication among the SOC team. What is the file name associated with this malware? Note: Don't include the file extension in the name.
> **Answer:** `Wextract`
Under Details TAB:
<img width="940" height="414" alt="image" src="https://github.com/user-attachments/assets/07180086-9350-4de4-8f37-e6e3c0d4a904" />

---

### **Q3.** Knowing the exact timestamp of when the malware was first observed can help prioritize response actions. Newly detected malware may require urgent containment and eradication compared to older, well-documented threats. What is the UTC timestamp of the malware's first submission to VirusTotal?
> **Answer:** `2023-10-06 04:41`
Under Details TAB:
<img width="769" height="270" alt="image" src="https://github.com/user-attachments/assets/9b7d613d-34dc-436f-a3ff-7c72a3a32d11" />

---

### **Q4.** Understanding the techniques used by malware helps in strategic security planning. What is the MITRE ATT&CK technique ID for the malware's data collection from the system before exfiltration?
> **Answer:** `T1005` — *Data from Local System*
Under Behavior TAB:
<img width="940" height="539" alt="image" src="https://github.com/user-attachments/assets/013cd9d0-e1d1-4e59-80dc-fe7b46858e2a" />
---

### **Q5.** Following execution, which social media-related domain names did the malware resolve via DNS queries?
> **Answer:** `facebook.com`
Under Behavior TAB:
<img width="572" height="844" alt="image" src="https://github.com/user-attachments/assets/4b4ca457-bbd0-4f26-bbfc-290c3ed9940d" />

---

### **Q6.** Once the malicious IP addresses are identified, network security devices such as firewalls can be configured to block traffic to and from these addresses. Can you provide the IP address and destination port the malware communicates with?
> **Answer:** `77.91.124.55:19071`
UNDER Behaviour TAB:
<img width="940" height="142" alt="image" src="https://github.com/user-attachments/assets/115b272d-6b4c-40a5-b825-f7d47d50b335" />

---

### **Q7.** YARA rules are designed to identify specific malware patterns and behaviors. Using MalwareBazaar, what's the name of the YARA rule created by "Varp0s" that detects the identified malware?
> **Answer:** `detect_redline_stealer`
<img width="940" height="450" alt="image" src="https://github.com/user-attachments/assets/22115ff2-46ea-4711-9962-2d907c7bafea" />

---

### **Q8.** Understanding which malware families are targeting the organization helps in strategic security planning for the future and prioritizing resources based on the threat. Can you provide the different malware alias associated with the malicious IP address according to ThreatFox/Malpedia?
> **Answer:** `recordstealer`
<img width="940" height="395" alt="image" src="https://github.com/user-attachments/assets/c8eb8f1a-1f0f-4aeb-adca-14486d23326c" />

---

### **Q9.** By identifying the malware's imported DLLs, we can configure security tools to monitor for the loading or unusual usage of these specific DLLs. Can you provide the DLL utilized by the malware for privilege escalation?
> **Answer:** `ADVAPI32.dll`
<img width="486" height="452" alt="image" src="https://github.com/user-attachments/assets/aeeb0ee2-2bb7-4311-80a0-c54b3e17211f" />

---

## 📑 Investigation Process
1. **VirusTotal**  
   - Looked up the malware hash to identify **category, file name, first submission date**, and **MITRE techniques**.
2. **ANY.RUN**  
   - Reviewed dynamic analysis to confirm DNS queries, IP communication, and DLL imports.
3. **MalwareBazaar**  
   - Retrieved relevant **YARA rules** for detection.
4. **ThreatFox**  
   - Checked **malware aliases** related to the identified C2 IP address.

---

## 📚 MITRE ATT&CK Reference
- **T1005 — Data from Local System:**  
  https://attack.mitre.org/techniques/T1005/

---

## 💡 Key Takeaways
- **Cross-platform tool usage** (VirusTotal, ANY.RUN, MalwareBazaar, ThreatFox) accelerates threat analysis.
- Identifying **MITRE techniques**, **YARA rules**, and **C2 infrastructure** strengthens defensive measures.
- Understanding the malware’s **network and privilege escalation behavior** enables proactive detection and response.

---
