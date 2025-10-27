
-
-
- 
  -------------------------------------------------------------
██████╗ ██╗ ██╗██╗ ██╗██╗ ██╗██╗ ██╗███████╗
██╔════╝ ██║ ██║██║ ██║██║ ██║██║ ██║██╔════╝
██║ ██╗ ██║ ██║██║ ██║██║ ██║██║ ██║█████╗
██║ ██║██║ ██║██║ ██║██║ ██║██║ ██║██╔══╝
╚██████╔╝╚██████╔╝╚██████╔╝╚██████╔╝╚██████╔╝███████╗
╚═════╝ ╚═════╝ ╚═════╝ ╚═════╝ ╚═════╝ ╚══════╝

--------------------------------------------------------

> `whoami` → pulutus  
> `id` → ethical hacker, red team enthusiast, full-stack dev  
> `motto` → “exploit. learn. patch. repeat.”

---

## 🧠 About Me
- 💻 Siber güvenlik & yazılım geliştirici karışımı bir varlık  
- 🕵️‍♂️ Red Team, pentest, OSINT, reverse engineering alanlarında aktif  
- 🧩 Network & web güvenliği üzerine çalışıyorum  
- ⚡ Offensive güvenlik, otomasyon ve exploit geliştirmeyi seviyorum  

---

## 🧰 Arsenal





[![Latest commit](https://img.shields.io/github/last-commit/pulutus?style=for-the-badge)](https://github.com/pulutus) [![Top Langs](https://img.shields.io/github/languages/top/pulutus?style=for-the-badge)](https://github.com/pulutus) [![Repo Size](https://img.shields.io/github/repo-size/pulutus?style=for-the-badge)](https://github.com/pulutus) [![Licence](https://img.shields.io/badge/license-MIT-blue?style=for-the-badge)](#license)

---

## ⚡ Kısa Tanıtım
`pulutus` — etik hacker, red-team meraklısı ve güvenlik odaklı geliştirici.  
Amacım: **vulnerabilities keşfetmek, exploitler geliştirmek, sonra patch’lemek**; öğrendiklerimi paylaşmak ve otomasyonu mümkün olduğunca arttırmak.

> `whoami` → pulutus  
> `motto` → *exploit. learn. patch. repeat.*

---

## 🧭 Uzmanlık Alanları
- Offensive: web app pentesting, network reconnaissance, exploit development  
- Defensive: secure code review, patch automation, basic hardening  
- Araçlar: `nmap`, `ffuf`, `Burp Suite`, `Metasploit`, `sqlmap`, `Wireshark`  
- Diller: Python, Bash, JavaScript, Go  
- Infra & DevOps: Docker, GitHub Actions, nginx, systemd

---

## 🧰 Hemen Kullanabileceğin Snippet'ler
```bash
# hızlı nmap taraması (tüm portlar + default scriptler)
nmap -sC -sV -p- --min-rate=1000 <target>

# dir fuzzing (example)
ffuf -u https://<target>/FUZZ -w /usr/share/wordlists/dirb/common.txt -t 50

# ters shell listener (nc)
nc -lvnp 4444

# basit SQLi test (sqlmap örneği)
sqlmap -u "http://<target>?id=1" --risk=3 --level=5 --batch

# payload test
curl -s -X POST "http://<target>/api" -d "input=$(python -c 'print(\"A\"*1000)')"


----------------------------         ----          -----         ---------------------------
