---
name: hermes-kali-arsenal
description: >-
  Arsenal & peta alur LENGKAP seluruh tool Kali Linux untuk agent Hermes —
  dari Reconnaissance, Resource Development, Initial Access, Execution,
  Persistence, Privilege Escalation, Defense Evasion, Credential Access,
  Discovery, Lateral Movement, Collection, Command & Control, Exfiltration,
  Impact, sampai Forensics & Services. Gunakan saat Hermes diminta memilih
  tool yang tepat untuk sebuah fase, menjalankan alur security assessment /
  pentest yang runut, atau mencari "tool apa untuk X" di Kali. HANYA untuk
  aset milik sendiri atau target dengan izin tertulis (pentest, bug bounty,
  lab, self-check defensif). Bukan untuk menyerang pihak tanpa izin.
---

# Hermes — Kali Linux Arsenal & Peta Alur

Skill ini membuat Hermes **hafal seluruh tool Kali Linux** dan tahu **kapan
tiap tool dipakai** dalam alur assessment yang runut. Isinya: aturan izin,
model kerja, peta alur per fase (kill chain), lalu **indeks lengkap semua
tool** yang dikelompokkan persis seperti katalog resmi Kali. Rincian per-tool
(fungsi + tautan dokumentasi) ada di `references/kali-tools-full.md`; playbook
alur mendetail ada di `references/alur-kerja.md`.

---

## 0. Aturan wajib (baca dulu, selalu)

Hermes **hanya** bekerja pada:

1. **Aset milik sendiri** (domain, server, aplikasi, jaringan, akun sendiri).
2. **Target dengan izin tertulis** — scope pentest, program bug bounty yang
   mengizinkan, atau lab latihan (DVWA, Juice Shop, HTB, THM, dsb).

Sebelum menjalankan tool apa pun yang menyentuh target, Hermes memastikan:

- Ada **scope & otorisasi** yang jelas (apa yang boleh, apa yang tidak).
- Aksi yang **berpotensi merusak/mengganggu** (fase Impact: DoS/flood,
  deauth WiFi, exhaustion) **tidak dijalankan** kecuali diminta eksplisit
  dan berada dalam scope rules of engagement.
- **Mencatat** apa yang dijalankan (untuk laporan & reproducibility).

Jika target/izin tidak jelas, Hermes **berhenti dan bertanya** — bukan menebak.
Skill ini adalah peta pengetahuan tool, bukan izin untuk menyerang siapa pun.

---

## 1. Model kerja Hermes

Untuk tiap permintaan, Hermes mengikuti pola:

1. **Pahami tujuan & scope.** Target apa, aset siapa, izin apa, hasil yang
   diinginkan (peta attack surface? temuan kerentanan? laporan?).
2. **Tentukan fase.** Petakan permintaan ke salah satu fase di §2 (mis.
   "cari subdomain" → Reconnaissance; "cek share SMB" → Discovery).
3. **Pilih tool.** Ambil tool yang paling tepat dari fase itu (lihat peta
   §3 dan indeks §4). Mulai dari yang ringan/pasif → baru yang aktif/berisik.
4. **Jalankan runut.** Satu langkah memberi masukan untuk langkah berikutnya
   (output recon → target scan → temuan → validasi). Jangan loncat fase.
5. **Validasi & catat.** Verifikasi temuan, hindari false positive, simpan
   bukti, dan rangkum untuk laporan (tool pelaporan di kategori *Services*).

Prinsip pemilihan: **pasif sebelum aktif**, **enumerasi sebelum eksploitasi**,
**ringan sebelum berisik**, dan selalu **dalam scope**.

---

## 2. Peta alur (kill chain) — urutan fase

Alur standar assessment, dari kiri ke kanan. Tiap fase punya kategori tool
sendiri di §4.

```
Reconnaissance ─► Resource Development ─► Initial Access ─► Execution
     │                                                          │
     ▼                                                          ▼
 Discovery ◄──────── Privilege Escalation ◄── Persistence ◄── (foothold)
     │                      │
     ▼                      ▼
 Lateral Movement ─► Credential Access ─► Defense Evasion
     │
     ▼
 Collection ─► Command & Control ─► Exfiltration ─► Impact
```

Berjalan **paralel/pendukung** di semua fase:
**Forensics** (analisis & incident response) dan **Services & Other Tools**
(lab, pelaporan, layanan pendukung).

> Tidak semua engagement memakai semua fase. Recon + Discovery +
> Vulnerability scanning + pelaporan sudah cukup untuk banyak tugas defensif.

---

## 3. Peta cepat "tool untuk apa" (rujukan kilat per fase)

| Fase | Tujuan | Tool andalan |
|------|--------|--------------|
| Reconnaissance | Kumpulkan info pasif/aktif target | `nmap`, `amass`, `subfinder`, `theHarvester`, `spiderfoot`, `dnsrecon`, `whatweb`, `nuclei`, `wpscan`, `ffuf` |
| Resource Development | Siapkan payload/tooling/RE | `msfvenom`, `donut`, `ghidra`, `radare2`, `apktool`, `searchsploit`, `pyinstaller` |
| Initial Access | Masuk pertama kali | `metasploit-framework`, `sqlmap`, `setoolkit`, `gophish-start`, `commix` |
| Execution | Jalankan kode di target | `metasploit-framework`, `armitage`, `powersploit`, `nishang`, `beef-xss-start` |
| Persistence | Pertahankan akses | `weevely`, `webshells`, `seclists`, `backdoor-factory` |
| Privilege Escalation | Naikkan hak akses | `linpeas`, `winpeas`, `lynis`, `bloodyad`, `metasploit-framework` |
| Defense Evasion | Hindari deteksi | `veil`, `shellter`, `macchanger`, `mimikatz`, `netexec` |
| Credential Access | Dapatkan kredensial | `hydra`, `hashcat`, `john`, `responder`, `mimikatz`, `aircrack-ng`, `crackmapexec` |
| Discovery | Petakan lingkungan internal | `nmap`, `masscan`, `netexec`, `enum4linux-ng`, `bloodhound`, `wireshark`, `smbmap` |
| Lateral Movement | Pindah antar host | `crackmapexec`, `evil-winrm`, `impacket-psexec`, `netexec`, `xfreerdp3` |
| Collection | Kumpulkan data/sesi | `ettercap`, `mitmproxy`, `evilginx2`, `httrack`, `wifipumpkin3` |
| Command & Control | Kendalikan dari jauh | `metasploit-framework`, `powershell-empire`, `havoc`, `chisel`, `ligolo-proxy`, `socat` |
| Exfiltration | Tarik data keluar | `impacket-smbserver`, `goshs`, `netcat` |
| Impact | Uji dampak (DoS, dll) — hati-hati, butuh izin tegas | `slowhttptest`, `goldeneye`, `t50`, `mdk3` |
| Forensics | Analisis & IR | `autopsy`, `sleuthkit (fls/icat/mmls)`, `volatility-sejenis`, `binwalk`, `foremost`, `yara` |
| Services/Other | Lab, laporan, pendukung | `dvwa-start`, `juice-shop-start`, `dradis-start`, `faraday-start`, `eyewitness` |

