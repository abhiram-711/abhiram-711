<p align="center">
  <img src="./banner.svg" alt="Abhiram Maheshwarapu — Cybersecurity & Security Automation Engineer" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/abhiram-711">
    <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=22&duration=2800&pause=900&color=00FF66&center=true&vCenter=true&width=780&lines=SOC+Automation+%7C+Wazuh+%2B+n8n+SOAR+Pipelines;Threat+Detection+%26+Tier-1+Alert+Triage;MITRE+ATT%26CK+Mapping+with+LLMs;VAPT+%7C+Web%2C+Network+%26+Linux+Security;TryHackMe+Top+6%25+Global" alt="SOC Automation | Threat Detection | MITRE ATT&CK | VAPT" />
  </a>
</p>

<p align="center">
  <a href="https://abhiram-711.github.io/My_portfolio/"><img src="https://img.shields.io/badge/-Portfolio-00E5FF?style=for-the-badge&logo=githubpages&logoColor=00E5FF&labelColor=0D1117" alt="Portfolio" /></a>
  <a href="https://tryhackme.com/p/Abhirammaheshwarapu"><img src="https://img.shields.io/badge/-TryHackMe%20Top%206%25-00FF66?style=for-the-badge&logo=tryhackme&logoColor=00FF66&labelColor=0D1117" alt="TryHackMe" /></a>
  <a href="https://www.linkedin.com/in/abhiram-maheshwarapu"><img src="https://img.shields.io/badge/in-LinkedIn-00E5FF?style=for-the-badge&labelColor=0D1117" alt="LinkedIn" /></a>
  <a href="https://medium.com/@abhirammaheshwarapu114"><img src="https://img.shields.io/badge/-Medium-00FF66?style=for-the-badge&logo=medium&logoColor=00FF66&labelColor=0D1117" alt="Medium" /></a>
  <a href="mailto:work.abhirammaheshwarapu@gmail.com"><img src="https://img.shields.io/badge/-Email-00E5FF?style=for-the-badge&logo=gmail&logoColor=00E5FF&labelColor=0D1117" alt="Email" /></a>
</p>

---

## 🧑‍💻 About Me

```yaml
whoami:
  name:       Abhiram Maheshwarapu
  role:       Cybersecurity Engineer — SOC Automation · Threat Detection · VAPT
  education:  B.Tech CSE (Cybersecurity) @ SR University, Warangal  # 2023 – 2027
  location:   Khammam / Warangal, Telangana, India
  focus:      [SOAR pipelines, detection engineering, MITRE ATT&CK, secure app development]
  tryhackme:  Top 6% global · 72+ labs (Web, Networking, Linux, Recon, PrivEsc)
  building:   LLM-assisted Tier-1 SOC automation that cuts alert noise, not corners
  open_to:    SOC Analyst · Security Engineering · Security Automation roles
```

