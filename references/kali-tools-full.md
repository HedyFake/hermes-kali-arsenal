# Arsenal Lengkap Kali Linux — Referensi Hermes

> Setiap tool: nama, fungsi singkat, dan tautan dokumentasi resmi Kali.
> Sumber data: halaman resmi kali.org/tools (katalog publik). Gunakan hanya untuk aset milik sendiri atau target berizin tertulis.


## Reconnaissance


### Host Information

| Tool | Fungsi | Dok |
|------|--------|-----|
| `metagoofil` | Ekstrak metadata dokumen publik (pdf/doc/xls) milik domain target untuk OSINT | [↗](https://www.kali.org/tools/metagoofil/#metagoofil-1) |
| `spiderfoot` | Framework OSINT otomatis: kumpulkan intel domain/IP/email dari banyak sumber | [↗](https://www.kali.org/tools/spiderfoot/#spiderfoot-1) |
| `spiderfoot-cli` | Antarmuka baris perintah untuk SpiderFoot | [↗](https://www.kali.org/tools/spiderfoot/#spiderfoot-cli) |


### Identity Information

| Tool | Fungsi | Dok |
|------|--------|-----|
| `email2phonenumber` | Cari nomor telepon dari sebuah alamat email via teknik OSINT | [↗](https://www.kali.org/tools/email2phonenumber/#email2phonenumber-1) |
| `emailharvester` | Panen alamat email terkait domain dari mesin pencari | [↗](https://www.kali.org/tools/emailharvester/#emailharvester-1) |
| `instaloader` | Unduh foto & metadata profil Instagram publik untuk OSINT | [↗](https://www.kali.org/tools/instaloader/#instaloader-1) |
| `linkedin2username` | Bangun daftar kemungkinan username karyawan dari profil LinkedIn perusahaan | [↗](https://www.kali.org/tools/linkedin2username/#linkedin2username-1) |
| `photon` | Crawler web cepat untuk OSINT (URL, email, file, endpoint, secret) | [↗](https://www.kali.org/tools/photon/#photon-1) |
| `sherlock` | Lacak keberadaan sebuah username di banyak situs media sosial | [↗](https://www.kali.org/tools/sherlock/#sherlock-1) |
| `tookie-osint` | Cari keberadaan username di ratusan situs sekaligus | [↗](https://www.kali.org/tools/tookie-osint/#tookie-osint-1) |


### Network Information

| Tool | Fungsi | Dok |
|------|--------|-----|
| `amass` | Pemetaan attack surface & enumerasi subdomain mendalam (OWASP Amass) | [↗](https://www.kali.org/tools/amass/#amass-1) |
| `autorecon` | Otomasi recon multi-thread yang menjalankan enumerasi layanan berurutan | [↗](https://www.kali.org/tools/autorecon/#autorecon-1) |
| `dmitry` | Deepmagic Information Gathering: whois, subdomain, port, email | [↗](https://www.kali.org/tools/dmitry/#dmitry-1) |
| `legion` | Framework GUI semi-otomatis untuk recon & pemindaian jaringan | [↗](https://www.kali.org/tools/legion/#legion-1) |
| `nmap` | Pemindai port, layanan, versi & OS fingerprinting utama | [↗](https://www.kali.org/tools/nmap/#nmap-1) |
| `zenmap` | Antarmuka grafis resmi untuk Nmap | [↗](https://www.kali.org/tools/nmap/#zenmap-1) |
| `theHarvester` | Panen email, subdomain, host & nama dari sumber publik | [↗](https://www.kali.org/tools/theharvester/#theharvester-1) |
| `unicornscan` | Pemindai port asinkron berkinerja tinggi | [↗](https://www.kali.org/tools/unicornscan/#unicornscan-1) |


### Network Information: DNS

| Tool | Fungsi | Dok |
|------|--------|-----|
| `dnsmap` | Enumerasi subdomain lewat brute force DNS | [↗](https://www.kali.org/tools/dnsmap/#dnsmap-1) |
| `dnsrecon` | Enumerasi DNS lengkap: record, zone transfer, brute force | [↗](https://www.kali.org/tools/dnsrecon/#dnsrecon-1) |
| `dnsenum` | Enumerasi informasi DNS & subdomain sebuah domain | [↗](https://www.kali.org/tools/dnsenum/#dnsenum-1) |
| `massdns` | Resolver DNS massal berkecepatan sangat tinggi | [↗](https://www.kali.org/tools/massdns/#massdns-1) |
| `dnstracer` | Telusuri rantai server DNS yang menjawab sebuah record | [↗](https://www.kali.org/tools/dnstracer/#dnstracer-1) |
| `dnswalk` | Audit konsistensi & kebenaran data zona DNS | [↗](https://www.kali.org/tools/dnswalk/#dnswalk-1) |


### Web Scanning

| Tool | Fungsi | Dok |
|------|--------|-----|
| `assetfinder` | Temukan domain & subdomain yang berkaitan dengan target | [↗](https://www.kali.org/tools/assetfinder/#assetfinder-1) |
| `arjun` | Temukan parameter HTTP tersembunyi pada endpoint web | [↗](https://www.kali.org/tools/arjun/#arjun-1) |
| `dirb` | Brute force direktori & file web memakai wordlist | [↗](https://www.kali.org/tools/dirb/#dirb-1) |
| `dirbuster` | Brute force direktori/file web berbasis GUI (OWASP) | [↗](https://www.kali.org/tools/dirbuster/#dirbuster-1) |
| `dirsearch` | Brute force path web cepat berbasis Python | [↗](https://www.kali.org/tools/dirsearch/#dirsearch-1) |
| `feroxbuster` | Content discovery direktori web rekursif (Rust) | [↗](https://www.kali.org/tools/feroxbuster/#feroxbuster-1) |
| `ffuf` | Fuzzer web cepat untuk direktori, parameter & vhost | [↗](https://www.kali.org/tools/ffuf/#ffuf-1) |
| `finalrecon` | Recon web all-in-one: header, whois, DNS, direktori | [↗](https://www.kali.org/tools/finalrecon/#finalrecon-1) |
| `findomain` | Enumerasi subdomain cepat dari sumber pasif | [↗](https://www.kali.org/tools/findomain/#findomain-1) |
| `gobuster` | Brute force direktori/DNS/vhost berperforma tinggi (Go) | [↗](https://www.kali.org/tools/gobuster/#gobuster-1) |
| `gospider` | Web spider/crawler cepat (Go) | [↗](https://www.kali.org/tools/gospider/#gospider-1) |
| `lbd` | Deteksi load balancer (DNS & HTTP) pada sebuah domain | [↗](https://www.kali.org/tools/lbd/#lbd-1) |
| `parsero` | Audit entri Disallow pada robots.txt yang terindeks | [↗](https://www.kali.org/tools/parsero/#parsero-1) |
| `recon-ng` | Framework recon web modular bergaya Metasploit | [↗](https://www.kali.org/tools/recon-ng/#recon-ng-1) |
| `subfinder` | Enumerasi subdomain pasif cepat | [↗](https://www.kali.org/tools/subfinder/#subfinder-1) |
| `sublist3r` | Enumerasi subdomain lewat mesin pencari | [↗](https://www.kali.org/tools/sublist3r/#sublist3r-1) |
| `uniscan-gui` | Pemindai kerentanan web (RFI/LFI/RCE) berbasis GUI | [↗](https://www.kali.org/tools/uniscan/#uniscan-gui) |
| `urlcrazy` | Hasilkan & cek domain typo untuk typosquatting/phishing | [↗](https://www.kali.org/tools/urlcrazy/#urlcrazy-1) |
| `uro` | Rapikan & deduplikasi daftar URL agar siap diuji | [↗](https://www.kali.org/tools/uro/#uro-1) |
| `wfuzz` | Fuzzer aplikasi web berbasis wordlist | [↗](https://www.kali.org/tools/wfuzz/#wfuzz-1) |
| `wpprobe` | Deteksi plugin & versi WordPress dengan cepat | [↗](https://www.kali.org/tools/wpprobe/#wpprobe-1) |


### Vulnerability Scanning

| Tool | Fungsi | Dok |
|------|--------|-----|
| `nmap` | Pemindai port, layanan, versi & OS fingerprinting utama | [↗](https://www.kali.org/tools/nmap/#nmap-1) |
| `zenmap` | Antarmuka grafis resmi untuk Nmap | [↗](https://www.kali.org/tools/nmap/#zenmap-1) |
| `CAT` | Cisco Auditing Tool: audit perangkat Cisco (SNMP/telnet) | [↗](https://www.kali.org/tools/cisco-auditing-tool/#cat) |
| `gvm-start` | Jalankan Greenbone Vulnerability Management (OpenVAS) | [↗](https://www.kali.org/tools/gvm/#gvm-start) |
| `heartleech` | Uji & eksploitasi kerentanan Heartbleed OpenSSL | [↗](https://www.kali.org/tools/heartleech/#heartleech-1) |
| `owasp-mantra-ff` | Browser Firefox berisi toolset pentest OWASP Mantra | [↗](https://www.kali.org/tools/owasp-mantra-ff/#owasp-mantra-ff-1) |


### Web Vulnerability Scanning

| Tool | Fungsi | Dok |
|------|--------|-----|
| `burpsuite` | Proxy & platform uji keamanan aplikasi web | [↗](https://www.kali.org/tools/burpsuite/#burpsuite-1) |
| `caido` | Proxy & toolkit audit web modern (alternatif Burp) | [↗](https://www.kali.org/tools/caido/#caido-1) |
| `caido-cli` | Versi baris perintah Caido | [↗](https://www.kali.org/tools/caido-cli/#caido-cli-1) |
| `crlfuzz` | Pemindai kerentanan CRLF injection | [↗](https://www.kali.org/tools/crlfuzz/#crlfuzz-1) |
| `davtest` | Uji unggah & eksekusi file pada server WebDAV | [↗](https://www.kali.org/tools/davtest/#davtest-1) |
| `joomscan` | Pemindai kerentanan CMS Joomla | [↗](https://www.kali.org/tools/joomscan/#joomscan-1) |
| `nikto` | Pemindai kerentanan server web klasik | [↗](https://www.kali.org/tools/nikto/#nikto-1) |
| `nuclei` | Pemindai kerentanan berbasis template YAML yang cepat | [↗](https://www.kali.org/tools/nuclei/#nuclei-1) |
| `paros` | Proxy uji keamanan aplikasi web (lawas) | [↗](https://www.kali.org/tools/paros/#paros-1) |
| `skipfish` | Pemindai keamanan aplikasi web rekonaktif & cepat | [↗](https://www.kali.org/tools/skipfish/#skipfish-1) |
| `sstimap` | Deteksi & eksploitasi Server-Side Template Injection | [↗](https://www.kali.org/tools/sstimap/#sstimap-1) |
| `subjack` | Deteksi subdomain takeover | [↗](https://www.kali.org/tools/subjack/#subjack-1) |
| `tinja` | Pemindai template injection (SSTI/CSTI) | [↗](https://www.kali.org/tools/tinja/#tinja-1) |
| `wapiti` | Pemindai kerentanan aplikasi web black-box | [↗](https://www.kali.org/tools/wapiti/#wapiti-1) |
| `watobo` | Toolkit analisis keamanan aplikasi web | [↗](https://www.kali.org/tools/watobo/#watobo-1) |
| `wcvs` | Web Cache Vulnerability Scanner (poisoning/deception) | [↗](https://www.kali.org/tools/web-cache-vulnerability-scanner/#wcvs) |
| `webscarab` | Proxy analisis aplikasi web (OWASP) | [↗](https://www.kali.org/tools/webscarab/#webscarab-1) |
| `whatweb` | Fingerprint teknologi, CMS & framework situs web | [↗](https://www.kali.org/tools/whatweb/#whatweb-1) |
| `wpscan` | Pemindai kerentanan WordPress (plugin, tema, user) | [↗](https://www.kali.org/tools/wpscan/#wpscan-1) |
| `zaproxy` | OWASP ZAP: proxy & pemindai keamanan web | [↗](https://www.kali.org/tools/zaproxy/#zaproxy-1) |


### Bluetooth

| Tool | Fungsi | Dok |
|------|--------|-----|
| `bettercap` | Framework serangan & monitoring jaringan, WiFi, BLE, HID | [↗](https://www.kali.org/tools/bettercap/#bettercap-1) |
| `bluelog` | Pemindai & logger perangkat Bluetooth | [↗](https://www.kali.org/tools/bluelog/#bluelog-1) |
| `bluesnarfer` | Uji pengambilan data dari perangkat Bluetooth rentan | [↗](https://www.kali.org/tools/bluesnarfer/#bluesnarfer-1) |
| `btscanner` | Pemindai & pengumpul info perangkat Bluetooth | [↗](https://www.kali.org/tools/btscanner/#btscanner-1) |
| `blueranger` | Perkirakan jarak perangkat Bluetooth lewat ping l2cap | [↗](https://www.kali.org/tools/blueranger/#blueranger-1) |
| `fang` | (redfang) Temukan perangkat Bluetooth yang non-discoverable | [↗](https://www.kali.org/tools/redfang/#fang) |
| `spooftooph` | Spoof & kloning identitas perangkat Bluetooth | [↗](https://www.kali.org/tools/spooftooph/#spooftooph-1) |
| `ubertooth-util` | Utilitas perangkat Ubertooth untuk monitoring Bluetooth | [↗](https://www.kali.org/tools/ubertooth/#ubertooth-util) |


### WiFi

| Tool | Fungsi | Dok |
|------|--------|-----|
| `asleap` | Pecahkan kredensial LEAP/PPTP Cisco | [↗](https://www.kali.org/tools/asleap/#asleap-1) |
| `bettercap` | Framework serangan & monitoring jaringan, WiFi, BLE, HID | [↗](https://www.kali.org/tools/bettercap/#bettercap-1) |
| `kismet` | Detektor jaringan nirkabel, sniffer & IDS | [↗](https://www.kali.org/tools/kismet/#kismet-1) |
| `sparrow-wifi` | Analisis spektrum WiFi/Bluetooth berbasis GUI | [↗](https://www.kali.org/tools/sparrow-wifi/#sparrow-wifi-1) |
| `wash` | (reaver) Deteksi akses point dengan WPS aktif | [↗](https://www.kali.org/tools/reaver/#wash) |


### Radio Frequency

| Tool | Fungsi | Dok |
|------|--------|-----|
| `hackrf_info` | Tampilkan info & uji perangkat SDR HackRF | [↗](https://www.kali.org/tools/hackrf/#hackrf_info) |
| `gnuradio` | Toolkit pemrosesan sinyal radio (SDR) | [↗](https://www.kali.org/tools/gnuradio/#gnuradio) |
| `gqrx` | Penerima SDR berbasis GUI | [↗](https://www.kali.org/tools/gqrx-sdr/#gqrx) |
| `chirp` | Perangkat lunak pemrograman radio amatir/HT | [↗](https://www.kali.org/tools/chirp/#chirp) |
| `rfcat` | Kontrol dongle radio sub-GHz (RfCat) | [↗](https://www.kali.org/tools/rfcat/#rfcat-1) |

| Tool | Fungsi | Dok |
|------|--------|-----|
| `photon` | Crawler web cepat untuk OSINT (URL, email, file, endpoint, secret) | [↗](https://www.kali.org/tools/photon/#photon-1) |
| `bettercap` | Framework serangan & monitoring jaringan, WiFi, BLE, HID | [↗](https://www.kali.org/tools/bettercap/#bettercap-1) |
| `burpsuite` | Proxy & platform uji keamanan aplikasi web | [↗](https://www.kali.org/tools/burpsuite/#burpsuite-1) |
| `caido` | Proxy & toolkit audit web modern (alternatif Burp) | [↗](https://www.kali.org/tools/caido/#caido-1) |
| `dirb` | Brute force direktori & file web memakai wordlist | [↗](https://www.kali.org/tools/dirb/#dirb-1) |
| `dirbuster` | Brute force direktori/file web berbasis GUI (OWASP) | [↗](https://www.kali.org/tools/dirbuster/#dirbuster-1) |
| `ffuf` | Fuzzer web cepat untuk direktori, parameter & vhost | [↗](https://www.kali.org/tools/ffuf/#ffuf-1) |
| `gobuster` | Brute force direktori/DNS/vhost berperforma tinggi (Go) | [↗](https://www.kali.org/tools/gobuster/#gobuster-1) |
| `legion` | Framework GUI semi-otomatis untuk recon & pemindaian jaringan | [↗](https://www.kali.org/tools/legion/#legion-1) |
| `maltego` | Platform OSINT & analisis grafik tautan | [↗](https://www.kali.org/tools/maltego/#maltego-1) |
| `maltego` | Platform OSINT & analisis grafik tautan | [↗](https://www.kali.org/tools/maltego/#maltego-1) |
| `nmap` | Pemindai port, layanan, versi & OS fingerprinting utama | [↗](https://www.kali.org/tools/nmap/#nmap-1) |
| `recon-ng` | Framework recon web modular bergaya Metasploit | [↗](https://www.kali.org/tools/recon-ng/#recon-ng-1) |
| `zenmap` | Antarmuka grafis resmi untuk Nmap | [↗](https://www.kali.org/tools/nmap/#zenmap-1) |


## Resource Development

| Tool | Fungsi | Dok |
|------|--------|-----|
| `code-oss` | Editor kode (VS Code OSS) untuk menulis tooling/skrip | [↗](https://www.kali.org/tools/code-oss/#code-oss-1) |
| `donut` | Hasilkan shellcode posisi-independen dari PE/DLL/.NET | [↗](https://www.kali.org/tools/donut-shellcode/#donut-1) |
| `sickle-pdk` | Toolkit pengembangan payload & shellcode | [↗](https://www.kali.org/tools/sickle-pdk/#sickle-pdk-1) |
| `wixl` | Bangun paket installer MSI Windows | [↗](https://www.kali.org/tools/msitools/#wixl-1) |
| `wmic` | Klien WMI untuk query sistem Windows jarak jauh | [↗](https://www.kali.org/tools/wmi/#wmic) |
| `wmis` | Eksekusi perintah lewat WMI pada Windows | [↗](https://www.kali.org/tools/wmi/#wmis) |
| `pyinstaller` | Bundel skrip Python menjadi executable mandiri | [↗](https://www.kali.org/tools/pyinstaller/#pyinstaller-1) |
| `olevba` | Ekstrak & analisis makro VBA dari dokumen Office | [↗](https://www.kali.org/tools/oletools/#olevba) |
| `olefile` | Baca/tulis struktur file OLE2 (dokumen Office) | [↗](https://www.kali.org/tools/oletools/#olefile) |
| `afl-fuzz` | Fuzzer berbasis coverage (AFL++) | [↗](https://www.kali.org/tools/aflplusplus/#afl-fuzz) |
| `bed` | Bruteforce Exploit Detector: fuzzer protokol teks | [↗](https://www.kali.org/tools/bed/#bed-1) |
| `generic_chunked` | Modul fuzzing SPIKE untuk HTTP chunked | [↗](https://www.kali.org/tools/spike/#generic_chunked) |
| `generic_listen_tcp` | Modul fuzzing SPIKE sebagai listener TCP | [↗](https://www.kali.org/tools/spike/#generic_listen_tcp) |
| `generic_send_tcp` | Kirim skrip fuzz SPIKE via TCP | [↗](https://www.kali.org/tools/spike/#generic_send_tcp) |
| `generic_send_udp` | Kirim skrip fuzz SPIKE via UDP | [↗](https://www.kali.org/tools/spike/#generic_send_udp) |
| `sfuzz` | Simple fuzzer untuk protokol jaringan | [↗](https://www.kali.org/tools/sfuzz/#sfuzz-1) |
| `msf-nasm_shell` | Assembler NASM interaktif dari Metasploit | [↗](https://www.kali.org/tools/metasploit-framework/#msf-nasm_shell) |
| `msfvenom` | Generator & encoder payload Metasploit | [↗](https://www.kali.org/tools/metasploit-framework/#msfvenom) |
| `msfpc` | Pembuat payload Metasploit otomatis (MSFPC) | [↗](https://www.kali.org/tools/msfpc/#msfpc-1) |
| `shellnoob` | Bantu menulis & mengonversi shellcode | [↗](https://www.kali.org/tools/shellnoob/#shellnoob-1) |
| `clang` | Kompiler C berbasis LLVM | [↗](https://www.kali.org/tools/llvm-defaults/#clang-1) |
| `clang++` | Kompiler C++ berbasis LLVM | [↗](https://www.kali.org/tools/llvm-defaults/#clang-2) |
| `edb` | Debugger untuk Linux (Evan's Debugger) | [↗](https://www.kali.org/tools/edb-debugger/#edb) |
| `ollydbg` | Debugger assembly Windows (via Wine) | [↗](https://www.kali.org/tools/ollydbg/#ollydbg-1) |
| `gef` | Ekstensi GDB untuk eksploitasi (GEF) | [↗](https://www.kali.org/tools/gef/#gef-1) |
| `gdb` | GNU Debugger | [↗](https://www.kali.org/tools/gdb/#gdb-1) |
| `cstool` | CLI disassembler engine Capstone | [↗](https://www.kali.org/tools/capstone/#cstool) |
| `ghidra` | Framework reverse engineering dari NSA | [↗](https://www.kali.org/tools/ghidra/#ghidra-1) |
| `radare2` | Framework reverse engineering & analisis biner | [↗](https://www.kali.org/tools/radare2/#radare2-1) |
| `rizin` | Fork radare2 untuk RE & analisis biner | [↗](https://www.kali.org/tools/rizin/#rizin-1) |
| `cutter` | GUI reverse engineering (frontend Rizin) | [↗](https://www.kali.org/tools/rizin-cutter/#cutter) |
| `recstudio` | Dekompiler biner REC Studio (GUI) | — |
| `recstudio-cli` | Dekompiler REC Studio baris perintah | — |
| `apktool` | Bongkar & bangun ulang aplikasi APK Android | [↗](https://www.kali.org/tools/apktool/#apktool-1) |
| `bytecode-viewer` | Penampil & dekompiler bytecode Java/Android | [↗](https://www.kali.org/tools/bytecode-viewer/#bytecode-viewer-1) |
| `jadx-gui` | Dekompiler APK/DEX ke kode Java (GUI) | [↗](https://www.kali.org/tools/jadx/#jadx-gui) |
| `javasnoop` | Intersepsi & modifikasi aplikasi Java yang berjalan | [↗](https://www.kali.org/tools/javasnoop/#javasnoop-1) |
| `jd-gui` | Dekompiler Java (.class) berbasis GUI | [↗](https://www.kali.org/tools/jd-gui/#jd-gui-1) |
| `d2j-dex2jar` | Konversi DEX Android menjadi JAR Java | [↗](https://www.kali.org/tools/dex2jar/#d2j-dex2jar) |
| `pompem` | Cari exploit & kerentanan dari berbagai database | [↗](https://www.kali.org/tools/pompem/#pompem-1) |
| `searchsploit` | Cari exploit lokal dari basis data Exploit-DB | [↗](https://www.kali.org/tools/exploitdb/#searchsploit) |
| `exploitdb-papers` | Arsip paper & dokumen dari Exploit-DB | [↗](https://www.kali.org/tools/exploitdb-papers/#exploitdb-papers-1) |


## Initial Access

| Tool | Fungsi | Dok |
|------|--------|-----|
| `dns-rebind` | Serangan DNS rebinding untuk menjangkau jaringan internal | [↗](https://www.kali.org/tools/rebind/#dns-rebind) |
| `gophish-start` | Jalankan layanan kampanye phishing GoPhish | [↗](https://www.kali.org/tools/gophish/#gophish-start) |
| `setoolkit` | Social-Engineer Toolkit (phishing, payload, kloning situs) | [↗](https://www.kali.org/tools/set/#setoolkit) |
| `metasploit-framework` | Framework pengembangan & eksekusi exploit | [↗](https://www.kali.org/tools/metasploit-framework/#metasploit-framework) |
| `sqlmap` | Deteksi & eksploitasi SQL injection otomatis | [↗](https://www.kali.org/tools/sqlmap/#sqlmap-1) |
| `sqlninja` | Eksploitasi SQLi pada Microsoft SQL Server | [↗](https://www.kali.org/tools/sqlninja/#sqlninja-1) |
| `sqlsus` | Alat injeksi & pengambilalihan MySQL | [↗](https://www.kali.org/tools/sqlsus/#sqlsus-1) |
| `jsql` | Injeksi SQL otomatis berbasis GUI (Java) | [↗](https://www.kali.org/tools/jsql/#jsql) |
| `commix` | Deteksi & eksploitasi command injection | [↗](https://www.kali.org/tools/commix/#commix-1) |
| `jboss-linux` | Payload autopwn JBoss untuk target Linux | [↗](https://www.kali.org/tools/jboss-autopwn/#jboss-linux) |
| `jboss-win` | Payload autopwn JBoss untuk target Windows | [↗](https://www.kali.org/tools/jboss-autopwn/#jboss-win) |


## Execution

| Tool | Fungsi | Dok |
|------|--------|-----|
| `armitage` | Antarmuka GUI kolaboratif untuk Metasploit | [↗](https://www.kali.org/tools/armitage/#armitage-1) |
| `metasploit-framework` | Framework pengembangan & eksekusi exploit | [↗](https://www.kali.org/tools/metasploit-framework/#metasploit-framework) |
| `evilgrade` | Serangan lewat mekanisme pembaruan software palsu | [↗](https://www.kali.org/tools/isr-evilgrade/#evilgrade) |
| `beef-xss-start` | Jalankan layanan BeEF (Browser Exploitation Framework) | [↗](https://www.kali.org/tools/beef-xss/#beef-xss-start) |
| `xsser` | Deteksi & eksploitasi Cross-Site Scripting (XSS) | [↗](https://www.kali.org/tools/xsser/#xsser-1) |
| `nishang` | Kumpulan skrip PowerShell ofensif | [↗](https://www.kali.org/tools/nishang/#nishang-1) |
| `powersploit` | Framework pasca-eksploitasi berbasis PowerShell | [↗](https://www.kali.org/tools/powersploit/#powersploit-1) |


## Persistence

| Tool | Fungsi | Dok |
|------|--------|-----|
| `laudanum` | Kumpulan webshell siap pakai berbagai bahasa | [↗](https://www.kali.org/tools/laudanum/#laudanum-1) |
| `phpggc` | Generator payload deserialisasi PHP (gadget chains) | [↗](https://www.kali.org/tools/phpggc/#phpggc-1) |
| `seclists` | Koleksi wordlist pentest (password, path, payload, dsb) | [↗](https://www.kali.org/tools/seclists/#seclists-1) |
| `webacoo` | Webshell backdoor PHP yang tersamar | [↗](https://www.kali.org/tools/webacoo/#webacoo-1) |
| `webshells` | Kumpulan webshell berbagai bahasa | [↗](https://www.kali.org/tools/webshells/#webshells-1) |
| `weevely` | Webshell PHP tersembunyi & terenkripsi | [↗](https://www.kali.org/tools/weevely/#weevely-1) |
| `backdoor-factory` | Suntik backdoor ke dalam biner yang sah | [↗](https://www.kali.org/tools/backdoor-factory/#backdoor-factory-1) |
| `cymothoa` | Suntik shellcode ke proses berjalan sebagai backdoor | [↗](https://www.kali.org/tools/cymothoa/#cymothoa-1) |


## Privilege Escalation

| Tool | Fungsi | Dok |
|------|--------|-----|
| `lynis` | Audit keamanan & hardening sistem Unix/Linux | [↗](https://www.kali.org/tools/lynis/#lynis-1) |
| `metasploit-framework` | Framework pengembangan & eksekusi exploit | [↗](https://www.kali.org/tools/metasploit-framework/#metasploit-framework) |
| `peass` | PEASS-ng: suite enumerasi privesc Linux & Windows | [↗](https://www.kali.org/tools/peass-ng/#peass-1) |
| `linpeas` | Skrip enumerasi jalur privilege escalation Linux | [↗](https://www.kali.org/tools/peass-ng/#linpeas) |
| `winpeas` | Skrip enumerasi jalur privilege escalation Windows | [↗](https://www.kali.org/tools/peass-ng/#winpeas) |
| `unix-privesc-check` | Cek jalur privilege escalation di sistem Unix | [↗](https://www.kali.org/tools/unix-privesc-check/#unix-privesc-check-1) |
| `bloodyad` | Manipulasi objek Active Directory untuk privesc | [↗](https://www.kali.org/tools/bloodyad/#bloodyad-1) |


## Defense Evasion


### Pass-the-Hash

| Tool | Fungsi | Dok |
|------|--------|-----|
| `crackmapexec` | Swiss-army pentest jaringan AD/SMB | [↗](https://www.kali.org/tools/crackmapexec/#crackmapexec-1) |
| `evil-winrm` | Shell WinRM untuk pasca-eksploitasi Windows | [↗](https://www.kali.org/tools/evil-winrm/#evil-winrm-1) |
| `evil-winrm-py` | Implementasi evil-winrm berbasis Python | [↗](https://www.kali.org/tools/evil-winrm-py/#evil-winrm-py-1) |
| `impacket-scripts` | Kumpulan skrip protokol jaringan Impacket | [↗](https://www.kali.org/tools/impacket-scripts/#impacket-scripts) |
| `mimikatz` | Ekstrak kredensial & tiket dari memori Windows | [↗](https://www.kali.org/tools/mimikatz/#mimikatz-1) |
| `netexec` | Penerus CrackMapExec (NetExec) untuk AD/SMB/WinRM | [↗](https://www.kali.org/tools/netexec/#netexec-1) |
| `passing-the-hash` | Toolkit serangan pass-the-hash | [↗](https://www.kali.org/tools/passing-the-hash/#passing-the-hash) |
| `rubeus` | Toolkit abuse Kerberos (tiket, kerberoast, pass-the-ticket) | [↗](https://www.kali.org/tools/rubeus/#rubeus-1) |
| `smbmap` | Enumerasi & akses share SMB | [↗](https://www.kali.org/tools/smbmap/#smbmap-1) |
| `xfreerdp3` | Klien Remote Desktop Protocol (FreeRDP 3) | [↗](https://www.kali.org/tools/freerdp3/#xfreerdp3) |

| Tool | Fungsi | Dok |
|------|--------|-----|
| `sniffjoke` | Anti-sniffer: kaburkan lalu lintas dari IDS | [↗](https://www.kali.org/tools/sniffjoke/#sniffjoke-1) |
| `ftest` | Firewall Tester: uji aturan firewall/IDS | [↗](https://www.kali.org/tools/ftester/#ftest) |
| `fragrouter` | Fragmentasi paket untuk mengelabui IDS | [↗](https://www.kali.org/tools/fragrouter/#fragrouter-1) |
| `macchanger` | Ubah/spoof alamat MAC antarmuka jaringan | [↗](https://www.kali.org/tools/macchanger/#macchanger-1) |
| `outguess` | Steganografi universal: sembunyikan data dalam gambar | [↗](https://www.kali.org/tools/outguess/#outguess-1) |
| `steghide` | Sembunyikan/ekstrak data dalam berkas gambar & audio | [↗](https://www.kali.org/tools/steghide/#steghide-1) |
| `stegosuite` | Steganografi berbasis GUI (Java) | [↗](https://www.kali.org/tools/stegosuite/#stegosuite-1) |
| `stegsnow` | Sembunyikan pesan di dalam whitespace teks | [↗](https://www.kali.org/tools/stegsnow/#stegsnow-1) |
| `donut` | Hasilkan shellcode posisi-independen dari PE/DLL/.NET | [↗](https://www.kali.org/tools/donut-shellcode/#donut-1) |
| `exe2hex` | Konversi EXE menjadi string hex untuk transfer berbasis teks | [↗](https://www.kali.org/tools/exe2hexbat/#exe2hex) |
| `msfvenom` | Generator & encoder payload Metasploit | [↗](https://www.kali.org/tools/metasploit-framework/#msfvenom) |
| `shellter` | Suntik shellcode dinamis ke PE untuk evasion antivirus | [↗](https://www.kali.org/tools/shellter/#shellter-1) |
| `veil` | Hasilkan payload yang mengelabui antivirus | [↗](https://www.kali.org/tools/veil/#veil-1) |
| `ccrypt` | Enkripsi/dekripsi berkas memakai stream cipher | [↗](https://www.kali.org/tools/ccrypt/#ccrypt-1) |
| `padbuster` | Eksploitasi padding oracle pada kriptografi | [↗](https://www.kali.org/tools/padbuster/#padbuster-1) |


## Credential Access


### OS Credential Dumping

| Tool | Fungsi | Dok |
|------|--------|-----|
| `chntpw` | Reset/ubah password akun Windows dari file SAM | [↗](https://www.kali.org/tools/chntpw/#chntpw-1) |
| `creddump7` | Ekstrak kredensial dari hive registry Windows | [↗](https://www.kali.org/tools/creddump7/#creddump7-1) |
| `mimikatz` | Ekstrak kredensial & tiket dari memori Windows | [↗](https://www.kali.org/tools/mimikatz/#mimikatz-1) |
| `rubeus` | Toolkit abuse Kerberos (tiket, kerberoast, pass-the-ticket) | [↗](https://www.kali.org/tools/rubeus/#rubeus-1) |
| `samdump2` | Dump hash dari file SAM Windows | [↗](https://www.kali.org/tools/samdump2/#samdump2-1) |


### Hash Identification

| Tool | Fungsi | Dok |
|------|--------|-----|
| `hashid` | Identifikasi tipe sebuah hash | [↗](https://www.kali.org/tools/hashid/#hashid-1) |
| `hash-identifier` | Identifikasi jenis algoritma hash | [↗](https://www.kali.org/tools/hash-identifier/#hash-identifier-1) |


### Password Profiling & Wordlists

| Tool | Fungsi | Dok |
|------|--------|-----|
| `bopscrk` | Generator wordlist cerdas berbasis profil target | [↗](https://www.kali.org/tools/bopscrk/#bopscrk-1) |
| `cewl` | Bangun wordlist khusus dari kata-kata di situs web | [↗](https://www.kali.org/tools/cewl/#cewl-1) |
| `crunch` | Generator wordlist kombinatorik | [↗](https://www.kali.org/tools/crunch/#crunch-1) |
| `maskgen` | Analisis & buat mask untuk hashcat (bagian PACK) | [↗](https://www.kali.org/tools/pack/#maskgen) |
| `policygen` | Buat mask sesuai kebijakan password (bagian PACK) | [↗](https://www.kali.org/tools/pack/#policygen) |
| `rsmangler` | Mangle & variasikan daftar kata | [↗](https://www.kali.org/tools/rsmangler/#rsmangler-1) |
| `seclists` | Koleksi wordlist pentest (password, path, payload, dsb) | [↗](https://www.kali.org/tools/seclists/#seclists-1) |
| `statsgen` | Hitung statistik pola password (bagian PACK) | [↗](https://www.kali.org/tools/pack/#statsgen) |
| `twofi` | Bangun wordlist dari aktivitas akun Twitter target | [↗](https://www.kali.org/tools/twofi/#twofi-1) |
| `wordlists` | Katalog & arsip wordlist bawaan Kali | [↗](https://www.kali.org/tools/wordlists/#wordlists-1) |


### Brute Force

| Tool | Fungsi | Dok |
|------|--------|-----|
| `CAT` | Cisco Auditing Tool: audit perangkat Cisco (SNMP/telnet) | [↗](https://www.kali.org/tools/cisco-auditing-tool/#cat) |
| `crackmapexec` | Swiss-army pentest jaringan AD/SMB | [↗](https://www.kali.org/tools/crackmapexec/#crackmapexec-1) |
| `crowbar` | Brute force protokol jarang (RDP, SSH key, VNC, OpenVPN) | [↗](https://www.kali.org/tools/crowbar/#crowbar-1) |
| `hydra` | Brute force login untuk banyak protokol jaringan | [↗](https://www.kali.org/tools/hydra/#hydra-1) |
| `hydra-gtk` | Antarmuka GUI untuk Hydra | [↗](https://www.kali.org/tools/hydra/#hydra-gtk) |
| `legba` | Brute force kredensial multiprotokol modern (Rust) | [↗](https://www.kali.org/tools/legba/#legba-1) |
| `medusa` | Brute force login paralel & modular | [↗](https://www.kali.org/tools/medusa/#medusa-1) |
| `ncrack` | Brute force autentikasi jaringan berkecepatan tinggi | [↗](https://www.kali.org/tools/ncrack/#ncrack-1) |
| `netexec` | Penerus CrackMapExec (NetExec) untuk AD/SMB/WinRM | [↗](https://www.kali.org/tools/netexec/#netexec-1) |
| `patator` | Brute force multiguna yang sangat fleksibel | [↗](https://www.kali.org/tools/patator/#patator-1) |
| `sqldict` | Serangan kamus login pada MS SQL Server | [↗](https://www.kali.org/tools/sqldict/#sqldict-1) |
| `thc-pptp-bruter` | Brute force endpoint VPN PPTP | [↗](https://www.kali.org/tools/thc-pptp-bruter/#thc-pptp-bruter-1) |


### Password Cracking

| Tool | Fungsi | Dok |
|------|--------|-----|
| `cmospwd` | Dekripsi/pulihkan password BIOS/CMOS | [↗](https://www.kali.org/tools/cmospwd/#cmospwd-1) |
| `crackle` | Pecahkan enkripsi Bluetooth Low Energy | [↗](https://www.kali.org/tools/crackle/#crackle-1) |
| `fcrackzip` | Pecahkan password arsip ZIP | [↗](https://www.kali.org/tools/fcrackzip/#fcrackzip-1) |
| `hashcat` | Pemulih password berbasis GPU tercepat | [↗](https://www.kali.org/tools/hashcat/#hashcat-1) |
| `john` | John the Ripper: pemecah hash password serbaguna | [↗](https://www.kali.org/tools/john/#john-1) |
| `johnny` | Antarmuka GUI untuk John the Ripper | [↗](https://www.kali.org/tools/johnny/#johnny-1) |
| `ophcrack` | Pecahkan password Windows lewat rainbow table | [↗](https://www.kali.org/tools/ophcrack/#ophcrack-1) |
| `ophcrack-cli` | Ophcrack versi baris perintah | [↗](https://www.kali.org/tools/ophcrack/#ophcrack-cli-1) |
| `rcrack` | Pemecah hash via rainbow table (RainbowCrack) | [↗](https://www.kali.org/tools/rainbowcrack/#rcrack) |
| `rcracki_mt` | Pemecah rainbow table format terindeks | [↗](https://www.kali.org/tools/rcracki-mt/#rcracki_mt) |
| `sipcrack` | Pecahkan autentikasi digest SIP | [↗](https://www.kali.org/tools/sipcrack/#sipcrack-1) |
| `sucrack` | Brute force password lokal lewat perintah su | [↗](https://www.kali.org/tools/sucrack/#sucrack-1) |
| `truecrack` | Brute force volume terenkripsi TrueCrypt | [↗](https://www.kali.org/tools/truecrack/#truecrack-1) |


### Unsecured Credentials

| Tool | Fungsi | Dok |
|------|--------|-----|
| `gitxray` | Pindai repo GitHub untuk rahasia & metadata | [↗](https://www.kali.org/tools/gitxray/#gitxray-1) |
| `trufflehog` | Cari rahasia/kredensial bocor di repo & berkas | [↗](https://www.kali.org/tools/trufflehog/#trufflehog-1) |


### WiFi Credential Access

| Tool | Fungsi | Dok |
|------|--------|-----|
| `aircrack-ng` | Suite audit keamanan WiFi (crack WEP/WPA/WPA2) | [↗](https://www.kali.org/tools/aircrack-ng/#aircrack-ng-1) |
| `airgeddon` | Skrip multiguna untuk audit jaringan WiFi | [↗](https://www.kali.org/tools/airgeddon/#airgeddon-1) |
| `bully` | Brute force PIN WPS | [↗](https://www.kali.org/tools/bully/#bully-1) |
| `cowpatty` | Serangan kamus terhadap WPA-PSK | [↗](https://www.kali.org/tools/cowpatty/#cowpatty-1) |
| `eapmd5pass` | Pecahkan autentikasi EAP-MD5 | [↗](https://www.kali.org/tools/eapmd5pass/#eapmd5pass-1) |
| `fern-wifi-cracker` | Cracker jaringan WiFi berbasis GUI | [↗](https://www.kali.org/tools/fern-wifi-cracker/#fern-wifi-cracker-1) |
| `freeradius` | Server RADIUS untuk uji WPA-Enterprise | [↗](https://www.kali.org/tools/freeradius/#freeradius-1) |
| `pixiewps` | Serangan offline Pixie-Dust terhadap WPS | [↗](https://www.kali.org/tools/pixiewps/#pixiewps-1) |
| `reaver` | Brute force WPS untuk memulihkan PSK WPA | [↗](https://www.kali.org/tools/reaver/#reaver-1) |
| `wifi-honey` | Buat honeypot akses point WiFi | [↗](https://www.kali.org/tools/wifi-honey/#wifi-honey-1) |
| `wifiphisher` | Serangan phishing & rogue AP WiFi | [↗](https://www.kali.org/tools/wifiphisher/#wifiphisher-1) |
| `wifite` | Otomasi serangan terhadap jaringan WiFi | [↗](https://www.kali.org/tools/wifite/#wifite-1) |


### Keylogger

| Tool | Fungsi | Dok |
|------|--------|-----|
| `xspy` | Mengintip keystroke dari sesi X11 | [↗](https://www.kali.org/tools/xspy/#xspy-1) |


### VoIP Credential Access

| Tool | Fungsi | Dok |
|------|--------|-----|
| `svcrack` | Brute force password akun SIP (SIPVicious) | [↗](https://www.kali.org/tools/sipvicious/#svcrack) |
| `enumiax` | Enumerasi username IAX2 pada Asterisk | [↗](https://www.kali.org/tools/enumiax/#enumiax-1) |


### NFC

| Tool | Fungsi | Dok |
|------|--------|-----|
| `mfcuk` | Serangan pemulihan kunci MIFARE Classic | [↗](https://www.kali.org/tools/mfcuk/#mfcuk-1) |
| `mfoc` | Pemulihan kunci MIFARE Classic (nested attack) | [↗](https://www.kali.org/tools/mfoc/#mfoc-1) |
| `mfterm` | Terminal interaksi kartu MIFARE | [↗](https://www.kali.org/tools/mfterm/#mfterm-1) |
| `mifare-classic-format` | Format ulang kartu MIFARE Classic | [↗](https://www.kali.org/tools/libfreefare/#mifare-classic-format) |
| `nfc-list` | Daftar tag NFC yang terdeteksi | [↗](https://www.kali.org/tools/libnfc/#nfc-list) |
| `nfc-mfclassic` | Baca/tulis kartu MIFARE Classic | [↗](https://www.kali.org/tools/libnfc/#nfc-mfclassic) |


### Kerberoasting

| Tool | Fungsi | Dok |
|------|--------|-----|
| `kerberoast` | Toolkit serangan Kerberoasting | [↗](https://www.kali.org/tools/kerberoast/#kerberoast-1) |
| `krbrelayx` | Serangan relay & abuse Kerberos | [↗](https://www.kali.org/tools/krbrelayx/#krbrelayx-1) |

| Tool | Fungsi | Dok |
|------|--------|-----|
| `responder` | Poisoning LLMNR/NBT-NS/mDNS & tangkap kredensial | [↗](https://www.kali.org/tools/responder/#responder-1) |
| `cewl` | Bangun wordlist khusus dari kata-kata di situs web | [↗](https://www.kali.org/tools/cewl/#cewl-1) |
| `crunch` | Generator wordlist kombinatorik | [↗](https://www.kali.org/tools/crunch/#crunch-1) |
| `hashcat` | Pemulih password berbasis GPU tercepat | [↗](https://www.kali.org/tools/hashcat/#hashcat-1) |
| `hydra` | Brute force login untuk banyak protokol jaringan | [↗](https://www.kali.org/tools/hydra/#hydra-1) |
| `hydra-gtk` | Antarmuka GUI untuk Hydra | [↗](https://www.kali.org/tools/hydra/#hydra-gtk) |
| `john` | John the Ripper: pemecah hash password serbaguna | [↗](https://www.kali.org/tools/john/#john-1) |
| `medusa` | Brute force login paralel & modular | [↗](https://www.kali.org/tools/medusa/#medusa-1) |
| `ncrack` | Brute force autentikasi jaringan berkecepatan tinggi | [↗](https://www.kali.org/tools/ncrack/#ncrack-1) |
| `ophcrack` | Pecahkan password Windows lewat rainbow table | [↗](https://www.kali.org/tools/ophcrack/#ophcrack-1) |
| `wordlists` | Katalog & arsip wordlist bawaan Kali | [↗](https://www.kali.org/tools/wordlists/#wordlists-1) |
| `netexec` | Penerus CrackMapExec (NetExec) untuk AD/SMB/WinRM | [↗](https://www.kali.org/tools/netexec/#netexec-1) |


## Discovery


### Network Service Discovery

| Tool | Fungsi | Dok |
|------|--------|-----|
| `amass` | Pemetaan attack surface & enumerasi subdomain mendalam (OWASP Amass) | [↗](https://www.kali.org/tools/amass/#amass-1) |
| `autorecon` | Otomasi recon multi-thread yang menjalankan enumerasi layanan berurutan | [↗](https://www.kali.org/tools/autorecon/#autorecon-1) |
| `masscan` | Pemindai port internet berkecepatan sangat tinggi | [↗](https://www.kali.org/tools/masscan/#masscan-1) |
| `nmap` | Pemindai port, layanan, versi & OS fingerprinting utama | [↗](https://www.kali.org/tools/nmap/#nmap-1) |
| `zenmap` | Antarmuka grafis resmi untuk Nmap | [↗](https://www.kali.org/tools/nmap/#zenmap-1) |
| `sctpscan` | Pemindai port protokol SCTP | [↗](https://www.kali.org/tools/sctpscan/#sctpscan-1) |
| `unicornscan` | Pemindai port asinkron berkinerja tinggi | [↗](https://www.kali.org/tools/unicornscan/#unicornscan-1) |
| `ike-scan` | Deteksi & fingerprint host IKE/IPsec VPN | [↗](https://www.kali.org/tools/ike-scan/#ike-scan-1) |


### SSL / TLS

| Tool | Fungsi | Dok |
|------|--------|-----|
| `sslscan` | Cek konfigurasi & cipher SSL/TLS | [↗](https://www.kali.org/tools/sslscan/#sslscan-1) |
| `sslyze` | Analisis konfigurasi SSL/TLS yang cepat | [↗](https://www.kali.org/tools/sslyze/#sslyze-1) |
| `tlssled` | Audit konfigurasi SSL/TLS berbasis skrip | [↗](https://www.kali.org/tools/tlssled/#tlssled-1) |


### SNMP

| Tool | Fungsi | Dok |
|------|--------|-----|
| `snmp-check` | Enumerasi informasi sistem lewat SNMP | [↗](https://www.kali.org/tools/snmpcheck/#snmp-check) |
| `braa` | Query SNMP massal berkecepatan tinggi | [↗](https://www.kali.org/tools/braa/#braa-1) |
| `onesixtyone` | Pemindai community string SNMP | [↗](https://www.kali.org/tools/onesixtyone/#onesixtyone-1) |


### Network Sniffing

| Tool | Fungsi | Dok |
|------|--------|-----|
| `above` | Sniffer protokol jaringan untuk serangan pasif | [↗](https://www.kali.org/tools/above/#above-1) |
| `arpspoof` | Spoofing ARP untuk MITM (bagian dsniff) | [↗](https://www.kali.org/tools/dsniff/#arpspoof) |
| `darkstat` | Statistik lalu lintas jaringan berbasis web | [↗](https://www.kali.org/tools/darkstat/#darkstat-1) |
| `dnschef` | Proxy DNS untuk MITM & manipulasi resolusi | [↗](https://www.kali.org/tools/dnschef/#dnschef-1) |
| `driftnet` | Tangkap gambar dari lalu lintas jaringan | [↗](https://www.kali.org/tools/driftnet/#driftnet-1) |
| `dsniff` | Sniffer kredensial dari lalu lintas jaringan | [↗](https://www.kali.org/tools/dsniff/#dsniff-1) |
| `hexinject` | Sniffer & injektor paket mentah | [↗](https://www.kali.org/tools/hexinject/#hexinject-1) |
| `netsniff-ng` | Toolkit analisis & penangkapan jaringan cepat | [↗](https://www.kali.org/tools/netsniff-ng/#netsniff-ng-1) |
| `wireshark` | Analisis protokol jaringan mendalam (GUI) | [↗](https://www.kali.org/tools/wireshark/#wireshark-1) |
| `scapy` | Kerajinan & manipulasi paket jaringan (Python) | [↗](https://www.kali.org/tools/scapy/#scapy) |
| `tcpdump` | Penangkap & analisis paket baris perintah | [↗](https://www.kali.org/tools/tcpdump/#tcpdump-1) |
| `tcpflow` | Rekam & rekonstruksi aliran TCP | [↗](https://www.kali.org/tools/tcpflow/#tcpflow-3) |


### Remote System Discovery

| Tool | Fungsi | Dok |
|------|--------|-----|
| `arping` | Ping pada lapisan ARP untuk deteksi host | [↗](https://www.kali.org/tools/arping/#arping-1) |
| `arpwatch` | Pantau pasangan IP/MAC di jaringan | [↗](https://www.kali.org/tools/arpwatch/#arpwatch-1) |
| `atk6-thcping6` | Ping IPv6 dari THC IPv6 suite | [↗](https://www.kali.org/tools/thc-ipv6/#atk6-thcping6) |
| `fierce` | Pemindai & enumerator DNS untuk pemetaan jaringan | [↗](https://www.kali.org/tools/fierce/#fierce-1) |
| `fping` | Ping banyak host secara paralel | [↗](https://www.kali.org/tools/fping/#fping-1) |
| `hping3` | Perakit & pengirim paket TCP/IP kustom | [↗](https://www.kali.org/tools/hping3/#hping3-1) |
| `iputils-arping` | Ping ARP bawaan paket iputils | — |
| `p0f` | Fingerprint OS secara pasif dari lalu lintas | [↗](https://www.kali.org/tools/p0f/#p0f-1) |


### Account Discovery

| Tool | Fungsi | Dok |
|------|--------|-----|
| `apache-users` | Enumerasi username pada server Apache | [↗](https://www.kali.org/tools/apache-users/#apache-users-1) |
| `smtp-user-enum` | Enumerasi akun user lewat layanan SMTP | [↗](https://www.kali.org/tools/smtp-user-enum/#smtp-user-enum-1) |


### Network Share Discovery

| Tool | Fungsi | Dok |
|------|--------|-----|
| `crackmapexec` | Swiss-army pentest jaringan AD/SMB | [↗](https://www.kali.org/tools/crackmapexec/#crackmapexec-1) |
| `enum4linux` | Enumerasi informasi Windows/Samba lewat SMB | [↗](https://www.kali.org/tools/enum4linux/#enum4linux-1) |
| `enum4linux-ng` | Enum4linux versi baru berbasis Python | [↗](https://www.kali.org/tools/enum4linux-ng/#enum4linux-ng-1) |
| `nbtscan` | Pemindai nama NetBIOS di jaringan | [↗](https://www.kali.org/tools/nbtscan/#nbtscan-1) |
| `netexec` | Penerus CrackMapExec (NetExec) untuk AD/SMB/WinRM | [↗](https://www.kali.org/tools/netexec/#netexec-1) |
| `smbclient` | Klien akses share SMB/CIFS | [↗](https://www.kali.org/tools/samba/#smbclient-1) |
| `smbmap` | Enumerasi & akses share SMB | [↗](https://www.kali.org/tools/smbmap/#smbmap-1) |


### Process Discovery

| Tool | Fungsi | Dok |
|------|--------|-----|
| `pspy` | Pantau proses Linux tanpa hak root | [↗](https://www.kali.org/tools/pspy/#pspy-1) |
| `pspy-binaries` | Biner pspy siap pakai untuk berbagai arsitektur | [↗](https://www.kali.org/tools/pspy/#pspy-binaries) |


### System Network Configuration Discovery

| Tool | Fungsi | Dok |
|------|--------|-----|
| `0trace.sh` | Traceroute siluman lewat koneksi TCP aktif | [↗](https://www.kali.org/tools/0trace/#0tracesh) |
| `ass` | Autonomous System Scanner protokol routing (IRPAS) | [↗](https://www.kali.org/tools/irpas/#ass) |
| `cdp` | Kirim/spoof paket Cisco Discovery Protocol (IRPAS) | [↗](https://www.kali.org/tools/irpas/#cdp) |
| `intrace` | Traceroute lewat koneksi TCP yang sudah ada | [↗](https://www.kali.org/tools/intrace/#intrace-1) |
| `netdiscover` | Temukan host aktif lewat ARP di jaringan | [↗](https://www.kali.org/tools/netdiscover/#netdiscover-1) |
| `netmask` | Hitung & konversi netmask jaringan | [↗](https://www.kali.org/tools/netmask/#netmask-1) |
| `sara` | Pemindai audit keamanan jaringan | [↗](https://www.kali.org/tools/sara/#sara-1) |
| `yersinia` | Serangan protokol lapisan 2 (STP, CDP, DHCP, dsb) | [↗](https://www.kali.org/tools/yersinia/#yersinia-1) |


### Network Security Appliances

| Tool | Fungsi | Dok |
|------|--------|-----|
| `firewalk` | Petakan aturan ACL firewall lewat manipulasi TTL | [↗](https://www.kali.org/tools/firewalk/#firewalk-1) |
| `tcpreplay` | Putar ulang lalu lintas jaringan yang tersimpan | [↗](https://www.kali.org/tools/tcpreplay/#tcpreplay-1) |
| `wafw00f` | Deteksi & fingerprint Web Application Firewall | [↗](https://www.kali.org/tools/wafw00f/#wafw00f-1) |


### Databases

| Tool | Fungsi | Dok |
|------|--------|-----|
| `impacket-mssqlclient` | Klien Microsoft SQL Server (Impacket) | [↗](https://www.kali.org/tools/impacket-scripts/#impacket-mssqlclient) |
| `mdb-sql` | Query database Microsoft Access (MDB) | [↗](https://www.kali.org/tools/mdbtools/#mdb-sql) |
| `mysql` | Klien baris perintah database MySQL | — |
| `oscanner` | Pemindai penilaian keamanan Oracle | [↗](https://www.kali.org/tools/oscanner/#oscanner-1) |
| `sidguess` | Tebak SID database Oracle | [↗](https://www.kali.org/tools/sidguesser/#sidguess) |
| `sqlitebrowser` | Penjelajah database SQLite (GUI) | [↗](https://www.kali.org/tools/sqlitebrowser/#sqlitebrowser-1) |
| `tnscmd10g` | Interaksi dengan Oracle TNS listener | [↗](https://www.kali.org/tools/tnscmd10g/#tnscmd10g-1) |


### SMTP

| Tool | Fungsi | Dok |
|------|--------|-----|
| `mxcheck` | Cek konfigurasi mail exchanger (MX) | [↗](https://www.kali.org/tools/mxcheck/#mxcheck-1) |
| `smtp-user-enum` | Enumerasi akun user lewat layanan SMTP | [↗](https://www.kali.org/tools/smtp-user-enum/#smtp-user-enum-1) |
| `swaks` | Alat uji transaksi SMTP serbaguna | [↗](https://www.kali.org/tools/swaks/#swaks-1) |


### Cisco Tools

| Tool | Fungsi | Dok |
|------|--------|-----|
| `cge.pl` | Cisco Global Exploiter: exploit perangkat Cisco | [↗](https://www.kali.org/tools/cisco-global-exploiter/#cgepl) |
| `cisco-ocs` | Pemindai massal perangkat Cisco | [↗](https://www.kali.org/tools/cisco-ocs/#cisco-ocs-1) |
| `cisco-torch` | Pemindai & serangan massal perangkat Cisco | [↗](https://www.kali.org/tools/cisco-torch/#cisco-torch-1) |
| `copy-router-config.pl` | Salin konfigurasi router lewat SNMP | [↗](https://www.kali.org/tools/copy-router-config/#copy-router-configpl) |
| `merge-router-config.pl` | Gabung/injeksi konfigurasi router lewat SNMP | [↗](https://www.kali.org/tools/copy-router-config/#merge-router-configpl) |


### Active Directory

| Tool | Fungsi | Dok |
|------|--------|-----|
| `azurehound` | Kumpulkan data Azure AD untuk BloodHound | [↗](https://www.kali.org/tools/azurehound/#azurehound-2) |
| `bloodhound` | Petakan jalur serangan Active Directory (graf) | [↗](https://www.kali.org/tools/bloodhound/#bloodhound-1) |
| `bloodhound-python` | Ingestor data BloodHound berbasis Python | [↗](https://www.kali.org/tools/bloodhound.py/#bloodhound-python) |
| `bloodhound-ce-python` | Ingestor BloodHound Community Edition (Python) | [↗](https://www.kali.org/tools/bloodhound-ce-python/#bloodhound-ce-python-1) |
| `ldeep` | Enumerasi mendalam LDAP/Active Directory | [↗](https://www.kali.org/tools/ldeep/#ldeep-1) |
| `sharphound` | Kolektor data BloodHound berbasis C# | [↗](https://www.kali.org/tools/sharphound/#sharphound-1) |


### VoIP

| Tool | Fungsi | Dok |
|------|--------|-----|
| `protos-sip` | Test suite ketahanan protokol SIP | [↗](https://www.kali.org/tools/protos-sip/#protos-sip-1) |
| `rtpbreak` | Analisis & rekonstruksi aliran RTP (VoIP) | [↗](https://www.kali.org/tools/rtpbreak/#rtpbreak-1) |
| `rtpinsertsound` | Suntik audio ke dalam panggilan RTP | [↗](https://www.kali.org/tools/rtpinsertsound/#rtpinsertsound-1) |
| `rtpmixsound` | Campur audio ke panggilan RTP yang aktif | [↗](https://www.kali.org/tools/rtpmixsound/#rtpmixsound-1) |
| `siparmyknife` | Fuzzer & alat serangan protokol SIP | [↗](https://www.kali.org/tools/siparmyknife/#siparmyknife-1) |
| `sipp` | Generator trafik & uji beban SIP | [↗](https://www.kali.org/tools/sipp/#sipp-1) |
| `sippts` | Suite pemindai & serangan SIP | [↗](https://www.kali.org/tools/sippts/#sippts-1) |
| `sipsak` | SIP Swiss army knife untuk uji & diagnostik | [↗](https://www.kali.org/tools/sipsak/#sipsak-1) |
| `svcrash` | Hentikan serangan SIPVicious (svcrash) | [↗](https://www.kali.org/tools/sipvicious/#svcrash) |
| `svmap` | Pemindai perangkat SIP di jaringan (SIPVicious) | [↗](https://www.kali.org/tools/sipvicious/#svmap) |
| `svreport` | Kelola laporan hasil SIPVicious | [↗](https://www.kali.org/tools/sipvicious/#svreport) |
| `svwar` | Enumerasi ekstensi pada PBX SIP (SIPVicious) | [↗](https://www.kali.org/tools/sipvicious/#svwar) |
| `voiphopper` | VoIP VLAN hopping: lompat ke VLAN suara | [↗](https://www.kali.org/tools/voiphopper/#voiphopper-1) |
| `ohrwurm` | Fuzzer RTP untuk telepon VoIP | [↗](https://www.kali.org/tools/ohrwurm/#ohrwurm-1) |

| Tool | Fungsi | Dok |
|------|--------|-----|
| `amass` | Pemetaan attack surface & enumerasi subdomain mendalam (OWASP Amass) | [↗](https://www.kali.org/tools/amass/#amass-1) |
| `bloodhound` | Petakan jalur serangan Active Directory (graf) | [↗](https://www.kali.org/tools/bloodhound/#bloodhound-1) |
| `masscan` | Pemindai port internet berkecepatan sangat tinggi | [↗](https://www.kali.org/tools/masscan/#masscan-1) |
| `nmap` | Pemindai port, layanan, versi & OS fingerprinting utama | [↗](https://www.kali.org/tools/nmap/#nmap-1) |
| `zenmap` | Antarmuka grafis resmi untuk Nmap | [↗](https://www.kali.org/tools/nmap/#zenmap-1) |
| `wireshark` | Analisis protokol jaringan mendalam (GUI) | [↗](https://www.kali.org/tools/wireshark/#wireshark-1) |
| `tcpdump` | Penangkap & analisis paket baris perintah | [↗](https://www.kali.org/tools/tcpdump/#tcpdump-1) |
| `hping3` | Perakit & pengirim paket TCP/IP kustom | [↗](https://www.kali.org/tools/hping3/#hping3-1) |
| `arping` | Ping pada lapisan ARP untuk deteksi host | [↗](https://www.kali.org/tools/arping/#arping-1) |
| `fierce` | Pemindai & enumerator DNS untuk pemetaan jaringan | [↗](https://www.kali.org/tools/fierce/#fierce-1) |
| `enum4linux` | Enumerasi informasi Windows/Samba lewat SMB | [↗](https://www.kali.org/tools/enum4linux/#enum4linux-1) |
| `netdiscover` | Temukan host aktif lewat ARP di jaringan | [↗](https://www.kali.org/tools/netdiscover/#netdiscover-1) |


## Lateral Movement


### Pass-the-Hash

| Tool | Fungsi | Dok |
|------|--------|-----|
| `crackmapexec` | Swiss-army pentest jaringan AD/SMB | [↗](https://www.kali.org/tools/crackmapexec/#crackmapexec-1) |
| `evil-winrm` | Shell WinRM untuk pasca-eksploitasi Windows | [↗](https://www.kali.org/tools/evil-winrm/#evil-winrm-1) |
| `evil-winrm-py` | Implementasi evil-winrm berbasis Python | [↗](https://www.kali.org/tools/evil-winrm-py/#evil-winrm-py-1) |
| `impacket-scripts` | Kumpulan skrip protokol jaringan Impacket | [↗](https://www.kali.org/tools/impacket-scripts/#impacket-scripts) |
| `mimikatz` | Ekstrak kredensial & tiket dari memori Windows | [↗](https://www.kali.org/tools/mimikatz/#mimikatz-1) |
| `netexec` | Penerus CrackMapExec (NetExec) untuk AD/SMB/WinRM | [↗](https://www.kali.org/tools/netexec/#netexec-1) |
| `passing-the-hash` | Toolkit serangan pass-the-hash | [↗](https://www.kali.org/tools/passing-the-hash/#passing-the-hash) |
| `rubeus` | Toolkit abuse Kerberos (tiket, kerberoast, pass-the-ticket) | [↗](https://www.kali.org/tools/rubeus/#rubeus-1) |
| `smbmap` | Enumerasi & akses share SMB | [↗](https://www.kali.org/tools/smbmap/#smbmap-1) |
| `xfreerdp3` | Klien Remote Desktop Protocol (FreeRDP 3) | [↗](https://www.kali.org/tools/freerdp3/#xfreerdp3) |

| Tool | Fungsi | Dok |
|------|--------|-----|
| `crackmapexec` | Swiss-army pentest jaringan AD/SMB | [↗](https://www.kali.org/tools/crackmapexec/#crackmapexec-1) |
| `evil-winrm` | Shell WinRM untuk pasca-eksploitasi Windows | [↗](https://www.kali.org/tools/evil-winrm/#evil-winrm-1) |
| `impacket-smbexec` | Eksekusi perintah jarak jauh lewat SMB (Impacket) | [↗](https://www.kali.org/tools/impacket-scripts/#impacket-smbexec) |
| `impacket-psexec` | Eksekusi perintah ala PsExec lewat SMB (Impacket) | [↗](https://www.kali.org/tools/impacket-scripts/#impacket-psexec) |
| `netexec` | Penerus CrackMapExec (NetExec) untuk AD/SMB/WinRM | [↗](https://www.kali.org/tools/netexec/#netexec-1) |
| `xfreerdp3` | Klien Remote Desktop Protocol (FreeRDP 3) | [↗](https://www.kali.org/tools/freerdp3/#xfreerdp3) |
| `rdesktop` | Klien Remote Desktop Protocol (RDP) lawas | [↗](https://www.kali.org/tools/rdesktop/#rdesktop-1) |


## Collection

| Tool | Fungsi | Dok |
|------|--------|-----|
| `httrack` | Salin/mirror situs web ke penyimpanan lokal | [↗](https://www.kali.org/tools/httrack/#httrack-1) |
| `ettercap-text-only` | Ettercap untuk MITM mode teks | [↗](https://www.kali.org/tools/ettercap/#ettercap-text-only) |
| `ettercap` | Suite serangan man-in-the-middle (GUI) | [↗](https://www.kali.org/tools/ettercap/#ettercap-1) |
| `evilginx2` | Proxy phishing MITM yang dapat melewati 2FA | [↗](https://www.kali.org/tools/evilginx2/#evilginx2-1) |
| `fiked` | Fake IKE daemon untuk menangkap kredensial VPN | [↗](https://www.kali.org/tools/fiked/#fiked-1) |
| `fluxion` | Serangan rogue AP WiFi untuk menangkap handshake | [↗](https://www.kali.org/tools/fluxion/#fluxion-1) |
| `mitmproxy` | Proxy intersepsi HTTP/HTTPS interaktif | [↗](https://www.kali.org/tools/mitmproxy/#mitmproxy-1) |
| `mitm6` | Serangan MITM lewat IPv6 DNS takeover | [↗](https://www.kali.org/tools/mitm6/#mitm6-1) |
| `ssldump` | Analisis & dump sesi SSL/TLS | [↗](https://www.kali.org/tools/ssldump/#ssldump-1) |
| `sslsplit` | MITM transparan untuk koneksi SSL/TLS | [↗](https://www.kali.org/tools/sslsplit/#sslsplit-1) |
| `sslsniff` | Intersepsi & sniffing koneksi SSL/TLS | [↗](https://www.kali.org/tools/sslsniff/#sslsniff-1) |
| `wifipumpkin3` | Framework serangan rogue access point | [↗](https://www.kali.org/tools/wifipumpkin3/#wifipumpkin3-1) |
| `ferret-sidejack` | Tangkap sesi/cookie untuk sidejacking | [↗](https://www.kali.org/tools/ferret-sidejack/#ferret-sidejack-1) |
| `hamster-sidejack` | Sidejacking sesi lewat proxy cookie | [↗](https://www.kali.org/tools/hamster-sidejack/#hamster-sidejack-1) |
| `copy-router-config.pl` | Salin konfigurasi router lewat SNMP | [↗](https://www.kali.org/tools/copy-router-config/#copy-router-configpl) |
| `merge-router-config.pl` | Gabung/injeksi konfigurasi router lewat SNMP | [↗](https://www.kali.org/tools/copy-router-config/#merge-router-configpl) |


## Command and Control


### Application Layer Protocol

| Tool | Fungsi | Dok |
|------|--------|-----|
| `cadaver` | Klien baris perintah untuk server WebDAV | [↗](https://www.kali.org/tools/cadaver/#cadaver-1) |
| `crackmapexec` | Swiss-army pentest jaringan AD/SMB | [↗](https://www.kali.org/tools/crackmapexec/#crackmapexec-1) |
| `evil-winrm` | Shell WinRM untuk pasca-eksploitasi Windows | [↗](https://www.kali.org/tools/evil-winrm/#evil-winrm-1) |
| `impacket-scripts` | Kumpulan skrip protokol jaringan Impacket | [↗](https://www.kali.org/tools/impacket-scripts/#impacket-scripts) |
| `minicom` | Program terminal komunikasi serial | [↗](https://www.kali.org/tools/minicom/#minicom-1) |
| `netexec` | Penerus CrackMapExec (NetExec) untuk AD/SMB/WinRM | [↗](https://www.kali.org/tools/netexec/#netexec-1) |
| `smbclient` | Klien akses share SMB/CIFS | [↗](https://www.kali.org/tools/samba/#smbclient-1) |
| `xfreerdp3` | Klien Remote Desktop Protocol (FreeRDP 3) | [↗](https://www.kali.org/tools/freerdp3/#xfreerdp3) |


### Non-Application Layer Protocol

| Tool | Fungsi | Dok |
|------|--------|-----|
| `dbd` | Netcat berfitur enkripsi untuk backdoor | [↗](https://www.kali.org/tools/dbd/#dbd-1) |
| `ncat` | Netcat modern (Nmap) untuk koneksi & relay | [↗](https://www.kali.org/tools/nmap/#ncat-1) |
| `netcat` | Utilitas baca/tulis koneksi jaringan (TCP/UDP) | — |
| `penelope` | Shell handler untuk reverse/bind shell | [↗](https://www.kali.org/tools/penelope/#penelope-1) |
| `powercat` | Implementasi Netcat berbasis PowerShell | [↗](https://www.kali.org/tools/powercat/#powercat-1) |
| `sbd` | Backdoor Netcat portabel yang terenkripsi | [↗](https://www.kali.org/tools/sbd/#sbd-1) |
| `socat` | Relay data multiguna antar dua soket | [↗](https://www.kali.org/tools/socat/#socat-1) |
| `termineter` | Framework uji keamanan smart meter | [↗](https://www.kali.org/tools/termineter/#termineter-1) |


### Protocol Tunneling

| Tool | Fungsi | Dok |
|------|--------|-----|
| `chisel` | Terowongan TCP/UDP lewat HTTP untuk pivoting | [↗](https://www.kali.org/tools/chisel/#chisel-1) |
| `chisel-common-binaries` | Biner Chisel untuk berbagai platform | [↗](https://www.kali.org/tools/chisel-common-binaries/#chisel-common-binaries-1) |
| `dns2tcpc` | Klien tunneling TCP di atas DNS | [↗](https://www.kali.org/tools/dns2tcp/#dns2tcpc) |
| `dns2tcpd` | Server tunneling TCP di atas DNS | [↗](https://www.kali.org/tools/dns2tcp/#dns2tcpd) |
| `dnscat` | Tunneling & Command-and-Control lewat DNS | [↗](https://www.kali.org/tools/dnscat2/#dnscat) |
| `iodine-client-start` | Klien tunneling IP lewat DNS (iodine) | [↗](https://www.kali.org/tools/iodine/#iodine-client-start) |
| `ligolo-agent` | Agen tunneling/pivoting Ligolo-ng | [↗](https://www.kali.org/tools/ligolo-ng/#ligolo-agent) |
| `ligolo-proxy` | Proxy tunneling/pivoting Ligolo-ng | [↗](https://www.kali.org/tools/ligolo-ng/#ligolo-proxy) |
| `ligolo-mp` | Server Ligolo versi multiplayer | [↗](https://www.kali.org/tools/ligolo-mp/#ligolo-mp-1) |
| `ligolo-mp-client` | Klien Ligolo multiplayer | [↗](https://www.kali.org/tools/ligolo-mp/#ligolo-mp-client) |
| `ligolo-ng-common-binaries` | Biner Ligolo-ng untuk berbagai platform | [↗](https://www.kali.org/tools/ligolo-ng-common-binaries/#ligolo-ng-common-binaries-1) |
| `miredo` | Tunneling IPv6 Teredo | [↗](https://www.kali.org/tools/miredo/#miredo-1) |
| `proxychains4` | Paksa koneksi aplikasi lewat rantai proxy | [↗](https://www.kali.org/tools/proxychains-ng/#proxychains4-1) |
| `proxytunnel` | Terowongan koneksi lewat proxy HTTPS | [↗](https://www.kali.org/tools/proxytunnel/#proxytunnel-1) |
| `ptunnel` | Terowongan TCP di atas ICMP | [↗](https://www.kali.org/tools/ptunnel/#ptunnel-1) |
| `pwnat` | Tembus NAT tanpa port forwarding | [↗](https://www.kali.org/tools/pwnat/#pwnat-1) |
| `sshuttle` | VPN transparan lewat koneksi SSH | [↗](https://www.kali.org/tools/sshuttle/#sshuttle-1) |
| `sslh` | Multiplexer SSL/SSH pada satu port | [↗](https://www.kali.org/tools/sslh/#sslh-1) |
| `stunnel4` | Bungkus layanan apa pun ke dalam TLS | [↗](https://www.kali.org/tools/stunnel4/#stunnel4-1) |
| `udptunnel` | Terowongan trafik UDP lewat TCP | [↗](https://www.kali.org/tools/udptunnel/#udptunnel-1) |

| Tool | Fungsi | Dok |
|------|--------|-----|
| `adaptixclient` | Klien framework C2 AdaptixC2 | [↗](https://www.kali.org/tools/adaptixc2/#adaptixclient) |
| `adaptixserver` | Server framework C2 AdaptixC2 | [↗](https://www.kali.org/tools/adaptixc2/#adaptixserver) |
| `armitage` | Antarmuka GUI kolaboratif untuk Metasploit | [↗](https://www.kali.org/tools/armitage/#armitage-1) |
| `havoc` | Framework Command & Control modern | [↗](https://www.kali.org/tools/havoc/#havoc-1) |
| `hoaxshell` | C2 reverse shell Windows lewat HTTP(S) | [↗](https://www.kali.org/tools/hoaxshell/#hoaxshell-1) |
| `koadic` | C2 pasca-eksploitasi Windows (JScript/VBScript) | [↗](https://www.kali.org/tools/koadic/#koadic-1) |
| `metasploit-framework` | Framework pengembangan & eksekusi exploit | [↗](https://www.kali.org/tools/metasploit-framework/#metasploit-framework) |
| `powershell-empire` | Framework C2 pasca-eksploitasi | [↗](https://www.kali.org/tools/powershell-empire/#powershell-empire-1) |
| `starkiller-start` | Antarmuka GUI untuk PowerShell Empire (Starkiller) | [↗](https://www.kali.org/tools/powershell-empire/#starkiller-start) |
| `villain` | Framework C2 & manajemen reverse shell | [↗](https://www.kali.org/tools/villain/#villain-1) |


## Exfiltration

| Tool | Fungsi | Dok |
|------|--------|-----|
| `netcat` | Utilitas baca/tulis koneksi jaringan (TCP/UDP) | — |
| `impacket-smbserver` | Jalankan server SMB untuk transfer file | [↗](https://www.kali.org/tools/impacket-scripts/#impacket-smbserver) |
| `goshs` | Server HTTP sederhana untuk serah/terima file | [↗](https://www.kali.org/tools/goshs/#goshs-1) |
| `raven` | Alat eksfiltrasi & relay data ringan | [↗](https://www.kali.org/tools/raven/#raven-1) |


## Impact

| Tool | Fungsi | Dok |
|------|--------|-----|
| `dhcpig` | Serangan DHCP exhaustion (menghabiskan alamat) | [↗](https://www.kali.org/tools/dhcpig/#dhcpig-1) |
| `goldeneye` | Uji beban/DoS pada lapisan HTTP | [↗](https://www.kali.org/tools/goldeneye/#goldeneye-1) |
| `iaxflood` | Membanjiri protokol IAX2 (DoS VoIP) | [↗](https://www.kali.org/tools/iaxflood/#iaxflood-1) |
| `inviteflood` | Membanjiri pesan SIP INVITE (DoS VoIP) | [↗](https://www.kali.org/tools/inviteflood/#inviteflood-1) |
| `mdk3` | Serangan gangguan jaringan WiFi (deauth/beacon flood) | [↗](https://www.kali.org/tools/mdk3/#mdk3-1) |
| `rtpflood` | Membanjiri paket RTP (DoS VoIP) | [↗](https://www.kali.org/tools/rtpflood/#rtpflood-1) |
| `siege` | Uji beban & stress HTTP | [↗](https://www.kali.org/tools/siege/#siege-1) |
| `slowhttptest` | Uji serangan DoS HTTP lambat (slowloris, dsb) | [↗](https://www.kali.org/tools/slowhttptest/#slowhttptest-1) |
| `t50` | Generator paket & stress-test jaringan cepat | [↗](https://www.kali.org/tools/t50/#t50-1) |
| `thc-ssl-dos` | Uji DoS lewat renegosiasi SSL | [↗](https://www.kali.org/tools/thc-ssl-dos/#thc-ssl-dos-1) |
| `scapy` | Kerajinan & manipulasi paket jaringan (Python) | [↗](https://www.kali.org/tools/scapy/#scapy) |


## Forensics


### Digital Forensics

| Tool | Fungsi | Dok |
|------|--------|-----|
| `dc3dd` | Imaging disk forensik (varian dd) dengan hashing | [↗](https://www.kali.org/tools/dc3dd/#dc3dd-1) |
| `dcfldd` | dd versi forensik dengan hashing on-the-fly | [↗](https://www.kali.org/tools/dcfldd/#dcfldd-1) |
| `hexwalk` | Editor & penganalisis hex (GUI) | [↗](https://www.kali.org/tools/hexwalk/#hexwalk-1) |
| `missidentify` | Temukan executable Windows tanpa ekstensi | [↗](https://www.kali.org/tools/missidentify/#missidentify-1) |
| `readpst` | Konversi arsip Outlook PST ke format mbox | [↗](https://www.kali.org/tools/libpst/#readpst) |
| `reglookup` | Baca & query registry Windows | [↗](https://www.kali.org/tools/reglookup/#reglookup-1) |
| `regripper` | Ekstrak data dari hive registry Windows | [↗](https://www.kali.org/tools/regripper/#regripper-1) |
| `undbx` | Ekstrak email dari arsip Outlook Express DBX | [↗](https://www.kali.org/tools/undbx/#undbx-1) |
| `vinetto` | Ekstrak thumbnail dari file Thumbs.db | [↗](https://www.kali.org/tools/vinetto/#vinetto-1) |


### Forensic Carving Tools

| Tool | Fungsi | Dok |
|------|--------|-----|
| `ext3grep` | Pulihkan file terhapus dari filesystem ext3 | [↗](https://www.kali.org/tools/ext3grep/#ext3grep-1) |
| `ext4magic` | Pulihkan file terhapus dari ext3/ext4 | [↗](https://www.kali.org/tools/ext4magic/#ext4magic-1) |
| `extundelete` | Pulihkan file terhapus dari ext3/ext4 | [↗](https://www.kali.org/tools/extundelete/#extundelete-1) |
| `foremost` | Carving file berdasarkan header/footer | [↗](https://www.kali.org/tools/foremost/#foremost-1) |
| `magicrescue` | Pulihkan file dari blok berdasarkan magic byte | [↗](https://www.kali.org/tools/magicrescue/#magicrescue-1) |
| `myrescue` | Selamatkan data dari hard disk yang rusak | [↗](https://www.kali.org/tools/myrescue/#myrescue-1) |
| `pasco` | Analisis file index.dat riwayat Internet Explorer | [↗](https://www.kali.org/tools/pasco/#pasco-1) |
| `photorec` | Pulihkan file & foto yang terhapus | [↗](https://www.kali.org/tools/testdisk/#photorec-1) |
| `readpe` | Analisis struktur file PE Windows | [↗](https://www.kali.org/tools/pev/#readpe) |
| `recoverdm` | Pulihkan data dari media yang rusak | [↗](https://www.kali.org/tools/recoverdm/#recoverdm-1) |
| `recoverjpeg` | Pulihkan gambar JPEG dari disk | [↗](https://www.kali.org/tools/recoverjpeg/#recoverjpeg-1) |
| `rifiuti` | Analisis Recycle Bin Windows (INFO2) | [↗](https://www.kali.org/tools/rifiuti/#rifiuti-1) |
| `rifiuti2` | Analisis Recycle Bin Windows (versi baru) | [↗](https://www.kali.org/tools/rifiuti2/#rifiuti2-1) |
| `safecopy` | Salin data dari media yang bermasalah | [↗](https://www.kali.org/tools/safecopy/#safecopy-1) |
| `scalpel` | Carving file cepat berbasis header/footer | [↗](https://www.kali.org/tools/scalpel/#scalpel-1) |
| `scrounge-ntfs` | Pulihkan data dari partisi NTFS yang rusak | [↗](https://www.kali.org/tools/scrounge-ntfs/#scrounge-ntfs-1) |
| `testdisk` | Pulihkan partisi & perbaiki sektor boot | [↗](https://www.kali.org/tools/testdisk/#testdisk-1) |


### Forensic Imaging Tools

| Tool | Fungsi | Dok |
|------|--------|-----|
| `affcat` | Baca isi image forensik format AFF | [↗](https://www.kali.org/tools/afflib/#affcat) |
| `dc3dd` | Imaging disk forensik (varian dd) dengan hashing | [↗](https://www.kali.org/tools/dc3dd/#dc3dd-1) |
| `dcfldd` | dd versi forensik dengan hashing on-the-fly | [↗](https://www.kali.org/tools/dcfldd/#dcfldd-1) |
| `dd_rescue` | Salin data dari media rusak (ddrescue) | [↗](https://www.kali.org/tools/ddrescue/#dd_rescue) |
| `ewfacquire` | Akuisisi image forensik format EWF/E01 | [↗](https://www.kali.org/tools/libewf/#ewfacquire) |
| `guymager` | Akuisisi image disk forensik (GUI) | [↗](https://www.kali.org/tools/guymager/#guymager-1) |


### PDF Forensics Tools

| Tool | Fungsi | Dok |
|------|--------|-----|
| `pdfid` | Pindai struktur & elemen mencurigakan dalam PDF | [↗](https://www.kali.org/tools/pdfid/#pdfid-1) |
| `pdf-parser` | Parsing & analisis objek di dalam PDF | [↗](https://www.kali.org/tools/pdf-parser/#pdf-parser-1) |


### Sleuth Kit Suite

| Tool | Fungsi | Dok |
|------|--------|-----|
| `autopsy` | Platform forensik digital (GUI Sleuth Kit) | [↗](https://www.kali.org/tools/autopsy/#autopsy-1) |
| `blkcalc` | Hitung lokasi blok disk (Sleuth Kit) | [↗](https://www.kali.org/tools/sleuthkit/#blkcalc) |
| `blkcat` | Tampilkan isi blok disk (Sleuth Kit) | [↗](https://www.kali.org/tools/sleuthkit/#blkcat) |
| `blkls` | Daftar/ekstrak blok data termasuk unallocated (Sleuth Kit) | [↗](https://www.kali.org/tools/sleuthkit/#blkls) |
| `blkstat` | Statistik sebuah blok disk (Sleuth Kit) | [↗](https://www.kali.org/tools/sleuthkit/#blkstat) |
| `ffind` | Temukan nama file dari inode (Sleuth Kit) | [↗](https://www.kali.org/tools/sleuthkit/#ffind) |
| `fls` | Daftar file & direktori termasuk yang terhapus (Sleuth Kit) | [↗](https://www.kali.org/tools/sleuthkit/#fls) |
| `fsstat` | Tampilkan detail filesystem (Sleuth Kit) | [↗](https://www.kali.org/tools/sleuthkit/#fsstat) |
| `grokevt-addlog` | Tambah log ke database event Windows (grokevt) | [↗](https://www.kali.org/tools/grokevt/#grokevt-addlog) |
| `grokevt-builddb` | Bangun database untuk parsing event log (grokevt) | [↗](https://www.kali.org/tools/grokevt/#grokevt-builddb) |
| `grokevt-findlogs` | Temukan event log Windows (grokevt) | [↗](https://www.kali.org/tools/grokevt/#grokevt-findlogs) |
| `grokevt-parselog` | Parse event log Windows (grokevt) | [↗](https://www.kali.org/tools/grokevt/#grokevt-parselog) |
| `grokevt-ripdll` | Ekstrak pesan dari DLL untuk event log (grokevt) | [↗](https://www.kali.org/tools/grokevt/#grokevt-ripdll) |
| `hfind` | Lookup hash dalam database (Sleuth Kit) | [↗](https://www.kali.org/tools/sleuthkit/#hfind) |
| `icat` | Ekstrak isi file berdasarkan inode (Sleuth Kit) | [↗](https://www.kali.org/tools/sleuthkit/#icat) |
| `ifind` | Temukan inode dari blok atau nama (Sleuth Kit) | [↗](https://www.kali.org/tools/sleuthkit/#ifind) |
| `ils` | Daftar entri inode (Sleuth Kit) | [↗](https://www.kali.org/tools/sleuthkit/#ils) |
| `img_cat` | Tampilkan isi mentah image (Sleuth Kit) | [↗](https://www.kali.org/tools/sleuthkit/#img_cat) |
| `img_stat` | Info image forensik (Sleuth Kit) | [↗](https://www.kali.org/tools/sleuthkit/#img_stat) |
| `istat` | Tampilkan detail sebuah inode (Sleuth Kit) | [↗](https://www.kali.org/tools/sleuthkit/#istat) |
| `jcat` | Tampilkan isi journal filesystem (Sleuth Kit) | [↗](https://www.kali.org/tools/sleuthkit/#jcat) |
| `jls` | Daftar entri journal filesystem (Sleuth Kit) | [↗](https://www.kali.org/tools/sleuthkit/#jls) |
| `mactime` | Bangun timeline aktivitas file (Sleuth Kit) | [↗](https://www.kali.org/tools/sleuthkit/#mactime) |
| `mmcat` | Ekstrak isi sebuah partisi (Sleuth Kit) | [↗](https://www.kali.org/tools/sleuthkit/#mmcat) |
| `mmls` | Tampilkan layout partisi (Sleuth Kit) | [↗](https://www.kali.org/tools/sleuthkit/#mmls) |
| `mmstat` | Info tabel partisi (Sleuth Kit) | [↗](https://www.kali.org/tools/sleuthkit/#mmstat) |
| `sigfind` | Cari signature biner di dalam file | [↗](https://www.kali.org/tools/sleuthkit/#sigfind) |
| `sorter` | Kategorikan file berdasarkan tipe (Sleuth Kit) | [↗](https://www.kali.org/tools/sleuthkit/#sorter) |
| `srch_strings` | Ekstrak string dari file biner (Sleuth Kit) | [↗](https://www.kali.org/tools/sleuthkit/#srch_strings) |
| `tsk_comparedir` | Bandingkan direktori dengan image (Sleuth Kit) | [↗](https://www.kali.org/tools/sleuthkit/#tsk_comparedir) |
| `tsk_gettimes` | Ekstrak data waktu untuk timeline (Sleuth Kit) | [↗](https://www.kali.org/tools/sleuthkit/#tsk_gettimes) |
| `tsk_loaddb` | Muat metadata image ke database (Sleuth Kit) | [↗](https://www.kali.org/tools/sleuthkit/#tsk_loaddb) |
| `tsk_recover` | Pulihkan file dari image (Sleuth Kit) | [↗](https://www.kali.org/tools/sleuthkit/#tsk_recover) |

| Tool | Fungsi | Dok |
|------|--------|-----|
| `autopsy` | Platform forensik digital (GUI Sleuth Kit) | [↗](https://www.kali.org/tools/autopsy/#autopsy-1) |
| `binwalk` | Analisis & ekstrak isi image firmware | [↗](https://www.kali.org/tools/binwalk/#binwalk-1) |
| `binwalk3` | Binwalk versi 3 | [↗](https://www.kali.org/tools/binwalk3/#binwalk3-1) |
| `bulk_extractor` | Ekstrak email/URL/nomor kartu dari image mentah | [↗](https://www.kali.org/tools/bulk-extractor/#bulk_extractor) |
| `chkrootkit` | Deteksi rootkit pada sistem Linux | [↗](https://www.kali.org/tools/chkrootkit/#chkrootkit-1) |
| `foremost` | Carving file berdasarkan header/footer | [↗](https://www.kali.org/tools/foremost/#foremost-1) |
| `galleta` | Analisis cookie Internet Explorer | [↗](https://www.kali.org/tools/galleta/#galleta-1) |
| `hashdeep` | Hashing rekursif & audit integritas berkas | [↗](https://www.kali.org/tools/hashdeep/#hashdeep-1) |
| `rkhunter` | Pemburu rootkit & backdoor Linux | [↗](https://www.kali.org/tools/rkhunter/#rkhunter-1) |
| `ssdeep` | Fuzzy hashing untuk mengukur kemiripan file | [↗](https://www.kali.org/tools/ssdeep/#ssdeep-1) |
| `unhide` | Temukan proses & port tersembunyi (anti-rootkit) | [↗](https://www.kali.org/tools/unhide/#unhide-1) |
| `xplico-webui-start` | Jalankan Xplico (analisis forensik jaringan) | [↗](https://www.kali.org/tools/xplico/#xplico-webui-start) |
| `yara` | Pencocokan pola untuk klasifikasi & identifikasi malware | [↗](https://www.kali.org/tools/yara/#yara-1) |


## Services and Other Tools


### Reporting Tools

| Tool | Fungsi | Dok |
|------|--------|-----|
| `cherrytree` | Aplikasi pencatatan hierarkis untuk dokumentasi | [↗](https://www.kali.org/tools/cherrytree/#cherrytree-1) |
| `dradis-start` | Jalankan platform pelaporan kolaboratif Dradis | [↗](https://www.kali.org/tools/dradis/#dradis-start) |
| `faraday-start` | Jalankan platform manajemen pentest Faraday | [↗](https://www.kali.org/tools/python-faraday/#faraday-start) |
| `maltego` | Platform OSINT & analisis grafik tautan | [↗](https://www.kali.org/tools/maltego/#maltego-1) |
| `obsidian` | Aplikasi catatan berbasis Markdown | [↗](https://www.kali.org/tools/obsidian/#obsidian-1) |
| `pipal` | Analisis statistik pola & kebiasaan password | [↗](https://www.kali.org/tools/pipal/#pipal-1) |
| `recordmydesktop` | Rekam aktivitas layar desktop | [↗](https://www.kali.org/tools/recordmydesktop/#recordmydesktop-1) |
| `redeye-start` | Jalankan RedEye untuk manajemen data pentest | [↗](https://www.kali.org/tools/redeye/#redeye-start) |
| `cutycapt` | Tangkapan layar halaman web ke berkas gambar | [↗](https://www.kali.org/tools/cutycapt/#cutycapt-1) |
| `eyewitness` | Screenshot massal situs web & layanan | [↗](https://www.kali.org/tools/eyewitness/#eyewitness-1) |
| `witnessme` | Screenshot web massal berbasis Python | [↗](https://www.kali.org/tools/witnessme/#witnessme-1) |


### Laboratories

| Tool | Fungsi | Dok |
|------|--------|-----|
| `juice-shop-start` | Jalankan lab aplikasi rentan OWASP Juice Shop | [↗](https://www.kali.org/tools/juice-shop/#juice-shop-start) |
| `dvwa-start` | Jalankan lab aplikasi rentan DVWA | [↗](https://www.kali.org/tools/dvwa/#dvwa-start) |


### System Services

| Tool | Fungsi | Dok |
|------|--------|-----|
| `beef-xss-start` | Jalankan layanan BeEF (Browser Exploitation Framework) | [↗](https://www.kali.org/tools/beef-xss/#beef-xss-start) |
| `beef-xss-stop` | Hentikan layanan beef xss | [↗](https://www.kali.org/tools/beef-xss/#beef-xss-stop) |
| `defectdojo-start` | Jalankan platform manajemen kerentanan DefectDojo | [↗](https://www.kali.org/tools/defectdojo/#defectdojo-start) |
| `defectdojo-stop` | Hentikan layanan defectdojo | [↗](https://www.kali.org/tools/defectdojo/#defectdojo-stop) |
| `dradis-start` | Jalankan platform pelaporan kolaboratif Dradis | [↗](https://www.kali.org/tools/dradis/#dradis-start) |
| `dradis-stop` | Hentikan layanan dradis | [↗](https://www.kali.org/tools/dradis/#dradis-stop) |
| `dvwa-start` | Jalankan lab aplikasi rentan DVWA | [↗](https://www.kali.org/tools/dvwa/#dvwa-start) |
| `dvwa-stop` | Hentikan layanan dvwa | [↗](https://www.kali.org/tools/dvwa/#dvwa-stop) |
| `faraday-start` | Jalankan platform manajemen pentest Faraday | [↗](https://www.kali.org/tools/python-faraday/#faraday-start) |
| `faraday-stop` | Hentikan layanan faraday | [↗](https://www.kali.org/tools/python-faraday/#faraday-stop) |
| `gophish-start` | Jalankan layanan kampanye phishing GoPhish | [↗](https://www.kali.org/tools/gophish/#gophish-start) |
| `gophish-stop` | Hentikan layanan gophish | [↗](https://www.kali.org/tools/gophish/#gophish-stop) |
| `gvm-check-setup` | Periksa instalasi GVM/OpenVAS | [↗](https://www.kali.org/tools/gvm/#gvm-check-setup) |
| `gvm-setup` | Siapkan & konfigurasi GVM/OpenVAS | [↗](https://www.kali.org/tools/gvm/#gvm-setup) |
| `gvm-start` | Jalankan Greenbone Vulnerability Management (OpenVAS) | [↗](https://www.kali.org/tools/gvm/#gvm-start) |
| `gvm-stop` | Hentikan layanan gvm | [↗](https://www.kali.org/tools/gvm/#gvm-stop) |
| `juice-shop-start` | Jalankan lab aplikasi rentan OWASP Juice Shop | [↗](https://www.kali.org/tools/juice-shop/#juice-shop-start) |
| `juice-shop-stop` | Hentikan layanan juice shop | [↗](https://www.kali.org/tools/juice-shop/#juice-shop-stop) |
| `portspoof-start` | Jalankan Portspoof untuk mengelabui pemindai port | [↗](https://www.kali.org/tools/portspoof/#portspoof-start) |
| `portspoof-stop` | Hentikan layanan portspoof | [↗](https://www.kali.org/tools/portspoof/#portspoof-stop) |
| `redeye-start` | Jalankan RedEye untuk manajemen data pentest | [↗](https://www.kali.org/tools/redeye/#redeye-start) |
| `redeye-stop` | Hentikan layanan redeye | [↗](https://www.kali.org/tools/redeye/#redeye-stop) |
| `starkiller-start` | Antarmuka GUI untuk PowerShell Empire (Starkiller) | [↗](https://www.kali.org/tools/powershell-empire/#starkiller-start) |
| `starkiller-stop` | Hentikan layanan starkiller | [↗](https://www.kali.org/tools/powershell-empire/#starkiller-stop) |
| `thehive-start` | Jalankan platform respons insiden TheHive | — |
| `thehive-stop` | Hentikan layanan thehive | — |
| `xplico-webui-start` | Jalankan Xplico (analisis forensik jaringan) | [↗](https://www.kali.org/tools/xplico/#xplico-webui-start) |
| `xplico-webui-stop` | Hentikan layanan xplico webui | [↗](https://www.kali.org/tools/xplico/#xplico-webui-stop) |

| Tool | Fungsi | Dok |
|------|--------|-----|
| `arsenal-ng` | Peluncur perintah pentest cepat berbasis cheatsheet | [↗](https://www.kali.org/tools/arsenal-ng/#arsenal-ng-1) |
| `code-oss` | Editor kode (VS Code OSS) untuk menulis tooling/skrip | [↗](https://www.kali.org/tools/code-oss/#code-oss-1) |
| `gemini-cli` | Asisten AI baris perintah (Google Gemini) | [↗](https://www.kali.org/tools/gemini-cli/#gemini-cli-1) |
| `hexstrike_server` | Server orkestrasi tool keamanan untuk agent AI | [↗](https://www.kali.org/tools/hexstrike-ai/#hexstrike_server) |
| `kali-tweaks` | Utilitas konfigurasi & penyetelan Kali Linux | [↗](https://www.kali.org/tools/kali-tweaks/#kali-tweaks-1) |
| `pwsh` | PowerShell untuk Linux | [↗](https://www.kali.org/tools/powershell/#pwsh-1) |
| `root-terminal` | Terminal dengan hak akses root | — |
| `snapper-gui` | Kelola snapshot filesystem Btrfs (GUI) | — |
| `shell-gpt` | Asisten AI (GPT) di dalam terminal | [↗](https://www.kali.org/tools/shell-gpt/#shell-gpt) |
| `tailscale` | VPN mesh berbasis WireGuard | [↗](https://www.kali.org/tools/tailscale/#tailscale-1) |