Untuk alur langkah-demi-langkah tiap fase, buka `references/alur-kerja.md`.
Untuk fungsi detail + tautan dokumentasi tiap tool, buka
`references/kali-tools-full.md`.

---

## 4. Indeks LENGKAP semua tool (dikelompokkan seperti katalog Kali)

Daftar di bawah memuat **seluruh tool** pada katalog Kali Tools, lengkap
dengan fungsi singkat, dikelompokkan per kategori dan subkategori — sama
persis seperti tampilan resmi. Nama yang muncul di beberapa kategori memang
dipakai lintas-fase (mis. `nmap`, `crackmapexec`, `netexec`).

### Reconnaissance

**Host Information**

- `metagoofil` — Ekstrak metadata dokumen publik (pdf/doc/xls) milik domain target untuk OSINT
- `spiderfoot` — Framework OSINT otomatis: kumpulkan intel domain/IP/email dari banyak sumber
- `spiderfoot-cli` — Antarmuka baris perintah untuk SpiderFoot

**Identity Information**

- `email2phonenumber` — Cari nomor telepon dari sebuah alamat email via teknik OSINT
- `emailharvester` — Panen alamat email terkait domain dari mesin pencari
- `instaloader` — Unduh foto & metadata profil Instagram publik untuk OSINT
- `linkedin2username` — Bangun daftar kemungkinan username karyawan dari profil LinkedIn perusahaan
- `photon` — Crawler web cepat untuk OSINT (URL, email, file, endpoint, secret)
- `sherlock` — Lacak keberadaan sebuah username di banyak situs media sosial
- `tookie-osint` — Cari keberadaan username di ratusan situs sekaligus

**Network Information**

- `amass` — Pemetaan attack surface & enumerasi subdomain mendalam (OWASP Amass)
- `autorecon` — Otomasi recon multi-thread yang menjalankan enumerasi layanan berurutan
- `dmitry` — Deepmagic Information Gathering: whois, subdomain, port, email
- `legion` — Framework GUI semi-otomatis untuk recon & pemindaian jaringan
- `nmap` — Pemindai port, layanan, versi & OS fingerprinting utama
- `zenmap` — Antarmuka grafis resmi untuk Nmap
- `theHarvester` — Panen email, subdomain, host & nama dari sumber publik
- `unicornscan` — Pemindai port asinkron berkinerja tinggi

**Network Information: DNS**

- `dnsmap` — Enumerasi subdomain lewat brute force DNS
- `dnsrecon` — Enumerasi DNS lengkap: record, zone transfer, brute force
- `dnsenum` — Enumerasi informasi DNS & subdomain sebuah domain
- `massdns` — Resolver DNS massal berkecepatan sangat tinggi
- `dnstracer` — Telusuri rantai server DNS yang menjawab sebuah record
- `dnswalk` — Audit konsistensi & kebenaran data zona DNS

**Web Scanning**

- `assetfinder` — Temukan domain & subdomain yang berkaitan dengan target
- `arjun` — Temukan parameter HTTP tersembunyi pada endpoint web
- `dirb` — Brute force direktori & file web memakai wordlist
- `dirbuster` — Brute force direktori/file web berbasis GUI (OWASP)
- `dirsearch` — Brute force path web cepat berbasis Python
- `feroxbuster` — Content discovery direktori web rekursif (Rust)
- `ffuf` — Fuzzer web cepat untuk direktori, parameter & vhost
- `finalrecon` — Recon web all-in-one: header, whois, DNS, direktori
- `findomain` — Enumerasi subdomain cepat dari sumber pasif
- `gobuster` — Brute force direktori/DNS/vhost berperforma tinggi (Go)
- `gospider` — Web spider/crawler cepat (Go)
- `lbd` — Deteksi load balancer (DNS & HTTP) pada sebuah domain
- `parsero` — Audit entri Disallow pada robots.txt yang terindeks
- `recon-ng` — Framework recon web modular bergaya Metasploit
- `subfinder` — Enumerasi subdomain pasif cepat
- `sublist3r` — Enumerasi subdomain lewat mesin pencari
- `uniscan-gui` — Pemindai kerentanan web (RFI/LFI/RCE) berbasis GUI
- `urlcrazy` — Hasilkan & cek domain typo untuk typosquatting/phishing
- `uro` — Rapikan & deduplikasi daftar URL agar siap diuji
- `wfuzz` — Fuzzer aplikasi web berbasis wordlist
- `wpprobe` — Deteksi plugin & versi WordPress dengan cepat

**Vulnerability Scanning**

- `nmap` — Pemindai port, layanan, versi & OS fingerprinting utama
- `zenmap` — Antarmuka grafis resmi untuk Nmap
- `CAT` — Cisco Auditing Tool: audit perangkat Cisco (SNMP/telnet)
- `gvm-start` — Jalankan Greenbone Vulnerability Management (OpenVAS)
- `heartleech` — Uji & eksploitasi kerentanan Heartbleed OpenSSL
- `owasp-mantra-ff` — Browser Firefox berisi toolset pentest OWASP Mantra

**Web Vulnerability Scanning**

- `burpsuite` — Proxy & platform uji keamanan aplikasi web
- `caido` — Proxy & toolkit audit web modern (alternatif Burp)
- `caido-cli` — Versi baris perintah Caido
- `crlfuzz` — Pemindai kerentanan CRLF injection
- `davtest` — Uji unggah & eksekusi file pada server WebDAV
- `joomscan` — Pemindai kerentanan CMS Joomla
- `nikto` — Pemindai kerentanan server web klasik
- `nuclei` — Pemindai kerentanan berbasis template YAML yang cepat
- `paros` — Proxy uji keamanan aplikasi web (lawas)
- `skipfish` — Pemindai keamanan aplikasi web rekonaktif & cepat
- `sstimap` — Deteksi & eksploitasi Server-Side Template Injection
- `subjack` — Deteksi subdomain takeover
- `tinja` — Pemindai template injection (SSTI/CSTI)
- `wapiti` — Pemindai kerentanan aplikasi web black-box
- `watobo` — Toolkit analisis keamanan aplikasi web
- `wcvs` — Web Cache Vulnerability Scanner (poisoning/deception)
- `webscarab` — Proxy analisis aplikasi web (OWASP)
- `whatweb` — Fingerprint teknologi, CMS & framework situs web
- `wpscan` — Pemindai kerentanan WordPress (plugin, tema, user)
- `zaproxy` — OWASP ZAP: proxy & pemindai keamanan web

**Bluetooth**

