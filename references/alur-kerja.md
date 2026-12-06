# Alur Kerja Per Fase — Playbook Hermes

Panduan metodologi (bukan daftar perintah siap-tembak). Tujuannya agar Hermes
menjalankan tiap fase **runut dan masuk akal**, memilih tool yang tepat, dan
tahu output satu langkah jadi masukan langkah berikutnya. Semua hanya untuk
**aset sendiri / target berizin tertulis**. Fase yang berpotensi merusak
(Impact) butuh izin eksplisit dalam rules of engagement.

---

## 1. Reconnaissance — kenali permukaan serang

Tujuan: dari "nama target" menjadi daftar aset, teknologi, dan titik masuk
potensial. Urutan: **pasif dulu, baru aktif**.

1. **OSINT pasif:** `theHarvester`, `spiderfoot`, `amass` (mode pasif),
   `subfinder`, `findomain`, `assetfinder` → kumpulkan subdomain, email, host.
   Metadata dokumen: `metagoofil`. Identitas/username: `sherlock`.
2. **Enumerasi DNS:** `dnsrecon`, `dnsenum`, `dnsmap`, `massdns` → resolusi,
   zone transfer, brute subdomain.
3. **Pemetaan port/layanan (aktif):** `nmap` (mulai `-sV -sC`), `autorecon`
   untuk otomasi, `masscan`/`unicornscan` untuk ruang IP besar.
4. **Fingerprint web:** `whatweb`, `wafw00f` (deteksi WAF), lalu content
   discovery `ffuf`/`feroxbuster`/`gobuster`, parameter tersembunyi `arjun`.
5. **Pemindaian kerentanan awal:** `nuclei` (template), `nikto`, `wpscan`
   (WordPress), `joomscan` (Joomla), `zaproxy`/`burpsuite` untuk web mendalam.

Output: daftar host/port/layanan/teknologi + dugaan kerentanan → masuk ke
Discovery (internal) atau Initial Access (eksploitasi terarah).

---

## 2. Resource Development — siapkan amunisi

Siapkan payload, tooling, dan pahami target lewat RE.

- **Payload:** `msfvenom`, `msfpc`, `donut` (shellcode PIC), `veil`/`shellter`
  untuk evasion, `pyinstaller` untuk bundel.
- **Reverse engineering:** `ghidra`, `radare2`/`rizin`+`cutter`, `gdb`+`gef`,
  `edb`. Android: `apktool`, `jadx-gui`, `d2j-dex2jar`.
- **Cari exploit siap:** `searchsploit` (Exploit-DB lokal), `pompem`.
- **Fuzzing:** `afl-fuzz`, `sfuzz`, modul `spike`.

---

## 3. Initial Access — masuk pertama kali

Pilih vektor sesuai temuan recon.

- **Web/DB:** `sqlmap` (SQLi), `commix` (command injection), `jsql`.
- **Social engineering (berizin):** `setoolkit`, `gophish-start` (phishing).
- **Framework exploit:** `metasploit-framework` untuk kerentanan layanan.
- **App server spesifik:** `jboss-linux`/`jboss-win`.

Setelah dapat foothold → Execution / Persistence.

---

## 4. Execution — jalankan kode

- `metasploit-framework` / `armitage` (handler & modul).
- PowerShell ofensif: `powersploit`, `nishang`.
- Browser: `beef-xss-start` (hook korban dalam scope), `xsser` (XSS).

---

## 5. Persistence — pertahankan akses

- Webshell: `weevely` (terenkripsi), `webshells`, `laudanum`, `webacoo`.
- Biner ber-backdoor: `backdoor-factory`.
- Wordlist/resource pendukung: `seclists`.

Catatan: pada pentest, persistence harus disepakati & dibersihkan setelahnya.

---

## 6. Privilege Escalation — naikkan hak

1. **Enumerasi otomatis:** `linpeas` (Linux), `winpeas` (Windows),
   `unix-privesc-check`, `lynis` (audit).
2. **Active Directory:** `bloodyad`, lalu petakan jalur dengan `bloodhound`.
3. **Modul privesc:** `metasploit-framework`.

---

## 7. Defense Evasion — hindari deteksi

- Payload mengelak AV: `veil`, `shellter`, `donut`, `exe2hex`.
- Identitas jaringan: `macchanger`, anti-IDS `fragrouter`/`sniffjoke`.
- Kredensial tanpa password mentah: `mimikatz`, `netexec`, `crackmapexec`,
  `rubeus`, pass-the-hash (`passing-the-hash`, `evil-winrm`).
- Steganografi: `steghide`, `outguess`, `stegsnow`.

---

## 8. Credential Access — kumpulkan kredensial

