# DATA CENTER FOUNDATION

## Panduan Belajar Data Center & IT Infrastructure Technician --- Module 01--13

**Nama:** Fahmi Riansyah\
**Fokus:** Data Center & IT Infrastructure Technician\
**Bahasa:** Indonesia\
**Tujuan:** Bahan belajar pribadi, referensi operasional awal, dan
dokumentasi portofolio GitHub.

> **Catatan penggunaan dan akurasi**
>
> Dokumen ini merangkum dan menyusun materi pembelajaran Data Center
> Foundation Module 01--13 berdasarkan materi percakapan yang tersedia.
> Beberapa bagian yang dahulu hanya berupa roadmap/topik disusun kembali
> menjadi materi belajar yang utuh agar menjadi satu handbook yang
> konsisten. Nilai teknis, desain, urutan operasi, alarm, batas
> suhu/kelembapan, lux, retensi CCTV, dan prosedur switching dapat
> berbeda menurut desain fasilitas, standar yang diadopsi, manual OEM,
> serta SOP lokasi.
>
> **Catatan gambar:** Pada percakapan sebelumnya, pembuatan gambar
> ilustrasi utama mengalami error sehingga tidak ada file gambar hasil
> generate yang berhasil diberikan. Karena itu dokumen ini tidak
> mengklaim menyertakan gambar lama yang sebenarnya tidak tersedia.
> Sebagai gantinya, dokumen menyertakan diagram visual berbasis
> **Mermaid** yang dapat dirender langsung oleh GitHub. Diagram ini
> menggambarkan jalur listrik, HVAC, aliran udara, jaringan, keamanan,
> fire protection, dan monitoring.

------------------------------------------------------------------------

## Daftar Isi