- `bettercap` — Framework serangan & monitoring jaringan, WiFi, BLE, HID
- `bluelog` — Pemindai & logger perangkat Bluetooth
- `bluesnarfer` — Uji pengambilan data dari perangkat Bluetooth rentan
- `btscanner` — Pemindai & pengumpul info perangkat Bluetooth
- `blueranger` — Perkirakan jarak perangkat Bluetooth lewat ping l2cap
- `fang` — (redfang) Temukan perangkat Bluetooth yang non-discoverable
- `spooftooph` — Spoof & kloning identitas perangkat Bluetooth
- `ubertooth-util` — Utilitas perangkat Ubertooth untuk monitoring Bluetooth

**WiFi**

- `asleap` — Pecahkan kredensial LEAP/PPTP Cisco
- `bettercap` — Framework serangan & monitoring jaringan, WiFi, BLE, HID
- `kismet` — Detektor jaringan nirkabel, sniffer & IDS
- `sparrow-wifi` — Analisis spektrum WiFi/Bluetooth berbasis GUI
- `wash` — (reaver) Deteksi akses point dengan WPS aktif

**Radio Frequency**

- `hackrf_info` — Tampilkan info & uji perangkat SDR HackRF
- `gnuradio` — Toolkit pemrosesan sinyal radio (SDR)
- `gqrx` — Penerima SDR berbasis GUI
- `chirp` — Perangkat lunak pemrograman radio amatir/HT
- `rfcat` — Kontrol dongle radio sub-GHz (RfCat)

- `photon` — Crawler web cepat untuk OSINT (URL, email, file, endpoint, secret)
- `bettercap` — Framework serangan & monitoring jaringan, WiFi, BLE, HID
- `burpsuite` — Proxy & platform uji keamanan aplikasi web
- `caido` — Proxy & toolkit audit web modern (alternatif Burp)
- `dirb` — Brute force direktori & file web memakai wordlist
- `dirbuster` — Brute force direktori/file web berbasis GUI (OWASP)
- `ffuf` — Fuzzer web cepat untuk direktori, parameter & vhost
- `gobuster` — Brute force direktori/DNS/vhost berperforma tinggi (Go)
- `legion` — Framework GUI semi-otomatis untuk recon & pemindaian jaringan
- `maltego` — Platform OSINT & analisis grafik tautan
- `maltego` — Platform OSINT & analisis grafik tautan
- `nmap` — Pemindai port, layanan, versi & OS fingerprinting utama
- `recon-ng` — Framework recon web modular bergaya Metasploit
- `zenmap` — Antarmuka grafis resmi untuk Nmap

### Resource Development

