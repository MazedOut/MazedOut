<p>
<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/hero-mobile-dark.svg">
  <source media="(max-width: 600px)" srcset="assets/hero-mobile-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
  <img src="assets/hero-light.svg" width="100%" alt="Yash Jadhav. Security, forensics and AI. A black and white 3D maze over moving coloured light, with a route running from an alert to an answer.">
</picture>
</p>

I'm a third-year Cyber Security and Digital Forensics student at Parul University, India, and a Certified Ethical Hacker (CEH v13). I build tools that help people work out what really happened in a system, mostly with Python, FastAPI, React and Docker.

I rank in the top 1% on [TryHackMe](https://tryhackme.com/p/MazedOut) with 350+ rooms completed, and I've responsibly disclosed 8+ vulnerabilities through Bugcrowd, including to Dell, Lenovo and NASA.

<p>
<a href="https://www.linkedin.com/in/yash-jadhav-8191412ba"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/link-linkedin-dark.svg"><img src="assets/link-linkedin-light.svg" height="42" alt="LinkedIn"></picture></a>
<a href="https://tryhackme.com/p/MazedOut"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/link-tryhackme-dark.svg"><img src="assets/link-tryhackme-light.svg" height="42" alt="TryHackMe"></picture></a>
<a href="https://www.credly.com/users/yash-jadhav.0ab00b2b"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/link-credly-dark.svg"><img src="assets/link-credly-light.svg" height="42" alt="Certificates on Credly"></picture></a>
</p>

## Things I've built

<p align="center">
<a href="https://github.com/MazedOut/recon-reconciliation-engine"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/soc-reconciliation-dark.svg"><img src="assets/soc-reconciliation-light.svg" width="410" alt="SOC Reconciliation Engine: weighs security tools that disagree and rebuilds one timeline you can replay"></picture></a>
<a href="https://github.com/MazedOut/IAM_Blast_Radius_Simulator"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/iam-blast-radius-dark.svg"><img src="assets/iam-blast-radius-light.svg" width="410" alt="IAM Blast Radius: shows every role and data store an attacker could reach from one compromised AWS user"></picture></a>
<a href="https://github.com/MazedOut/TallyBook_Ai_Finance_Controller"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/tallybook-dark.svg"><img src="assets/tallybook-light.svg" width="410" alt="TallyBook: matches bank records to the books by rule and asks an LLM only when the rules cannot decide"></picture></a>
<a href="https://github.com/GhostX1407/LogSetu"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/logsetu-dark.svg"><img src="assets/logsetu-light.svg" width="410" alt="LogSetu, a team project: turns mixed log formats into one schema and signs them so later edits show"></picture></a>
<a href="https://github.com/MazedOut/Sentinel_Gujarat_CCTV_Platform"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/drishti-dark.svg"><img src="assets/drishti-light.svg" width="410" alt="Drishti, a team project: finds vehicles in CCTV, reads plates and follows a journey across 30 camera nodes"></picture></a>
<a href="https://github.com/MazedOut/web-security-awareness-portal"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/chakravyuh-dark.svg"><img src="assets/chakravyuh-light.svg" width="410" alt="Chakravyuh, a team project: a Hindi and English portal for spotting fraud, with safe security labs"></picture></a>
</p>

<details>
<summary><b>Five smaller tools</b></summary>
<br>

- [VendorGuard CTI](https://github.com/MazedOut/vendorguard-cti-engine) checks a vendor's DNS, SSL, SPF and DMARC setup and maps the risk to India's DPDPA 2023 and CERT-In rules.
- [Weapon Detection](https://github.com/MazedOut/Weapon_Detection_using_YOLO) is a notebook that trains and tests a YOLO model to find weapons in images.
- [LogLens](https://github.com/MazedOut/LogLens) is a Flask app that finds anomalies in log files and sorts them by severity.
- [Threat Feed Aggregator](https://github.com/MazedOut/Threat-Feed-Aggregator) collects and de-duplicates malicious IPs, URLs, domains and file hashes from public feeds.
- [PortHawk](https://github.com/MazedOut/PortHawk-) is a multi-threaded port scanner with host discovery and banner grabbing.

</details>

## Can you find the way out?

You're on shift, and four tools are telling you different things about one machine, `10.0.0.5`.

| Log arrived | Tool | What it says |
| :-- | :-- | :-- |
| 10:00:00 | Nmap | Port 445 is closed |
| 10:00:02 | Snort | Someone is exploiting port 445 |
| 10:01:00 | CrowdStrike | The host is healthy |
| 10:02:00 | PowerShell | `psexec` ran at 10:00:45 (this log arrived late) |

**Who do you believe?** Open one.

<details>
<summary>Nmap. The port is closed, so this is a false alarm.</summary>
<br>

> **Dead end.** A scan only shows one moment. The port could have opened a second later, and Snort saw traffic two seconds later. Try another way.

</details>

<details>
<summary>CrowdStrike. It checked after the alert and the host is healthy.</summary>
<br>

> **Dead end.** That verdict came before the PowerShell log arrived, so it was made without the most important evidence. Try another way.

</details>

<details>
<summary>Nobody yet. First, sort events by when they happened, not when they arrived.</summary>
<br>

> **Good, keep going.** In the right order it reads: port closed at 10:00:00, exploit at 10:00:02, `psexec` at 10:00:45, and only then "healthy" at 10:01:00. That looks like someone moving through your network.
>
> **What do you do with the machine?**
>
> <details>
> <summary>Wipe it and reinstall, quickly.</summary>
> <br>
>
> **Dead end.** The attacker may be gone, but so is the evidence of how they got in and where they went next.
>
> </details>
>
> <details>
> <summary>Isolate it from the network, then preserve its memory and logs.</summary>
> <br>
>
> **You're out.** The attack is contained and the evidence survives. Weighing sources and fixing the order of events is what my [SOC Reconciliation Engine](https://github.com/MazedOut/recon-reconciliation-engine) does automatically.
>
> </details>

</details>

## The route so far

- **Now:** Machine Learning Intern at e-Suvidha Foundation, and AI Intern at InAmigos Foundation building n8n and LLM automations
- **2026:** Semester exchange at ITMO University, St. Petersburg. 10 subjects, GPA 5.00/5.00
- **2024:** Cyber Domain Intern at Cyber Sanskar. Built a vulnerability scanner and analysed 500+ malware samples
- **Studying:** B.Sc. (Hons) IT, Cyber Security & Digital Forensics, 2024 to 2028. CGPA 9.26
- **Research:** A paper on where India's DPDPA 2023 and Russia's data-localization laws conflict, under review
- **Hackathons:** 4th of 650+ teams in Fintech at Tetrathon, runner-up at CodeCraft
- **On campus:** President of the Cyber Security & Forensics Club, Technical Lead of the Software Development Club

<details>
<summary><b>Tools I work with</b></summary>
<br>

**Security:** Burp Suite, OWASP ZAP, Nmap, Wireshark, Metasploit, Nessus, Snort, Autopsy<br>
**AI and data:** TensorFlow, PyTorch, Scikit-learn, OpenCV, YOLO, Pandas, LLM APIs, n8n<br>
**Building:** Python, TypeScript, SQL, Bash, FastAPI, Flask, React, Docker, AWS IAM, Git<br>
**Certifications:** Certified Ethical Hacker v13 (EC-Council), Cisco Certified Support Technician, and SOC Level 1, Security Engineer and DevSecOps (TryHackMe)

</details>