-   [Gambaran Besar Data Center](#gambaran-besar-data-center)
-   [Module 01 --- Introduction to Data
    Center](#module-01--introduction-to-data-center)
-   [Module 02 --- Data Center and
    Business](#module-02--data-center-and-business)
-   [Module 03 --- Data Center Standards and
    Ratings](#module-03--data-center-standards-and-ratings)
-   [Module 04 --- Data Center Site
    Selection](#module-04--data-center-site-selection)
-   [Module 05 --- Data Center Facilities
    Areas](#module-05--data-center-facilities-areas)
-   [Module 06 --- Data Center Topology
    Designs](#module-06--data-center-topology-designs)
-   [Module 07 --- Power
    Infrastructure](#module-07--power-infrastructure)
-   [Module 08 --- Lighting and Emergency
    Lighting](#module-08--lighting-and-emergency-lighting)
-   [Module 09 --- Cooling
    Infrastructure](#module-09--cooling-infrastructure)
-   [Module 10 --- ICT and Network
    Infrastructure](#module-10--ict-and-network-infrastructure)
-   [Module 11 --- Data Center
    Security](#module-11--data-center-security)
-   [Module 12 --- Fire Detection and
    Suppression](#module-12--fire-detection-and-suppression)
-   [Module 13 --- Monitoring and
    Reporting](#module-13--monitoring-and-reporting)
-   [Final Summary](#final-summary)
-   [Lampiran --- Checklist dan Latihan
    Gabungan](#lampiran--checklist-dan-latihan-gabungan)

------------------------------------------------------------------------

# Gambaran Besar Data Center

## 1. Apa itu Data Center?

Data Center adalah fasilitas yang dirancang untuk menempatkan,
mengoperasikan, melindungi, dan menghubungkan perangkat teknologi
informasi seperti server, storage, perangkat jaringan, serta sistem
pendukungnya.

Data Center bukan hanya ruangan yang berisi rak server. Agar perangkat
IT dapat beroperasi secara kontinu, fasilitas membutuhkan:

1.  **Electrical infrastructure** --- menyediakan daya listrik yang
    stabil dan memiliki sistem cadangan.
2.  **Mechanical/HVAC infrastructure** --- membuang panas yang
    dihasilkan perangkat IT.
3.  **ICT/network infrastructure** --- menghubungkan server, storage,
    jaringan internal, dan jaringan eksternal.
4.  **Fire protection** --- mendeteksi dan menangani risiko kebakaran.
5.  **Physical security** --- mengendalikan akses manusia dan melindungi
    aset.
6.  **Monitoring and control** --- memantau kondisi fasilitas dan
    memberikan alarm.
7.  **Operational processes** --- SOP, MOP, EOP, preventive maintenance,
    incident handling, dan shift handover.

## 2. Peta hubungan seluruh infrastruktur

``` mermaid
flowchart TB
    DC["DATA CENTER FACILITY"]

    DC --> P["Electrical / Power"]
    DC --> C["Mechanical / Cooling"]
    DC --> IT["ICT / Network"]
    DC --> F["Fire Detection & Suppression"]
    DC --> S["Physical Security"]
    DC --> M["Monitoring: DCIM / BMS / EMS / NMS"]
    DC --> O["Operations: SOP / MOP / EOP"]

    P --> P1["Utility / Generator"]
    P --> P2["MV / Transformer / LV"]
    P --> P3["UPS / Battery"]
    P --> P4["PDU / RPP / Rack PDU"]
    P4 --> IT

    C --> C1["Chiller / DX System"]
    C --> C2["Pump / Cooling Tower"]
    C --> C3["CRAC / CRAH / AHU"]
    C3 --> C4["Cold Aisle → IT Rack → Hot Aisle"]
    IT --> C4

    M --> M1["Sensors / Controllers"]
    M1 --> M2["Alarm / Dashboard / Reports"]
    O --> M2
```

## 3. Alur listrik secara umum

> Diagram berikut adalah contoh arsitektur konseptual. Konfigurasi
> aktual dapat berbeda, misalnya lokasi ATS, generator, UPS, static
> bypass, transformer, dan sistem A/B power.

``` mermaid
flowchart TD
    U["Utility / PLN"] --> MV["MV Switchgear"]
    G["Diesel Generator"] --> ATS["ATS / Synchronizing System"]
    MV --> T["Transformer"]
    T --> LV["LV Main Switchboard"]
    LV --> ATS
    ATS --> UPS["UPS Rectifier / DC Bus / Inverter"]
    BAT["Battery Bank"] <--> UPS
    UPS --> PDU["PDU / Power Distribution"]
    PDU --> RPP["RPP / Branch Circuit"]
    RPP --> RPDU["Rack PDU A / B"]
    RPDU --> SERVER["Server / Storage / Network Equipment"]
```

**Cara membaca:** - Sumber normal berasal dari utility. - Generator
menyediakan sumber cadangan ketika sumber normal gagal. - Transformer
menyesuaikan level tegangan sesuai kebutuhan sistem. - LV switchboard
mendistribusikan daya tegangan rendah. - UPS menjaga suplai tanpa jeda
yang berarti ketika sumber normal terganggu, sesuai desain dan
kapasitasnya. - Battery menyuplai energi DC ke inverter UPS ketika
diperlukan. - PDU/RPP/rack PDU membagikan daya ke beban IT.

## 4. Alur HVAC dan sirkulasi udara

Ada dua konsep yang perlu dibedakan: - **Chilled-water system:** chiller
menghasilkan chilled water yang dialirkan menuju CRAH atau cooling
coil. - **DX system:** refrigeran bersirkulasi langsung melalui komponen
refrigerasi seperti evaporator dan condenser.

``` mermaid
flowchart TD
    CH["Chiller"] -->|Chilled water supply| PUMP["Chilled Water Pump"]
    PUMP --> CRAH["CRAH Cooling Coil"]
    CRAH -->|Chilled water return| CH

    CRAH -->|Supply cold air| COLD["Cold Aisle"]
    COLD --> RACK["Server Rack"]
    RACK -->|Hot exhaust air| HOT["Hot Aisle"]
    HOT --> RETURN["Return Air Path"]
    RETURN --> CRAH
```

``` mermaid
flowchart LR
    COLD["COLD AISLE\nUdara dingin"] --> FRONT["Bagian depan server"]
    FRONT --> SERVER["Server: fan menarik udara"]
    SERVER --> HEAT["Komponen IT menghasilkan panas"]
    HEAT --> REAR["Bagian belakang server"]
    REAR --> HOT["HOT AISLE\nUdara panas"]
    HOT --> RETURN["Return air ke unit pendingin"]
```

**Prinsip penting:** udara dingin diarahkan ke sisi intake server, lalu
udara panas dari exhaust server dikumpulkan dan dikembalikan ke sistem
pendingin. Hot aisle/cold aisle containment membantu mengurangi
pencampuran udara panas dan dingin.

## 5. Alur jaringan dan data

``` mermaid
flowchart LR
    ISP1["Carrier / ISP A"] --> EDGE["Edge Router"]
    ISP2["Carrier / ISP B"] --> EDGE
    EDGE --> FW["Firewall"]
    FW --> CORE["Core / Spine Switch"]
    CORE --> TOR["ToR / Leaf Switch"]
    TOR --> SERVER["Server"]
    SERVER --> STORAGE["Storage"]
    SERVER --> APP["Application / Database"]
    CLIENT["User / Customer"] <--> ISP1
```

Jalur jaringan aktual bergantung pada arsitektur, misalnya leaf-spine,
three-tier, ToR, EoR, atau desain hybrid.

## 6. Siklus operasi Data Center

``` mermaid
flowchart TD
    PLAN["Plan & Design"] --> BUILD["Build & Install"]
    BUILD --> TEST["Testing & Commissioning"]
    TEST --> HAND["Handover"]
    HAND --> MON["Monitor 24/7"]
    MON --> MAINT["Preventive / Predictive Maintenance"]
    MAINT --> INC["Incident / Fault Handling"]
    INC --> RCA["Root Cause Analysis"]
    RCA --> IMP["Corrective Action & Improvement"]
    IMP --> MON
```

------------------------------------------------------------------------

# Module 01 --- Introduction to Data Center

## 1. Learning objectives

Setelah mempelajari modul ini, peserta diharapkan mampu: - Menjelaskan
pengertian dan tujuan Data Center. - Mengenali tipe Data Center. -
Mengidentifikasi komponen utama fasilitas. - Memahami perbedaan IT
equipment dan facility infrastructure. - Menjelaskan gambaran dasar alur
listrik, pendinginan, dan jaringan.

## 2. Sejarah singkat

Pada awal perkembangan komputer, sistem komputasi berukuran besar dan
membutuhkan ruangan khusus, suplai daya, pendinginan, serta kontrol
lingkungan. Seiring berkembangnya server, virtualisasi, cloud computing,
dan kebutuhan layanan digital, Data Center berkembang menjadi fasilitas
dengan sistem redundansi, monitoring, keamanan, dan operasi 24/7.

## 3. Jenis Data Center

  -----------------------------------------------------------------------
  Jenis                   Penjelasan              Contoh kebutuhan
  ----------------------- ----------------------- -----------------------
  Enterprise Data Center  Dimiliki/dioperasikan   Bank, perusahaan besar
                          organisasi untuk        
                          kebutuhan internal      

  Colocation              Pelanggan menyewa       Perusahaan yang tidak
                          ruang, rack, daya, dan  membangun fasilitas
                          konektivitas            sendiri

  Hyperscale              Fasilitas sangat besar  Cloud provider
                          untuk layanan cloud dan 
                          platform skala global   

  Edge Data Center        Fasilitas lebih dekat   Telekomunikasi, IoT
                          ke pengguna/perangkat   
                          untuk mengurangi        
                          latency                 

  Managed Data Center     Operasional tertentu    Organisasi yang
                          dikelola penyedia       melakukan outsourcing
                          layanan                 
  -----------------------------------------------------------------------

## 4. Komponen utama

### A. IT equipment

-   Server: menjalankan aplikasi, layanan, dan workload.
-   Storage: menyimpan data.
-   Switch: menghubungkan perangkat dalam jaringan.
-   Router: meneruskan paket antarjaringan.
-   Firewall: mengontrol lalu lintas berdasarkan kebijakan keamanan.
-   Rack/cabinet: tempat pemasangan perangkat.

### B. Facility infrastructure

-   Utility/PLN dan generator.
-   Transformer dan switchgear.
-   UPS dan battery.
-   PDU/RPP/rack PDU.
-   Chiller, CRAC/CRAH, pump, cooling tower.
-   Fire detection dan suppression.
-   CCTV, access control, dan perimeter security.
-   DCIM, BMS, EMS, NMS.

## 5. Perbedaan IT load dan facility load

-   **IT load:** energi yang digunakan perangkat IT, seperti server,
    storage, dan network.
-   **Facility load:** energi untuk mendukung operasi fasilitas, seperti
    pendinginan, UPS losses, pompa, pencahayaan, dan sistem pendukung
    lainnya.

## 6. Istilah dasar

  Istilah         Makna
  --------------- --------------------------------------------------------
  Rack            Kabinet untuk memasang perangkat
  Rack Unit (U)   Satuan tinggi perangkat; 1U = 44,45 mm
  IT Load         Beban daya perangkat IT
  Redundancy      Penyediaan komponen/jalur cadangan
  Availability    Tingkat ketersediaan layanan
  Downtime        Periode layanan tidak tersedia
  PUE             Perbandingan total energi fasilitas terhadap energi IT

## 7. Contoh sederhana

Sebuah Data Center memiliki: - 10 rack server. - Dua jalur distribusi
daya A dan B. - UPS untuk menjaga suplai daya. - Generator sebagai
sumber cadangan. - CRAH untuk mengalirkan udara dingin. - Sensor suhu
dan kelembapan. - CCTV dan access control.

Jika listrik utility terputus, UPS menjaga suplai sementara generator
mulai beroperasi. Pada saat yang sama, sistem monitoring mengirim alarm
kepada operator. Sistem pendinginan juga harus tetap bekerja sesuai
desain agar temperatur ruang IT terkendali.

## 8. Checklist pemahaman

-   [ ] Dapat menjelaskan apa itu Data Center.
-   [ ] Dapat membedakan IT equipment dan facility equipment.
-   [ ] Dapat menyebutkan lima jenis Data Center.
-   [ ] Memahami fungsi UPS, generator, PDU, dan cooling system.
-   [ ] Memahami bahwa Data Center merupakan gabungan sistem yang saling
    bergantung.

## 9. Latihan soal

1.  Apa fungsi utama Data Center?
2.  Apa perbedaan Enterprise Data Center dan Colocation?
3.  Sebutkan lima contoh perangkat IT.
4.  Apa perbedaan IT load dan facility load?
5.  Mengapa Data Center membutuhkan sistem pendinginan?
6.  Apa fungsi rack?
7.  Apa yang dimaksud redundancy?
8.  Mengapa monitoring diperlukan selama 24 jam?

### Kunci ringkas

1.  Menyediakan lingkungan yang aman dan andal untuk menjalankan serta
    menghubungkan sistem IT.
2.  Enterprise dimiliki/dioperasikan organisasi; colocation menyediakan
    fasilitas yang disewa pelanggan.
3.  Server, storage, switch, router, firewall.
4.  IT load adalah konsumsi perangkat IT; facility load adalah konsumsi
    sistem pendukung.
5.  Perangkat IT menghasilkan panas yang harus dibuang.
6.  Menempatkan dan mengorganisasi perangkat.
7.  Penyediaan jalur atau komponen cadangan.
8.  Untuk mendeteksi kondisi abnormal dan menjaga layanan.

### Interview questions

-   What is a data center?
-   What are the main components of a data center?
-   What is the difference between IT equipment and facility equipment?
-   Why does a data center require redundancy?
-   What is the role of a data center technician?

------------------------------------------------------------------------

# Module 02 --- Data Center and Business

## 1. Hubungan Data Center dengan bisnis

Data Center mendukung layanan digital dan proses bisnis. Gangguan
fasilitas dapat berdampak pada: - Aplikasi tidak dapat diakses. -
Transaksi gagal. - Kehilangan produktivitas. - Gangguan komunikasi. -
Kerugian finansial dan reputasi. - Potensi pelanggaran kewajiban layanan
atau regulasi.

## 2. Business continuity

**Business Continuity** adalah kemampuan organisasi untuk mempertahankan
atau memulihkan proses bisnis ketika terjadi gangguan.

Konsep yang berkaitan:

  -----------------------------------------------------------------------
  Istilah                             Penjelasan
  ----------------------------------- -----------------------------------
  BCP                                 Business Continuity Plan: rencana
                                      menjaga kelangsungan bisnis

  DRP                                 Disaster Recovery Plan: rencana
                                      pemulihan sistem/layanan setelah
                                      bencana

  RTO                                 Recovery Time Objective: target
                                      waktu pemulihan

  RPO                                 Recovery Point Objective: batas
                                      kehilangan data yang dapat diterima
                                      berdasarkan waktu

  SLA                                 Service Level Agreement:
                                      kesepakatan tingkat layanan
  -----------------------------------------------------------------------

**Contoh:** jika RTO suatu aplikasi adalah 2 jam, targetnya adalah
layanan dipulihkan dalam waktu maksimal 2 jam setelah gangguan, sesuai
definisi dan cakupan yang disepakati. Jika RPO 15 menit, target
kehilangan data maksimal setara 15 menit perubahan data.

## 3. Availability dan downtime

Rumus availability:

\[ Availability = `\frac{Uptime}{Uptime + Downtime}`{=tex}
`\times 100`{=tex}% \]

Contoh: dalam periode 30 hari, layanan mengalami downtime 30 menit.

Total waktu = 30 × 24 × 60 = 43.200 menit.

Availability = (43.200 − 30) / 43.200 × 100% ≈ **99,9306%**.

Angka SLA dan metode pengukuran harus mengikuti kontrak layanan.

## 4. Peran Data Center Technician

Tugas umum: - Memantau kondisi fasilitas. - Melakukan inspeksi visual. -
Mencatat parameter operasional. - Menindaklanjuti alarm sesuai SOP. -
Mendampingi vendor/kontraktor. - Melaksanakan preventive maintenance
sesuai kompetensi dan otorisasi. - Membuat laporan shift. - Melakukan
eskalasi saat menemukan kondisi abnormal.

## 5. Contoh skenario bisnis

Sebuah layanan pembayaran mengalami gangguan karena salah satu jalur
daya bermasalah. Technician tidak boleh langsung melakukan switching
tanpa kewenangan. Langkah awal adalah memastikan keselamatan, memeriksa
alarm dan status yang diizinkan, menghubungi pihak berwenang, mengikuti
EOP/SOP, mencatat waktu serta kondisi, lalu mendukung pemulihan dan
dokumentasi.

## 6. Latihan soal

1.  Apa tujuan Business Continuity?
2.  Apa perbedaan BCP dan DRP?
3.  Apa arti RTO?
4.  Apa arti RPO?
5.  Mengapa SLA penting?
6.  Jika downtime meningkat, apa dampaknya terhadap bisnis?
7.  Sebutkan empat tanggung jawab technician.
8.  Mengapa pencatatan shift penting?

### Kunci ringkas

1.  Menjaga proses bisnis tetap berjalan saat gangguan.
2.  BCP menjaga kelangsungan bisnis; DRP berfokus pada pemulihan
    sistem/layanan.
3.  Target waktu pemulihan.
4.  Target batas kehilangan data berdasarkan waktu.
5.  Menetapkan ekspektasi dan ukuran layanan.
6.  Layanan terganggu, potensi kerugian dan reputasi.
7.  Monitoring, inspeksi, pencatatan, eskalasi, maintenance sesuai
    otorisasi.
8.  Menjaga kesinambungan informasi antarshift.

### Interview questions

-   What is the difference between RTO and RPO?
-   Why is uptime important for a data center?
-   What should a technician do when a critical alarm occurs?
-   Why is shift handover important?

------------------------------------------------------------------------

# Module 03 --- Data Center Standards and Ratings

## 1. Mengapa standar diperlukan?

Standar membantu menetapkan persyaratan desain, instalasi, keselamatan,
pengujian, operasi, dan pemeliharaan. Standar bukan pengganti desain
engineering atau SOP lokasi.

## 2. Standar dan kerangka yang umum dijumpai

  -----------------------------------------------------------------------
  Standar/kerangka                    Area utama
  ----------------------------------- -----------------------------------
  ANSI/TIA-942                        Infrastruktur telekomunikasi dan
                                      fasilitas Data Center

  Uptime Institute Tier Standard      Topologi dan kemampuan
                                      infrastruktur fasilitas terkait
                                      availability

  ISO/IEC 22237                       Fasilitas dan infrastruktur Data
                                      Center

  ISO/IEC 27001                       Sistem manajemen keamanan informasi

  ASHRAE Thermal Guidelines           Kondisi lingkungan termal untuk
                                      perangkat IT

  NFPA                                Berbagai aspek fire protection dan
                                      life safety

  IEC                                 Standar elektroteknik

  TIA-568                             Structured cabling

  TIA-606                             Administrasi dan labeling
                                      infrastruktur telekomunikasi

  TIA-607                             Grounding dan bonding
                                      telekomunikasi

  GB 50174                            Standar desain Data Center di
                                      Tiongkok
  -----------------------------------------------------------------------

Edisi standar dan ruang lingkup penerapan perlu diverifikasi pada
dokumen resmi yang berlaku untuk proyek.

## 3. Uptime Tier --- konsep umum

  -----------------------------------------------------------------------
  Tier                    Konsep umum             Gambaran
  ----------------------- ----------------------- -----------------------
  Tier I                  Basic Capacity          Kapasitas dasar, jalur
                                                  distribusi tidak
                                                  memiliki redundansi
                                                  penuh

  Tier II                 Redundant Capacity      Memiliki komponen
                          Components              kapasitas redundan,
                                                  tetapi jalur distribusi
                                                  masih memiliki
                                                  keterbatasan

  Tier III                Concurrently            Komponen/jalur tertentu
                          Maintainable            dapat dipelihara tanpa
                                                  menghentikan beban IT,
                                                  sesuai persyaratan
                                                  desain

  Tier IV                 Fault Tolerant          Dirancang untuk tetap
                                                  beroperasi saat terjadi
                                                  satu kegagalan
                                                  tertentu, sesuai
                                                  persyaratan standar
  -----------------------------------------------------------------------

**Penting:** Tier bukan sekadar jumlah UPS atau generator. Penilaian
memperhatikan keseluruhan topologi, jalur distribusi, komponen, dan
kriteria standar. Jangan menyamakan Tier dengan klaim uptime tertentu
tanpa melihat definisi dan sertifikasi yang relevan.

## 4. N, N+1, 2N, dan 2N+1

-   **N:** kapasitas yang dibutuhkan untuk mendukung beban.
-   **N+1:** kapasitas N ditambah satu komponen cadangan.
-   **2N:** dua sistem/jalur independen, masing-masing dirancang untuk
    mendukung kebutuhan beban sesuai desain.
-   **2N+1:** dua sistem dengan tambahan redundansi komponen sesuai
    arsitektur.

Contoh: jika beban membutuhkan tiga unit pendingin, N = 3. Konfigurasi
N+1 dapat berarti empat unit, dengan kapasitas satu unit sebagai
cadangan. Ini hanya contoh konseptual; kapasitas aktual harus dihitung
berdasarkan engineering.

## 5. Redundancy vs resilience

-   **Redundancy:** menyediakan komponen/jalur cadangan.
-   **Resilience:** kemampuan sistem untuk bertahan, pulih, atau tetap
    menyediakan layanan saat gangguan.
-   Redundancy tidak otomatis menjamin resilience jika jalur cadangan
    memiliki common point of failure.

## 6. Latihan soal

1.  Mengapa Data Center membutuhkan standar?
2.  Apa fokus TIA-942?
3.  Apa fokus ISO/IEC 27001?
4.  Apa perbedaan N dan N+1?
5.  Apa makna 2N?
6.  Apa konsep utama Tier III?
7.  Mengapa dua UPS belum tentu berarti dua jalur independen?
8.  Apa yang dimaksud common point of failure?

### Kunci ringkas

1.  Konsistensi, keselamatan, keandalan, dan kesesuaian persyaratan.
2.  Infrastruktur telekomunikasi dan fasilitas Data Center.
3.  Sistem manajemen keamanan informasi.
4.  N adalah kebutuhan kapasitas; N+1 menambahkan satu komponen
    redundan.
5.  Dua sistem/jalur independen sesuai desain.
6.  Concurrent maintainability.
7.  Keduanya mungkin berbagi panel, transformer, kabel, atau titik
    kegagalan lain.
8.  Satu titik yang dapat menggagalkan beberapa jalur sekaligus.

### Interview questions

-   Explain N, N+1, and 2N.
-   What is concurrent maintainability?
-   Why does redundancy need independent paths?
-   What is the purpose of TIA-942?

------------------------------------------------------------------------

# Module 04 --- Data Center Site Selection

## 1. Tujuan pemilihan lokasi

Lokasi Data Center harus mendukung keselamatan, keandalan daya,
konektivitas, pendinginan, keamanan, akses operasional, serta
kemungkinan ekspansi.

## 2. Faktor pemilihan lokasi

### A. Risiko geografis dan bencana

Periksa: - Risiko banjir dan genangan. - Gempa bumi. - Longsor. -
Kebakaran hutan. - Petir dan badai. - Risiko lingkungan sekitar. -
Riwayat bencana dan akses evakuasi.

### B. Risiko banjir

Hal yang diperiksa: - Elevasi tapak terhadap area sekitar. - Drainase. -
Jalur aliran air. - Proteksi pintu dan penetrasi bangunan. - Sump pit
dan sump pump. - Alarm level air dan sensor kebocoran. - Sumber daya
cadangan untuk sistem pompa bila disyaratkan desain.

Komponen sump pump dapat mencakup sump pit, pompa, pipa discharge, check
valve, float/level sensor, panel kontrol, dan alarm. Pemeriksaan
dilakukan sesuai SOP, termasuk status pompa, alarm, kebocoran, dan
kondisi discharge.

### C. Gempa bumi

Perhatikan: - Desain struktur bangunan. - Seismic bracing. - Anchoring
rack dan peralatan. - Flexible connection pada pipa/kabel sesuai
desain. - Pengamanan baterai, panel, dan peralatan berat.

### D. Iklim dan lingkungan

Pertimbangkan suhu luar, kelembapan, curah hujan, angin, debu, kualitas
udara, dan ketersediaan air untuk sistem pendingin.

### E. Utility power

Evaluasi: - Kapasitas daya. - Kualitas dan stabilitas suplai. - Waktu
pemulihan gangguan. - Jalur masuk kabel. - Ketersediaan sumber
alternatif. - Kemungkinan jalur benar-benar independen.

### F. Konektivitas

Evaluasi: - Jumlah carrier/ISP. - Jalur fiber. - Route diversity. -
Latency ke pengguna dan lokasi lain. - Bandwidth dan skalabilitas. -
Carrier neutrality jika dibutuhkan.

Dua provider belum tentu memiliki jalur fisik yang berbeda. Perlu
verifikasi route diversity.

### G. Air dan pendinginan

Periksa ketersediaan air, kualitas air, kapasitas sistem, pembatasan
lingkungan, dan opsi pendinginan alternatif.

### H. Keamanan dan akses

Periksa perimeter, akses kendaraan, CCTV, access control, jarak dari
risiko eksternal, dan akses petugas darurat.

### I. Tanah dan bangunan

Periksa daya dukung tanah, floor loading, tinggi ruang, akses loading
dock, ruang ekspansi, dan jalur maintenance.

## 3. PUE

\[ PUE = `\frac{Total\ Facility\ Energy}{IT\ Equipment\ Energy}`{=tex}
\]

Contoh: total energi fasilitas 1.500 kWh dan energi IT 1.000 kWh.

PUE = 1.500 / 1.000 = **1,5**.

PUE lebih dekat ke 1 berarti overhead energi fasilitas relatif lebih
kecil. Perbandingan harus memperhatikan metode pengukuran, periode,
beban, dan kondisi lingkungan.

## 4. Contoh risk matrix

  Risiko            Kemungkinan      Dampak   Tindakan mitigasi
  ----------------- ---------------- -------- --------------------------------------
  Banjir            Sedang           Tinggi   Elevasi, drainase, sump pump, sensor
  Utility failure   Sedang           Tinggi   Generator, UPS, jalur alternatif
  Fiber cut         Sedang           Tinggi   Route diversity, multi-carrier
  Gempa             Rendah--sedang   Tinggi   Desain seismik dan anchoring
  Akses tidak sah   Sedang           Tinggi   Perimeter, CCTV, access control

## 5. Site inspection checklist

-   [ ] Riwayat banjir dan bencana telah diperiksa.
-   [ ] Kapasitas utility telah diverifikasi.
-   [ ] Jalur daya dan jalur fiber telah ditinjau.
-   [ ] Route diversity dikonfirmasi.
-   [ ] Ketersediaan air/pendinginan diperiksa.
-   [ ] Sistem drainase dan sump pump diperiksa.
-   [ ] Keamanan perimeter dievaluasi.
-   [ ] Akses kendaraan dan petugas darurat tersedia.
-   [ ] Kapasitas struktur dan ruang ekspansi diperiksa.

## 6. Latihan soal

1.  Sebutkan lima faktor site selection.
2.  Mengapa route diversity penting?
3.  Apa fungsi sump pump?
4.  Apa tujuan seismic bracing?
5.  Hitung PUE jika energi fasilitas 2.000 kWh dan IT 1.250 kWh.
6.  Mengapa dua ISP belum tentu memberikan redundansi jalur?
7.  Apa yang perlu diperiksa terkait floor loading?
8.  Mengapa akses petugas darurat penting?

### Kunci ringkas

1.  Bencana, daya, konektivitas, pendinginan, keamanan, struktur, akses.
2.  Mengurangi risiko satu kejadian memutus semua jalur.
3.  Mengeluarkan air dari area penampungan.
4.  Mengurangi risiko pergeseran/kerusakan peralatan saat gempa.
5.  2.000 / 1.250 = 1,6.
6.  Karena dapat berbagi duct, manhole, atau rute fisik yang sama.
7.  Kemampuan lantai menahan beban peralatan.
8.  Mendukung respons darurat dan keselamatan.

------------------------------------------------------------------------

# Module 05 --- Data Center Facilities Areas

## 1. Tujuan

Mengenali area-area fisik Data Center, fungsi masing-masing, serta batas
akses dan risiko operasionalnya.

## 2. Area utama

  -----------------------------------------------------------------------
  Area                                Fungsi
  ----------------------------------- -----------------------------------
  Data Hall / White Space             Tempat rack server, storage, dan
                                      perangkat IT

  MMR (Meet-Me Room)                  Titik interkoneksi carrier dan
                                      cross-connect

  Entrance Room                       Titik masuk layanan telekomunikasi
                                      ke fasilitas

  Electrical Room                     Area switchgear, panel, transformer
                                      atau peralatan listrik sesuai
                                      desain

  UPS Room                            Area UPS dan perangkat terkait

  Battery Room                        Area baterai jika dipisahkan dari
                                      UPS room

  Generator Yard/Room                 Area generator dan sistem
                                      pendukungnya

  Fuel Storage Area                   Penyimpanan bahan bakar sesuai
                                      persyaratan keselamatan

  Mechanical Plant Room               Area chiller, pump, heat exchanger,
                                      dan peralatan mekanikal

  CRAH/CRAC Area                      Area unit pendingin ruangan IT

  NOC                                 Network Operations Center untuk
                                      pemantauan jaringan/layanan

  SOC/Security Control Room           Pemantauan keamanan

  Loading Dock                        Penerimaan dan pengiriman peralatan

  Storage/Workshop                    Penyimpanan spare part dan
                                      pekerjaan teknis yang diizinkan

  Office/Support Area                 Area administrasi dan fasilitas
                                      staf
  -----------------------------------------------------------------------

## 3. Hubungan area

``` mermaid
flowchart TB
    ENTRY["Site Entrance"] --> SECURITY["Security Screening / Reception"]
    SECURITY --> OFFICE["Office / Support"]
    SECURITY --> NOC["NOC / Control Room"]
    SECURITY --> MMR["MMR / Entrance Room"]
    SECURITY --> TECH["Controlled Technical Areas"]

    TECH --> DATA["Data Hall"]
    TECH --> ELEC["Electrical / UPS / Battery Rooms"]
    TECH --> MECH["Mechanical Plant / Cooling"]
    TECH --> GEN["Generator / Fuel Area"]
    TECH --> FIRE["Fire System Equipment Area"]
    LOAD["Loading Dock"] --> STORAGE["Receiving / Storage"]
    STORAGE --> DATA
```

Akses antararea harus mengikuti zoning, access authorization, escort
policy, dan SOP fasilitas.

## 4. Area kritis dan pertimbangan keselamatan

-   Electrical room: risiko sengatan listrik dan arc flash.
-   Battery room: risiko listrik, berat baterai, dan potensi gas/kimia
    tergantung teknologi.
-   Generator/fuel area: risiko bahan bakar, panas, kebisingan, dan gas
    buang.
-   Mechanical plant: risiko rotating equipment, tekanan, temperatur,
    dan bahan kimia water treatment.
-   Data Hall: risiko gangguan layanan, ESD, airflow obstruction, dan
    akses tidak sah.
-   Loading dock: risiko pengangkatan dan pemindahan beban berat.

## 5. Latihan soal

1.  Apa fungsi MMR?
2.  Apa perbedaan Data Hall dan NOC?
3.  Mengapa battery room mungkin dipisahkan?
4.  Apa fungsi loading dock?
5.  Mengapa electrical room memiliki akses terbatas?
6.  Sebutkan tiga risiko di mechanical plant room.
7.  Apa tujuan zoning area?
8.  Mengapa material receiving perlu dikendalikan?

### Kunci ringkas

1.  Interkoneksi carrier dan cross-connect.
2.  Data Hall menempatkan perangkat IT; NOC memantau operasi
    jaringan/layanan.
3.  Untuk memenuhi kebutuhan keselamatan, ventilasi, dan desain baterai.
4.  Penerimaan/pengiriman peralatan.
5.  Bahaya listrik dan kebutuhan personel berwenang.
6.  Bagian berputar, tekanan, suhu, bahan kimia.
7.  Membatasi akses sesuai risiko dan tugas.

------------------------------------------------------------------------

# Module 06 --- Data Center Topology Designs

## 1. Apa itu topology?

Topology adalah susunan hubungan antar-sumber, jalur distribusi,
komponen, dan beban. Dalam Data Center, topologi menentukan bagaimana
daya dan pendinginan disediakan, bagaimana jalur jaringan dibangun,
serta bagaimana sistem merespons kegagalan dan maintenance.

## 2. Topologi daya: jalur tunggal

``` mermaid
flowchart LR
    SOURCE["Utility"] --> UPS["UPS"] --> PDU["PDU"] --> LOAD["IT Load"]
```

Kelebihan: sederhana.\
Keterbatasan: satu jalur utama dapat menjadi single point of failure,
tergantung desain dan komponen.

## 3. Topologi A/B

``` mermaid
flowchart TB
    A["Power Path A"] --> RPA["Rack PDU A"]
    B["Power Path B"] --> RPB["Rack PDU B"]
    RPA --> DUAL["Dual-corded IT Equipment"]
    RPB --> DUAL
```

Perangkat dual-corded dapat menerima daya dari dua input. Namun,
independensi A/B harus diverifikasi dari sumber hingga rack; label A dan
B saja tidak membuktikan jalur independen.

## 4. Topologi cooling

Contoh sistem chilled water:

``` mermaid
flowchart LR
    CH["Chiller Plant"] --> P["Pump"]
    P --> CRAH["CRAH"]
    CRAH --> AIR["Cold Air to Data Hall"]
    AIR --> RACK["IT Rack"]
    RACK --> HOT["Hot Return Air"]
    HOT --> CRAH
```

Redundansi cooling dapat berupa N+1 atau konfigurasi lain. Perlu
memeriksa kapasitas, jalur pipa, power supply, kontrol, dan common point
of failure.

## 5. Topologi jaringan

-   **Three-tier:** access, aggregation/distribution, core.
-   **Leaf-spine:** setiap leaf terhubung ke spine untuk arsitektur data
    center modern.
-   **ToR (Top of Rack):** switch ditempatkan di setiap rack.
-   **EoR (End of Row):** switch ditempatkan di ujung baris rack.
-   **MoR (Middle of Row):** switch ditempatkan di tengah baris.

## 6. Konsep availability dan maintainability

-   Jalur alternatif dapat mengurangi dampak kegagalan.
-   Komponen cadangan harus memiliki kapasitas yang memadai.
-   Maintenance harus direncanakan agar tidak menyebabkan gangguan.
-   Common point of failure harus diidentifikasi.
-   Sistem kontrol dan sumber daya pendukung juga perlu diperhitungkan.

## 7. Latihan soal

1.  Apa yang dimaksud topology?
2.  Apa perbedaan single path dan A/B path?
3.  Apa arti N+1?
4.  Mengapa dual-corded server memerlukan dua input yang sesuai?
5.  Apa itu single point of failure?
6.  Apa perbedaan ToR dan EoR?
7.  Mengapa dua jalur yang berbagi satu panel belum tentu independen?
8.  Apa yang dimaksud concurrent maintenance?

### Kunci ringkas

1.  Susunan hubungan antar komponen dan jalur.
2.  Single path memiliki satu jalur; A/B menyediakan dua jalur sesuai
    desain.
3.  Kapasitas N ditambah satu unit cadangan.
4.  Agar dapat menerima daya dari dua jalur yang dirancang mendukung
    redundansi.
5.  Titik tunggal yang kegagalannya dapat mengganggu sistem.
6.  Lokasi switch di atas rack vs ujung baris.
7.  Panel tersebut menjadi common point of failure.
8.  Maintenance tanpa menghentikan beban/layanan sesuai kriteria desain.

------------------------------------------------------------------------

# Module 07 --- Power Infrastructure

## 1. Tujuan power infrastructure

Menyediakan daya yang: - Cukup untuk beban. - Stabil dan sesuai
spesifikasi. - Terdistribusi dengan aman. - Memiliki backup/redundancy
sesuai desain. - Dapat dipantau dan dipelihara.

## 2. Alur listrik umum

Utility → MV switchgear → transformer → LV switchboard → UPS/backup
arrangement → PDU → RPP → rack PDU → server.

Generator, ATS, synchronizing system, dan battery masuk sesuai
arsitektur fasilitas.

## 3. Utility dan medium voltage

Utility adalah sumber listrik normal. Di Indonesia, sistem distribusi
menengah yang sering dijumpai adalah 20 kV, tetapi level tegangan harus
dikonfirmasi dari fasilitas.

Komponen MV switchgear dapat meliputi: - Circuit breaker. -
Disconnecting switch/isolator. - Earthing switch. - CT (Current
Transformer). - PT/VT (Potential/Voltage Transformer). - Protection
relay. - Busbar. - Voltage presence indicator.

**Keselamatan:** pengoperasian MV switchgear hanya oleh personel yang
kompeten dan berwenang, mengikuti switching program, permit, interlock,
PPE, dan prosedur site.

## 4. Transformer

Transformer bekerja berdasarkan induksi elektromagnetik untuk mengubah
level tegangan AC.

Jenis umum: - Dry-type transformer. - Oil-immersed transformer.

Hal yang dipantau sesuai desain: - Suhu. - Beban. - Kebisingan/getaran
abnormal. - Kondisi ventilasi. - Alarm proteksi. - Kebocoran pada unit
berisi minyak. - Kondisi koneksi dan grounding oleh personel berwenang.

## 5. Generator

Bagian umum: - Diesel engine. - Alternator. - AVR. - Fuel system. -
Cooling system. - Lubrication system. - Starting battery. - Exhaust. -
Control panel.

Frekuensi generator sinkron:

\[ f = `\frac{P \times N}{120}`{=tex} \]

Keterangan: - f = frekuensi (Hz) - P = jumlah kutub - N = kecepatan
putar (RPM)

Contoh: generator 4 kutub pada 1.500 RPM menghasilkan 50 Hz.

## 6. Fuel system

Dapat terdiri dari bulk tank, day tank, transfer pump, filter, pipa,
level sensor, leak detection, dan sistem ventilasi/keamanan sesuai
desain.

## 7. ATS

ATS (Automatic Transfer Switch) memindahkan sumber beban antara sumber
normal dan sumber alternatif sesuai logika kontrol dan interlock.

Contoh urutan konseptual saat utility gagal: 1. Sistem mendeteksi sumber
normal di luar batas. 2. UPS mempertahankan suplai ke beban selama
kapasitasnya tersedia. 3. Generator menerima perintah start. 4.
Generator mencapai parameter yang diterima sistem. 5. ATS/synchronizing
arrangement memindahkan beban sesuai desain. 6. UPS kembali menerima
input dari sumber yang tersedia dan mengisi battery sesuai logika
kontrol.

Urutan aktual bergantung pada desain dan konfigurasi. Jangan melakukan
switching tanpa otorisasi.

## 8. UPS

Jenis umum: - Offline/standby. - Line-interactive. - Online
double-conversion.

Komponen online UPS: - Rectifier. - DC bus. - Battery. - Inverter. -
Static bypass. - Maintenance bypass. - Control and monitoring.

Dalam online double-conversion, daya AC dikonversi menjadi DC lalu
kembali menjadi AC. Ini membantu mengondisikan suplai dan menyediakan
transisi ke battery melalui DC bus.

## 9. Battery

Teknologi yang umum: - VRLA/lead-acid. - Lithium-ion.

Parameter: - SOC (State of Charge): tingkat pengisian. - SOH (State of
Health): kondisi kesehatan relatif baterai. - String voltage. -
Temperature. - Alarm battery. - Internal resistance/conductance jika
metode tersebut digunakan OEM.

Baterai seri: tegangan bertambah, kapasitas Ah string pada umumnya tetap
sama seperti satu baterai dalam string, jika seluruh unit identik dan
terhubung seri.

## 10. LV power distribution

Komponen: - LV main switchboard. - ACB/MCCB. - Busbar. - PDU. - RPP. -
Rack PDU. - Cable/busway. - Grounding and bonding.

Perbedaan ringkas: - **PDU:** mendistribusikan daya ke downstream
distribution. - **RPP:** panel distribusi remote dengan branch
circuit. - **Rack PDU:** mendistribusikan daya di dalam rack ke
perangkat IT.

## 11. Parameter listrik

  Parameter   Makna
  ----------- ----------------
  V           Voltage
  A           Current
  kW          Active power
  kVA         Apparent power
  kVAR        Reactive power
  PF          Power factor
  Hz          Frequency
  kWh         Energy

Untuk sistem tiga fase seimbang:

\[ S = `\sqrt{3}`{=tex} `\times `{=tex}V_L `\times `{=tex}I_L \]

\[ P = `\sqrt{3}`{=tex} `\times `{=tex}V_L `\times `{=tex}I_L
`\times `{=tex}PF \]

Pastikan satuan dan jenis tegangan (line-to-line atau line-to-neutral)
benar.

## 12. Maintenance dan fault response

Jenis maintenance: - Preventive. - Corrective. - Predictive. -
Condition-based.

Saat alarm: 1. Pastikan keselamatan. 2. Baca alarm dan waktu kejadian.
3. Periksa informasi yang diizinkan. 4. Jangan melakukan
switching/isolasi tanpa kewenangan. 5. Eskalasi sesuai SOP. 6. Catat
tindakan dan kondisi. 7. Ikuti proses recovery dan dokumentasi.

## 13. Checklist inspeksi visual

-   [ ] Tidak ada bau terbakar/asap.
-   [ ] Tidak ada suara atau getaran abnormal.
-   [ ] Tidak ada alarm yang belum ditindaklanjuti.
-   [ ] Parameter pada display berada dalam batas site.
-   [ ] Area panel bersih dan tidak terhalang.
-   [ ] Tidak ada kebocoran atau kerusakan terlihat.
-   [ ] Status UPS/generator sesuai kondisi operasi.
-   [ ] Hasil pemeriksaan dicatat.

## 14. Latihan soal

1.  Apa fungsi transformer?
2.  Apa fungsi ATS?
3.  Apa fungsi UPS?
4.  Apa perbedaan kW dan kVA?
5.  Apa fungsi rectifier?
6.  Apa fungsi inverter?
7.  Apa arti SOC dan SOH?
8.  Apa perbedaan PDU dan rack PDU?
9.  Apa fungsi CT?
10. Hitung frekuensi generator 4 kutub pada 1.500 RPM.
11. Mengapa jalur A/B harus independen?
12. Apa tindakan awal saat alarm UPS muncul?

### Kunci ringkas

1.  Mengubah level tegangan AC.
2.  Memindahkan sumber sesuai logika kontrol.
3.  Menjaga kontinuitas suplai sesuai desain dan kapasitas.
4.  kW daya aktif; kVA daya semu.
5.  Mengubah AC menjadi DC.
6.  Mengubah DC menjadi AC.
7.  State of Charge dan State of Health.
8.  PDU mendistribusikan daya ke downstream; rack PDU membagikan daya di
    rack.
9.  Mengukur/mendeteksi arus untuk metering/proteksi.
10. 50 Hz.
11. Menghindari satu titik kegagalan memutus kedua jalur.
12. Pastikan keselamatan, baca alarm, cek status yang diizinkan,
    eskalasi sesuai SOP.

------------------------------------------------------------------------

# Module 08 --- Lighting and Emergency Lighting

## 1. Fungsi pencahayaan

Pencahayaan mendukung: - Keselamatan pergerakan. - Pekerjaan inspeksi
dan maintenance. - Identifikasi label dan peralatan. - Evakuasi saat
kondisi darurat.

## 2. Parameter pencahayaan

  Parameter    Makna
  ------------ ----------------------------------------
  Lumen (lm)   Total luminous flux dari sumber cahaya
  Lux (lx)     Illuminance: lumen per meter persegi
  Kelvin (K)   Correlated color temperature
  CRI          Color Rendering Index
  Glare        Silau yang mengganggu penglihatan
  Uniformity   Keseragaman pencahayaan

Nilai lux target mengikuti standar, jenis ruang, tugas, dan desain
fasilitas; tidak ada satu angka universal untuk seluruh area.

## 3. Normal lighting dan emergency lighting

-   **Normal lighting:** pencahayaan untuk operasi normal.
-   **Emergency lighting:** pencahayaan yang aktif saat suplai normal
    gagal atau kondisi darurat sesuai desain.
-   **Exit sign:** membantu menunjukkan jalur keluar.

Sumber emergency lighting dapat berupa: - Unit baterai mandiri. -
Central battery system. - Sistem yang disuplai dari sumber emergency/UPS
sesuai desain.

## 4. Area yang memerlukan pencahayaan

-   Data Hall.
-   Electrical room.
-   UPS/battery room.
-   Generator room.
-   Mechanical plant.
-   MMR/network room.
-   Koridor dan tangga.
-   Loading dock.
-   Ruang kontrol/NOC.
-   Jalur evakuasi dan pintu keluar.

## 5. Komponen

Lampu/luminaire, lighting panel, circuit breaker, kabel, switch,
occupancy sensor, emergency battery unit, exit sign, controller, dan
integrasi BMS bila tersedia.

## 6. Pemeriksaan dan maintenance

-   Periksa lampu mati/flicker.
-   Periksa kerusakan fisik.
-   Periksa exit sign.
-   Uji emergency lighting sesuai jadwal dan SOP.
-   Periksa status baterai dan indikator.
-   Pastikan jalur evakuasi tidak terhalang.
-   Catat hasil pengujian dan tindak lanjut.

## 7. Troubleshooting awal

  -----------------------------------------------------------------------
  Gejala                  Kemungkinan penyebab    Tindakan awal
  ----------------------- ----------------------- -----------------------
  Lampu mati              Lampu, driver, breaker, Catat lokasi; inspeksi
                          kabel                   sesuai kewenangan

  Lampu berkedip          Driver, koneksi, suplai Laporkan dan minta
                                                  pemeriksaan teknis

  Emergency light tidak   Battery, charger,       Periksa indikator dan
  aktif                   supply, unit            eskalasi

  Exit sign mati          Supply/unit/battery     Laporkan segera

  Sensor tidak bekerja    Sensor, setting,        Periksa indikasi dan
                          kontrol                 eskalasi
  -----------------------------------------------------------------------

**Keselamatan:** pekerjaan listrik dilakukan oleh personel berwenang
dengan isolasi/LOTO dan verifikasi bebas tegangan sesuai prosedur.
Jangan menonaktifkan emergency lighting ketika area digunakan.

## 8. Latihan soal

1.  Apa perbedaan lumen dan lux?
2.  Apa fungsi emergency lighting?
3.  Mengapa exit sign penting?
4.  Sebutkan tiga lokasi yang perlu diperiksa.
5.  Apa yang harus dilakukan jika emergency light gagal saat pengujian?
6.  Mengapa jalur evakuasi harus bebas hambatan?
7.  Apa fungsi CRI?
8.  Mengapa pengujian harus didokumentasikan?

### Kunci ringkas

1.  Lumen mengukur luminous flux; lux mengukur illuminance.
2.  Memberi penerangan saat suplai normal gagal/darurat.
3.  Menunjukkan arah keluar.
4.  Koridor, tangga, ruang listrik, Data Hall, dan lainnya.
5.  Catat, laporkan, dan eskalasi untuk perbaikan.
6.  Mendukung evakuasi aman.
7.  Menunjukkan kemampuan sumber cahaya merender warna.
8.  Menjadi bukti kondisi dan pemenuhan jadwal pengujian.

------------------------------------------------------------------------

# Module 09 --- Cooling Infrastructure

## 1. Mengapa cooling penting?

Server, storage, dan perangkat jaringan menghasilkan panas. Jika panas
tidak dibuang, temperatur komponen dapat meningkat, performa menurun,
perangkat melakukan thermal throttling, atau terjadi
shutdown/protection.

Sistem cooling harus mengendalikan: - Temperatur. - Kelembapan. - Aliran
udara. - Distribusi udara. - Pembuangan panas ke lingkungan.

## 2. Siklus refrigerasi vapor-compression

``` mermaid
flowchart LR
    COMP["Compressor"] --> COND["Condenser"]
    COND --> EXP["Expansion Valve"]
    EXP --> EVAP["Evaporator"]
    EVAP --> COMP
```

Penjelasan: 1. Compressor menaikkan tekanan dan temperatur refrigeran.
2. Condenser membuang panas dan mengembunkan refrigeran. 3. Expansion
valve menurunkan tekanan. 4. Evaporator menyerap panas dari udara/medium
yang didinginkan.

## 3. DX system

DX (Direct Expansion) menggunakan refrigeran yang menyerap panas
langsung pada evaporator di unit pendingin.

Komponen umum: - Compressor. - Condenser. - Expansion valve. -
Evaporator. - Refrigerant piping. - Fan. - Controller dan sensor.

## 4. Chilled-water system

``` mermaid
flowchart TD
    CH["Chiller"] --> PUMP["Chilled Water Pump"]
    PUMP --> COIL["CRAH Cooling Coil"]
    COIL --> RET["Chilled Water Return"]
    RET --> CH
    COIL --> COLD["Supply Cold Air"]
    COLD --> RACK["Server Rack"]
    RACK --> HOT["Hot Return Air"]
    HOT --> COIL
```

Sistem dapat mencakup cooling tower, condenser water pump, heat
exchanger, buffer tank, valve, strainer, water treatment, dan
instrumentasi sesuai desain.

## 5. CRAC vs CRAH

  -----------------------------------------------------------------------
  CRAC                                CRAH
  ----------------------------------- -----------------------------------
  Computer Room Air Conditioner       Computer Room Air Handler

  Umumnya menggunakan DX/refrigerant  Umumnya menggunakan chilled-water
  system                              coil

  Memiliki komponen refrigerasi       Menerima chilled water dari chiller
  terkait                             plant

  Konfigurasi bergantung OEM          Konfigurasi bergantung OEM
  -----------------------------------------------------------------------

## 6. Parameter moist air

-   **Temperature:** tingkat panas/dingin udara.
-   **Humidity:** kandungan uap air.
-   **Pressure:** tekanan udara.
-   **Density:** massa per satuan volume.
-   **Specific volume:** volume per satuan massa.
-   **Enthalpy:** kandungan energi termodinamika per satuan massa.

Relative humidity bukan ukuran langsung jumlah massa uap air tanpa
mempertimbangkan temperatur.

## 7. Airflow dan containment

-   Cold aisle: sisi intake server.
-   Hot aisle: sisi exhaust server.
-   Containment: pemisahan fisik hot/cold aisle.
-   Raised floor: ruang di bawah lantai dapat digunakan untuk distribusi
    udara atau kabel sesuai desain.
-   Non-raised floor: distribusi udara dilakukan melalui
    duct/overhead/konfigurasi lain.

## 8. Ethylene glycol

Ethylene glycol dapat digunakan sebagai campuran fluida pendingin untuk
menurunkan titik beku. Konsentrasi campuran memengaruhi titik beku,
viskositas, kapasitas perpindahan panas, dan kebutuhan pompa. Penanganan
harus mengikuti SDS, spesifikasi OEM, dan prosedur lingkungan karena
ethylene glycol berbahaya jika tertelan dan perlu ditangani dengan
benar.

## 9. Monitoring cooling

Parameter: - Supply air temperature. - Return air temperature. - Chilled
water supply/return temperature. - Humidity. - Differential pressure. -
Fan speed. - Pump status. - Compressor status. - Valve position. - Water
leakage. - Alarm unit.

## 10. Masalah umum

  -----------------------------------------------------------------------
  Gejala                              Kemungkinan penyebab
  ----------------------------------- -----------------------------------
  Temperatur rack tinggi              Airflow kurang, cooling unit gagal,
                                      beban meningkat

  Hot spot                            Airflow tidak merata, blanking
                                      panel hilang, containment bocor

  Humidity abnormal                   Kontrol
                                      humidification/dehumidification
                                      atau sensor

  Chiller alarm                       Flow, pressure, temperature,
                                      compressor, sensor

  Pump alarm                          Motor, power, bearing, flow
                                      restriction

  Water leak                          Pipa, valve, coil, drain, koneksi
  -----------------------------------------------------------------------

## 11. Checklist inspeksi

-   [ ] Tidak ada alarm kritis.
-   [ ] Supply/return temperature dicatat.
-   [ ] Humidity sesuai batas site.
-   [ ] Fan dan pump menunjukkan status normal.
-   [ ] Tidak ada kebocoran air.
-   [ ] Airflow tidak terhalang.
-   [ ] Blanking panel terpasang sesuai kebutuhan.
-   [ ] Hot/cold aisle tidak tercampur berlebihan.
-   [ ] Kondisi filter dan drain diperiksa sesuai SOP.

## 12. Latihan soal

1.  Mengapa Data Center membutuhkan cooling?
2.  Sebutkan empat tahap vapor-compression cycle.
3.  Apa perbedaan CRAC dan CRAH?
4.  Apa fungsi chiller?
5.  Apa fungsi expansion valve?
6.  Apa perbedaan cold aisle dan hot aisle?
7.  Apa tujuan containment?
8.  Sebutkan lima parameter cooling yang dipantau.
9.  Apa fungsi ethylene glycol dalam sistem tertentu?
10. Apa tindakan awal saat temperatur rack tinggi?

### Kunci ringkas

1.  Membuang panas dari perangkat IT.
2.  Compression, condensation, expansion, evaporation.
3.  CRAC umumnya DX; CRAH umumnya chilled-water air handler.
4.  Menghasilkan chilled water/menyediakan proses pendinginan sesuai
    desain.
5.  Menurunkan tekanan refrigeran.
6.  Cold aisle sisi intake; hot aisle sisi exhaust.
7.  Mengurangi pencampuran udara panas dan dingin.
8.  Temperatur, humidity, airflow, tekanan diferensial, status fan/pump,
    dan lain-lain.
9.  Menurunkan titik beku fluida.
10. Pastikan keselamatan, cek alarm/parameter yang diizinkan, eskalasi
    sesuai SOP.

------------------------------------------------------------------------

# Module 10 --- ICT and Network Infrastructure

## 1. Tujuan ICT infrastructure

Menghubungkan server, storage, perangkat jaringan, pengguna, dan layanan
eksternal secara terstruktur, aman, serta dapat dipantau.

## 2. Rack dan rack unit

-   Rack/cabinet menempatkan perangkat.
-   1U = 1,75 inch = 44,45 mm.
-   Perhatikan rail, mounting, grounding, airflow, cable management, dan
    kapasitas beban.
-   Blanking panel membantu mengurangi bypass airflow pada ruang kosong.

## 3. Perangkat jaringan

  Perangkat       Fungsi
  --------------- -------------------------------------------------------------
  Switch          Menghubungkan perangkat dalam LAN
  Router          Meneruskan paket antarjaringan
  Firewall        Menegakkan kebijakan keamanan trafik
  Load balancer   Membagi trafik ke beberapa server
  Patch panel     Terminasi dan pengorganisasian kabel
  ODF             Optical Distribution Frame untuk terminasi/organisasi fiber

## 4. Fiber optic

Struktur fiber secara umum: - Core. - Cladding. - Coating/buffer. -
Strength member. - Outer jacket.

Fiber membawa data menggunakan cahaya. Prinsip internal reflection
menjaga cahaya merambat di core sesuai karakteristik desain fiber.

### Single-mode vs multimode

  -----------------------------------------------------------------------
  Single-mode                         Multimode
  ----------------------------------- -----------------------------------
  Core kecil, umumnya sekitar 9 µm    Core umum 50 µm atau 62,5 µm

  Cocok untuk jarak lebih jauh        Umumnya untuk jarak lebih pendek

  Menggunakan sumber cahaya sesuai    Menggunakan transceiver yang sesuai
  transceiver                         tipe fiber

  Contoh kategori OS1/OS2             Contoh kategori OM1--OM5
  -----------------------------------------------------------------------

## 5. Connector fiber

-   LC.
-   SC.
-   ST.
-   MPO/MTP.

Konektor dan transceiver harus kompatibel. Perhatikan polarity, tipe
fiber, wavelength, dan spesifikasi link.

## 6. Copper cabling

Kategori yang umum: - Cat5e. - Cat6. - Cat6A. - Cat8.

Konektor umum: RJ45 untuk Ethernet twisted pair. Skema terminasi T568A
dan T568B harus konsisten sesuai desain.

## 7. Struktur ruang telekomunikasi

  Area   Makna umum
  ------ ------------------------------
  ER     Equipment Room
  MDA    Main Distribution Area
  HDA    Horizontal Distribution Area
  ZDA    Zone Distribution Area
  EDA    Equipment Distribution Area

Istilah dan implementasi mengikuti desain/standar yang digunakan.

## 8. ToR, EoR, MoR

-   ToR: switch diletakkan di rack.
-   EoR: switch diletakkan di ujung baris.
-   MoR: switch diletakkan di tengah baris.

## 9. Cable management

-   Label kedua ujung kabel.
-   Hindari bending radius di bawah batas pabrikan.
-   Jangan menarik kabel berlebihan.
-   Pisahkan jalur power dan data sesuai desain dan aturan EMC.
-   Jaga airflow.
-   Gunakan tray/ladder sesuai kapasitas.
-   Hindari kabel melintang yang menghalangi akses.

## 10. Pengujian dan inspeksi fiber

Alat: - Visual fault locator. - Optical power meter. - Light source. -
OTDR. - Fiber inspection microscope.

Metode penting: **Inspect -- Clean -- Inspect**. Jangan melihat langsung
ke ujung fiber; sumber laser dapat membahayakan mata meskipun cahaya
tidak terlihat.

## 11. Troubleshooting

  Gejala              Kemungkinan
  ------------------- ------------------------------------------------
  Link down           Kabel, transceiver, port, konfigurasi
  Fiber loss tinggi   Connector kotor, bending, splice, kerusakan
  Salah koneksi       Label tidak akurat atau patching salah
  Intermittent link   Koneksi longgar, kabel rusak, transceiver
  Packet loss         Congestion, interface error, jaringan upstream

## 12. Checklist ICT

-   [ ] Label kabel terbaca.
-   [ ] Kabel tidak tertekuk tajam.
-   [ ] Fiber connector bersih dan terlindungi.
-   [ ] Port dan transceiver sesuai.
-   [ ] Patch panel/ODF tertata.
-   [ ] Rack tidak menghalangi airflow.
-   [ ] Jalur kabel tidak mengganggu akses.
-   [ ] Perubahan patching tercatat.

## 13. Latihan soal

1.  Berapa tinggi 1U?
2.  Apa fungsi switch?
3.  Apa fungsi router?
4.  Apa perbedaan single-mode dan multimode?
5.  Sebutkan empat konektor fiber.
6.  Apa fungsi ODF?
7.  Apa tujuan TIA-606?
8.  Apa perbedaan ToR dan EoR?
9.  Apa kepanjangan OTDR?
10. Mengapa fiber connector harus dibersihkan?
11. Apa arti Inspect--Clean--Inspect?
12. Mengapa label kabel penting?

### Kunci ringkas

1.  44,45 mm.
2.  Menghubungkan perangkat dalam LAN.
3.  Meneruskan paket antarjaringan.
4.  Ukuran core dan karakteristik/jarak aplikasi.
5.  LC, SC, ST, MPO/MTP.
6.  Terminasi dan pengorganisasian fiber.
7.  Administrasi/labeling infrastruktur telekomunikasi.
8.  Switch di atas rack vs ujung baris.
9.  Optical Time-Domain Reflectometer.
10. Kontaminasi meningkatkan loss atau mengganggu koneksi.
11. Periksa, bersihkan bila perlu, lalu periksa ulang.
12. Mempercepat troubleshooting dan mengurangi kesalahan.

------------------------------------------------------------------------

# Module 11 --- Data Center Security

## 1. Tujuan keamanan

Melindungi: - Manusia. - Bangunan dan peralatan. - Data dan layanan. -
Ketersediaan fasilitas. - Area kritis dari akses tidak sah.

Keamanan fisik berbeda dari cybersecurity, tetapi keduanya saling
melengkapi.

## 2. Defense in depth

Keamanan berlapis dapat mencakup: 1. Perimeter. 2. Gate dan vehicle
barrier. 3. Reception dan identity verification. 4. Access control. 5.
Security zone. 6. CCTV. 7. Mantrap. 8. Pengawasan dan incident response.

## 3. Security zones

Contoh pembagian: - Public area. - Reception/visitor area. - Controlled
area. - Restricted area. - Data Hall dan critical rooms.

Hak akses harus berdasarkan kebutuhan tugas dan persetujuan.

## 4. CCTV

Komponen: - Camera. - Network/video cabling. - NVR/VMS. - Monitoring
workstation. - Storage. - Time synchronization.

Periksa coverage, blind spot, kualitas gambar, status kamera, waktu
sistem, dan kebijakan retensi. Retensi rekaman mengikuti kebijakan
organisasi dan regulasi, bukan satu angka universal.

## 5. Access control

Metode: - Access card. - PIN. - Fingerprint. - Face recognition. - Iris
recognition. - Electronic lock. - Door contact. - Request-to-exit.

Biometric perlu memperhatikan akurasi, fallback, privacy, dan kebijakan
perlindungan data.

## 6. Mantrap dan tailgating

**Mantrap** menggunakan dua pintu yang dikendalikan agar akses dilakukan
satu orang atau satu kelompok yang diotorisasi sesuai kebijakan.
Interlock tidak boleh menghalangi emergency egress.

-   **Tailgating:** seseorang mengikuti orang yang memiliki akses tanpa
    autentikasi sendiri.
-   **Piggybacking:** orang yang memiliki akses secara sengaja
    mengizinkan orang lain ikut masuk.

## 7. Visitor management

Langkah umum: 1. Pre-registration. 2. Verifikasi identitas. 3.
Persetujuan host. 4. Visitor badge. 5. Escort sesuai kebijakan. 6.
Pembatasan area dan waktu. 7. Sign-in/sign-out. 8. Pengendalian
peralatan yang dibawa masuk/keluar.

## 8. Incident response

Contoh kejadian: - Lost access card. - Forced door. - Suspicious
person. - Tailgating. - CCTV failure. - Unauthorized access attempt.

Respons: 1. Jangan membahayakan diri. 2. Ikuti SOP keamanan. 3. Hubungi
security/control room. 4. Amankan informasi dan catat waktu/lokasi. 5.
Jangan menghapus atau mengubah bukti. 6. Eskalasi kepada pihak
berwenang.

## 9. Peran technician

-   Jangan meminjamkan badge.
-   Jangan menahan pintu akses terbatas.
-   Jangan membiarkan orang masuk tanpa otorisasi.
-   Ikuti escort policy.
-   Laporkan pintu terbuka/alarm abnormal.
-   Jangan menonaktifkan CCTV/access control tanpa izin.
-   Jaga kerahasiaan informasi fasilitas.

## 10. Checklist keamanan

-   [ ] Pintu tertutup dan terkunci sesuai status.
-   [ ] Tidak ada orang tanpa badge/escort.
-   [ ] CCTV online.
-   [ ] Tidak ada pintu yang diganjal.
-   [ ] Alarm access control ditindaklanjuti.
-   [ ] Visitor log lengkap.
-   [ ] Lost badge dilaporkan.
-   [ ] Jalur evakuasi tetap bebas.

## 11. Latihan soal

1.  Apa tujuan physical security?
2.  Apa itu defense in depth?
3.  Apa fungsi CCTV?
4.  Apa fungsi access control?
5.  Apa perbedaan tailgating dan piggybacking?
6.  Apa fungsi mantrap?
7.  Mengapa visitor harus dicatat?
8.  Apa yang dilakukan jika access card hilang?
9.  Mengapa pintu tidak boleh diganjal?
10. Mengapa emergency egress harus tetap tersedia?

### Kunci ringkas

1.  Melindungi manusia, aset, fasilitas, dan layanan.
2.  Pertahanan berlapis.
3.  Pemantauan dan perekaman sesuai kebijakan.
4.  Membatasi akses sesuai otorisasi.
5.  Mengikuti tanpa autentikasi vs diizinkan masuk oleh pemegang akses.
6.  Mengendalikan proses masuk melalui dua pintu/interlock.
7.  Akuntabilitas dan audit akses.
8.  Segera lapor agar akses dapat dinonaktifkan sesuai prosedur.
9.  Menghilangkan kontrol akses dan meningkatkan risiko.
10. Keselamatan jiwa menjadi prioritas.

------------------------------------------------------------------------

# Module 12 --- Fire Detection and Suppression

## 1. Dasar kebakaran

Fire tetrahedron menggambarkan empat unsur yang mendukung api: - Fuel. -
Heat. - Oxygen. - Chemical chain reaction.

Menghilangkan atau mengendalikan salah satu unsur dapat membantu
memadamkan api, bergantung jenis kebakaran dan metode yang sesuai.

## 2. Fire detection

Jenis detektor: - Smoke detector. - Heat detector. - Flame detector. -
Aspirating Smoke Detection (ASD), termasuk sistem yang dikenal sebagai
VESDA.

Komponen sistem: - Detector. - Fire alarm control panel. - Notification
device. - Manual call point. - Interface module. -
Monitoring/annunciation.

## 3. Fire suppression

Pilihan sistem bergantung desain dan risiko: - Pre-action sprinkler. -
Water mist. - Clean agent. - Inert gas system. - Portable fire
extinguisher.

Clean agent/inert gas harus dirancang untuk ruang, konsentrasi,
keselamatan penghuni, tekanan ruang, dan prosedur evakuasi. Tidak semua
media cocok untuk semua jenis kebakaran.

## 4. Contoh urutan alarm dan suppression

Urutan konseptual dapat mencakup: 1. Detector mendeteksi kondisi. 2.
Fire alarm panel menerima sinyal. 3. Alarm awal diberikan. 4. Jika
logika konfirmasi terpenuhi, pre-discharge warning aktif. 5. Sistem
menjalankan time delay sesuai desain. 6. Discharge terjadi bila syarat
dan interlock terpenuhi. 7. HVAC/damper/interface lain bekerja sesuai
cause-and-effect matrix.

Urutan aktual harus mengacu pada cause-and-effect matrix, desain, dan
SOP site. Jangan menguji, menonaktifkan, mereset, atau mengoperasikan
suppression system tanpa otorisasi.

## 5. Fire extinguisher

Jenis dan klasifikasi kebakaran harus mengikuti sistem klasifikasi yang
berlaku di lokasi. Pemilihan media pemadam harus sesuai kelas kebakaran
dan instruksi keselamatan. Jangan menggunakan air pada peralatan listrik
yang masih bertegangan atau pada bahan yang bereaksi dengan air.

## 6. Life safety

-   Kenali alarm dan jalur evakuasi.
-   Jangan menghalangi fire door.
-   Jangan menutup atau mengganjal pintu darurat.
-   Ikuti instruksi petugas.
-   Evakuasi lebih penting daripada menyelamatkan peralatan.
-   Jangan kembali ke area sampai dinyatakan aman.

## 7. Inspection dan maintenance

Pemeriksaan sesuai kompetensi dan jadwal: - Status panel. -
Trouble/fault alarm. - Detector status. - Manual call point. -
Sounder/strobe. - Tabung/pressure indicator jika relevan. - Nozzle dan
obstruction. - Pintu dan jalur evakuasi. - Impairment permit dan
compensating measure jika sistem tidak tersedia.

## 8. Latihan soal

1.  Sebutkan empat unsur fire tetrahedron.
2.  Apa fungsi smoke detector?
3.  Apa fungsi fire alarm control panel?
4.  Apa itu ASD?
5.  Apa perbedaan detection dan suppression?
6.  Apa fungsi pre-discharge warning?
7.  Mengapa jalur evakuasi harus bebas?
8.  Apa yang dilakukan jika fire panel menunjukkan trouble?
9.  Mengapa suppression system tidak boleh diuji sembarangan?
10. Apa prioritas utama saat terjadi kebakaran?

### Kunci ringkas

1.  Fuel, heat, oxygen, chemical chain reaction.
2.  Mendeteksi partikel/asap sesuai prinsip sensor.
3.  Menerima dan memproses sinyal serta mengendalikan output sesuai
    desain.
4.  Aspirating Smoke Detection.
5.  Detection mendeteksi; suppression melakukan pemadaman/pengendalian.
6.  Memberi peringatan sebelum discharge sesuai sistem.
7.  Mendukung evakuasi.
8.  Laporkan dan eskalasi sesuai SOP; jangan reset sembarangan.
9.  Dapat menyebabkan discharge tidak sengaja atau mengganggu life
    safety.
10. Keselamatan manusia dan evakuasi.

------------------------------------------------------------------------

# Module 13 --- Monitoring and Reporting

## 1. Mengapa monitoring penting?

Monitoring membantu operator mengetahui kondisi fasilitas, mendeteksi
perubahan, mengidentifikasi alarm, dan mengambil tindakan sesuai SOP
sebelum gangguan berdampak lebih besar.

## 2. Sistem monitoring

  -----------------------------------------------------------------------
  Sistem                              Fokus
  ----------------------------------- -----------------------------------
  DCIM                                Infrastruktur Data Center, aset,
                                      kapasitas, energi, alarm

  BMS                                 Building/mechanical systems: HVAC,
                                      pompa, lighting, tank, sensor

  EMS                                 Energi dan parameter kelistrikan

  NMS                                 Jaringan: switch, router, firewall,
                                      bandwidth, latency
  -----------------------------------------------------------------------

Integrasi antarplatform berbeda pada setiap fasilitas.

## 3. Komponen monitoring

-   Sensor.
-   Transmitter.
-   Controller.
-   Network/gateway.
-   Monitoring server.
-   Dashboard/workstation.
-   Alarm notification.
-   Historian/database.

## 4. Environmental monitoring

Parameter: - Temperature. - Relative humidity. - Airflow. - Differential
pressure. - Water leak. - Smoke. - Dust/particulate jika dipantau.

Sensor harus ditempatkan sesuai desain agar data mewakili kondisi area
yang dipantau.

## 5. Power monitoring

Parameter: - Voltage. - Current. - kW. - kVA. - kVAR. - Power factor. -
Frequency. - kWh. - UPS load. - Battery status.

Untuk daya aktif tiga fase seimbang:

\[ P = `\sqrt{3}`{=tex} `\times `{=tex}V_L `\times `{=tex}I_L
`\times `{=tex}PF \]

## 6. Cooling monitoring

Pantau: - Supply/return air temperature. - Chilled water
supply/return. - Humidity. - Differential pressure. - Fan speed. - Pump
status. - Compressor status. - Valve position. - Water leak.

## 7. Alarm management

Contoh klasifikasi: - Critical. - Major. - Minor. - Warning.

Kategori dan prioritas mengikuti kebijakan site. Bedakan: - **Alarm:**
kondisi yang membutuhkan perhatian/tindakan. - **Event:**
kejadian/status yang dicatat, belum tentu membutuhkan tindakan
darurat. - **Acknowledge:** operator menyatakan alarm telah diketahui;
bukan berarti masalah selesai.

## 8. Reporting

Jenis laporan: - Daily report. - Shift report. - Incident report. -
Alarm report. - Maintenance report. - Energy report. - Availability
report. - Capacity report.

Isi laporan ideal: - Tanggal dan waktu. - Lokasi/peralatan. - Kondisi
awal. - Alarm/indikasi. - Tindakan yang dilakukan. - Pihak yang
dihubungi. - Status akhir. - Follow-up. - Nama/identitas petugas sesuai
kebijakan.

## 9. Shift handover

Informasi yang harus diserahkan: - Alarm aktif. - Equipment under
maintenance. - Work permit aktif. - Sistem yang sedang di-bypass/isolasi
dengan otorisasi. - Pekerjaan yang belum selesai. - Perubahan kondisi. -
Vendor/kontraktor yang masih berada di site. - Follow-up dan PIC.

## 10. SLA, uptime, downtime, dan PUE

Availability:

\[ Availability = `\frac{Uptime}{Uptime + Downtime}`{=tex}
`\times 100`{=tex}% \]

PUE:

\[ PUE = `\frac{Total\ Facility\ Energy}{IT\ Equipment\ Energy}`{=tex}
\]

Keduanya perlu dihitung menggunakan definisi, periode, dan metode
pengukuran yang konsisten.

## 11. Protokol komunikasi

  Protokol         Penggunaan umum
  ---------------- --------------------------------------------------
  SNMP             Monitoring perangkat jaringan dan perangkat lain
  Modbus RTU/TCP   Komunikasi perangkat industri dan metering
  BACnet           Building automation
  MQTT             Messaging ringan berbasis publish/subscribe
  OPC UA           Integrasi data industri
  REST API         Pertukaran data antar aplikasi

Keamanan komunikasi, autentikasi, segmentasi, dan kontrol akses harus
diperhatikan.

## 12. Studi kasus

### Kasus A --- High temperature alarm

1.  Baca lokasi dan sensor yang alarm.
2.  Bandingkan supply/return temperature dan sensor sekitar.
3.  Periksa status cooling unit dari dashboard.
4.  Periksa apakah ada pekerjaan maintenance atau perubahan beban.
5.  Eskalasi sesuai SOP.
6.  Catat waktu, nilai, alarm, dan tindak lanjut.

### Kasus B --- UPS battery low

1.  Identifikasi UPS dan alarm spesifik.
2.  Periksa status battery yang tersedia di monitoring.
3.  Jangan melakukan battery isolation atau switching tanpa otorisasi.
4.  Hubungi tim electrical/UPS sesuai prosedur.
5.  Dokumentasikan alarm dan tindakan.

### Kasus C --- Network link down

1.  Identifikasi perangkat dan interface.
2.  Periksa alarm NMS.
3.  Lakukan pengecekan hanya pada informasi yang diizinkan.
4.  Eskalasi ke network team.
5.  Catat waktu mulai, dampak, dan status pemulihan.

## 13. Daily monitoring checklist

### Electrical

-   [ ] Utility status.
-   [ ] Generator status.
-   [ ] UPS status/load.
-   [ ] Battery alarm.
-   [ ] Panel/metering alarm.
-   [ ] PDU/RPP status.

### Cooling

-   [ ] Chiller status.
-   [ ] CRAH/CRAC status.
-   [ ] Supply/return temperature.
-   [ ] Humidity.
-   [ ] Pump/fan status.
-   [ ] Water leak alarm.

### ICT

-   [ ] Core/network device status.
-   [ ] Link/interface alarm.
-   [ ] Bandwidth/latency jika relevan.
-   [ ] NMS alert.

### Safety/security

-   [ ] Fire panel normal.
-   [ ] Access control/CCTV status.
-   [ ] Emergency exit clear.
-   [ ] Tidak ada kondisi abnormal yang terlihat.

### Reporting

-   [ ] Log shift diperbarui.
-   [ ] Alarm aktif memiliki PIC/follow-up.
-   [ ] Pekerjaan maintenance dicatat.
-   [ ] Handover disiapkan.

## 14. Latihan soal

1.  Apa fungsi DCIM?
2.  Apa fokus BMS?
3.  Apa fokus EMS?
4.  Apa fokus NMS?
5.  Apa perbedaan alarm dan event?
6.  Apa arti acknowledge?
7.  Sebutkan lima parameter environmental monitoring.
8.  Apa isi penting shift handover?
9.  Apa fungsi SNMP?
10. Apa fungsi Modbus?
11. Hitung availability jika downtime 45 menit dalam periode 30 hari.
12. Hitung PUE jika energi fasilitas 1.800 kWh dan energi IT 1.200 kWh.

### Kunci ringkas

1.  Mengelola/memantau infrastruktur Data Center.
2.  Sistem gedung dan mekanikal.
3.  Energi dan parameter kelistrikan.
4.  Jaringan.
5.  Alarm membutuhkan perhatian; event adalah catatan kejadian/status.
6.  Menyatakan alarm telah diketahui, bukan selesai.
7.  Temperature, humidity, airflow, differential pressure, water leak.
8.  Alarm, maintenance, permit, pekerjaan terbuka, perubahan, follow-up.
9.  Monitoring perangkat melalui protokol manajemen jaringan.
10. Komunikasi perangkat industri/metering.
11. Total 43.200 menit; availability = (43.200−45)/43.200 × 100% ≈
    99,8958%.
12. 1.800/1.200 = 1,5.

------------------------------------------------------------------------

# Final Summary

## 1. Ringkasan 13 modul

  -----------------------------------------------------------------------
  Modul                   Topik                   Kompetensi inti
  ----------------------- ----------------------- -----------------------
  01                      Introduction to Data    Memahami fungsi dan
                          Center                  komponen Data Center

  02                      Data Center and         Memahami availability,
                          Business                SLA, BCP, DRP, RTO, RPO

  03                      Standards and Ratings   Mengenali standar,
                                                  Tier, N, N+1, 2N

  04                      Site Selection          Menilai risiko lokasi,
                                                  daya, konektivitas, dan
                                                  lingkungan

  05                      Facilities Areas        Mengenali ruangan dan
                                                  fungsi fasilitas

  06                      Topology Designs        Memahami jalur daya,
                                                  cooling, jaringan, dan
                                                  redundansi

  07                      Power Infrastructure    Memahami utility,
                                                  MV/LV, transformer,
                                                  generator, ATS, UPS,
                                                  battery, distribution

  08                      Lighting                Memahami
                                                  normal/emergency
                                                  lighting dan inspeksi

  09                      Cooling Infrastructure  Memahami HVAC, chiller,
                                                  DX, CRAC/CRAH, airflow

  10                      ICT and Network         Memahami rack, server,
                                                  fiber, copper, switch,
                                                  router, cabling

  11                      Security                Memahami perimeter,
                                                  CCTV, access control,
                                                  mantrap, visitor

  12                      Fire Detection and      Memahami deteksi,
                          Suppression             alarm, suppression, dan
                                                  life safety

  13                      Monitoring and          Memahami DCIM, BMS,
                          Reporting               EMS, NMS, alarm,
                                                  report, handover
  -----------------------------------------------------------------------

## 2. Gambaran cara kerja Data Center dari ujung ke ujung

1.  Utility menyediakan sumber daya listrik normal.
2.  Generator menyediakan sumber alternatif ketika dibutuhkan.
3.  Transformer dan switchgear menyesuaikan serta mendistribusikan daya.
4.  UPS dan battery menjaga kontinuitas suplai sesuai desain.
5.  PDU/RPP/rack PDU mengirimkan daya ke perangkat IT.
6.  Server, storage, dan network menjalankan aplikasi dan layanan.
7.  Perangkat IT menghasilkan panas.
8.  Sistem cooling mengambil panas dari area IT dan membuangnya melalui
    sistem DX atau chilled water.
9.  Jaringan menghubungkan sistem internal ke jaringan eksternal dan
    pengguna.
10. Fire detection, suppression, physical security, dan life safety
    melindungi fasilitas.
11. DCIM/BMS/EMS/NMS memantau status infrastruktur.
12. Technician melakukan monitoring, inspeksi, maintenance, incident
    response, dokumentasi, dan handover berdasarkan SOP.

## 3. Prinsip yang harus selalu diingat technician

-   Safety first.
-   Jangan melakukan pekerjaan di luar kompetensi dan otorisasi.
-   Ikuti SOP, MOP, EOP, permit, dan LOTO yang berlaku.
-   Jangan melakukan switching listrik tanpa otorisasi.
-   Jangan bypass interlock atau proteksi.
-   Jangan menonaktifkan fire alarm/suppression atau emergency lighting
    tanpa prosedur resmi.
-   Jangan menganggap alarm selesai hanya karena sudah di-acknowledge.
-   Catat kondisi aktual, waktu, tindakan, dan hasil.
-   Eskalasi lebih awal jika risiko melebihi kewenangan.
-   Lakukan handover yang jelas dan dapat ditelusuri.

## 4. Glossary singkat

  Singkatan   Kepanjangan
  ----------- --------------------------------------------
  ATS         Automatic Transfer Switch
  ACB         Air Circuit Breaker
  BCP         Business Continuity Plan
  BMS         Building Management System
  CRAH        Computer Room Air Handler
  CRAC        Computer Room Air Conditioner
  DCIM        Data Center Infrastructure Management
  DRP         Disaster Recovery Plan
  EDA         Equipment Distribution Area
  EMS         Energy Management System
  EOP         Emergency Operating Procedure
  ER          Equipment Room
  HDA         Horizontal Distribution Area
  HVAC        Heating, Ventilation, and Air Conditioning
  MDA         Main Distribution Area
  MMR         Meet-Me Room
  MOP         Method of Procedure
  NMS         Network Management System
  ODF         Optical Distribution Frame
  PDU         Power Distribution Unit
  RPP         Remote Power Panel
  RPO         Recovery Point Objective
  RTO         Recovery Time Objective
  SLA         Service Level Agreement
  SOP         Standard Operating Procedure
  UPS         Uninterruptible Power Supply

------------------------------------------------------------------------

# Lampiran --- Checklist dan Latihan Gabungan

## A. Checklist kompetensi Foundation

-   [ ] Saya dapat menjelaskan gambaran besar Data Center.
-   [ ] Saya dapat menggambar alur listrik sederhana.
-   [ ] Saya dapat menjelaskan fungsi UPS, generator, ATS, transformer,
    dan PDU.
-   [ ] Saya dapat menjelaskan alur chilled water dan airflow.
-   [ ] Saya dapat membedakan CRAC dan CRAH.
-   [ ] Saya dapat mengenali perangkat jaringan dan jenis kabel.
-   [ ] Saya memahami fungsi MMR, Data Hall, NOC, electrical room, dan
    mechanical room.
-   [ ] Saya memahami konsep N, N+1, 2N, dan A/B path.
-   [ ] Saya memahami access control, CCTV, visitor management, dan
    mantrap.
-   [ ] Saya memahami fire detection dan suppression secara konseptual.
-   [ ] Saya memahami DCIM, BMS, EMS, dan NMS.
-   [ ] Saya dapat membuat catatan shift dan eskalasi alarm.

## B. Latihan studi kasus terpadu

### Skenario 1 --- Utility failure

Utility mengalami gangguan dan alarm muncul pada sistem daya.

Pertanyaan: 1. Sistem apa yang seharusnya menjaga beban IT pada transisi
awal sesuai desain? 2. Sistem apa yang menyediakan sumber alternatif? 3.
Mengapa technician tidak boleh melakukan switching tanpa otorisasi? 4.
Informasi apa yang perlu dicatat?

### Skenario 2 --- High temperature

Salah satu rack menunjukkan temperatur meningkat.

Pertanyaan: 1. Parameter apa yang perlu dibandingkan? 2. Apa hubungan
cold aisle dan hot aisle? 3. Apa kemungkinan penyebab airflow terganggu?
4. Kapan harus eskalasi?

### Skenario 3 --- Fiber link down

NMS menunjukkan interface down pada salah satu link.

Pertanyaan: 1. Informasi apa yang perlu dikumpulkan? 2. Apa kemungkinan
penyebab fisik? 3. Mengapa konektor fiber tidak boleh dilihat langsung?
4. Tim mana yang perlu menerima eskalasi?

### Skenario 4 --- Unauthorized access

CCTV menunjukkan seseorang masuk mengikuti pemegang badge.

Pertanyaan: 1. Apa nama kejadian tersebut? 2. Apa tindakan awal sesuai
SOP? 3. Mengapa visitor/access log penting? 4. Mengapa technician tidak
boleh mengabaikan kejadian tersebut?

### Skenario 5 --- Fire panel trouble

Fire alarm panel menunjukkan trouble/fault.

Pertanyaan: 1. Apa perbedaan trouble dan fire alarm aktif menurut sistem
site? 2. Mengapa fault harus segera dilaporkan? 3. Mengapa sistem tidak
boleh di-reset sembarangan? 4. Bagaimana memastikan life safety tetap
terjaga?

## C. Format catatan inspeksi sederhana

  -----------------------------------------------------------------------------------------------------------
  Tanggal/Waktu   Area/Equipment   Parameter/Status   Temuan     Tindakan/Eskalasi   PIC        Status
  --------------- ---------------- ------------------ ---------- ------------------- ---------- -------------
  YYYY-MM-DD      UPS-01           Normal/Alarm       Isi temuan Isi tindakan        Nama/Tim   Open/Closed
  HH:MM                                                                                         

  YYYY-MM-DD      CRAH-01          Normal/Alarm       Isi temuan Isi tindakan        Nama/Tim   Open/Closed
  HH:MM                                                                                         

  YYYY-MM-DD      Rack/Network     Normal/Alarm       Isi temuan Isi tindakan        Nama/Tim   Open/Closed
  HH:MM                                                                                         
  -----------------------------------------------------------------------------------------------------------

## D. Rekomendasi tahap belajar berikutnya

Setelah menyelesaikan Data Center Foundation Module 01--13, tahap
berikutnya adalah:

**DATA CENTER TECHNICIAN --- PRACTICAL & OPERATIONAL TRAINING**

Urutan materi praktik yang disarankan: 1. Reading Electrical Single Line
Diagram (SLD). 2. Electrical Panel Inspection and Safety. 3. UPS
Operation & Troubleshooting. 4. Generator Operation & ATS. 5.
Transformer and Switchgear Inspection. 6. CRAC/CRAH Troubleshooting. 7.
Chiller and Pump Operation. 8. Temperature & Humidity Measurement. 9.
Rack and Server Installation. 10. Fiber Optic Inspection. 11. Structured
Cabling. 12. DCIM/BMS Operation. 13. Preventive Maintenance Procedure.
14. Incident Handling and Escalation. 15. MOP, SOP, and EOP. 16. Shift
Handover and Technical Reporting. 17. Data Center Emergency Response.
18. Practical Technician Interview Preparation.

> **Peringatan keselamatan:** modul praktik harus membedakan pemeriksaan
> visual/monitoring yang boleh dilakukan technician dari pekerjaan
> listrik, switching, pengujian, isolasi, dan pekerjaan mekanikal yang
> hanya boleh dilakukan personel kompeten serta berwenang. Selalu ikuti
> SOP lokasi, permit, LOTO, manual OEM, dan instruksi supervisor.

------------------------------------------------------------------------

## Tentang diagram di GitHub

GitHub dapat merender blok Mermaid pada file Markdown. Jika diagram
tidak tampil pada platform lain, gunakan GitHub atau editor Markdown
yang mendukung Mermaid. Diagram dalam dokumen ini adalah ilustrasi
konseptual, bukan as-built drawing atau dokumen engineering untuk
melakukan switching/instalasi.

## License and portfolio note

Materi ini disusun sebagai catatan pembelajaran pribadi. Untuk
penggunaan profesional, verifikasi setiap prosedur dan parameter
terhadap standar resmi, desain fasilitas, manual pabrikan, dan SOP
organisasi. Jangan menggunakan diagram konseptual ini sebagai instruksi
kerja lapangan.