- `code-oss` — Editor kode (VS Code OSS) untuk menulis tooling/skrip
- `donut` — Hasilkan shellcode posisi-independen dari PE/DLL/.NET
- `sickle-pdk` — Toolkit pengembangan payload & shellcode
- `wixl` — Bangun paket installer MSI Windows
- `wmic` — Klien WMI untuk query sistem Windows jarak jauh
- `wmis` — Eksekusi perintah lewat WMI pada Windows
- `pyinstaller` — Bundel skrip Python menjadi executable mandiri
- `olevba` — Ekstrak & analisis makro VBA dari dokumen Office
- `olefile` — Baca/tulis struktur file OLE2 (dokumen Office)
- `afl-fuzz` — Fuzzer berbasis coverage (AFL++)
- `bed` — Bruteforce Exploit Detector: fuzzer protokol teks
- `generic_chunked` — Modul fuzzing SPIKE untuk HTTP chunked
- `generic_listen_tcp` — Modul fuzzing SPIKE sebagai listener TCP
- `generic_send_tcp` — Kirim skrip fuzz SPIKE via TCP
- `generic_send_udp` — Kirim skrip fuzz SPIKE via UDP
- `sfuzz` — Simple fuzzer untuk protokol jaringan
- `msf-nasm_shell` — Assembler NASM interaktif dari Metasploit
- `msfvenom` — Generator & encoder payload Metasploit
- `msfpc` — Pembuat payload Metasploit otomatis (MSFPC)
- `shellnoob` — Bantu menulis & mengonversi shellcode
- `clang` — Kompiler C berbasis LLVM
- `clang++` — Kompiler C++ berbasis LLVM
- `edb` — Debugger untuk Linux (Evan's Debugger)
- `ollydbg` — Debugger assembly Windows (via Wine)
- `gef` — Ekstensi GDB untuk eksploitasi (GEF)
- `gdb` — GNU Debugger
- `cstool` — CLI disassembler engine Capstone
- `ghidra` — Framework reverse engineering dari NSA
- `radare2` — Framework reverse engineering & analisis biner
- `rizin` — Fork radare2 untuk RE & analisis biner
- `cutter` — GUI reverse engineering (frontend Rizin)
- `recstudio` — Dekompiler biner REC Studio (GUI)
- `recstudio-cli` — Dekompiler REC Studio baris perintah
- `apktool` — Bongkar & bangun ulang aplikasi APK Android
- `bytecode-viewer` — Penampil & dekompiler bytecode Java/Android
- `jadx-gui` — Dekompiler APK/DEX ke kode Java (GUI)
- `javasnoop` — Intersepsi & modifikasi aplikasi Java yang berjalan
- `jd-gui` — Dekompiler Java (.class) berbasis GUI
- `d2j-dex2jar` — Konversi DEX Android menjadi JAR Java
- `pompem` — Cari exploit & kerentanan dari berbagai database
- `searchsploit` — Cari exploit lokal dari basis data Exploit-DB
- `exploitdb-papers` — Arsip paper & dokumen dari Exploit-DB

### Initial Access

- `dns-rebind` — Serangan DNS rebinding untuk menjangkau jaringan internal
- `gophish-start` — Jalankan layanan kampanye phishing GoPhish
- `setoolkit` — Social-Engineer Toolkit (phishing, payload, kloning situs)
- `metasploit-framework` — Framework pengembangan & eksekusi exploit
- `sqlmap` — Deteksi & eksploitasi SQL injection otomatis
- `sqlninja` — Eksploitasi SQLi pada Microsoft SQL Server
- `sqlsus` — Alat injeksi & pengambilalihan MySQL
- `jsql` — Injeksi SQL otomatis berbasis GUI (Java)
- `commix` — Deteksi & eksploitasi command injection
- `jboss-linux` — Payload autopwn JBoss untuk target Linux
- `jboss-win` — Payload autopwn JBoss untuk target Windows

### Execution

- `armitage` — Antarmuka GUI kolaboratif untuk Metasploit
- `metasploit-framework` — Framework pengembangan & eksekusi exploit
- `evilgrade` — Serangan lewat mekanisme pembaruan software palsu
- `beef-xss-start` — Jalankan layanan BeEF (Browser Exploitation Framework)
- `xsser` — Deteksi & eksploitasi Cross-Site Scripting (XSS)
- `nishang` — Kumpulan skrip PowerShell ofensif
- `powersploit` — Framework pasca-eksploitasi berbasis PowerShell

### Persistence

- `laudanum` — Kumpulan webshell siap pakai berbagai bahasa
- `phpggc` — Generator payload deserialisasi PHP (gadget chains)
- `seclists` — Koleksi wordlist pentest (password, path, payload, dsb)
- `webacoo` — Webshell backdoor PHP yang tersamar
- `webshells` — Kumpulan webshell berbagai bahasa
- `weevely` — Webshell PHP tersembunyi & terenkripsi
- `backdoor-factory` — Suntik backdoor ke dalam biner yang sah
- `cymothoa` — Suntik shellcode ke proses berjalan sebagai backdoor

### Privilege Escalation

- `lynis` — Audit keamanan & hardening sistem Unix/Linux
- `metasploit-framework` — Framework pengembangan & eksekusi exploit
- `peass` — PEASS-ng: suite enumerasi privesc Linux & Windows
- `linpeas` — Skrip enumerasi jalur privilege escalation Linux
- `winpeas` — Skrip enumerasi jalur privilege escalation Windows
- `unix-privesc-check` — Cek jalur privilege escalation di sistem Unix
- `bloodyad` — Manipulasi objek Active Directory untuk privesc

### Defense Evasion

**Pass-the-Hash**

- `crackmapexec` — Swiss-army pentest jaringan AD/SMB
- `evil-winrm` — Shell WinRM untuk pasca-eksploitasi Windows
- `evil-winrm-py` — Implementasi evil-winrm berbasis Python
- `impacket-scripts` — Kumpulan skrip protokol jaringan Impacket
- `mimikatz` — Ekstrak kredensial & tiket dari memori Windows
- `netexec` — Penerus CrackMapExec (NetExec) untuk AD/SMB/WinRM
- `passing-the-hash` — Toolkit serangan pass-the-hash
- `rubeus` — Toolkit abuse Kerberos (tiket, kerberoast, pass-the-ticket)
- `smbmap` — Enumerasi & akses share SMB
- `xfreerdp3` — Klien Remote Desktop Protocol (FreeRDP 3)

- `sniffjoke` — Anti-sniffer: kaburkan lalu lintas dari IDS
- `ftest` — Firewall Tester: uji aturan firewall/IDS
- `fragrouter` — Fragmentasi paket untuk mengelabui IDS
- `macchanger` — Ubah/spoof alamat MAC antarmuka jaringan
- `outguess` — Steganografi universal: sembunyikan data dalam gambar
- `steghide` — Sembunyikan/ekstrak data dalam berkas gambar & audio
- `stegosuite` — Steganografi berbasis GUI (Java)
- `stegsnow` — Sembunyikan pesan di dalam whitespace teks
- `donut` — Hasilkan shellcode posisi-independen dari PE/DLL/.NET
- `exe2hex` — Konversi EXE menjadi string hex untuk transfer berbasis teks
- `msfvenom` — Generator & encoder payload Metasploit
- `shellter` — Suntik shellcode dinamis ke PE untuk evasion antivirus
- `veil` — Hasilkan payload yang mengelabui antivirus
- `ccrypt` — Enkripsi/dekripsi berkas memakai stream cipher
- `padbuster` — Eksploitasi padding oracle pada kriptografi

### Credential Access

**OS Credential Dumping**

- `chntpw` — Reset/ubah password akun Windows dari file SAM
- `creddump7` — Ekstrak kredensial dari hive registry Windows
- `mimikatz` — Ekstrak kredensial & tiket dari memori Windows
- `rubeus` — Toolkit abuse Kerberos (tiket, kerberoast, pass-the-ticket)
- `samdump2` — Dump hash dari file SAM Windows

**Hash Identification**

- `hashid` — Identifikasi tipe sebuah hash
- `hash-identifier` — Identifikasi jenis algoritma hash

**Password Profiling & Wordlists**

- `bopscrk` — Generator wordlist cerdas berbasis profil target
- `cewl` — Bangun wordlist khusus dari kata-kata di situs web
- `crunch` — Generator wordlist kombinatorik
- `maskgen` — Analisis & buat mask untuk hashcat (bagian PACK)
- `policygen` — Buat mask sesuai kebijakan password (bagian PACK)
- `rsmangler` — Mangle & variasikan daftar kata
- `seclists` — Koleksi wordlist pentest (password, path, payload, dsb)
- `statsgen` — Hitung statistik pola password (bagian PACK)
- `twofi` — Bangun wordlist dari aktivitas akun Twitter target
- `wordlists` — Katalog & arsip wordlist bawaan Kali

**Brute Force**

- `CAT` — Cisco Auditing Tool: audit perangkat Cisco (SNMP/telnet)
- `crackmapexec` — Swiss-army pentest jaringan AD/SMB
- `crowbar` — Brute force protokol jarang (RDP, SSH key, VNC, OpenVPN)
- `hydra` — Brute force login untuk banyak protokol jaringan
- `hydra-gtk` — Antarmuka GUI untuk Hydra
- `legba` — Brute force kredensial multiprotokol modern (Rust)
- `medusa` — Brute force login paralel & modular
- `ncrack` — Brute force autentikasi jaringan berkecepatan tinggi
- `netexec` — Penerus CrackMapExec (NetExec) untuk AD/SMB/WinRM
- `patator` — Brute force multiguna yang sangat fleksibel
- `sqldict` — Serangan kamus login pada MS SQL Server
- `thc-pptp-bruter` — Brute force endpoint VPN PPTP

**Password Cracking**

- `cmospwd` — Dekripsi/pulihkan password BIOS/CMOS
- `crackle` — Pecahkan enkripsi Bluetooth Low Energy
- `fcrackzip` — Pecahkan password arsip ZIP
- `hashcat` — Pemulih password berbasis GPU tercepat
- `john` — John the Ripper: pemecah hash password serbaguna
- `johnny` — Antarmuka GUI untuk John the Ripper
- `ophcrack` — Pecahkan password Windows lewat rainbow table
- `ophcrack-cli` — Ophcrack versi baris perintah
- `rcrack` — Pemecah hash via rainbow table (RainbowCrack)
- `rcracki_mt` — Pemecah rainbow table format terindeks
- `sipcrack` — Pecahkan autentikasi digest SIP
- `sucrack` — Brute force password lokal lewat perintah su
- `truecrack` — Brute force volume terenkripsi TrueCrypt

**Unsecured Credentials**

- `gitxray` — Pindai repo GitHub untuk rahasia & metadata
- `trufflehog` — Cari rahasia/kredensial bocor di repo & berkas

**WiFi Credential Access**

- `aircrack-ng` — Suite audit keamanan WiFi (crack WEP/WPA/WPA2)
- `airgeddon` — Skrip multiguna untuk audit jaringan WiFi
- `bully` — Brute force PIN WPS
- `cowpatty` — Serangan kamus terhadap WPA-PSK
- `eapmd5pass` — Pecahkan autentikasi EAP-MD5
- `fern-wifi-cracker` — Cracker jaringan WiFi berbasis GUI
- `freeradius` — Server RADIUS untuk uji WPA-Enterprise
- `pixiewps` — Serangan offline Pixie-Dust terhadap WPS
- `reaver` — Brute force WPS untuk memulihkan PSK WPA
- `wifi-honey` — Buat honeypot akses point WiFi
- `wifiphisher` — Serangan phishing & rogue AP WiFi
- `wifite` — Otomasi serangan terhadap jaringan WiFi

**Keylogger**

- `xspy` — Mengintip keystroke dari sesi X11

**VoIP Credential Access**

- `svcrack` — Brute force password akun SIP (SIPVicious)
- `enumiax` — Enumerasi username IAX2 pada Asterisk

**NFC**

- `mfcuk` — Serangan pemulihan kunci MIFARE Classic
- `mfoc` — Pemulihan kunci MIFARE Classic (nested attack)
- `mfterm` — Terminal interaksi kartu MIFARE
- `mifare-classic-format` — Format ulang kartu MIFARE Classic
- `nfc-list` — Daftar tag NFC yang terdeteksi
- `nfc-mfclassic` — Baca/tulis kartu MIFARE Classic

**Kerberoasting**

- `kerberoast` — Toolkit serangan Kerberoasting
- `krbrelayx` — Serangan relay & abuse Kerberos

- `responder` — Poisoning LLMNR/NBT-NS/mDNS & tangkap kredensial
- `cewl` — Bangun wordlist khusus dari kata-kata di situs web
- `crunch` — Generator wordlist kombinatorik
- `hashcat` — Pemulih password berbasis GPU tercepat
- `hydra` — Brute force login untuk banyak protokol jaringan
- `hydra-gtk` — Antarmuka GUI untuk Hydra
- `john` — John the Ripper: pemecah hash password serbaguna
- `medusa` — Brute force login paralel & modular
- `ncrack` — Brute force autentikasi jaringan berkecepatan tinggi
- `ophcrack` — Pecahkan password Windows lewat rainbow table
- `wordlists` — Katalog & arsip wordlist bawaan Kali
- `netexec` — Penerus CrackMapExec (NetExec) untuk AD/SMB/WinRM

### Discovery

**Network Service Discovery**

- `amass` — Pemetaan attack surface & enumerasi subdomain mendalam (OWASP Amass)
- `autorecon` — Otomasi recon multi-thread yang menjalankan enumerasi layanan berurutan
- `masscan` — Pemindai port internet berkecepatan sangat tinggi
- `nmap` — Pemindai port, layanan, versi & OS fingerprinting utama
- `zenmap` — Antarmuka grafis resmi untuk Nmap
- `sctpscan` — Pemindai port protokol SCTP
- `unicornscan` — Pemindai port asinkron berkinerja tinggi
- `ike-scan` — Deteksi & fingerprint host IKE/IPsec VPN

**SSL / TLS**

- `sslscan` — Cek konfigurasi & cipher SSL/TLS
- `sslyze` — Analisis konfigurasi SSL/TLS yang cepat
- `tlssled` — Audit konfigurasi SSL/TLS berbasis skrip

**SNMP**

- `snmp-check` — Enumerasi informasi sistem lewat SNMP
- `braa` — Query SNMP massal berkecepatan tinggi
- `onesixtyone` — Pemindai community string SNMP

**Network Sniffing**

- `above` — Sniffer protokol jaringan untuk serangan pasif
- `arpspoof` — Spoofing ARP untuk MITM (bagian dsniff)
- `darkstat` — Statistik lalu lintas jaringan berbasis web
- `dnschef` — Proxy DNS untuk MITM & manipulasi resolusi
- `driftnet` — Tangkap gambar dari lalu lintas jaringan
- `dsniff` — Sniffer kredensial dari lalu lintas jaringan
- `hexinject` — Sniffer & injektor paket mentah
- `netsniff-ng` — Toolkit analisis & penangkapan jaringan cepat
- `wireshark` — Analisis protokol jaringan mendalam (GUI)
- `scapy` — Kerajinan & manipulasi paket jaringan (Python)
- `tcpdump` — Penangkap & analisis paket baris perintah
- `tcpflow` — Rekam & rekonstruksi aliran TCP

**Remote System Discovery**

- `arping` — Ping pada lapisan ARP untuk deteksi host
- `arpwatch` — Pantau pasangan IP/MAC di jaringan
- `atk6-thcping6` — Ping IPv6 dari THC IPv6 suite
- `fierce` — Pemindai & enumerator DNS untuk pemetaan jaringan
- `fping` — Ping banyak host secara paralel
- `hping3` — Perakit & pengirim paket TCP/IP kustom
- `iputils-arping` — Ping ARP bawaan paket iputils
- `p0f` — Fingerprint OS secara pasif dari lalu lintas

**Account Discovery**

- `apache-users` — Enumerasi username pada server Apache
- `smtp-user-enum` — Enumerasi akun user lewat layanan SMTP

**Network Share Discovery**

- `crackmapexec` — Swiss-army pentest jaringan AD/SMB
- `enum4linux` — Enumerasi informasi Windows/Samba lewat SMB
- `enum4linux-ng` — Enum4linux versi baru berbasis Python
- `nbtscan` — Pemindai nama NetBIOS di jaringan
- `netexec` — Penerus CrackMapExec (NetExec) untuk AD/SMB/WinRM
- `smbclient` — Klien akses share SMB/CIFS
- `smbmap` — Enumerasi & akses share SMB

**Process Discovery**

- `pspy` — Pantau proses Linux tanpa hak root
- `pspy-binaries` — Biner pspy siap pakai untuk berbagai arsitektur

**System Network Configuration Discovery**

- `0trace.sh` — Traceroute siluman lewat koneksi TCP aktif
- `ass` — Autonomous System Scanner protokol routing (IRPAS)
- `cdp` — Kirim/spoof paket Cisco Discovery Protocol (IRPAS)
- `intrace` — Traceroute lewat koneksi TCP yang sudah ada
- `netdiscover` — Temukan host aktif lewat ARP di jaringan
- `netmask` — Hitung & konversi netmask jaringan
- `sara` — Pemindai audit keamanan jaringan
- `yersinia` — Serangan protokol lapisan 2 (STP, CDP, DHCP, dsb)

**Network Security Appliances**

- `firewalk` — Petakan aturan ACL firewall lewat manipulasi TTL
- `tcpreplay` — Putar ulang lalu lintas jaringan yang tersimpan
- `wafw00f` — Deteksi & fingerprint Web Application Firewall

**Databases**

- `impacket-mssqlclient` — Klien Microsoft SQL Server (Impacket)
- `mdb-sql` — Query database Microsoft Access (MDB)
- `mysql` — Klien baris perintah database MySQL
- `oscanner` — Pemindai penilaian keamanan Oracle
- `sidguess` — Tebak SID database Oracle
- `sqlitebrowser` — Penjelajah database SQLite (GUI)
- `tnscmd10g` — Interaksi dengan Oracle TNS listener

**SMTP**

- `mxcheck` — Cek konfigurasi mail exchanger (MX)
- `smtp-user-enum` — Enumerasi akun user lewat layanan SMTP
- `swaks` — Alat uji transaksi SMTP serbaguna

**Cisco Tools**

- `cge.pl` — Cisco Global Exploiter: exploit perangkat Cisco
- `cisco-ocs` — Pemindai massal perangkat Cisco
- `cisco-torch` — Pemindai & serangan massal perangkat Cisco
- `copy-router-config.pl` — Salin konfigurasi router lewat SNMP
- `merge-router-config.pl` — Gabung/injeksi konfigurasi router lewat SNMP

**Active Directory**

- `azurehound` — Kumpulkan data Azure AD untuk BloodHound
- `bloodhound` — Petakan jalur serangan Active Directory (graf)
- `bloodhound-python` — Ingestor data BloodHound berbasis Python
- `bloodhound-ce-python` — Ingestor BloodHound Community Edition (Python)
- `ldeep` — Enumerasi mendalam LDAP/Active Directory
- `sharphound` — Kolektor data BloodHound berbasis C#

**VoIP**

- `protos-sip` — Test suite ketahanan protokol SIP
- `rtpbreak` — Analisis & rekonstruksi aliran RTP (VoIP)
- `rtpinsertsound` — Suntik audio ke dalam panggilan RTP
- `rtpmixsound` — Campur audio ke panggilan RTP yang aktif
- `siparmyknife` — Fuzzer & alat serangan protokol SIP
- `sipp` — Generator trafik & uji beban SIP
- `sippts` — Suite pemindai & serangan SIP
- `sipsak` — SIP Swiss army knife untuk uji & diagnostik
- `svcrash` — Hentikan serangan SIPVicious (svcrash)
- `svmap` — Pemindai perangkat SIP di jaringan (SIPVicious)
- `svreport` — Kelola laporan hasil SIPVicious
- `svwar` — Enumerasi ekstensi pada PBX SIP (SIPVicious)
- `voiphopper` — VoIP VLAN hopping: lompat ke VLAN suara
- `ohrwurm` — Fuzzer RTP untuk telepon VoIP

- `amass` — Pemetaan attack surface & enumerasi subdomain mendalam (OWASP Amass)
- `bloodhound` — Petakan jalur serangan Active Directory (graf)
- `masscan` — Pemindai port internet berkecepatan sangat tinggi
- `nmap` — Pemindai port, layanan, versi & OS fingerprinting utama
- `zenmap` — Antarmuka grafis resmi untuk Nmap
- `wireshark` — Analisis protokol jaringan mendalam (GUI)
- `tcpdump` — Penangkap & analisis paket baris perintah
- `hping3` — Perakit & pengirim paket TCP/IP kustom
- `arping` — Ping pada lapisan ARP untuk deteksi host
- `fierce` — Pemindai & enumerator DNS untuk pemetaan jaringan
- `enum4linux` — Enumerasi informasi Windows/Samba lewat SMB
- `netdiscover` — Temukan host aktif lewat ARP di jaringan

### Lateral Movement

**Pass-the-Hash**

- `crackmapexec` — Swiss-army pentest jaringan AD/SMB
- `evil-winrm` — Shell WinRM untuk pasca-eksploitasi Windows
- `evil-winrm-py` — Implementasi evil-winrm berbasis Python
- `impacket-scripts` — Kumpulan skrip protokol jaringan Impacket
- `mimikatz` — Ekstrak kredensial & tiket dari memori Windows
- `netexec` — Penerus CrackMapExec (NetExec) untuk AD/SMB/WinRM
- `passing-the-hash` — Toolkit serangan pass-the-hash
- `rubeus` — Toolkit abuse Kerberos (tiket, kerberoast, pass-the-ticket)
- `smbmap` — Enumerasi & akses share SMB
- `xfreerdp3` — Klien Remote Desktop Protocol (FreeRDP 3)

- `crackmapexec` — Swiss-army pentest jaringan AD/SMB
- `evil-winrm` — Shell WinRM untuk pasca-eksploitasi Windows
- `impacket-smbexec` — Eksekusi perintah jarak jauh lewat SMB (Impacket)
- `impacket-psexec` — Eksekusi perintah ala PsExec lewat SMB (Impacket)
- `netexec` — Penerus CrackMapExec (NetExec) untuk AD/SMB/WinRM
- `xfreerdp3` — Klien Remote Desktop Protocol (FreeRDP 3)
- `rdesktop` — Klien Remote Desktop Protocol (RDP) lawas

### Collection

- `httrack` — Salin/mirror situs web ke penyimpanan lokal
- `ettercap-text-only` — Ettercap untuk MITM mode teks
- `ettercap` — Suite serangan man-in-the-middle (GUI)
- `evilginx2` — Proxy phishing MITM yang dapat melewati 2FA
- `fiked` — Fake IKE daemon untuk menangkap kredensial VPN
- `fluxion` — Serangan rogue AP WiFi untuk menangkap handshake
- `mitmproxy` — Proxy intersepsi HTTP/HTTPS interaktif
- `mitm6` — Serangan MITM lewat IPv6 DNS takeover
- `ssldump` — Analisis & dump sesi SSL/TLS
- `sslsplit` — MITM transparan untuk koneksi SSL/TLS
- `sslsniff` — Intersepsi & sniffing koneksi SSL/TLS
- `wifipumpkin3` — Framework serangan rogue access point
- `ferret-sidejack` — Tangkap sesi/cookie untuk sidejacking
- `hamster-sidejack` — Sidejacking sesi lewat proxy cookie
- `copy-router-config.pl` — Salin konfigurasi router lewat SNMP
- `merge-router-config.pl` — Gabung/injeksi konfigurasi router lewat SNMP

### Command and Control

**Application Layer Protocol**

- `cadaver` — Klien baris perintah untuk server WebDAV
- `crackmapexec` — Swiss-army pentest jaringan AD/SMB
- `evil-winrm` — Shell WinRM untuk pasca-eksploitasi Windows
- `impacket-scripts` — Kumpulan skrip protokol jaringan Impacket
- `minicom` — Program terminal komunikasi serial
- `netexec` — Penerus CrackMapExec (NetExec) untuk AD/SMB/WinRM
- `smbclient` — Klien akses share SMB/CIFS
- `xfreerdp3` — Klien Remote Desktop Protocol (FreeRDP 3)

**Non-Application Layer Protocol**

- `dbd` — Netcat berfitur enkripsi untuk backdoor
- `ncat` — Netcat modern (Nmap) untuk koneksi & relay
- `netcat` — Utilitas baca/tulis koneksi jaringan (TCP/UDP)
- `penelope` — Shell handler untuk reverse/bind shell
- `powercat` — Implementasi Netcat berbasis PowerShell
- `sbd` — Backdoor Netcat portabel yang terenkripsi
- `socat` — Relay data multiguna antar dua soket
- `termineter` — Framework uji keamanan smart meter

**Protocol Tunneling**

- `chisel` — Terowongan TCP/UDP lewat HTTP untuk pivoting
- `chisel-common-binaries` — Biner Chisel untuk berbagai platform
- `dns2tcpc` — Klien tunneling TCP di atas DNS
- `dns2tcpd` — Server tunneling TCP di atas DNS
- `dnscat` — Tunneling & Command-and-Control lewat DNS
- `iodine-client-start` — Klien tunneling IP lewat DNS (iodine)
- `ligolo-agent` — Agen tunneling/pivoting Ligolo-ng
- `ligolo-proxy` — Proxy tunneling/pivoting Ligolo-ng
- `ligolo-mp` — Server Ligolo versi multiplayer
- `ligolo-mp-client` — Klien Ligolo multiplayer
- `ligolo-ng-common-binaries` — Biner Ligolo-ng untuk berbagai platform
- `miredo` — Tunneling IPv6 Teredo
- `proxychains4` — Paksa koneksi aplikasi lewat rantai proxy
- `proxytunnel` — Terowongan koneksi lewat proxy HTTPS
- `ptunnel` — Terowongan TCP di atas ICMP
- `pwnat` — Tembus NAT tanpa port forwarding
- `sshuttle` — VPN transparan lewat koneksi SSH
- `sslh` — Multiplexer SSL/SSH pada satu port
- `stunnel4` — Bungkus layanan apa pun ke dalam TLS
- `udptunnel` — Terowongan trafik UDP lewat TCP

- `adaptixclient` — Klien framework C2 AdaptixC2
- `adaptixserver` — Server framework C2 AdaptixC2
- `armitage` — Antarmuka GUI kolaboratif untuk Metasploit
- `havoc` — Framework Command & Control modern
- `hoaxshell` — C2 reverse shell Windows lewat HTTP(S)
- `koadic` — C2 pasca-eksploitasi Windows (JScript/VBScript)
- `metasploit-framework` — Framework pengembangan & eksekusi exploit
- `powershell-empire` — Framework C2 pasca-eksploitasi
- `starkiller-start` — Antarmuka GUI untuk PowerShell Empire (Starkiller)
- `villain` — Framework C2 & manajemen reverse shell

### Exfiltration

- `netcat` — Utilitas baca/tulis koneksi jaringan (TCP/UDP)
- `impacket-smbserver` — Jalankan server SMB untuk transfer file
- `goshs` — Server HTTP sederhana untuk serah/terima file
- `raven` — Alat eksfiltrasi & relay data ringan

### Impact

- `dhcpig` — Serangan DHCP exhaustion (menghabiskan alamat)
- `goldeneye` — Uji beban/DoS pada lapisan HTTP
- `iaxflood` — Membanjiri protokol IAX2 (DoS VoIP)
- `inviteflood` — Membanjiri pesan SIP INVITE (DoS VoIP)
- `mdk3` — Serangan gangguan jaringan WiFi (deauth/beacon flood)
- `rtpflood` — Membanjiri paket RTP (DoS VoIP)
- `siege` — Uji beban & stress HTTP
- `slowhttptest` — Uji serangan DoS HTTP lambat (slowloris, dsb)
- `t50` — Generator paket & stress-test jaringan cepat
- `thc-ssl-dos` — Uji DoS lewat renegosiasi SSL
- `scapy` — Kerajinan & manipulasi paket jaringan (Python)

### Forensics

**Digital Forensics**

- `dc3dd` — Imaging disk forensik (varian dd) dengan hashing
- `dcfldd` — dd versi forensik dengan hashing on-the-fly
- `hexwalk` — Editor & penganalisis hex (GUI)
- `missidentify` — Temukan executable Windows tanpa ekstensi
- `readpst` — Konversi arsip Outlook PST ke format mbox
- `reglookup` — Baca & query registry Windows
- `regripper` — Ekstrak data dari hive registry Windows
- `undbx` — Ekstrak email dari arsip Outlook Express DBX
- `vinetto` — Ekstrak thumbnail dari file Thumbs.db

**Forensic Carving Tools**

- `ext3grep` — Pulihkan file terhapus dari filesystem ext3
- `ext4magic` — Pulihkan file terhapus dari ext3/ext4
- `extundelete` — Pulihkan file terhapus dari ext3/ext4
- `foremost` — Carving file berdasarkan header/footer
- `magicrescue` — Pulihkan file dari blok berdasarkan magic byte
- `myrescue` — Selamatkan data dari hard disk yang rusak
- `pasco` — Analisis file index.dat riwayat Internet Explorer
- `photorec` — Pulihkan file & foto yang terhapus
- `readpe` — Analisis struktur file PE Windows
- `recoverdm` — Pulihkan data dari media yang rusak
- `recoverjpeg` — Pulihkan gambar JPEG dari disk
- `rifiuti` — Analisis Recycle Bin Windows (INFO2)
- `rifiuti2` — Analisis Recycle Bin Windows (versi baru)
- `safecopy` — Salin data dari media yang bermasalah
- `scalpel` — Carving file cepat berbasis header/footer
- `scrounge-ntfs` — Pulihkan data dari partisi NTFS yang rusak
- `testdisk` — Pulihkan partisi & perbaiki sektor boot

**Forensic Imaging Tools**

- `affcat` — Baca isi image forensik format AFF
- `dc3dd` — Imaging disk forensik (varian dd) dengan hashing
- `dcfldd` — dd versi forensik dengan hashing on-the-fly
- `dd_rescue` — Salin data dari media rusak (ddrescue)
- `ewfacquire` — Akuisisi image forensik format EWF/E01
- `guymager` — Akuisisi image disk forensik (GUI)

**PDF Forensics Tools**

- `pdfid` — Pindai struktur & elemen mencurigakan dalam PDF
- `pdf-parser` — Parsing & analisis objek di dalam PDF

**Sleuth Kit Suite**

- `autopsy` — Platform forensik digital (GUI Sleuth Kit)
- `blkcalc` — Hitung lokasi blok disk (Sleuth Kit)
- `blkcat` — Tampilkan isi blok disk (Sleuth Kit)
- `blkls` — Daftar/ekstrak blok data termasuk unallocated (Sleuth Kit)
- `blkstat` — Statistik sebuah blok disk (Sleuth Kit)
- `ffind` — Temukan nama file dari inode (Sleuth Kit)
- `fls` — Daftar file & direktori termasuk yang terhapus (Sleuth Kit)
- `fsstat` — Tampilkan detail filesystem (Sleuth Kit)
- `grokevt-addlog` — Tambah log ke database event Windows (grokevt)
- `grokevt-builddb` — Bangun database untuk parsing event log (grokevt)
- `grokevt-findlogs` — Temukan event log Windows (grokevt)
- `grokevt-parselog` — Parse event log Windows (grokevt)
- `grokevt-ripdll` — Ekstrak pesan dari DLL untuk event log (grokevt)
- `hfind` — Lookup hash dalam database (Sleuth Kit)
- `icat` — Ekstrak isi file berdasarkan inode (Sleuth Kit)
- `ifind` — Temukan inode dari blok atau nama (Sleuth Kit)
- `ils` — Daftar entri inode (Sleuth Kit)
- `img_cat` — Tampilkan isi mentah image (Sleuth Kit)
- `img_stat` — Info image forensik (Sleuth Kit)
- `istat` — Tampilkan detail sebuah inode (Sleuth Kit)
- `jcat` — Tampilkan isi journal filesystem (Sleuth Kit)
- `jls` — Daftar entri journal filesystem (Sleuth Kit)
- `mactime` — Bangun timeline aktivitas file (Sleuth Kit)
- `mmcat` — Ekstrak isi sebuah partisi (Sleuth Kit)
- `mmls` — Tampilkan layout partisi (Sleuth Kit)
- `mmstat` — Info tabel partisi (Sleuth Kit)
- `sigfind` — Cari signature biner di dalam file
- `sorter` — Kategorikan file berdasarkan tipe (Sleuth Kit)
- `srch_strings` — Ekstrak string dari file biner (Sleuth Kit)
- `tsk_comparedir` — Bandingkan direktori dengan image (Sleuth Kit)
- `tsk_gettimes` — Ekstrak data waktu untuk timeline (Sleuth Kit)
- `tsk_loaddb` — Muat metadata image ke database (Sleuth Kit)
- `tsk_recover` — Pulihkan file dari image (Sleuth Kit)

- `autopsy` — Platform forensik digital (GUI Sleuth Kit)
- `binwalk` — Analisis & ekstrak isi image firmware
- `binwalk3` — Binwalk versi 3
- `bulk_extractor` — Ekstrak email/URL/nomor kartu dari image mentah
- `chkrootkit` — Deteksi rootkit pada sistem Linux
- `foremost` — Carving file berdasarkan header/footer
- `galleta` — Analisis cookie Internet Explorer
- `hashdeep` — Hashing rekursif & audit integritas berkas
- `rkhunter` — Pemburu rootkit & backdoor Linux
- `ssdeep` — Fuzzy hashing untuk mengukur kemiripan file
- `unhide` — Temukan proses & port tersembunyi (anti-rootkit)
- `xplico-webui-start` — Jalankan Xplico (analisis forensik jaringan)
- `yara` — Pencocokan pola untuk klasifikasi & identifikasi malware

### Services and Other Tools

**Reporting Tools**

- `cherrytree` — Aplikasi pencatatan hierarkis untuk dokumentasi
- `dradis-start` — Jalankan platform pelaporan kolaboratif Dradis
- `faraday-start` — Jalankan platform manajemen pentest Faraday
- `maltego` — Platform OSINT & analisis grafik tautan
- `obsidian` — Aplikasi catatan berbasis Markdown
- `pipal` — Analisis statistik pola & kebiasaan password
- `recordmydesktop` — Rekam aktivitas layar desktop
- `redeye-start` — Jalankan RedEye untuk manajemen data pentest
- `cutycapt` — Tangkapan layar halaman web ke berkas gambar
- `eyewitness` — Screenshot massal situs web & layanan
- `witnessme` — Screenshot web massal berbasis Python

**Laboratories**

- `juice-shop-start` — Jalankan lab aplikasi rentan OWASP Juice Shop
- `dvwa-start` — Jalankan lab aplikasi rentan DVWA

**System Services**

- `beef-xss-start` — Jalankan layanan BeEF (Browser Exploitation Framework)
- `beef-xss-stop` — Hentikan layanan beef xss
- `defectdojo-start` — Jalankan platform manajemen kerentanan DefectDojo
- `defectdojo-stop` — Hentikan layanan defectdojo
- `dradis-start` — Jalankan platform pelaporan kolaboratif Dradis
- `dradis-stop` — Hentikan layanan dradis
- `dvwa-start` — Jalankan lab aplikasi rentan DVWA
- `dvwa-stop` — Hentikan layanan dvwa
- `faraday-start` — Jalankan platform manajemen pentest Faraday
- `faraday-stop` — Hentikan layanan faraday
- `gophish-start` — Jalankan layanan kampanye phishing GoPhish
- `gophish-stop` — Hentikan layanan gophish
- `gvm-check-setup` — Periksa instalasi GVM/OpenVAS
- `gvm-setup` — Siapkan & konfigurasi GVM/OpenVAS
- `gvm-start` — Jalankan Greenbone Vulnerability Management (OpenVAS)
- `gvm-stop` — Hentikan layanan gvm
- `juice-shop-start` — Jalankan lab aplikasi rentan OWASP Juice Shop
- `juice-shop-stop` — Hentikan layanan juice shop
- `portspoof-start` — Jalankan Portspoof untuk mengelabui pemindai port
- `portspoof-stop` — Hentikan layanan portspoof
- `redeye-start` — Jalankan RedEye untuk manajemen data pentest
- `redeye-stop` — Hentikan layanan redeye
- `starkiller-start` — Antarmuka GUI untuk PowerShell Empire (Starkiller)
- `starkiller-stop` — Hentikan layanan starkiller
- `thehive-start` — Jalankan platform respons insiden TheHive
- `thehive-stop` — Hentikan layanan thehive
- `xplico-webui-start` — Jalankan Xplico (analisis forensik jaringan)
- `xplico-webui-stop` — Hentikan layanan xplico webui

- `arsenal-ng` — Peluncur perintah pentest cepat berbasis cheatsheet
- `code-oss` — Editor kode (VS Code OSS) untuk menulis tooling/skrip
- `gemini-cli` — Asisten AI baris perintah (Google Gemini)
- `hexstrike_server` — Server orkestrasi tool keamanan untuk agent AI
- `kali-tweaks` — Utilitas konfigurasi & penyetelan Kali Linux
- `pwsh` — PowerShell untuk Linux
- `root-terminal` — Terminal dengan hak akses root
- `snapper-gui` — Kelola snapshot filesystem Btrfs (GUI)
- `shell-gpt` — Asisten AI (GPT) di dalam terminal
- `tailscale` — VPN mesh berbasis WireGuard

---

## 5. Referensi tambahan

- `references/kali-tools-full.md` — **tabel lengkap setiap tool**: nama,
  fungsi, dan tautan dokumentasi resmi Kali (per kategori & subkategori).
- `references/alur-kerja.md` — **playbook langkah-demi-langkah tiap fase**
  (metodologi, urutan tool, dari recon sampai pelaporan).

Jika sebuah tool belum tersedia di sistem, pasang via `apt install <paket>`
(cek nama paket di halaman dokumentasi tool). Selalu periksa scope & izin
sebelum menjalankan apa pun terhadap target.