1. **Dumping OS:** `mimikatz`, `samdump2`, `creddump7`, `chntpw`.
2. **Identifikasi hash:** `hashid`, `hash-identifier`.
3. **Wordlist:** `cewl` (dari situs), `crunch`, `bopscrk`, `seclists`,
   `wordlists`; mask dengan `maskgen`/`policygen` (PACK).
4. **Brute force online:** `hydra`, `medusa`, `ncrack`, `patator`, `legba`,
   `netexec`/`crackmapexec` (AD/SMB).
5. **Cracking offline:** `hashcat` (GPU), `john`, `ophcrack` (rainbow).
6. **Jaringan:** `responder` (LLMNR/NBT-NS poisoning).
7. **WiFi:** `aircrack-ng`, `reaver`/`bully` (WPS), `pixiewps`, `wifite`.
8. **AD/Kerberos:** `kerberoast`, `rubeus`, `krbrelayx`.

---

## 9. Discovery — petakan lingkungan internal

- **Layanan:** `nmap`, `masscan`, `netexec`, `sctpscan`, `ike-scan`.
- **SMB/share:** `enum4linux-ng`, `smbmap`, `smbclient`, `nbtscan`.
- **AD:** `bloodhound` + `sharphound`/`bloodhound-python`, `ldeep`,
  `azurehound` (Azure).
- **Sniffing:** `wireshark`, `tcpdump`, `netdiscover`, `arpspoof`.
- **TLS/SNMP:** `sslscan`/`sslyze`, `snmp-check`/`onesixtyone`.
- **Database:** `impacket-mssqlclient`, `oscanner` (Oracle).

---

## 10. Lateral Movement — pindah host

- `crackmapexec`/`netexec` (eksekusi massal), `evil-winrm` (WinRM),
  `impacket-psexec`/`impacket-smbexec` (SMB), `xfreerdp3`/`rdesktop` (RDP).
- Andalkan kredensial/hash dari fase Credential Access (pass-the-hash).

---

## 11. Collection — kumpulkan data & sesi

- MITM: `ettercap`, `mitmproxy`, `mitm6`, `sslsplit`.
- Phishing proxy (bypass 2FA, berizin): `evilginx2`.
- Mirror situs: `httrack`. Rogue AP: `wifipumpkin3`, `fluxion`.

---

## 12. Command & Control — kendali jarak jauh

- Framework C2: `metasploit-framework`, `powershell-empire`+`starkiller-start`,
  `havoc`, `villain`, `adaptixserver`/`adaptixclient`.
- Shell/relay: `netcat`/`ncat`, `socat`, `powercat`, `penelope`.
- Tunneling/pivoting: `chisel`, `ligolo-proxy`/`ligolo-agent`,
  `proxychains4`, `sshuttle`, `dnscat`/`dns2tcpc` (DNS tunnel).

---

## 13. Exfiltration — tarik data (uji terkontrol)

- Server penampung: `impacket-smbserver`, `goshs` (HTTP), `netcat`.
- Hanya pada data uji dalam scope; jangan pernah data pribadi nyata pihak lain.

---

## 14. Impact — uji dampak (HATI-HATI)

Fase destruktif. **Jalankan hanya dengan izin tegas & jadwal yang disepakati.**

- DoS HTTP: `slowhttptest`, `goldeneye`, `siege`.
- Jaringan: `t50`, `dhcpig`. WiFi: `mdk3`. VoIP: `inviteflood`, `rtpflood`.

Default Hermes: **tidak menjalankan** fase ini kecuali diminta eksplisit dan
dikonfirmasi ada dalam rules of engagement.

---

## 15. Forensics & Incident Response (pendukung/defensif)

- Imaging: `guymager`, `dc3dd`, `dcfldd`, `ewfacquire`.
- Analisis disk: `autopsy` + Sleuth Kit (`mmls`, `fls`, `icat`, `fsstat`).
- Carving/recovery: `foremost`, `scalpel`, `photorec`, `testdisk`, `binwalk`.
- Malware/IOC: `yara`, `chkrootkit`, `rkhunter`, `ssdeep`.
- Artefak: `regripper`, `bulk_extractor`, `pdfid`/`pdf-parser`.

---

## 16. Services & pelaporan

- Lab latihan: `dvwa-start`, `juice-shop-start`.
- Dokumentasi/laporan: `dradis-start`, `faraday-start`, `cherrytree`,
  `obsidian`, `pipal` (analisis password).
- Bukti visual: `eyewitness`, `witnessme`, `cutycapt` (screenshot massal).
- Scanner enterprise: `gvm-setup`/`gvm-start` (OpenVAS/Greenbone).

Akhiri setiap engagement dengan **rangkuman temuan + rekomendasi perbaikan**,
bukan sekadar daftar output tool.
