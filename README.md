[README.md](https://github.com/user-attachments/files/36364517/README1.md)
# DATA CENTER TECHNICIAN — FOUNDATION

Dokumentasi pembelajaran mandiri mengenai **Data Center & IT Infrastructure**, disusun dari tingkat fundamental hingga pemahaman menyeluruh tentang infrastruktur, sistem pendukung, monitoring, dan operasional data center.

Repository ini dibuat sebagai catatan belajar sekaligus portofolio pengembangan kompetensi menuju peran **Data Center Technician / IT Infrastructure Technician**.

---

## 🎯 Tujuan Pembelajaran

Setelah mempelajari seluruh materi dalam repository ini, diharapkan pembaca mampu:

- Menjelaskan fungsi dan hubungan antarkomponen utama data center.
- Memahami alur distribusi listrik dari sumber utilitas hingga perangkat IT.
- Memahami sistem pendinginan dan sirkulasi udara di data hall.
- Mengenali infrastruktur jaringan, keamanan fisik, dan sistem proteksi kebakaran.
- Memahami fungsi DCIM, BMS, EMS, dan NMS.
- Melakukan observasi dan inspeksi dasar sesuai kewenangan, SOP, serta prosedur keselamatan.
- Memahami dasar pelaporan, monitoring, dan penanganan alarm.

> **Catatan keselamatan:** Materi ini ditujukan untuk pembelajaran. Pekerjaan pada sistem listrik, switchgear, UPS, generator, baterai, HVAC, dan sistem fire suppression harus dilakukan hanya oleh personel yang kompeten dan berwenang, mengikuti SOP, izin kerja, serta prosedur keselamatan di fasilitas masing-masing. Jangan melakukan switching, membuka panel bertegangan, bypass interlock, atau menonaktifkan sistem proteksi tanpa otorisasi.

---

## 📚 Daftar Modul

Materi utama tersedia dalam satu file Markdown:

**[DATA_CENTER_FOUNDATION_MODULE_01-13.md](./DATA_CENTER_FOUNDATION_MODULE_01-13.md)**

Materi mencakup 13 modul berikut:

| Modul | Materi |
|---|---|
| 01 | Introduction to Data Centers |
| 02 | Data Center & Business |
| 03 | Data Center Standards |
| 04 | Data Center Site Selection |
| 05 | Data Center Facilities Areas |
| 06 | Data Center Topology Designs |
| 07 | Power Infrastructure |
| 08 | Lighting & Emergency Lighting System |
| 09 | Cooling Infrastructure |
| 10 | ICT & Network Infrastructure |
| 11 | Data Center Security |
| 12 | Fire Detection & Fire Suppression System |
| 13 | Monitoring & Reporting |

Setiap modul dirancang sebagai bahan belajar bertahap dan mencakup penjelasan konsep, komponen, fungsi, contoh penerapan, serta materi pendukung seperti checklist, pertanyaan interview, latihan, atau studi kasus sesuai topiknya.

---

## 🏗️ Gambaran Umum Infrastruktur Data Center

Secara umum, data center terdiri dari beberapa sistem yang saling mendukung:

1. **Power Infrastructure** — menyediakan dan mendistribusikan energi listrik untuk perangkat IT dan fasilitas.
2. **Cooling Infrastructure** — membuang panas yang dihasilkan server dan peralatan lainnya.
3. **ICT & Network Infrastructure** — menghubungkan server, storage, perangkat jaringan, dan pengguna.
4. **Fire Protection** — mendeteksi indikasi kebakaran dan menyediakan sistem proteksi sesuai desain fasilitas.
5. **Physical Security** — membatasi dan memantau akses ke area fasilitas.
6. **Monitoring & Building Systems** — memantau kondisi fasilitas, energi, lingkungan, dan perangkat.

### Diagram hubungan sistem utama

```mermaid
flowchart TB
    U[Utility Power] --> P[Power Distribution]
    P --> UPS[UPS and Battery System]
    UPS --> R[ rack PDU / Rack Power ]
    R --> IT[Servers, Storage and Network]

    IT -->|Heat generated| C[Cooling System]
    C -->|Cold air / chilled cooling| IT
    C --> H[Heat Rejection]

    NET[Network Connectivity] <--> IT
    SEC[Physical Security] --> DC[Data Center Facility]
    FIRE[Fire Detection and Suppression] --> DC

    MON[DCIM / BMS / EMS / NMS] -. Monitoring .-> P
    MON -. Monitoring .-> UPS
    MON -. Monitoring .-> C
    MON -. Monitoring .-> IT
    MON -. Monitoring .-> SEC
    MON -. Monitoring .-> FIRE
```

Diagram di atas merupakan gambaran konseptual. Arsitektur, urutan peralatan, jalur redundansi, dan integrasi sistem dapat berbeda pada setiap data center.

---

## 🧭 Cara Menggunakan Repository

1. Mulai dari Module 01 dan pelajari secara berurutan.
2. Baca penjelasan konsep dan pahami fungsi setiap komponen.
3. Pelajari diagram untuk memahami hubungan antarsistem.
4. Kerjakan latihan soal dan evaluasi pemahaman.
5. Gunakan checklist sebagai panduan belajar dan simulasi observasi.
6. Catat istilah teknis baru dan buat rangkuman pribadi.
7. Setelah menyelesaikan Module 01–13, lanjutkan ke tahap **Practical & Operational Training**.

### Rekomendasi urutan belajar

```mermaid
flowchart TD
    A[Module 01–03: Fundamentals] --> B[Module 04–06: Site, Facilities and Topology]
    B --> C[Module 07–09: Power, Lighting and Cooling]
    C --> D[Module 10–12: ICT, Security and Fire Protection]
    D --> E[Module 13: Monitoring and Reporting]
    E --> F[Practical & Operational Training]
```

---

## 🛠️ Tahap Pembelajaran Berikutnya

Setelah menyelesaikan Foundation Modules 01–13, tahap berikutnya adalah praktik dan pemahaman operasional, antara lain:

- Reading Electrical Single Line Diagram (SLD)
- Electrical Panel Inspection and Safety
- UPS Operation & Troubleshooting
- Generator Operation & ATS
- Transformer and Switchgear Inspection
- CRAC/CRAH Troubleshooting
- Chiller and Pump Operation
- Temperature & Humidity Measurement
- Rack and Server Installation
- Fiber Optic Inspection
- Structured Cabling
- DCIM/BMS Operation
- Preventive Maintenance Procedure
- Incident Handling and Escalation
- MOP, SOP, and EOP
- Shift Handover and Technical Reporting
- Data Center Emergency Response

---

## 📖 Referensi Standar dan Dokumentasi

Standar yang dapat dipelajari lebih lanjut, sesuai relevansi dan ketersediaan dokumen resmi:

- **ANSI/TIA-942** — Telecommunications Infrastructure Standard for Data Centers.
- **ISO/IEC 22237** — Data centre facilities and infrastructures.
- **Uptime Institute Tier Standard** — konsep klasifikasi topologi dan ketahanan fasilitas.
- **ASHRAE Thermal Guidelines** — panduan kondisi lingkungan termal untuk peralatan pemrosesan data.
- **NFPA Standards** — standar terkait keselamatan kebakaran dan sistem proteksi kebakaran.
- **IEC Standards** — standar teknis untuk instalasi dan peralatan listrik.

Gunakan edisi standar resmi dan persyaratan lokal yang berlaku. Ringkasan dalam repository ini bukan pengganti dokumen standar resmi.

---

## ⚠️ Disclaimer

Repository ini merupakan dokumentasi pembelajaran pribadi dan portofolio. Materi disusun untuk tujuan edukasi, bukan sebagai instruksi kerja resmi, desain engineering, commissioning procedure, atau pengganti SOP perusahaan.

Implementasi di lapangan harus mengikuti desain fasilitas, standar yang berlaku, instruksi pabrikan, risk assessment, izin kerja, dan arahan personel yang berwenang.

---

## 👨‍💻 Author

**Fahmi Riansyah**  
Learning focus: Data Center & IT Infrastructure Technician

Repository ini akan dikembangkan secara bertahap seiring proses pembelajaran, praktik, dan dokumentasi teknis.

---

*Keep learning. Understand the system. Follow the procedure. Work safely.*