I build security tooling that makes a SOC faster: pipelines that ingest Wazuh alerts, kill duplicate noise, enrich with threat intel, score risk and hand analysts a MITRE ATT&CK-mapped ticket in seconds. On the offensive side I sharpen my skills on TryHackMe and in vulnerability assessment work, and I write about what I learn on [Medium](https://medium.com/@abhirammaheshwarapu114).

---

## 🛡️ Featured Projects

### ⚡ [AI-SOC-Automation-Pipeline](https://github.com/abhiram-711/AI-SOC-Automation-Pipeline) — L1 SOC Automation Pipeline

> A Wazuh → n8n SOAR pipeline that triages, enriches, scores and routes Tier-1 alerts, with an LLM mapping each incident to MITRE ATT&CK.

| **~89%** | **31** | **0–100** | **5.24 s** |
|:---:|:---:|:---:|:---:|
| alert-storm reduction<br/>(27 → 3 alerts) | node SOAR workflow<br/>(Wazuh → n8n) | threat scoring<br/>engine | LSASS simulation →<br/>Slack + Jira (`T1003.001`) |

- **Noise reduction:** SHA-256 alert fingerprinting with a 5-minute deduplication window collapses alert storms before they reach an analyst.
- **Enrichment & scoring:** automatic VirusTotal and AbuseIPDB lookups feed a 0–100 threat score that drives triage and routing.
- **AI-assisted mapping:** a tool-less Llama 3.3 70B (via Groq) maps alerts to MITRE ATT&CK, validated end-to-end with an Atomic Red Team LSASS credential-dump simulation.

<p>
  <img src="https://img.shields.io/badge/Wazuh-161B22?style=flat-square" alt="Wazuh" />
  <img src="https://img.shields.io/badge/n8n-161B22?style=flat-square&logo=n8n&logoColor=00E5FF" alt="n8n" />
  <img src="https://img.shields.io/badge/Docker-161B22?style=flat-square&logo=docker&logoColor=00E5FF" alt="Docker" />
  <img src="https://img.shields.io/badge/Llama%203.3%2070B%20(Groq)-161B22?style=flat-square&logo=meta&logoColor=00E5FF" alt="Llama 3.3 70B" />
  <img src="https://img.shields.io/badge/VirusTotal-161B22?style=flat-square&logo=virustotal&logoColor=00E5FF" alt="VirusTotal" />
  <img src="https://img.shields.io/badge/AbuseIPDB-161B22?style=flat-square" alt="AbuseIPDB" />
  <img src="https://img.shields.io/badge/Atomic%20Red%20Team-161B22?style=flat-square" alt="Atomic Red Team" />
</p>

### 🗺️ [Community-Scam-Map-Platform](https://github.com/abhiram-711/Community-Scam-Map-Platform)

> A privacy-first scam-intelligence platform with built-in anti-abuse controls and offline receipt forensics.

| **Ed25519** | **100-pt** | **12-digit UTR** | **OTP 2FA** |
|:---:|:---:|:---:|:---:|
| signed license middleware<br/>with clock-rollback protection | Trust & Anti-Abuse engine<br/>(Sybil resistance) | offline OCR extraction to<br/>flag doctored UPI receipts | Gmail OTP + PIN-level<br/>privacy controls |

- **Licensing integrity:** Ed25519 digital-signature middleware (PyNaCl) that resists clock-rollback tampering.
- **Anti-abuse:** a 100-point trust score that mitigates Sybil attacks through IP-subnet clustering.
- **Forensics:** an offline, Windows-native OCR pipeline extracts 12-digit UPI UTRs to detect doctored payment screenshots.

<p>
  <img src="https://img.shields.io/badge/Python-161B22?style=flat-square&logo=python&logoColor=00E5FF" alt="Python" />
  <img src="https://img.shields.io/badge/FastAPI-161B22?style=flat-square&logo=fastapi&logoColor=00E5FF" alt="FastAPI" />
  <img src="https://img.shields.io/badge/React-161B22?style=flat-square&logo=react&logoColor=00E5FF" alt="React" />
  <img src="https://img.shields.io/badge/SQLAlchemy-161B22?style=flat-square&logo=sqlalchemy&logoColor=00E5FF" alt="SQLAlchemy" />
  <img src="https://img.shields.io/badge/PyNaCl%20(Ed25519)-161B22?style=flat-square" alt="PyNaCl" />
  <img src="https://img.shields.io/badge/Windows%20OCR-161B22?style=flat-square" alt="Windows OCR" />
  <img src="https://img.shields.io/badge/Pytest-161B22?style=flat-square&logo=pytest&logoColor=00E5FF" alt="Pytest" />
</p>

### 📂 More Projects

| Project | What it does | Stack |
|---|---|---|
| [**My_portfolio**](https://github.com/abhiram-711/My_portfolio) · [live ↗](https://abhiram-711.github.io/My_portfolio/) | Personal cybersecurity portfolio showcasing security engineering projects, CTF writeups and vulnerability analysis work. | HTML5 · CSS3 · JavaScript |
| [**AI-video-summarizer**](https://github.com/abhiram-711/AI-video-summarizer) | Automated tool that extracts and summarizes the key insights from video content. | Python · AI / NLP |

---

## 🧰 Tech Stack

**🔐 Cybersecurity Tools**

<p>
  <img src="https://img.shields.io/badge/-Wazuh-00FF66?style=for-the-badge&labelColor=0D1117" alt="Wazuh" />
  <img src="https://img.shields.io/badge/-Nmap-00FF66?style=for-the-badge&labelColor=0D1117" alt="Nmap" />
  <img src="https://img.shields.io/badge/-Wireshark-00FF66?style=for-the-badge&logo=wireshark&logoColor=00FF66&labelColor=0D1117" alt="Wireshark" />
  <img src="https://img.shields.io/badge/-Burp%20Suite-00FF66?style=for-the-badge&logo=burpsuite&logoColor=00FF66&labelColor=0D1117" alt="Burp Suite" />
  <img src="https://img.shields.io/badge/-Metasploit-00FF66?style=for-the-badge&logo=metasploit&logoColor=00FF66&labelColor=0D1117" alt="Metasploit" />
  <img src="https://img.shields.io/badge/-Atomic%20Red%20Team-00FF66?style=for-the-badge&labelColor=0D1117" alt="Atomic Red Team" />
</p>

**🧠 Security Concepts & Frameworks**

<p>
  <img src="https://img.shields.io/badge/SIEM-00FF66?style=for-the-badge" alt="SIEM" />
  <img src="https://img.shields.io/badge/SOAR-00FF66?style=for-the-badge" alt="SOAR" />
  <img src="https://img.shields.io/badge/SOC%20Operations-00FF66?style=for-the-badge" alt="SOC Operations" />
  <img src="https://img.shields.io/badge/Threat%20Detection-00FF66?style=for-the-badge" alt="Threat Detection" />
  <img src="https://img.shields.io/badge/Incident%20Response-00FF66?style=for-the-badge" alt="Incident Response" />
  <img src="https://img.shields.io/badge/Vulnerability%20Assessment-00FF66?style=for-the-badge" alt="Vulnerability Assessment" />
  <img src="https://img.shields.io/badge/MITRE%20ATT%26CK-00FF66?style=for-the-badge" alt="MITRE ATT&CK" />
  <img src="https://img.shields.io/badge/Threat%20Intelligence-00FF66?style=for-the-badge" alt="Threat Intelligence" />
</p>

**💻 Languages & Core CS**

<p>
  <img src="https://img.shields.io/badge/-Python-00E5FF?style=for-the-badge&logo=python&logoColor=00E5FF&labelColor=0D1117" alt="Python" />
  <img src="https://img.shields.io/badge/-C-00E5FF?style=for-the-badge&logo=c&logoColor=00E5FF&labelColor=0D1117" alt="C" />
  <img src="https://img.shields.io/badge/-Bash-00E5FF?style=for-the-badge&logo=gnubash&logoColor=00E5FF&labelColor=0D1117" alt="Bash" />
  <img src="https://img.shields.io/badge/-JavaScript-00E5FF?style=for-the-badge&logo=javascript&logoColor=00E5FF&labelColor=0D1117" alt="JavaScript" />
  <img src="https://img.shields.io/badge/DSA%20%C2%B7%20OS%20%C2%B7%20Computer%20Networks-00E5FF?style=for-the-badge" alt="DSA, OS, Computer Networks" />
</p>

**☁️ Cloud, Web & DevOps**

<p>
  <img src="https://img.shields.io/badge/AWS-EC2%20%7C%20S3%20%7C%20IAM-00E5FF?style=for-the-badge&labelColor=0D1117" alt="AWS" />
  <img src="https://img.shields.io/badge/-FastAPI-00E5FF?style=for-the-badge&logo=fastapi&logoColor=00E5FF&labelColor=0D1117" alt="FastAPI" />
  <img src="https://img.shields.io/badge/-React-00E5FF?style=for-the-badge&logo=react&logoColor=00E5FF&labelColor=0D1117" alt="React" />
  <img src="https://img.shields.io/badge/-SQLAlchemy-00E5FF?style=for-the-badge&logo=sqlalchemy&logoColor=00E5FF&labelColor=0D1117" alt="SQLAlchemy" />
  <img src="https://img.shields.io/badge/-Docker-00E5FF?style=for-the-badge&logo=docker&logoColor=00E5FF&labelColor=0D1117" alt="Docker" />
  <img src="https://img.shields.io/badge/-Linux-00E5FF?style=for-the-badge&logo=linux&logoColor=00E5FF&labelColor=0D1117" alt="Linux" />
  <img src="https://img.shields.io/badge/-Git-00E5FF?style=for-the-badge&logo=git&logoColor=00E5FF&labelColor=0D1117" alt="Git" />
  <img src="https://img.shields.io/badge/-GitHub-00E5FF?style=for-the-badge&logo=github&logoColor=00E5FF&labelColor=0D1117" alt="GitHub" />
</p>

---

## 🏅 Certifications & Education

<p>
  <img src="https://img.shields.io/badge/Salesforce-Certified%20AI%20Associate%20%C2%B7%20Feb%202025-00FF66?style=for-the-badge&labelColor=0D1117" alt="Salesforce Certified AI Associate" />
  <img src="https://img.shields.io/badge/AWS%20Academy-Cloud%20Foundations%20Graduate%20%C2%B7%20Feb%202025-00E5FF?style=for-the-badge&labelColor=0D1117" alt="AWS Academy Graduate – Cloud Foundations" />
  <img src="https://img.shields.io/badge/B.Tech%20CSE%20(Cybersecurity)-SR%20University%20%C2%B7%202023%E2%80%932027-00FF66?style=for-the-badge&labelColor=0D1117" alt="B.Tech CSE (Cybersecurity), SR University" />
</p>

---

## 🏴 TryHackMe

<p align="center">
  <a href="https://tryhackme.com/p/Abhirammaheshwarapu">
    <img src="https://tryhackme-badges.s3.amazonaws.com/Abhirammaheshwarapu.png" alt="TryHackMe badge for Abhirammaheshwarapu" />
  </a>
</p>

<p align="center">
  <b>Top 6% globally</b> · <b>72+ labs</b> across Web Security, Networking, Linux, Recon &amp; Privilege Escalation
</p>

---

## 📊 GitHub Stats

<p align="center">
  <img height="170" src="https://github-readme-stats.vercel.app/api?username=abhiram-711&show_icons=true&hide_border=true&include_all_commits=true&count_private=true&rank_icon=github&bg_color=0D1117&title_color=00FF66&icon_color=00E5FF&text_color=C9D1D9&ring_color=00FF66" alt="GitHub stats" />
  <img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=abhiram-711&layout=compact&langs_count=8&hide_border=true&bg_color=0D1117&title_color=00FF66&text_color=C9D1D9" alt="Top languages" />
</p>

<p align="center">
  <img src="https://streak-stats.demolab.com?user=abhiram-711&hide_border=true&background=0D1117&stroke=00E5FF&ring=00FF66&fire=00FF66&currStreakNum=00FF66&currStreakLabel=00E5FF&sideNums=00E5FF&sideLabels=C9D1D9&dates=8B949E" alt="GitHub streak" />
</p>

---

<p align="center">
  <code>$ echo "Let's build safer systems together"</code><br/><br/>
  📫 <a href="mailto:work.abhirammaheshwarapu@gmail.com">work.abhirammaheshwarapu@gmail.com</a> ·
  🌐 <a href="https://abhiram-711.github.io/My_portfolio/">Portfolio</a> ·
  💼 <a href="https://www.linkedin.com/in/abhiram-maheshwarapu">LinkedIn</a>
  <br/><br/>
  <img src="https://komarev.com/ghpvc/?username=abhiram-711&label=PROFILE%20VIEWS&color=00E5FF&style=flat-square" alt="Profile views" />
</p>
