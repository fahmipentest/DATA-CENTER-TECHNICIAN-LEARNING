[01_COMMISSIONING_FUNDAMENTALS.md](https://github.com/user-attachments/files/36968460/01_COMMISSIONING_FUNDAMENTALS.md)
# MODUL 01 — COMMISSIONING FUNDAMENTALS
## Dasar-Dasar Commissioning pada Data Center

**Nama file:** `01_COMMISSIONING_FUNDAMENTALS.md`  
**Program:** Data Center Commissioning Learning Program  
**Target pembaca:** Pemula, Commissioning Technician, Junior Commissioning Engineer  
**Level:** Beginner  
**Disiplin:** Mechanical, Electrical, Plumbing, Controls, dan Integrated Systems

---

## 1. Tujuan Pembelajaran

Setelah mempelajari modul ini, peserta diharapkan mampu:

1. Menjelaskan pengertian Commissioning (Cx).
2. Memahami alasan Commissioning sangat penting pada fasilitas Data Center.
3. Membedakan installation, inspection, testing, verification, dan Commissioning.
4. Memahami hubungan Commissioning dengan Quality Assurance (QA) dan Quality Control (QC).
5. Menjelaskan tujuan umum tahapan Cx1 sampai Cx5.
6. Mengenali pihak-pihak yang terlibat dalam proses Commissioning.
7. Memahami tanggung jawab dasar Commissioning Technician.
8. Mengenali istilah dasar yang sering digunakan dalam pekerjaan Commissioning.
9. Memahami pentingnya dokumen, evidence, acceptance criteria, dan keselamatan kerja.

---

# 2. Apa Itu Commissioning?

**Commissioning (Cx)** adalah proses yang terencana, sistematis, dan terdokumentasi untuk memastikan bahwa fasilitas, sistem, serta equipment telah dirancang, dipasang, diuji, dan dapat dioperasikan sesuai kebutuhan Owner dan persyaratan proyek.

Dalam proyek Data Center, Commissioning dilakukan untuk membuktikan bahwa infrastruktur pendukung operasional Data Center bekerja sesuai design intent.

Commissioning bukan hanya kegiatan menyalakan mesin atau memastikan equipment dapat berjalan. Proses ini juga mencakup pembuktian bahwa:

- Equipment sesuai dengan persyaratan proyek.
- Instalasi sesuai dengan dokumen desain yang disetujui.
- Prasyarat pengoperasian telah terpenuhi.
- Fungsi dan performa sesuai acceptance criteria.
- Alarm, interlock, dan kontrol bekerja sesuai rancangan.
- Sistem yang saling terhubung dapat bekerja bersama sesuai skenario yang direncanakan.
- Hasil inspeksi dan pengujian terdokumentasi serta dapat ditelusuri.

### 2.1 Contoh sederhana

Bayangkan sebuah Data Center memiliki beberapa equipment utama:

- Transformer.
- Generator.
- Main Switchgear.
- UPS.
- Battery Bank.
- PDU.
- Chiller.
- Pump.
- CRAH.
- Fire Protection System.
- BMS.
- EPMS.

Semua equipment tersebut memiliki fungsi masing-masing. Namun, keberadaan equipment saja belum membuktikan bahwa fasilitas siap beroperasi.

Sebagai contoh, ketika sumber listrik utama mengalami gangguan, sistem kelistrikan harus memberikan respons sesuai filosofi desain. UPS, generator, sistem transfer, dan distribusi listrik memiliki peran yang saling berkaitan.

Pada saat yang sama, sistem pendinginan harus mempertahankan kondisi lingkungan sesuai kebutuhan fasilitas dan strategi operasional yang telah ditetapkan.

Commissioning membantu membuktikan bahwa respons tersebut benar-benar sesuai dengan design intent dan dokumen proyek.

---

# 3. Mengapa Commissioning Penting pada Data Center?

Data Center merupakan fasilitas yang menyediakan infrastruktur untuk menjalankan sistem IT, server, jaringan, penyimpanan data, dan layanan digital.

Agar layanan IT dapat berjalan, Data Center membutuhkan dukungan infrastruktur yang andal, terutama:

1. **Electrical Infrastructure** — menyediakan dan mendistribusikan energi listrik.
2. **Mechanical Infrastructure** — mengelola panas dan kondisi lingkungan.
3. **Plumbing Infrastructure** — mendukung kebutuhan distribusi air dan drainase sesuai desain.
4. **Control and Monitoring Systems** — memantau serta mengendalikan kondisi fasilitas.
5. **Fire and Life Safety Systems** — mendukung keselamatan personel dan perlindungan fasilitas.

Kegagalan satu sistem dapat berdampak pada sistem lain.

### 3.1 Contoh risiko pada Data Center

| Sistem | Contoh masalah | Potensi dampak |
|---|---|---|
| Electrical | Gangguan sumber listrik | Suplai ke beban IT dapat terganggu |
| UPS | UPS tidak memberikan respons sesuai desain | Kontinuitas suplai ke beban kritis dapat terpengaruh |
| Generator | Generator tidak tersedia saat dibutuhkan | Sumber alternatif tidak dapat digunakan sesuai kebutuhan |
| Cooling | Chiller atau CRAH gagal beroperasi | Kondisi termal ruang IT dapat terganggu |
| Pump | Pump tidak bekerja sesuai fungsi | Aliran fluida dapat terganggu |
| Plumbing | Drainage atau sump system tidak berfungsi | Air dapat terakumulasi di area yang seharusnya terlindungi |
| Controls | Sensor atau komunikasi gagal | Monitoring, alarm, atau kontrol dapat terpengaruh |
| Fire Protection | Sistem tidak merespons sesuai desain | Fungsi perlindungan kebakaran dapat terganggu |

Tabel di atas merupakan contoh risiko konseptual. Dampak aktual bergantung pada arsitektur, redundansi, proteksi, dan strategi operasi fasilitas.

### 3.2 Apa yang dibuktikan oleh Commissioning?

Commissioning bertujuan mengumpulkan bukti bahwa:

- Sistem dibangun sesuai persyaratan yang berlaku.
- Equipment dapat menjalankan fungsi yang dirancang.
- Sistem dapat merespons kondisi operasi yang ditentukan.
- Interface antar-sistem bekerja sesuai sequence of operation.
- Temuan telah dicatat, ditindaklanjuti, dan diverifikasi.
- Dokumentasi untuk penerimaan dan operasi tersedia.

**Intinya:** Commissioning mengurangi ketidakpastian mengenai kesiapan fasilitas sebelum fasilitas diterima dan dioperasikan.

---

# 4. Perbedaan Installation, Inspection, Testing, Verification, dan Commissioning

Istilah-istilah ini sering digunakan dalam proyek konstruksi dan Commissioning. Meskipun saling berhubungan, artinya berbeda.

| Istilah | Pengertian | Contoh konseptual |
|---|---|---|
| Installation | Kegiatan memasang equipment atau sistem | Memasang UPS pada lokasi yang ditentukan |
| Inspection | Pemeriksaan kondisi atau karakteristik | Memeriksa identitas dan kondisi pemasangan UPS |
| Testing | Pengujian karakteristik, kondisi, atau respons | Menguji fungsi tertentu sesuai test procedure |
| Verification | Pembuktian bahwa kondisi atau hasil memenuhi persyaratan | Membandingkan hasil aktual dengan acceptance criteria |
| Commissioning | Proses menyeluruh untuk membuktikan fasilitas dan sistem memenuhi persyaratan | Memastikan sistem bekerja sesuai design intent dan siap diterima |

### 4.1 Installation

Installation adalah proses pemasangan equipment atau sistem berdasarkan dokumen desain, spesifikasi, dan instruksi yang berlaku.

Contoh:
- Memasang transformer.
- Memasang panel listrik.
- Memasang UPS.
- Memasang chiller.
- Memasang pump.
- Memasang piping.
- Memasang ducting.

Pemasangan yang selesai belum otomatis berarti equipment telah memenuhi seluruh persyaratan Commissioning.

### 4.2 Inspection

Inspection adalah kegiatan memeriksa kondisi atau karakteristik equipment dan instalasi.

Pemeriksaan dapat mencakup:
- Identitas dan equipment tag.
- Kondisi fisik.
- Posisi dan orientasi.
- Kelengkapan.
- Kondisi instalasi.
- Label dan penandaan.
- Kesesuaian terhadap dokumen yang berlaku.

Inspection dapat bersifat visual atau menggunakan alat bantu sesuai kebutuhan dan prosedur.

**Catatan:** Pemeriksaan visual tidak otomatis membuktikan parameter teknis seperti kontinuitas grounding, tahanan isolasi, performa, atau fungsi equipment.

### 4.3 Testing

Testing adalah kegiatan menguji karakteristik, kondisi, atau respons equipment maupun sistem.

Contoh kategori:
- Electrical testing.
- Mechanical testing.
- Pressure testing.
- Functional testing.
- Performance testing.
- Integrated systems testing.

Jenis pengujian, tahap pelaksanaan, metode, dan kriteria penerimaan harus ditentukan oleh dokumen proyek yang disetujui.

### 4.4 Verification

Verification adalah pembuktian bahwa hasil atau kondisi memenuhi persyaratan yang telah ditentukan.

Contoh konseptual:

Jika spesifikasi proyek menetapkan persyaratan tertentu untuk suatu equipment, hasil aktual harus dibandingkan dengan persyaratan tersebut. Hasilnya kemudian dicatat dan ditinjau oleh pihak yang berwenang.

### 4.5 Commissioning

Commissioning menggabungkan proses perencanaan, pemeriksaan, pengujian, verifikasi, pengelolaan temuan, dokumentasi, dan penerimaan untuk membuktikan kesiapan fasilitas.

---

# 5. Commissioning vs Quality Assurance dan Quality Control

Commissioning memiliki hubungan erat dengan QA dan QC. Ketiganya saling melengkapi, tetapi fokusnya tidak sama.

| Aspek | Quality Assurance (QA) | Quality Control (QC) | Commissioning |
|---|---|---|---|
| Fokus | Sistem dan proses untuk mencegah masalah mutu | Pemeriksaan mutu hasil pekerjaan | Pembuktian fungsi, performa, dan kesiapan sistem |
| Tujuan | Memastikan proses mutu diterapkan | Memastikan hasil pekerjaan sesuai persyaratan | Memastikan sistem memenuhi design intent dan persyaratan proyek |
| Contoh aktivitas | Audit proses dan prosedur mutu | Material inspection dan installation inspection | Functional test dan integrated test |
| Contoh output | Quality records | Inspection records | Commissioning records dan reports |

### 5.1 Contoh hubungan QA, QC, dan Commissioning

Misalnya proyek sedang memasang UPS.

- **QA:** memastikan proses pekerjaan mengikuti sistem manajemen mutu dan prosedur proyek.
- **QC:** memeriksa kualitas material dan pekerjaan instalasi sesuai ITP.
- **Commissioning:** membantu membuktikan bahwa UPS dan sistem terkait menjalankan fungsi sesuai persyaratan desain melalui tahapan pengujian yang disetujui.

Aktivitas dan tanggung jawab aktual dapat saling beririsan. Pembagian final harus mengikuti kontrak, ITP, Commissioning Plan, dan responsibility matrix proyek.

---

# 6. Gambaran Umum Tahapan Cx1 sampai Cx5

Dalam modul pembelajaran ini digunakan pemetaan berikut:

| Level | Nama pembelajaran | Fokus utama | Pertanyaan yang dijawab |
|---|---|---|---|
| Cx1 | Factory Verification / FAT | Verifikasi equipment di pabrik | Apakah equipment memenuhi persyaratan factory test sebelum dikirim? |
| Cx2 | Installation Verification | Verifikasi instalasi di site | Apakah equipment diterima dan dipasang sesuai persyaratan? |
| Cx3 | Pre-Commissioning & Startup | Kesiapan dan operasi awal | Apakah prasyarat terpenuhi dan equipment siap dijalankan? |
| Cx4 | Functional Performance Testing (FPT) | Fungsi dan performa | Apakah equipment/sistem bekerja sesuai fungsi dan performa yang diminta? |
| Cx5 | Integrated Systems Testing (IST) | Integrasi antar-sistem | Apakah beberapa sistem bekerja bersama sesuai skenario yang direncanakan? |

```mermaid
flowchart TD
    A["Cx1 - Factory Verification / FAT"] --> B["Cx2 - Installation Verification"]
    B --> C["Cx3 - Pre-Commissioning & Startup"]
    C --> D["Cx4 - Functional Performance Testing"]
    D --> E["Cx5 - Integrated Systems Testing"]
    E --> F["Handover and Operational Readiness"]
```

**Catatan penting:** Pemetaan Cx1–Cx5 di atas adalah kerangka pembelajaran yang umum digunakan dalam konteks proyek Data Center, bukan nomenklatur universal. Penamaan dan pembagian aktivitas dapat berbeda antarproyek atau perusahaan. Commissioning Plan, kontrak, ITP, approved procedure, spesifikasi proyek, OEM manual, dan arahan Cx Authority merupakan acuan utama.

## 6.1 Cx1 — Factory Verification

Fokus pembelajaran Cx1 adalah verifikasi equipment di pabrik, termasuk FAT sesuai scope yang disetujui.

Contoh equipment:
- UPS.
- Transformer.
- Switchgear.
- Generator control panel.
- Chiller.
- Pump package.
- Control panel.

FAT tidak membuktikan bahwa instalasi di site sudah benar atau bahwa seluruh interface site telah berfungsi.

## 6.2 Cx2 — Installation Verification

Fokus Cx2 adalah memastikan equipment yang diterima dan dipasang di lokasi memenuhi persyaratan proyek.

Secara konseptual, verifikasi dapat berkaitan dengan:
- Identitas equipment.
- Kesesuaian terhadap drawing.
- Kondisi fisik.
- Kesesuaian instalasi.
- Dokumen dan catatan inspeksi.
- Status deficiency.

Detail aktivitas inspeksi dan pengukuran ditempatkan dalam modul teknis Cx2.

## 6.3 Cx3 — Pre-Commissioning & Startup

Fokus Cx3 adalah memastikan prasyarat terpenuhi sebelum equipment dijalankan dan mendukung proses startup sesuai prosedur.

Pre-Commissioning berfokus pada readiness. Startup berfokus pada proses menjalankan equipment sesuai instruksi yang berlaku.

## 6.4 Cx4 — Functional Performance Testing

FPT bertujuan membuktikan fungsi dan performa equipment atau sistem terhadap design intent dan acceptance criteria.

Contoh area fungsi:
- Mode operasi.
- Respons kontrol.
- Alarm.
- Interlock.
- Urutan operasi.
- Parameter performa yang ditetapkan.

## 6.5 Cx5 — Integrated Systems Testing

IST bertujuan membuktikan bahwa beberapa sistem yang saling terhubung dapat bekerja bersama sesuai skenario yang disetujui.

Contoh konseptual: skenario gangguan sumber listrik dapat melibatkan UPS, generator, sistem transfer, distribusi listrik, cooling system, BMS, dan EPMS.

IST tidak sekadar mengulang pengujian equipment satu per satu. Fokusnya adalah respons terintegrasi dan hubungan antar-sistem.

---

# 7. Pihak yang Terlibat dalam Commissioning

Commissioning merupakan pekerjaan kolaboratif. Pihak yang terlibat dan tanggung jawabnya dapat berbeda sesuai kontrak dan struktur proyek.

| Pihak | Tanggung jawab umum |
|---|---|
| Owner | Menetapkan kebutuhan dan menerima fasilitas sesuai kontrak |
| Owner's Representative | Mewakili kepentingan Owner dalam koordinasi proyek |
| Consultant / Design Engineer | Mengembangkan desain dan menjelaskan design intent |
| Main Contractor | Mengelola pekerjaan konstruksi sesuai kontrak |
| MEP Contractor | Melaksanakan pekerjaan instalasi MEP |
| Specialist Contractor | Melaksanakan pekerjaan spesialis sesuai scope |
| OEM / Vendor | Menyediakan equipment, manual, dan dukungan teknis |
| QA/QC Team | Menjalankan aktivitas penjaminan dan pengendalian mutu |
| Commissioning Authority / Provider | Mengelola atau mengawasi proses Commissioning sesuai mandat |
| Commissioning Engineer | Mendukung koordinasi dan evaluasi teknis |
| Commissioning Technician | Mendukung inspeksi, pengujian, pencatatan, dan evidence sesuai kewenangan |
| Operations Team | Memberikan masukan operasional dan menerima fasilitas |

## 7.1 Commissioning Technician

Commissioning Technician mendukung kegiatan Commissioning di lapangan. Peran ini tidak hanya membutuhkan kemampuan menggunakan alat, tetapi juga pemahaman terhadap equipment, dokumen, prosedur, dan keselamatan.

Kemampuan dasar yang perlu dikembangkan:

1. Mengenali equipment dan equipment tag.
2. Memahami fungsi dasar equipment.
3. Membaca drawing dan dokumen terkait sesuai kompetensi.
4. Memahami scope aktivitas dan tahapan Cx.
5. Mengikuti approved procedure.
6. Memahami bahaya dan kontrol keselamatan.
7. Mengenali alat ukur yang digunakan dan memeriksa kesesuaian serta status kalibrasinya.
8. Mencatat hasil aktual dengan satuan yang benar.
9. Mengumpulkan evidence.
10. Melaporkan kondisi tidak normal atau deficiency.
11. Memahami batas kewenangan dan melakukan eskalasi bila diperlukan.

### 7.2 Batas kewenangan dan keselamatan

Commissioning Technician tidak boleh menganggap bahwa semua aktivitas teknis boleh dilakukan sendiri.

Aktivitas seperti:
- Electrical switching.
- Energization.
- Pengoperasian equipment berisiko tinggi.
- Perubahan protection setting.
- Simulasi kegagalan pada sistem live.
- Pekerjaan yang memerlukan LOTO atau permit khusus.

harus mengikuti prosedur proyek dan hanya dilakukan oleh personel yang kompeten serta berwenang.

Jangan memulai pekerjaan apabila:
- Prosedur belum disetujui.
- Permit atau otorisasi belum tersedia.
- Risiko belum dikendalikan.
- Kondisi isolasi energi belum dipastikan.
- Personel atau witness wajib belum tersedia.
- Kondisi lapangan tidak sesuai rencana kerja.

---

# 8. Prinsip Dasar Commissioning

Seorang Commissioning Technician perlu memahami prinsip berikut.

## 8.1 Do not assume

Jangan membuat asumsi bahwa equipment sudah benar hanya karena terlihat rapi, sudah terpasang, atau dapat menyala.

Gunakan dokumen dan bukti untuk memverifikasi kondisi.

## 8.2 Follow approved documents

Gunakan dokumen yang berlaku dan telah disetujui, termasuk:
- Commissioning Plan.
- Approved drawing.
- ITP.
- Approved test procedure.
- Project specification.
- OEM manual.
- Method statement.
- JSA dan permit yang relevan.

## 8.3 Know the acceptance criteria

Sebelum menyatakan hasil PASS, pahami kriteria penerimaan yang berlaku.

Acceptance criteria tidak boleh dibuat berdasarkan perkiraan atau pengalaman pribadi apabila dokumen proyek telah menetapkannya.

## 8.4 Record actual results

Catat hasil aktual, satuan, waktu, kondisi pengujian, identitas alat ukur, dan informasi relevan lainnya.

Jangan mengubah atau mengarang hasil pengukuran.

## 8.5 Evidence matters

Setiap hasil harus didukung evidence yang sesuai, seperti checklist, test sheet, foto, event log, instrument record, atau witness record.

## 8.6 Safety comes first

Keselamatan personel, fasilitas, dan beban IT harus menjadi prioritas. Pengujian tidak boleh dilakukan dengan mengabaikan permit, risk assessment, LOTO, batas kewenangan, dan prosedur yang berlaku.

## 8.7 Traceability

Setiap aktivitas harus dapat ditelusuri ke equipment tag, dokumen dan revisi, prosedur, hasil, deficiency, serta pihak yang melakukan review/approval.

---

# 9. Konsep PASS, FAIL, HOLD, dan N/A

Hasil inspeksi atau pengujian umumnya diberi status sesuai sistem dokumentasi proyek.

| Status | Makna umum | Tindakan |
|---|---|---|
| PASS | Hasil memenuhi acceptance criteria | Dokumentasikan dan ajukan review/sign-off |
| FAIL | Hasil tidak memenuhi acceptance criteria | Catat deficiency dan lakukan tindak lanjut |
| HOLD | Aktivitas belum dapat dilanjutkan atau hasil belum dapat dinilai | Tahan aktivitas/penilaian dan selesaikan prasyarat |
| N/A | Item tidak berlaku untuk scope tersebut | Berikan alasan dan approval sesuai prosedur |

**Penting:** Definisi status dan kewenangan untuk menetapkannya harus mengikuti prosedur proyek.

---

# 10. Istilah Dasar Commissioning

| Istilah | Kepanjangan / arti |
|---|---|
| Cx | Commissioning |
| CxA | Commissioning Authority |
| CxP | Commissioning Provider |
| MEP | Mechanical, Electrical, Plumbing |
| OPR | Owner's Project Requirements |
| BOD | Basis of Design |
| FAT | Factory Acceptance Test |
| SAT | Site Acceptance Test |
| FPT | Functional Performance Test |
| IST | Integrated Systems Test |
| ITP | Inspection and Test Plan |
| OEM | Original Equipment Manufacturer |
| QA | Quality Assurance |
| QC | Quality Control |
| NCR | Non-Conformance Report |
| SOP | Standard Operating Procedure |
| MOP | Method of Procedure |
| EOP | Emergency Operating Procedure |
| O&M | Operations and Maintenance |
| BMS | Building Management System |
| EPMS | Electrical Power Monitoring System |
| UPS | Uninterruptible Power Supply |
| ATS | Automatic Transfer Switch |
| PDU | Power Distribution Unit |
| CRAH | Computer Room Air Handler |
| CRAC | Computer Room Air Conditioner |
| HVAC | Heating, Ventilation, and Air Conditioning |
| JSA | Job Safety Analysis |
| LOTO | Lockout/Tagout |
| PIC | Person in Charge |

---

# 11. Contoh Penerapan 5W + 1H dalam Commissioning

Kerangka 5W + 1H membantu memahami tujuan sebuah aktivitas sebelum mempelajari prosedur teknisnya.

Contoh konseptual: verifikasi fungsi UPS.

| Elemen | Pertanyaan | Contoh jawaban konseptual |
|---|---|---|
| What | Apa yang diverifikasi? | Fungsi UPS sesuai scope test |
| Why | Mengapa dilakukan? | Untuk membuktikan fungsi sesuai persyaratan desain |
| Who | Siapa yang terlibat? | Personel berwenang, OEM bila diperlukan, Cx Team, dan witness proyek |
| Where | Di mana? | Pada UPS dan batas sistem yang ditentukan |
| When | Kapan? | Setelah prerequisite dan approval terpenuhi |
| How | Bagaimana? | Mengikuti approved test procedure, safety control, dan acceptance criteria |

Kerangka ini bukan prosedur pengujian. Detail teknis harus mengikuti dokumen yang disetujui.

---

# 12. Latihan dan Evaluasi Modul 01

## Bagian A — Pertanyaan Pemahaman

1. Jelaskan pengertian Commissioning dengan bahasa sendiri.
2. Mengapa Commissioning sangat penting bagi Data Center?
3. Apa perbedaan installation dan Commissioning?
4. Apa perbedaan inspection dan testing?
5. Apa tujuan verification?
6. Apa perbedaan QA, QC, dan Commissioning?
7. Apa yang dimaksud design intent?
8. Mengapa FAT tidak membuktikan bahwa instalasi di site sudah benar?
9. Apa perbedaan tujuan FPT dan IST?
10. Mengapa Commissioning Technician harus memahami batas kewenangannya?

## Bagian B — Studi Kasus

### Kasus 1: Equipment sudah terpasang

Sebuah UPS telah ditempatkan di ruang listrik dan terlihat dalam kondisi baik. Tim instalasi menyampaikan bahwa pekerjaan telah selesai.

**Pertanyaan:**
1. Apakah kondisi tersebut cukup untuk menyatakan UPS lulus Commissioning?
2. Informasi dan dokumen apa yang masih perlu diperiksa?
3. Mengapa pemeriksaan visual saja belum membuktikan fungsi UPS?

**Arah jawaban:** Tidak cukup. Perlu verifikasi terhadap dokumen, scope, prasyarat, pemeriksaan, pengujian, acceptance criteria, evidence, dan approval sesuai tahapan proyek.

### Kasus 2: Hasil pengujian tidak sesuai

Dalam suatu pengujian, hasil aktual tidak memenuhi acceptance criteria yang tercantum pada approved test procedure.

**Pertanyaan:**
1. Apakah hasil boleh dicatat PASS?
2. Apa yang harus dilakukan terhadap temuan?
3. Mengapa hasil aktual tidak boleh diubah agar terlihat memenuhi kriteria?

**Arah jawaban:** Jangan menyatakan PASS. Catat hasil faktual, ikuti proses deficiency, lakukan investigasi dan corrective action, kemudian retest setelah disetujui.

### Kasus 3: Permintaan melakukan switching

Seorang personel meminta Commissioning Technician melakukan switching pada panel, tetapi otorisasi dan prosedur belum tersedia.

**Pertanyaan:**
1. Apakah pekerjaan boleh langsung dilakukan?
2. Apa yang harus dipastikan terlebih dahulu?
3. Kepada siapa kondisi tersebut harus dieskalasikan?

**Arah jawaban:** Jangan melakukan switching. Pastikan prosedur, otorisasi, personel berwenang, permit, risk assessment, dan kontrol keselamatan tersedia. Eskalasikan kepada supervisor atau pihak berwenang.

## Bagian C — Tugas Praktik Konseptual

Pilih satu equipment Data Center:
- UPS.
- Generator.
- Transformer.
- Chiller.
- CRAH.
- Pump.
- Sump Pump.

Buat ringkasan satu halaman yang berisi:

1. Nama dan fungsi equipment.
2. Disiplin MEP terkait.
3. Sistem upstream dan downstream.
4. Risiko apabila equipment gagal.
5. Gambaran apa yang ingin dibuktikan pada Cx1–Cx5 sesuai scope proyek.
6. Dokumen yang perlu dipelajari.
7. Hal keselamatan yang perlu diperhatikan.

Tugas ini merupakan latihan pemahaman, bukan izin untuk melakukan pengujian atau pengoperasian equipment.

---

# 13. Ringkasan Modul 01

Commissioning adalah proses terencana dan terdokumentasi untuk membuktikan bahwa fasilitas, sistem, dan equipment memenuhi kebutuhan Owner serta persyaratan proyek.

Hal-hal utama yang perlu diingat:

- Installation berarti memasang equipment.
- Inspection berarti memeriksa kondisi atau karakteristik.
- Testing berarti menguji karakteristik atau respons.
- Verification berarti membuktikan kesesuaian terhadap persyaratan.
- Commissioning adalah proses menyeluruh yang menghubungkan perencanaan, inspeksi, pengujian, verifikasi, deficiency management, dokumentasi, dan penerimaan.
- QA, QC, dan Commissioning saling melengkapi tetapi memiliki fokus berbeda.
- Cx1–Cx5 dalam modul ini adalah kerangka pembelajaran; definisi proyek harus selalu diperiksa.
- Commissioning Technician harus memahami dokumen, evidence, acceptance criteria, keselamatan, dan batas kewenangannya.

> **Prinsip utama: Do not assume. Verify, test, document, and prove.**

---

# 14. Referensi Pembelajaran

Referensi berikut dapat digunakan untuk pendalaman. Periksa edisi, relevansi, adopsi nasional, dan persyaratan kontrak sebelum menggunakannya sebagai dasar penerimaan proyek.

1. **ASHRAE Guideline 0 — The Commissioning Process.** Kerangka umum proses Commissioning.
2. **ASHRAE Standard 202 — Commissioning Process for Buildings and Systems.** Kerangka proses Commissioning untuk bangunan dan sistem.
3. **ANSI/TIA-942 — Telecommunications Infrastructure Standard for Data Centers.** Referensi infrastruktur Data Center.
4. **Uptime Institute — Data Center Tier Standard.** Referensi konsep Tier dan topologi Data Center.
5. **Project Commissioning Plan, ITP, approved procedures, specifications, dan contract documents.** Acuan utama pelaksanaan proyek.
6. **OEM Installation, Operation & Maintenance Manuals.** Acuan khusus equipment dari produsen.

Standar atau referensi umum tidak otomatis berlaku untuk setiap proyek. Dokumen kontrak, regulasi, standar yang diadopsi, dan persyaratan proyek yang berlaku tetap menjadi acuan.

---

**Akhir Modul 01 — Commissioning Fundamentals**
