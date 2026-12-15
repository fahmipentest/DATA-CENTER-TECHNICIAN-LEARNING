# DATA CENTER FOUNDATION — EXTENSION

## HVAC dan Cooling Deep Dive + Materi Pelengkap — Module 14–23

**Bahasa:** Indonesia
**Fokus:** Data Center Technician — HVAC, sistem pendinginan, dan materi pelengkap yang belum dibahas di Module 01–13
**Tujuan:** Melengkapi *Data Center Foundation Module 01–13* dengan pendalaman HVAC (konsep, hitungan, operasi, perawatan, troubleshooting) dan perhitungan dasar listrik.

> **Catatan penggunaan dan akurasi**
>
> Dokumen ini adalah **ekstensi** dari handbook Module 01–13 dan dirancang berdiri di sampingnya, bukan menggantikannya. Angka dalam dokumen ini (suhu, kelembapan, tekanan, kapasitas, efisiensi, jadwal perawatan, ambang alarm) adalah **contoh umum untuk belajar**. Nilai sebenarnya bergantung pada desain fasilitas, standar yang diadopsi, manual pabrikan (OEM), regulasi setempat, dan SOP lokasi.
>
> Diagram Mermaid bersifat **konseptual**, bukan as-built drawing, dan tidak boleh dipakai sebagai instruksi kerja lapangan. Pekerjaan pada sistem refrigerasi, listrik, switching, isolasi, dan pengujian hanya boleh dilakukan personel kompeten dan berwenang dengan permit, LOTO, dan SOP yang berlaku.

---

## Cara Memakai Dokumen Ini

1. Pelajari dahulu Module 01–13 (terutama Module 07 Power dan Module 09 Cooling) sebagai gambaran besar.
2. Ikuti urutan **Module 14 → 23**. Urutannya dibangun bertahap: panas (14) → udara dan kelembapan (15) → siklus refrigerasi (16) → pendingin ruangan (17) → chilled water plant (18) → kontrol (19) → liquid cooling (20) → efisiensi (21) → perawatan dan keselamatan (22) → respons darurat (23).
3. Kerjakan contoh hitungan dengan kalkulator, lalu ganti angkanya sendiri.
4. Jawab latihan soal **tanpa melihat kunci**, lalu cocokkan.
5. Lampiran A (perhitungan listrik) berguna sebagai pelengkap Module 07.

### Hubungan dengan Module 01–13

| Module di file utama | Dilengkapi oleh |
|---|---|
| Module 09 — Cooling Infrastructure | Module 14–21 (pendalaman penuh) |
| Module 07 — Power Infrastructure | Lampiran A (perhitungan listrik) |
| Module 06 — Topology Designs (topologi cooling) | Module 18 (arsitektur loop chilled water) |
| Module 12 — Fire Detection and Suppression | Module 17 dan 23 (koordinasi HVAC dan pemadam) |
| Module 13 — Monitoring and Reporting | Module 19 (kontrol dan BMS), Module 23 (respons alarm) |
| Module 02 — Data Center and Business | Module 23 (ride-through dan dampak bisnis kegagalan cooling) |
| Module 03 — Standards and Ratings | Module 15 (ASHRAE thermal guidelines) |

---

## Daftar Isi

- [Module 14 — Thermal Fundamentals dan Heat Load](#module-14--thermal-fundamentals-dan-heat-load)
- [Module 15 — Psychrometrics dan Environmental Envelope](#module-15--psychrometrics-dan-environmental-envelope)
- [Module 16 — Refrigeration Cycle in Depth](#module-16--refrigeration-cycle-in-depth)
- [Module 17 — Room Cooling dan Airflow Management](#module-17--room-cooling-dan-airflow-management)
- [Module 18 — Chilled Water Plant](#module-18--chilled-water-plant)
- [Module 19 — HVAC Controls dan BMS](#module-19--hvac-controls-dan-bms)
- [Module 20 — Liquid Cooling dan High-Density](#module-20--liquid-cooling-dan-high-density)
- [Module 21 — Cooling Efficiency dan Metrics](#module-21--cooling-efficiency-dan-metrics)
- [Module 22 — HVAC Maintenance, Troubleshooting, dan Safety](#module-22--hvac-maintenance-troubleshooting-dan-safety)
- [Module 23 — Thermal Emergency Response dan Case Studies](#module-23--thermal-emergency-response-dan-case-studies)
- [Lampiran A — Electrical Calculation Primer](#lampiran-a--electrical-calculation-primer)
- [Lampiran B — Cheat Sheet Rumus](#lampiran-b--cheat-sheet-rumus)
- [Lampiran C — Glossary HVAC](#lampiran-c--glossary-hvac)
- [Lampiran D — Interview Questions HVAC](#lampiran-d--interview-questions-hvac)
- [Lampiran E — Rencana Belajar dan Referensi](#lampiran-e--rencana-belajar-dan-referensi)

---

# Module 14 — Thermal Fundamentals dan Heat Load

## 1. Learning objectives

Setelah module ini, Anda mampu:

- Membedakan suhu dan panas.
- Menjelaskan kalor sensibel dan laten.
- Mengonversi kW, TR, BTU/jam, dan kcal/jam.
- Menghitung beban panas (heat load) ruang server.
- Menghitung kebutuhan aliran udara dan aliran air.

## 2. Suhu dan panas itu berbeda

- **Suhu**: seberapa panas suatu benda (°C, K, °F).
- **Panas (kalor)**: energi yang berpindah karena perbedaan suhu (joule, kWh).

Analogi: suhu seperti tinggi air di bak, panas seperti jumlah air. Secangkir air mendidih bersuhu tinggi tetapi menyimpan panas jauh lebih sedikit daripada sebak air hangat.

```text
K  = °C + 273,15
°F = (°C × 1,8) + 32
Selisih 1 K = selisih 1 °C   (ΔT boleh ditulis dalam K atau °C)
```

## 3. Daya dan energi

- **Daya** adalah laju: 1 W = 1 J/s. 1 kW = 1.000 W.
- **Energi** adalah total: 1 kWh = 1 kW × 1 jam = 3.600 kJ.

Kapasitas pendinginan dinyatakan sebagai **daya** (kW), yaitu seberapa cepat panas dapat dibuang.

## 4. Kalor sensibel dan kalor laten

**Kalor sensibel** mengubah suhu tanpa mengubah wujud:

```text
Q = m × c × ΔT
Q = kalor, m = massa, c = kalor jenis, ΔT = perubahan suhu
```

| Zat | Kalor jenis (c) | Massa jenis (perkiraan) |
|---|---|---|
| Udara | 1,005 kJ/kg·K | 1,2 kg/m³ |
| Air | 4,186 kJ/kg·K | 1.000 kg/m³ |
| Larutan propilen glikol 25% | sekitar 3,9 kJ/kg·K | sekitar 1.020 kg/m³ |

Poin penting: per volume, air menyimpan panas sekitar **3.500 kali** lebih banyak dari udara. Itu sebabnya pipa air kecil dapat memindahkan panas yang memerlukan saluran udara besar, dan itu alasan liquid cooling berkembang (Module 20).

**Kalor laten** mengubah wujud tanpa mengubah suhu. Menguapkan 1 kg air pada suhu ruangan memerlukan sekitar **2.400 kJ**. Karena itu:

- Cooling tower efektif membuang panas lewat penguapan sebagian kecil air.
- Mengembunkan uap air di udara (dehumidifikasi) memboroskan kapasitas pendingin.

## 5. Tiga cara perpindahan panas

| Cara | Penjelasan | Contoh di data center |
|---|---|---|
| Konduksi | Panas merambat melalui padatan | Chip ke heat sink |
| Konveksi | Panas dibawa aliran fluida | Udara dingin meniup panas server |
| Radiasi | Panas dipancarkan sebagai gelombang | Panas matahari lewat jendela (kecil di ruang server) |

Pendingin tidak "menciptakan dingin"; pendingin **memindahkan panas** dari tempat yang tidak diinginkan ke lingkungan.

```mermaid
flowchart LR
    IT["IT Load<br/>(daya listrik menjadi panas)"] --> AIR["Udara panas<br/>dari server"]
    AIR --> COIL["Koil CRAH"]
    COIL --> CHW["Chilled Water"]
    CHW --> CH["Chiller"]
    CH --> CW["Condenser Water"]
    CW --> CT["Cooling Tower"]
    CT --> ATM["Atmosfer"]
```

## 6. Satuan kapasitas pendingin

| Satuan | Konversi |
|---|---|
| kW | 1 kW = 3.412 BTU/jam = 860 kcal/jam |
| BTU/jam | 1 BTU/jam = 0,293 W |
| TR (Ton Refrigerasi) | 1 TR = 12.000 BTU/jam = 3,517 kW |

Contoh: 100 kW = 341.200 BTU/jam = 100 ÷ 3,517 ≈ **28,4 TR**.

> Catatan: "PK" pada AC rumah adalah satuan daya motor kompresor, bukan kapasitas pendinginan. Kapasitas pendinginan AC memakai BTU/jam.

## 7. Beban panas (heat load) ruang server

Pendingin harus membuang **semua panas** di ruangan.

| Sumber | Perkiraan |
|---|---|
| Peralatan IT | Hampir 100% dari daya IT |
| Kehilangan UPS | (1 ÷ efisiensi − 1) × beban |
| Trafo, PDU, kabel | Sebagian kecil persen |
| Penerangan | Sekitar 5–12 W/m² |
| Manusia | Sekitar 100–120 W/orang |
| Selubung bangunan dan kebocoran udara | Bergantung insulasi dan tekanan ruang |

**Contoh:** ruang 400 m², IT 500 kW, efisiensi UPS 95%, penerangan 10 W/m², 3 orang, selubung bangunan 5 kW.

```text
IT              = 500,0 kW
Loss UPS        = 500 / 0,95 − 500 = 26,3 kW
Penerangan      = 400 × 10 W       =  4,0 kW
Manusia         = 3 × 0,1          =  0,3 kW
Selubung        =                     5,0 kW
Total           ≈ 535,6 kW  = 152 TR
```

Aturan praktis awal: beban panas total ≈ beban IT × 1,05–1,3. Kapasitas terpasang harus lebih besar karena redundansi (N+1).

## 8. Kebutuhan aliran udara

```text
Q udara (m³/s) = P (kW) ÷ (1,2 × 1,005 × ΔT) = P ÷ (1,206 × ΔT)
```

ΔT adalah kenaikan suhu udara saat melewati server (umumnya 10–15 K).

| ΔT server | Aliran udara per 1 kW |
|---|---|
| 8 K | 0,104 m³/s (± 373 m³/jam) |
| 10 K | 0,083 m³/s (± 298 m³/jam) |
| 12 K | 0,069 m³/s (± 249 m³/jam) |
| 15 K | 0,055 m³/s (± 199 m³/jam) |

Contoh: rak 12 kW, ΔT 12 K → 12 × 0,069 = **0,83 m³/s** (± 2.990 m³/jam). Rumus pendekatan satuan Amerika: `CFM ≈ 3,16 × Watt ÷ ΔT(°F)`.

Semakin kecil ΔT, semakin banyak udara dibutuhkan. Udara yang kurang memicu **recirculation** (Module 17).

## 9. Kebutuhan aliran air

```text
Q air (L/s) = P (kW) ÷ (4,186 × ΔT)
```

| ΔT air | Aliran untuk beban 1.000 kW |
|---|---|
| 5 K | 47,8 L/s (± 172 m³/jam) |
| 6 K | 39,8 L/s (± 143 m³/jam) |
| 8 K | 29,9 L/s (± 108 m³/jam) |
| 10 K | 23,9 L/s (± 86 m³/jam) |

ΔT air lebih besar → aliran lebih kecil → pompa lebih hemat. ΔT yang terlalu kecil (*low delta-T*) merugikan (Module 18).

## 10. Contoh: seberapa cepat suhu naik jika cooling mati?

Ruang tertutup 100 m³ berisi udara ± 120 kg. Kapasitas panas udara = 120 × 1,005 ≈ 121 kJ/K. Beban IT 10 kW:

```text
Kenaikan suhu ≈ 10 kW ÷ 121 kJ/K ≈ 0,083 K/detik ≈ 5 K/menit
```

Kenyataannya lebih lambat karena perangkat dan struktur ikut menyerap panas (thermal mass), tetapi **dalam hitungan menit** suhu dapat melewati batas aman. Inilah alasan cooling dirancang redundan dan dipantau terus-menerus.

## 11. Checklist pemahaman

- [ ] Saya dapat menjelaskan beda suhu dan panas.
- [ ] Saya dapat mengonversi kW ↔ TR ↔ BTU/jam.
- [ ] Saya dapat menghitung beban panas ruang server.
- [ ] Saya dapat menghitung aliran udara dan air dari daya dan ΔT.
- [ ] Saya paham mengapa air jauh lebih efisien membawa panas dibanding udara.

## 12. Latihan soal

1. Konversikan 250 kW ke TR.
2. Hitung aliran udara untuk rak 15 kW dengan ΔT server 12 K.
3. Hitung aliran air (L/s) untuk 600 kW dengan ΔT 6 K.
4. IT 300 kW, efisiensi UPS 96%, penerangan 2 kW. Hitung total beban panas dan TR.
5. Jelaskan perbedaan kalor sensibel dan laten.
6. Mengapa semakin kecil ΔT server, semakin banyak udara dibutuhkan?

### Kunci ringkas

1. 250 ÷ 3,517 ≈ **71,1 TR**.
2. 15 × 0,0691 ≈ **1,04 m³/s**.
3. 600 ÷ (4,186 × 6) ≈ **23,9 L/s**.
4. Loss UPS = 300 ÷ 0,96 − 300 = 12,5 kW. Total = 300 + 12,5 + 2 = **314,5 kW ≈ 89,4 TR**.
5. Sensibel mengubah suhu; laten mengubah wujud (misalnya penguapan atau pengembunan) tanpa mengubah suhu.
6. Panas yang sama harus dibawa dengan kenaikan suhu yang lebih kecil, sehingga massa udara yang mengalir harus lebih besar.

### Interview questions

1. Mengapa data center menghitung kapasitas pendinginan dalam kW atau TR?
2. Jelaskan cara menghitung kebutuhan aliran udara sebuah rak.
3. Jika pendingin mati, seberapa cepat suhu naik dan mengapa?

---

# Module 15 — Psychrometrics dan Environmental Envelope

## 1. Learning objectives

- Menjelaskan dry-bulb, wet-bulb, dew point, RH, humidity ratio, dan enthalpy.
- Menjelaskan mengapa kelembapan penting di data center.
- Menjelaskan kelas dan rentang suhu ASHRAE.
- Membedakan koil kering dan koil basah.
- Memahami tantangan iklim tropis.

## 2. Istilah utama

| Istilah | Arti |
|---|---|
| Dry-bulb (DB) | Suhu udara biasa |
| Wet-bulb (WB) | Suhu termometer berkain basah. Menentukan batas cooling tower dan pendinginan evaporatif |
| Dew point (DP) | Suhu saat uap mulai mengembun jika udara didinginkan tanpa menambah uap |
| Relative humidity (RH) | Perbandingan kandungan uap dengan maksimum pada suhu itu (%) |
| Humidity ratio (W) | Massa uap per kg udara kering (g/kg) |
| Enthalpy (h) | Total energi udara (sensibel + laten), kJ/kg |

RH bukan ukuran langsung jumlah uap tanpa melihat suhu. Udara hangat menampung lebih banyak uap. Jika udara didinginkan tanpa mengubah jumlah uap, RH **naik**; di 100% uap mengembun.

**Contoh:** udara 24 °C, RH 50% → titik embun ≈ **12,9 °C**, humidity ratio ≈ **9,4 g/kg**. Permukaan apa pun di bawah 12,9 °C akan berembun.

## 3. Mengapa kelembapan penting?

- **Terlalu lembap:** kondensasi, korosi, jamur.
- **Terlalu kering:** listrik statis (ESD) yang merusak komponen.

Pedoman lama menyebut RH 40–60%. Pedoman ASHRAE yang lebih baru mengatur kelembapan berdasarkan **titik embun** dan RH maksimum (rekomendasi sekitar −9 °C sampai 15 °C titik embun dengan RH tidak melebihi sekitar 60–70%, bergantung edisi). Titik embun lebih stabil karena tidak berubah dengan suhu. Selalu cek edisi dan kebijakan lokasi.

## 4. Standar suhu ASHRAE untuk peralatan IT

Suhu diukur di **sisi masuk udara (inlet) peralatan IT**, bukan di return air.

| Kelas | Rentang allowable |
|---|---|
| A1 | 15–32 °C |
| A2 | 10–35 °C |
| A3 | 5–40 °C |
| A4 | 5–45 °C |

**Recommended** pada inlet: **18–27 °C**. Rentang *allowable* untuk kondisi sementara atau perangkat tertentu.

## 5. Proses psikrometrik dasar

| Proses | Yang terjadi | Di data center |
|---|---|---|
| Pendinginan sensibel | Suhu turun, kandungan uap dan titik embun tetap | Mayoritas beban |
| Pendinginan + dehumidifikasi | Suhu turun dan uap mengembun | Dihindari bila tidak perlu |
| Humidifikasi | Uap ditambahkan | Saat terlalu kering |
| Pemanasan | Suhu naik | Reheat tertentu |

**SHR (Sensible Heat Ratio)** = kalor sensibel ÷ total. AC kenyamanan sekitar 0,7. Data center hampir seluruhnya sensibel (**SHR 0,9–1,0**), sehingga memakai AC presisi dengan aliran udara besar dan pengembunan minimal.

## 6. Koil kering vs koil basah

```mermaid
flowchart TD
    A["Suhu permukaan koil"] --> B{"Di bawah titik embun ruangan?"}
    B -- "Tidak" --> C["Koil kering<br/>tidak ada pengembunan<br/>efisien"]
    B -- "Ya" --> D["Koil basah<br/>uap mengembun<br/>kapasitas terbuang untuk laten"]
```

Contoh: titik embun ruangan 13 °C. Air dingin 18 °C → koil kering. Air dingin 7 °C → koil basah. Inilah salah satu alasan desain modern menaikkan suhu chilled water.

## 7. Udara luar di iklim tropis

Udara luar sekitar 32 °C dengan RH 70% memiliki titik embun ≈ **26 °C**. Artinya sangat "basah" bagi data center.

- Jaga ruang server bertekanan **sedikit positif** dan pintu tertutup.
- Waspadai pintu terbuka lama dan proses bongkar muat.
- Peluang *free cooling* udara luar terbatas.
- Wet-bulb tinggi sepanjang tahun membatasi kinerja cooling tower (Module 18).

## 8. Kontrol kelembapan

- **Humidifier:** steam canister, infrared, ultrasonic, adiabatic. Humidifier uap boros listrik.
- **Dehumidifikasi** terjadi saat koil di bawah titik embun.
- **Hindari konflik:** satu unit melembapkan sementara unit lain mengeringkan. Gunakan kontrol terpusat dan setpoint berbasis titik embun yang sama.
- **Vapor barrier** pada dinding dan atap mencegah uap luar masuk.

## 9. Alat ukur

Termo-higrometer, data logger (bawah, tengah, atas inlet rak), sling psychrometer (DB dan WB), anemometer atau balometer (aliran udara tile), dan manometer diferensial (tekanan underfloor atau antar aisle).

## 10. Checklist pemahaman

- [ ] Saya dapat menjelaskan titik embun dan hubungannya dengan RH.
- [ ] Saya paham kelas ASHRAE A1–A4 dan rentang recommended.
- [ ] Saya dapat menjelaskan koil kering vs basah.
- [ ] Saya paham mengapa udara luar tropis menjadi tantangan.

## 11. Latihan soal

1. Apa itu titik embun?
2. Apa yang terjadi pada RH jika udara didinginkan tanpa menambah uap?
3. Rentang suhu recommended ASHRAE pada inlet IT?
4. Mengapa SHR data center mendekati 1?
5. Titik embun ruangan 13 °C. Permukaan koil 10 °C. Apa yang terjadi?
6. Mengapa kelembapan sebaiknya dikontrol berdasarkan titik embun?

### Kunci ringkas

1. Suhu saat uap mulai mengembun pada pendinginan tanpa penambahan uap.
2. RH naik, mencapai 100% di titik embun.
3. 18–27 °C.
4. Beban hampir seluruhnya dari peralatan listrik (kalor sensibel), nyaris tanpa uap.
5. Koil basah: terjadi pengembunan dan dehumidifikasi (kapasitas terbuang).
6. Titik embun tidak berubah dengan suhu sehingga stabil untuk dipantau dan dikontrol.

### Interview questions

1. Jelaskan perbedaan dry-bulb dan wet-bulb.
2. Mengapa kondensasi di pipa chilled water bisa terjadi?
3. Mengapa menaikkan suhu chilled water bisa menaikkan efisiensi?

---

# Module 16 — Refrigeration Cycle in Depth

## 1. Learning objectives

- Menjelaskan siklus kompresi uap dan fungsi tiap komponen.
- Menghitung COP, kW/TR, dan EER.
- Menjelaskan superheat dan subcooling.
- Mengenali jenis refrigeran, GWP, dan klas keselamatan.
- Mengenali jenis kompresor dan komponen pendukung.

## 2. Prinsip dasar

Panas dipindahkan oleh **refrigeran** yang menguap (menyerap panas) dan mengembun (melepas panas). Titik didih bergantung pada **tekanan**: di evaporator tekanan rendah sehingga refrigeran menguap pada sekitar 5–10 °C; di kondenser tekanan tinggi sehingga mengembun pada sekitar 40–55 °C.

```mermaid
flowchart LR
    EVAP["Evaporator<br/>menyerap panas<br/>cair ke uap"] --> COMP["Kompresor<br/>menaikkan tekanan<br/>dan suhu"]
    COMP --> COND["Kondenser<br/>membuang panas<br/>uap ke cair"]
    COND --> EXP["Katup ekspansi<br/>menurunkan tekanan"]
    EXP --> EVAP
```

| Komponen | Fungsi | Kondisi refrigeran |
|---|---|---|
| Evaporator | Menyerap panas dari udara atau air | Cair-uap menjadi uap, tekanan rendah |
| Kompresor | Menaikkan tekanan dan suhu | Uap panas bertekanan tinggi |
| Kondenser | Membuang panas | Uap menjadi cair, tekanan tinggi |
| Katup ekspansi | Menurunkan tekanan, mengatur aliran | Campuran cair-uap dingin |

## 3. Energi dan efisiensi

Panas yang dibuang kondenser = panas yang diserap evaporator + kerja kompresor.

```text
COP   = kapasitas pendinginan (kW) ÷ daya listrik masuk (kW)
kW/TR = 3,517 ÷ COP
EER   = 3,412 × COP   (BTU/jam per watt)
```

**Contoh:** chiller 500 TR (1.758 kW pendinginan), 0,6 kW/TR → 300 kW listrik.

```text
COP = 1.758 ÷ 300 = 5,86
Panas dibuang kondenser = 1.758 + 300 = 2.058 kW (1,17 × beban pendinginan)
```

Cooling tower atau kondenser harus dirancang untuk 2.058 kW, bukan 1.758 kW.

Perkiraan efisiensi: chiller water-cooled sekitar 0,5–0,7 kW/TR; air-cooled sekitar 1,0–1,4 kW/TR (bergantung beban dan suhu lingkungan).

## 4. Superheat dan subcooling

```text
Superheat  = suhu uap di saluran hisap − suhu jenuh pada tekanan hisap   (sekitar 5–10 K)
Subcooling = suhu jenuh pada tekanan cairan − suhu saluran cairan        (sekitar 5–12 K)
```

Superheat memastikan hanya **uap** masuk kompresor. Subcooling memastikan hanya **cairan** mencapai katup ekspansi. Nilai pasti mengikuti manual OEM.

**Diagnosis awal (panduan umum, bukan pengganti manual):**

| Gejala | Kemungkinan penyebab |
|---|---|
| Superheat tinggi, subcooling rendah, tekanan rendah | Refrigeran kurang (bocor) |
| Subcooling tinggi, tekanan tinggi | Refrigeran berlebih atau kondenser kotor |
| Superheat dan subcooling tinggi, tekanan hisap rendah | Sumbatan saluran cairan (misalnya filter drier) |
| Superheat sangat rendah | Katup ekspansi membuka berlebih, risiko cairan ke kompresor |
| Tekanan dan suhu buang tinggi | Kondenser kotor, kipas bermasalah, suhu lingkungan tinggi |

## 5. Jenis refrigeran

| Refrigeran | Perkiraan GWP | Klas keselamatan | Catatan |
|---|---|---|---|
| R-410A | ± 2.090 | A1 | CRAC dan unit lama-menengah, tekanan tinggi |
| R-134a | ± 1.430 | A1 | Chiller screw dan centrifugal |
| R-407C | ± 1.770 | A1 | Pengganti R-22, ada glide |
| R-32 | ± 675 | A2L | GWP lebih rendah, sedikit mudah terbakar |
| R-513A | ± 630 | A1 | Pengganti R-134a |
| R-1234ze | < 1 | A2L | Chiller baru |
| R-454B | ± 470 | A2L | Pengganti R-410A |
| R-290 (propana) | ± 3 | A3 | Mudah terbakar |

GWP mengukur dampak pemanasan global dibanding CO₂ dan bervariasi antar laporan IPCC. Klas keselamatan: **A1** tidak beracun dan tidak mudah terbakar, **A2L** sedikit mudah terbakar, **A3** mudah terbakar. Tren global menurunkan penggunaan HFC sehingga makin banyak peralatan A2L.

Aturan penting:

- Jangan mencampur jenis refrigeran.
- Isi refrigeran **menurut berat** sesuai nameplate.
- **Dilarang melepas refrigeran ke udara**; gunakan mesin recovery.
- Penanganan hanya oleh teknisi bersertifikat sesuai aturan setempat.

## 6. Komponen pendukung

| Komponen | Fungsi |
|---|---|
| Filter drier | Menyaring kotoran dan menyerap kelembapan di saluran cairan |
| Sight glass | Melihat aliran refrigeran (gelembung: kurang atau sumbatan) |
| Katup solenoid | Membuka atau menutup aliran cairan |
| Receiver | Menampung refrigeran cair |
| Accumulator | Mencegah cairan masuk kompresor |
| Oil separator | Memisahkan oli dari gas panas dan mengembalikannya |
| Pressure switch HP/LP | Mematikan kompresor saat tekanan terlalu tinggi atau rendah |
| Crankcase heater | Menjaga oli hangat agar refrigeran tidak larut saat mati |
| TXV / EEV | Katup ekspansi termostatik atau elektronik |
| Kontrol tekanan kondenser | Mengatur kipas agar tekanan stabil |

## 7. Jenis kompresor

| Jenis | Kapasitas khas | Dipakai pada | Pengaturan kapasitas |
|---|---|---|---|
| Reciprocating | Kecil–menengah | Unit lama | Pembebanan silinder |
| Scroll | Kecil–menengah | CRAC, chiller kecil | On/off, digital scroll, VFD |
| Screw | Menengah–besar (hingga sekitar 1.500 kW) | Chiller air/water-cooled | Slide valve, VFD |
| Centrifugal | Besar | Chiller water-cooled besar | Inlet guide vane, VFD |
| Centrifugal magnetic bearing (oil-free) | Menengah–besar | Chiller modern efisien | VFD, tanpa oli |

## 8. Sistem DX: cara membuang panas kondenser

| Tipe | Cara kerja | Perhatian |
|---|---|---|
| Air-cooled | Pipa refrigeran ke kondenser di luar | Batas panjang dan ketinggian pipa, jebakan oli, kebocoran |
| Glycol-cooled | Air-glikol ke dry cooler | Pompa dan campuran glikol benar |
| Water-cooled | Air dari cooling tower | Pengolahan air dan tower |

## 9. Alat ukur refrigerasi

Manifold gauge (tekanan sisi rendah dan tinggi, dikonversi ke suhu jenuh dengan tabel P-T), termometer clamp, leak detector elektronik, timbangan refrigeran, dan mesin recovery. Pekerjaan pada sisi refrigeran (membuka sistem, mengisi, recovery) **harus oleh teknisi bersertifikat**. Teknisi data center umumnya mengamati pembacaan, melaporkan anomali, dan membantu tugas pendukung.

## 10. Checklist pemahaman

- [ ] Saya dapat menjelaskan empat tahap siklus dan kondisi refrigeran di tiap titik.
- [ ] Saya dapat menghitung COP dan kW/TR.
- [ ] Saya paham superheat dan subcooling.
- [ ] Saya paham klas keselamatan refrigeran A1, A2L, A3.

## 11. Latihan soal

1. Mengapa refrigeran menguap pada suhu rendah di evaporator?
2. Chiller 800 kW pendinginan memakai 160 kW listrik. Berapa COP dan kW/TR?
3. Suhu saluran hisap 12 °C, suhu jenuh 5 °C. Berapa superheat?
4. Suhu jenuh cairan 45 °C, saluran cairan 38 °C. Berapa subcooling?
5. Apa arti klas A2L?
6. Mengapa panas yang dibuang kondenser lebih besar dari kapasitas pendinginan?

### Kunci ringkas

1. Tekanan di evaporator rendah sehingga titik didih rendah.
2. COP = 800 ÷ 160 = **5**; kW/TR = 3,517 ÷ 5 ≈ **0,70**.
3. 12 − 5 = **7 K**.
4. 45 − 38 = **7 K**.
5. Sedikit mudah terbakar (kebocoran perlu perhatian, jauhkan sumber nyala).
6. Karena kondenser membuang panas dari evaporator ditambah kerja kompresor.

### Interview questions

1. Jelaskan siklus refrigerasi dengan kata sendiri.
2. Apa tanda refrigeran kurang?
3. Mengapa refrigeran tidak boleh dilepas ke udara?

---

# Module 17 — Room Cooling dan Airflow Management

## 1. Learning objectives

- Membedakan jenis unit pendingin ruang server.
- Menjelaskan raised floor, hot/cold aisle, dan containment.
- Mengenali masalah bypass dan recirculation serta solusinya.
- Menghitung jumlah unit pendingin dengan redundansi N+1.
- Memahami koordinasi containment dan pemadam kebakaran.

## 2. Jenis unit pendingin

| Jenis | Cara kerja | Kelebihan | Kekurangan |
|---|---|---|---|
| CRAC | Refrigeran dan kompresor di dalam unit (DX) | Mandiri, tanpa chilled water | Efisiensi lebih rendah, kapasitas terbatas |
| CRAH | Koil air dingin dan kipas, tanpa kompresor | Efisien, kontrol presisi, kapasitas besar | Butuh chiller plant dan pipa |
| In-row cooler | Unit di antara rak | Cocok kepadatan tinggi, jalur udara pendek | Pipa air di white space |
| Rear-door heat exchanger | Radiator di pintu belakang rak | Panas diserap di sumber | Pipa ke rak, risiko kebocoran |
| Fan wall | Dinding kipas dan koil | Kapasitas sangat besar, redundansi kipas banyak | Butuh plenum khusus |
| Indirect evaporative / air-side economizer | Memanfaatkan udara luar atau penguapan | Hemat energi saat cuaca cocok | Terbatas di iklim lembap |

## 3. Bagian-bagian CRAH

- Koil air dingin, kipas EC (kecepatan variabel), filter udara.
- Katup kontrol air (2-way atau 3-way).
- Sensor suhu dan kelembapan (supply dan return).
- Baki dan pompa kondensat (jika koil basah), humidifier opsional, controller.
- Arah aliran: *downflow*, *upflow*, atau *horizontal*.

Kontrol suhu **supply** umumnya lebih baik dibanding suhu **return**, karena suhu supply mendekati yang dirasakan server dan tidak menyesatkan akibat pencampuran udara.

## 4. Raised floor

```mermaid
flowchart LR
    CRAH["CRAH"] --> PLEN["Plenum<br/>di bawah lantai"]
    PLEN --> TILE["Perforated tile<br/>di cold aisle"]
    TILE --> RACKIN["Inlet server"]
    RACKIN --> RACKOUT["Exhaust server<br/>hot aisle"]
    RACKOUT --> RET["Return ke CRAH"]
    RET --> CRAH
```

- Tekanan underfloor biasanya hanya puluhan Pascal (sekitar 10–25 Pa).
- Perforated tile punya persen bukaan (misalnya 25%, 50%); pilih sesuai beban rak.
- **Tile hanya di cold aisle.** Tile berlubang di hot aisle membuang udara dingin.
- **Tutup lubang kabel** dengan brush grommet.
- **Hindari penghalang** di bawah lantai (kabel dan pipa menumpuk).
- Lantai harus bersih dan bebas debu.

## 5. Hot aisle, cold aisle, dan containment

Rak disusun berhadapan: sisi depan (inlet) membentuk **cold aisle**, sisi belakang (exhaust) membentuk **hot aisle**.

| | Cold Aisle Containment (CAC) | Hot Aisle Containment (HAC) |
|---|---|---|
| Yang disekat | Lorong dingin | Lorong panas |
| Ruangan di luar | "Hangat" | "Dingin" (netral) |
| Kelebihan | Mudah dipasang pada ruang lama | Ruangan nyaman, return panas langsung ke CRAH |
| Perhatian | Lorong dingin sempit | Lorong panas sangat panas saat bekerja |

Containment memisahkan udara sehingga aliran pas dengan kebutuhan IT, suhu supply bisa dinaikkan, ΔT koil naik, dan energi turun.

## 6. Koordinasi containment dengan fire protection

- Penyekat harus **jatuh atau terbuka otomatis** saat alarm kebakaran agar gas atau sprinkler menjangkau semua area (sesuai desain dan persetujuan fire engineer).
- Pintu containment harus memungkinkan evakuasi.
- Detektor asap dan nozzle ditempatkan dengan memperhitungkan penyekat.

## 7. Bypass dan recirculation

- **Bypass airflow:** udara dingin kembali ke CRAH tanpa melewati server (terbuang).
- **Recirculation:** udara panas dari belakang rak terhisap lagi ke depan (menaikkan suhu inlet).

| Masalah | Gejala | Solusi |
|---|---|---|
| Slot rak kosong | Hotspot di bagian atas rak | Blanking panel |
| Celah antar rak, bawah, samping | Udara panas bocor ke depan | Side panel, air dam, penutup celah |
| Lubang kabel di lantai | Udara dingin bocor | Brush grommet |
| Tile salah tempat | Cold aisle kurang udara | Pindahkan tile ke cold aisle |
| Hambatan di bawah lantai | Aliran tidak merata | Rapikan kabel dan pipa |
| Tanpa containment | Suhu inlet tidak merata | Pasang containment |
| CRAH saling melawan | Humidifikasi dan dehumidifikasi bersamaan | Kontrol terpusat |

**Indikator cepat:** jika ΔT CRAH jauh **lebih kecil** daripada ΔT server → ada bypass. Jika suhu inlet rak atas jauh lebih tinggi dari rak bawah → ada recirculation.

## 8. Menghitung jumlah unit (N+1)

Contoh: beban panas 535 kW, kapasitas **sensibel bersih** 100 kW per CRAH.

```text
N   = 535 ÷ 100 = 5,35 → 6 unit
N+1 = 7 unit
Cek: jika satu unit mati, 6 × 100 = 600 kW ≥ 535 kW  → aman
```

Gunakan kapasitas sensibel bersih pada kondisi operasi nyata, bukan kapasitas total pada katalog (yang mencakup bagian laten).

## 9. Filtrasi udara

- Filter berjenjang: pre-filter (misalnya MERV 8) dan filter halus (MERV 11–13).
- ASHRAE merekomendasikan kebersihan partikel setara **ISO Class 8**.
- Di lokasi berpolusi, gas korosif (misalnya sulfur) dapat merusak elektronik; filter kimia dan coupon korosi dapat dipakai.
- Ganti filter sesuai jadwal. Filter kotor menurunkan aliran dan efisiensi.

## 10. Kondensat dan air di dalam ruang

- Jauhkan pipa air dan saluran kondensat dari rak.
- Pasang sensor kebocoran di bawah lantai, di bawah CRAH, di jalur pipa, dan dekat unit.
- Jaga baki dan pompa kondensat bersih dan berfungsi.
- Uji sensor kebocoran dan alarm berkala.

## 11. Checklist inspeksi

- [ ] Suhu inlet rak (bawah, tengah, atas) dalam batas.
- [ ] Blanking panel lengkap, celah tertutup.
- [ ] Perforated tile hanya di cold aisle dan tidak terhalang.
- [ ] Lubang kabel tertutup brush grommet.
- [ ] Containment tidak bocor, pintu berfungsi.
- [ ] Filter CRAH dalam batas ΔP.
- [ ] Tidak ada kebocoran atau genangan.

## 12. Latihan soal

1. Apa beda CRAC dan CRAH?
2. Apa beda bypass dan recirculation?
3. Mengapa tile berlubang tidak boleh di hot aisle?
4. Beban 420 kW, CRAH 80 kW per unit. Berapa unit untuk N+1?
5. Mengapa kontrol suhu supply lebih baik daripada return?
6. Mengapa containment perlu dikoordinasikan dengan sistem kebakaran?

### Kunci ringkas

1. CRAC memakai refrigeran dan kompresor sendiri (DX); CRAH memakai chilled water tanpa kompresor.
2. Bypass: udara dingin tidak melewati IT. Recirculation: udara panas terhisap lagi ke inlet.
3. Udara dingin terbuang ke hot aisle.
4. N = 420 ÷ 80 = 5,25 → 6; N+1 = **7 unit** (6 × 80 = 480 ≥ 420).
5. Suhu supply lebih mendekati kondisi inlet server dan tidak menyesatkan akibat pencampuran udara.
6. Agar gas atau sprinkler menjangkau semua area dan evakuasi tidak terhambat.

### Interview questions

1. Bagaimana Anda menangani hotspot di satu rak?
2. Jelaskan perbedaan CAC dan HAC.
3. Bagaimana cara mengetahui adanya bypass airflow?

---

# Module 18 — Chilled Water Plant

## 1. Learning objectives

- Menjelaskan dua loop plant air dingin (CHW dan CW).
- Menjelaskan fungsi dan parameter chiller dan cooling tower.
- Menjelaskan pompa, hukum afinitas, dan low delta-T.
- Memahami pipa, katup, tangki penyangga, dan free cooling.
- Memahami urutan start dan stop plant.

## 2. Gambaran dua loop

```mermaid
flowchart LR
    CRAH["CRAH<br/>(koil air dingin)"] -- "CHW return" --> CH["Chiller"]
    CH -- "CHW supply" --> CRAH
    CH -- "CW supply" --> CT["Cooling Tower"]
    CT -- "CW return" --> CH
    CT --> ATM["Panas dibuang<br/>ke atmosfer"]
```

- **Loop CHW:** air dingin (misalnya supply 18 °C, return 24 °C) menyerap panas di CRAH.
- **Loop CW:** air kondensor membawa panas dari chiller ke cooling tower.

Desain modern menaikkan suhu CHW (misalnya 15–25 °C supply) dibanding gedung biasa (7/12 °C) untuk efisiensi dan koil kering.

## 3. Chiller

| | Air-cooled | Water-cooled |
|---|---|---|
| Pembuangan panas | Kipas dan koil kondenser | Air kondensor ke cooling tower |
| Efisiensi | Lebih rendah (± 1,0–1,4 kW/TR) | Lebih tinggi (± 0,5–0,7 kW/TR) |
| Butuh tower dan air | Tidak | Ya |
| Perawatan | Lebih sederhana | Lebih kompleks |
| Cocok untuk | Skala kecil-menengah, air terbatas | Skala besar, efisiensi diutamakan |

**Parameter yang dibaca teknisi:** CHW supply/return, CW supply/return, % load atau arus, kW/TR, tekanan dan suhu refrigeran, level dan tekanan oli, alarm (low flow, freeze protection, high head pressure, low suction, motor overload).

**Interlock penting:** chiller **tidak boleh start** sebelum pompa CHW dan CW berjalan dan *flow switch* mendeteksi aliran. Tanpa aliran, evaporator dapat membeku dan pecah, atau kondenser panas berlebih. Ada pula *anti-short-cycle timer*.

**Part load:** chiller jarang di beban penuh; efisiensi sebagian beban dinyatakan dengan IPLV/NPLV.

## 4. Cooling tower

Cooling tower mendinginkan air kondensor dengan **menguapkan sebagian kecil air**.

```text
Range    = suhu air masuk tower − suhu air keluar tower
Approach = suhu air keluar tower − suhu wet-bulb udara luar
```

Contoh: wet-bulb 27 °C, approach 4 K → air keluar tower ≈ **31 °C**; range 5 K → air masuk tower ≈ **36 °C**. Di iklim tropis wet-bulb tinggi sepanjang tahun sehingga suhu air kondensor tetap tinggi.

**Komponen:** fill, drift eliminator, kipas (sebaiknya VFD), basin, nozzle, katup make-up, katup blowdown.

**Konsumsi air:**

- Penguapan ≈ sekitar 1% dari aliran air untuk setiap range 5,6 K.
- Ada blowdown (membuang air pekat) dan drift.
- Contoh: panas dibuang 4.115 kW (chiller 1.000 TR) → penguapan ≈ 4.115 ÷ 2.400 kJ/kg ≈ **1,7 kg/s ≈ 6 m³/jam ≈ 150 m³/hari**.
- Dengan cycles of concentration (COC) 4: make-up ≈ E × COC ÷ (COC − 1) ≈ 2,3 L/s.

**Pengolahan air:** mencegah scale, korosi, dan pertumbuhan biologis (termasuk risiko **Legionella** dari aerosol): dosing kimia, kontrol konduktivitas, pengujian rutin, pembersihan terjadwal.

## 5. Pompa

- **Kurva pompa** (Q vs H), **kurva sistem**, dan **titik operasi** (perpotongan).
- **Kavitasi:** gelembung uap akibat tekanan hisap terlalu rendah; terdengar seperti kerikil, merusak impeller.

**Hukum afinitas** (kecepatan N diubah):

```text
Aliran  ∝ N
Head    ∝ N²
Daya    ∝ N³
```

| Kecepatan | Daya relatif |
|---|---|
| 100% | 100% |
| 90% | 72,9% |
| 80% | 51,2% |
| 70% | 34,3% |
| 50% | 12,5% |

Karena itu VFD pada pompa dan kipas sangat menghemat energi.

**Konfigurasi:** pompa duty dan standby bergantian; katup isolasi di hisap dan tekan, check valve, strainer, manometer, seal mekanis, dan pondasi rata.

**Loop CHW:**

- **Primary-secondary:** pompa primer (tetap) untuk chiller, pompa sekunder (VFD) untuk beban, dihubungkan *decoupler*.
- **Variable primary flow:** satu pompa VFD, sederhana dan hemat, butuh kontrol baik.

**Low delta-T syndrome:** ΔT air jauh di bawah desain. Penyebab umum: katup 3-way atau bypass terbuka, katup kontrol terlalu besar, koil kotor, setpoint supply terlalu rendah, aliran berlebih. Akibat: pompa memompa banyak air tanpa memindahkan banyak panas dan chiller tidak efisien. Solusi: PICV, katup 2-way, perbaikan koil.

## 6. Pipa dan katup

- Pipa baja, tembaga, atau HDPE. **Insulasi** closed-cell dengan vapor barrier mencegah kondensasi.
- Kecepatan air biasa 1,0–2,5 m/s (terlalu cepat: bising, erosi).

**Contoh ukuran pipa:** aliran 100 L/s pada 2,4 m/s.

```text
A = 0,1 ÷ 2,4 = 0,0417 m²
d = √(4 × 0,0417 ÷ π) = 0,23 m  → pilih DN250 (v sebenarnya ≈ 2 m/s)
```

| Katup / perangkat | Fungsi |
|---|---|
| Isolasi (butterfly, gate, ball) | Memutus bagian pipa untuk perawatan |
| Check valve | Mencegah aliran balik |
| Balancing valve | Menyeimbangkan aliran cabang |
| Control valve 2-way / 3-way | Mengatur aliran koil |
| PICV | Menjaga aliran tanpa terpengaruh tekanan |
| Strainer | Menyaring kotoran |
| Air vent / drain | Membuang udara / mengosongkan pipa |
| Tangki ekspansi | Menyerap perubahan volume air |

**Arsitektur untuk Tier tinggi:** loop ring atau dual loop dengan banyak katup isolasi, sehingga satu bagian pipa dapat dikeluarkan tanpa mematikan beban. Katup yang jarang dipakai harus di-*exercise* berkala agar tidak macet.

```mermaid
flowchart LR
    CH1["Chiller 1"] --> RING["Ring pipa CHW<br/>dengan katup isolasi"]
    CH2["Chiller 2"] --> RING
    CH3["Chiller 3 (standby)"] --> RING
    RING --> CRAH1["CRAH zona A"]
    RING --> CRAH2["CRAH zona B"]
    RING --> CRAH3["CRAH zona C"]
```

## 7. Tangki penyangga (thermal storage)

Saat listrik padam, genset menyala dalam detik, tetapi **chiller membutuhkan beberapa menit** (sekitar 5–15 menit bergantung model) untuk start ulang. Selama itu server tetap menghasilkan panas.

```text
Waktu bertahan (detik) = (Volume × massa jenis × 4,186 × ΔT boleh dipakai) ÷ Beban (kW)
```

Contoh: tangki 100 m³, ΔT 5 K, beban 1.000 kW → energi 100.000 × 4,186 × 5 = 2.093.000 kJ → waktu = 2.093 detik ≈ **35 menit**.

Syarat: **pompa CHW dan kipas CRAH tetap hidup** (UPS atau start cepat dari genset); tangki hanya berguna bila air dingin terus disirkulasi.

## 8. Free cooling sisi air

- **Waterside economizer:** CHW didinginkan air tower lewat plate heat exchanger.
- Chiller dengan koil free cooling terpadu.
- Dry cooler untuk loop glikol.

Di iklim tropis peluangnya terbatas karena wet-bulb tinggi, kecuali suhu CHW dinaikkan (misalnya 22–25 °C) sehingga free cooling parsial lebih sering tercapai.

## 9. Urutan start dan stop plant

```mermaid
flowchart TD
    A["Start tower dan pompa CW"] --> B["Start pompa CHW"]
    B --> C{"Flow switch<br/>mendeteksi aliran?"}
    C -- "Ya" --> D["Start chiller"]
    C -- "Tidak" --> E["Chiller tidak boleh start<br/>cek pompa dan katup"]
    D --> F["Staging sesuai beban"]
```

**Stop** dilakukan terbalik. Staging: chiller ditambah saat beban melewati batas dan dikurangi saat turun; chiller lead dan lag bergantian agar jam kerja merata. Prosedur manual hanya sesuai SOP.

## 10. Kualitas air loop tertutup

Loop CHW butuh air yang diolah (inhibitor korosi, kadang glikol). Periksa pH, konduktivitas, kekeruhan; saring partikel. Air buruk menyumbat koil dan merusak katup.

## 11. Checklist inspeksi plant

- [ ] Tidak ada alarm kritis di chiller, pompa, dan tower.
- [ ] Suhu CHW supply/return dan ΔT dicatat.
- [ ] Tekanan hisap dan tekan pompa normal; seal tidak bocor.
- [ ] Tidak ada bunyi, getaran, atau panas berlebih.
- [ ] Level basin tower, make-up, kipas, dan kualitas air normal.
- [ ] Strainer, katup, dan insulasi dalam kondisi baik.
- [ ] Unit standby siap dan rotasi berjalan.

## 12. Latihan soal

1. Sebutkan dua loop pada plant air dingin dan fungsinya.
2. Mengapa chiller tidak boleh start sebelum aliran terdeteksi?
3. Wet-bulb 27 °C, approach 4 K, range 5 K. Berapa suhu air tower keluar dan masuk?
4. Pompa diturunkan ke 70% kecepatan. Berapa persen daya?
5. Tangki 50 m³, ΔT 6 K, beban 600 kW. Berapa menit bertahan?
6. Aliran 60 L/s pada 2,0 m/s. Berapa diameter dalam minimal?
7. Apa itu low delta-T dan akibatnya?
8. Mengapa tangki penyangga tak berguna tanpa pompa dan kipas yang tetap hidup?

### Kunci ringkas

1. CHW: membawa panas dari CRAH ke chiller. CW: membawa panas dari chiller ke tower.
2. Tanpa aliran evaporator bisa membeku dan pecah, atau kondenser terlalu panas.
3. Keluar 27 + 4 = **31 °C**; masuk 31 + 5 = **36 °C**.
4. 0,7³ = 0,343 → **≈ 34%**.
5. 50.000 × 4,186 × 6 = 1.255.800 kJ ÷ 600 kW = 2.093 s ≈ **35 menit**.
6. A = 0,06 ÷ 2,0 = 0,03 m²; d = √(4 × 0,03 ÷ π) ≈ **0,195 m** (pilih DN200).
7. ΔT air jauh di bawah desain; pompa bekerja berlebih dan chiller kurang efisien.
8. Tangki hanya menyimpan air dingin; tanpa sirkulasi dan hembusan udara, panas tidak berpindah dari server ke air.

### Interview questions

1. Jelaskan alur panas dari server sampai atmosfer.
2. Apa itu approach pada cooling tower?
3. Mengapa VFD pada pompa menghemat banyak energi?
4. Apa yang Anda lakukan jika alarm low CHW flow muncul?

---

# Module 19 — HVAC Controls dan BMS

## 1. Learning objectives

- Menjelaskan sensor, controller, dan aktuator.
- Memahami PID, hunting, dan setpoint.
- Mengenali strategi kontrol HVAC data center.
- Memahami BMS, protokol, HOA, dan fail-safe.
- Menangani alarm HVAC dengan tindakan awal yang tepat.

## 2. Konsep dasar kontrol

```mermaid
flowchart LR
    SP["Setpoint"] --> CTRL["Controller"]
    SENS["Sensor<br/>(suhu, tekanan, aliran)"] --> CTRL
    CTRL --> ACT["Aktuator<br/>(katup, VFD, damper)"]
    ACT --> PROC["Proses<br/>(pendinginan)"]
    PROC --> SENS
```

**PID:**

- **P** (proportional): reaksi sebanding dengan selisih.
- **I** (integral): mengakumulasi selisih yang bertahan lama.
- **D** (derivative): mengantisipasi laju perubahan.

Analogi keran shower. **Tuning yang salah menyebabkan hunting**: katup atau kipas naik turun terus-menerus.

## 3. Sensor

| Sensor | Untuk | Catatan |
|---|---|---|
| Suhu (RTD, termistor) | Supply, return, CHW, inlet rak | Letakkan di inlet rak (bawah, tengah, atas) |
| Kelembapan | RH atau titik embun | Cenderung drift, kalibrasi rutin |
| Tekanan diferensial | Underfloor, antar aisle, filter, pompa | Menentukan kecepatan kipas dan pompa |
| Aliran (magnetik, ultrasonik) | CHW dan CW | Penting untuk kapasitas dan ΔT |
| Kebocoran | Bawah lantai, dekat unit | Alarm dini |
| Daya | kW unit | Efisiensi |

Sensor yang tidak terkalibrasi menghasilkan keputusan yang salah. Kalibrasi berkala wajib.

## 4. Aktuator dan fail-safe

- Katup kontrol (2-way atau 3-way) bermotor, VFD, kipas EC, damper.
- **Posisi fail-safe:** saat sinyal atau daya hilang, katup menutup, membuka, atau diam. Di data center umumnya dipilih posisi yang menjaga pendinginan (misalnya katup CHW membuka).

## 5. Strategi kontrol yang umum

| Strategi | Penjelasan |
|---|---|
| Kontrol suhu supply | Katup CHW dimodulasi menjaga suhu supply |
| Kecepatan kipas CRAH | Diatur oleh tekanan underfloor atau suhu inlet rak |
| Reset tekanan diferensial pompa | Tekanan loop turun saat beban rendah |
| Reset suhu CHW | Suhu CHW naik saat beban rendah |
| Staging chiller | Tambah atau kurangi chiller sesuai beban |
| Lead-lag-standby | Giliran unit utama dan cadangan, failover otomatis |
| Kontrol kelembapan terpusat | Mencegah unit saling melawan |

## 6. BMS dan komunikasi

- **BMS/BAS** menggabungkan kontrol, tren, dan alarm.
- Protokol: **BACnet** dan **Modbus** (HVAC), **SNMP** (jaringan, UPS), kadang OPC.
- **Trend log** membantu mencari penyebab (misalnya suhu naik perlahan sebelum alarm).
- **Keamanan siber:** BMS tidak boleh langsung terhubung ke internet; akses jarak jauh lewat jaringan terpisah dengan autentikasi.
- **Setiap override manual harus dicatat** dan dikembalikan ke otomatis.

## 7. Mode manual: HOA

Panel starter dan VFD punya saklar **Hand-Off-Auto**:

- **Hand:** jalan manual.
- **Off:** mati.
- **Auto:** mengikuti BMS.

Saat BMS gagal, controller lokal tetap menjalankan unit secara mandiri. Rangkaian **keselamatan** (flow switch, pressure cut-out, overload) tetap aktif dan **tidak boleh di-bypass**.

## 8. Alarm HVAC dan tindakan awal

| Alarm | Tindakan awal |
|---|---|
| High inlet temp | Cek unit pendingin, airflow, beban, eskalasi |
| CRAH fail / fan fail | Pastikan unit cadangan mengambil alih, laporkan |
| Low CHW flow | Cek pompa, katup tertutup, strainer |
| High CHW supply temp | Cek chiller dan beban, kurangi beban non-kritis bila diizinkan |
| Chiller trip | Baca panel, pastikan standby start, jangan reset sembarangan |
| Leak detected | Lokalisasi, isolasi sumber, amankan listrik terdekat sesuai SOP |
| High/low humidity | Cek humidifier, pintu, kontrol |
| Dirty filter | Jadwalkan penggantian |
| Tower fan fail / low basin level | Cek make-up dan kipas, laporkan |

## 9. Checklist pemahaman

- [ ] Saya dapat menjelaskan loop sensor, controller, dan aktuator.
- [ ] Saya paham PID dan hunting.
- [ ] Saya paham arti Hand-Off-Auto dan fail-safe.
- [ ] Saya tahu tindakan awal untuk alarm HVAC utama.

## 10. Latihan soal

1. Apa tiga elemen dasar sistem kontrol?
2. Apa itu hunting dan apa penyebabnya?
3. Apa arti HOA?
4. Mengapa kontrol suhu supply lebih disukai?
5. Mengapa override manual harus dicatat?
6. Mengapa rangkaian safety tidak boleh di-bypass?

### Kunci ringkas

1. Sensor, controller, aktuator.
2. Osilasi aktuator terus-menerus; umumnya tuning PID yang salah.
3. Hand (manual), Off (mati), Auto (mengikuti BMS).
4. Lebih mendekati kondisi inlet server dan tidak menyesatkan akibat pencampuran udara.
5. Agar kondisi sistem diketahui dan override tidak terlupa, sehingga otomatis kembali normal.
6. Melindungi peralatan dan manusia dari kondisi berbahaya (misalnya freeze, overpressure).

### Interview questions

1. Jelaskan bagaimana CRAH menjaga suhu supply.
2. Apa yang Anda lakukan bila BMS tidak merespons?
3. Apa itu fail-safe position?

---

# Module 20 — Liquid Cooling dan High-Density

## 1. Learning objectives

- Menjelaskan mengapa liquid cooling dipakai.
- Membedakan rear-door HX, direct-to-chip, dan immersion.
- Menjelaskan CDU, FWS, TCS.
- Menghitung aliran cairan untuk rak direct-to-chip.
- Memahami risiko dan operasi liquid cooling.

## 2. Mengapa liquid cooling?

Kepadatan daya rak meningkat (server AI dengan GPU dapat 30–100 kW atau lebih per rak). Udara memiliki kemampuan membawa panas yang terbatas. Pada kepadatan tertentu (kira-kira di atas 20–30 kW per rak), pendinginan udara tidak lagi praktis sehingga dipakai cairan.

## 3. Jenis liquid cooling

| Jenis | Cara kerja | Catatan |
|---|---|---|
| Rear-door heat exchanger | Radiator air di pintu belakang rak | Paling mudah untuk upgrade |
| Direct-to-chip (cold plate) | Pelat dingin menempel pada CPU atau GPU | Menangkap sekitar 70–80% panas, sisanya tetap lewat udara |
| Immersion single-phase | Server direndam cairan dielektrik | Hampir tanpa kipas |
| Immersion two-phase | Cairan mendidih di chip lalu mengembun | Efisiensi tinggi, kompleks |

## 4. Komponen direct-to-chip

```mermaid
flowchart LR
    FWS["Facility Water System<br/>(chiller atau dry cooler)"] --> CDU["CDU<br/>penukar panas,<br/>pompa, filter"]
    CDU --> TCS["Technology Cooling System<br/>(loop cairan ke rak)"]
    TCS --> MAN["Manifold rak"]
    MAN --> CP["Cold plate<br/>CPU / GPU"]
    CP --> MAN
    MAN --> TCS
    TCS --> CDU
```

- **CDU:** pusat distribusi (pompa, penukar panas, filter, kontrol), memisahkan loop fasilitas dari loop server.
- **FWS:** loop air fasilitas.
- **TCS:** loop cairan di sisi server (umumnya air-propilen glikol sekitar 25% dengan aditif).
- Manifold dan selang dengan **quick disconnect** agar server dapat dilepas tanpa menumpahkan cairan.
- Sensor kebocoran, aliran, tekanan, dan suhu.

Suhu air fasilitas dapat **lebih tinggi** (misalnya 25–40 °C atau lebih, kelas ASHRAE **W**), sehingga sering cukup dengan dry cooler tanpa chiller.

## 5. Contoh hitungan

Rak 80 kW, direct-to-chip menangkap 75% (60 kW), sisa 20 kW lewat udara. PG25: c = 3,9 kJ/kg·K, massa jenis 1,02 kg/L, ΔT cairan 10 K.

```text
Aliran cairan = 60 ÷ (3,9 × 10) = 1,54 kg/s ≈ 1,5 L/s ≈ 90 L/menit
Udara sisa    = 20 ÷ (1,206 × 12) = 1,4 m³/s   (ΔT udara 12 K)
```

Rak liquid cooling **tetap butuh pendinginan udara** untuk sisa panas (memori, power supply, disk).

## 6. Operasi dan risiko

- **Kebocoran:** deteksi (sensor dan kabel), katup isolasi per rak, prosedur respons.
- **Kualitas cairan:** filtrasi halus, kontrol pH, inhibitor, jangan mencampur cairan berbeda.
- **Flush and fill:** buang udara dari loop dengan benar.
- **Kompatibilitas material:** logam dan karet yang bersentuhan harus cocok.
- **Pantau tekanan dan aliran:** penurunan aliran menaikkan suhu chip dengan cepat.
- **Redundansi pompa CDU** dan alarm aliran penting.
- Pelatihan khusus untuk selang, kopling, dan penggantian server.

## 7. Checklist pemahaman

- [ ] Saya paham mengapa udara tidak cukup untuk rak berdaya sangat tinggi.
- [ ] Saya dapat menjelaskan CDU, FWS, dan TCS.
- [ ] Saya dapat menghitung aliran cairan dari daya dan ΔT.
- [ ] Saya tahu risiko utama dan mitigasinya.

## 8. Latihan soal

1. Mengapa air lebih efektif membawa panas daripada udara?
2. Apa fungsi CDU?
3. Hitung aliran PG25 untuk 60 kW dengan ΔT 10 K (c = 3,9; 1,02 kg/L).
4. Mengapa rak direct-to-chip tetap butuh pendinginan udara?
5. Sebutkan dua risiko liquid cooling dan mitigasinya.

### Kunci ringkas

1. Per volume, air menyimpan panas ribuan kali lebih banyak dari udara.
2. Memisahkan loop fasilitas dari loop server dan mengatur aliran, tekanan, dan suhu cairan.
3. ≈ 1,54 kg/s ≈ **1,5 L/s ≈ 90 L/menit**.
4. Sebagian panas (memori, power supply, disk) tidak ditangkap cold plate.
5. Kebocoran (deteksi, katup isolasi, quick disconnect) dan kegagalan aliran (pompa redundan, alarm aliran dan suhu).

### Interview questions

1. Jelaskan perbedaan direct-to-chip dan immersion.
2. Apa yang Anda lakukan bila sensor kebocoran liquid cooling aktif?

---

# Module 21 — Cooling Efficiency dan Metrics

## 1. Learning objectives

- Menghitung dan menafsirkan PUE, DCiE, WUE, dan CUE.
- Mengenali cara menurunkan konsumsi energi pendinginan berdasarkan prioritas.
- Memahami trade-off antara setpoint, efisiensi, dan keandalan.

## 2. Metrik utama

| Metrik | Rumus | Arti |
|---|---|---|
| PUE | Daya total fasilitas ÷ Daya IT | Semakin dekat 1,0 semakin efisien |
| DCiE | 1 ÷ PUE (%) | Kebalikan PUE |
| WUE | Air tahunan (liter) ÷ Energi IT (kWh) | Efisiensi penggunaan air |
| CUE | Emisi karbon (kg CO₂e) ÷ Energi IT (kWh) | Jejak karbon |

**Contoh PUE:** IT 1.000 kW, pendinginan 300 kW, kehilangan daya (UPS, trafo, PDU) 80 kW, penerangan dan lainnya 20 kW.

```text
Total = 1.000 + 300 + 80 + 20 = 1.400 kW
PUE   = 1.400 ÷ 1.000 = 1,40
```

```mermaid
pie title Komposisi daya fasilitas (kW)
    "IT" : 1000
    "Pendinginan" : 300
    "Kehilangan daya" : 80
    "Penerangan dan lainnya" : 20
```

PUE rata-rata industri sekitar 1,5–1,6; fasilitas sangat efisien sekitar 1,1–1,3. Di iklim tropis, PUE rendah lebih sulit dicapai.

Perhatikan **titik pengukuran** (daya IT diukur di keluaran UPS, PDU, atau input server). PUE hanya adil dibandingkan jika titik ukurnya sama.

## 3. Menurunkan konsumsi pendinginan (urutan prioritas)

1. **Manajemen aliran udara:** blanking panel, penutup lubang, containment (murah dan berdampak besar).
2. **Naikkan suhu supply** ke dalam rentang recommended (18–27 °C di inlet) selama aliran udara baik.
3. **VFD pada kipas dan pompa** (hukum afinitas, Module 18).
4. **Naikkan suhu chilled water** dan gunakan reset suhu.
5. **Free cooling** bila memungkinkan.
6. **Optimalkan staging chiller** dan suhu air kondensor.
7. **Hindari over-cooling** dan konflik kelembapan.
8. **Perawatan:** kondenser, koil, dan tower bersih menjaga efisiensi.

**Contoh penghematan:** 20 kipas CRAH masing-masing 7,5 kW pada 100% (total 150 kW). Diturunkan ke 80% kecepatan (aliran tetap memadai karena containment):

```text
Daya baru = 150 × 0,8³ = 76,8 kW   → hemat 73,2 kW
Setahun   = 73,2 × 8.760 jam = ± 641.000 kWh
Tarif contoh Rp 1.500/kWh → hemat ± Rp 960 juta per tahun
```

## 4. Trade-off

- **Setpoint lebih tinggi** menghemat energi pendingin, tetapi kipas server berputar lebih cepat (daya kipas naik tajam) dan **waktu bertahan saat pendingin gagal lebih pendek** karena margin ke batas atas lebih kecil. Ada titik optimum.
- **Kelembapan terlalu rendah** menambah risiko ESD.
- Efisiensi **tidak boleh mengorbankan redundansi dan keandalan.**

## 5. Pemanfaatan kembali panas

Panas buangan bersuhu rendah dapat dipakai untuk pemanas air atau gedung di sekitar pada proyek tertentu. Di iklim tropis penerapannya terbatas.

## 6. Checklist pemahaman

- [ ] Saya dapat menghitung PUE dan menjelaskan titik ukurnya.
- [ ] Saya paham perbedaan PUE, WUE, dan CUE.
- [ ] Saya dapat menyebut prioritas penghematan energi pendinginan.
- [ ] Saya paham trade-off setpoint tinggi.

## 7. Latihan soal

1. Total fasilitas 900 kW, IT 600 kW. Berapa PUE?
2. Apa beda PUE dan WUE?
3. Mengapa manajemen aliran udara menjadi langkah pertama penghematan?
4. Kipas 10 kW diturunkan ke 70% kecepatan. Berapa dayanya?
5. Mengapa menaikkan setpoint tidak selalu menghemat energi total?

### Kunci ringkas

1. 900 ÷ 600 = **1,5**.
2. PUE: efisiensi listrik (total ÷ IT). WUE: efisiensi air (liter ÷ kWh IT).
3. Murah, berdampak besar, dan menjadi syarat agar langkah lain (setpoint, VFD) aman.
4. 10 × 0,7³ = **3,43 kW**.
5. Kipas server berputar lebih cepat (daya naik tajam) dan margin saat pendingin gagal berkurang.

### Interview questions

1. Bagaimana Anda menurunkan PUE tanpa mengurangi keandalan?
2. Mengapa PUE di iklim tropis cenderung lebih tinggi?

---

# Module 22 — HVAC Maintenance, Troubleshooting, dan Safety

## 1. Learning objectives

- Membedakan perawatan preventif, prediktif, dan korektif.
- Membaca tren dan indikator kesehatan peralatan.
- Menerapkan troubleshooting sistematis.
- Memahami bahaya HVAC dan prosedur LOTO mekanikal.

## 2. Jenis perawatan

| Jenis | Tujuan | Contoh |
|---|---|---|
| Preventif (PM) | Mencegah kerusakan lewat servis terjadwal | Ganti filter, bersihkan koil, uji alarm |
| Prediktif (PdM) | Memprediksi kerusakan dari data kondisi | Analisis getaran, termografi, analisis oli |
| Korektif | Memperbaiki setelah rusak | Ganti bearing, ganti sensor |

Pekerjaan perawatan pada sistem produksi **wajib melalui change management dan MOP**, terutama bila mengurangi redundansi (misalnya satu pompa dikeluarkan saat unit lain juga dalam perawatan). Sediakan **suku cadang kritis** dan catat semua pekerjaan.

## 3. Contoh jadwal perawatan

Jadwal nyata mengikuti manual OEM. Tabel ini contoh umum.

| Peralatan | Frekuensi | Tugas |
|---|---|---|
| CRAH/CRAC | Harian | Alarm, suhu supply/return, bunyi kipas |
| | Bulanan | ΔP filter, baki kondensat, kebocoran, kondisi kipas |
| | Triwulan | Bersihkan koil, cek katup kontrol, kencangkan terminal listrik |
| | Tahunan | Kalibrasi sensor, bearing kipas, uji humidifier, termografi panel |
| Chiller | Harian | Catat tekanan, suhu, arus, level oli, alarm |
| | Bulanan | Kebocoran refrigeran, kondisi oli dan isolasi |
| | Tahunan | Analisis oli dan refrigeran, bersihkan tube kondenser, uji safety (flow switch, pressure cut-out), kalibrasi sensor |
| Cooling tower | Mingguan | Kualitas air, level basin dan make-up, kipas |
| | Bulanan | Fill, nozzle, drift eliminator, kebocoran |
| | Tahunan | Pembersihan dan disinfeksi, inspeksi struktur, oli gearbox |
| Pompa | Harian | Bunyi, getaran, seal, suhu bearing |
| | Tahunan | Alignment, analisis getaran, uji kurva kinerja |
| Katup isolasi | Tahunan | Exercise (gerak penuh) |
| Strainer | Triwulan | Buka dan bersihkan sesuai SOP |
| Sensor kebocoran | Triwulan | Uji fungsi dan alarm |
| BMS | Triwulan | Backup konfigurasi, uji jalur alarm |

## 4. Membaca tren dan indikator kesehatan

Catat pembacaan rutin dan bandingkan dengan **baseline** (kondisi normal saat sehat).

- **Approach kondenser chiller naik:** tube kondenser kotor (fouling).
- **ΔT CHW menurun dengan aliran naik:** low delta-T.
- **Tekanan buang naik perlahan:** kondenser atau tower kotor.
- **Arus motor naik:** gesekan bearing, beban naik, atau tegangan turun.
- **Getaran dan suhu bearing naik:** bearing mulai rusak.
- **ΔP filter naik:** filter tersumbat.
- **Jam operasi tidak seimbang:** rotasi lead-lag tidak berjalan.

## 5. Tabel troubleshooting

| Gejala | Kemungkinan penyebab | Pemeriksaan dan tindakan |
|---|---|---|
| Suhu inlet tinggi di satu rak | Blanking hilang, tile salah, beban rak naik, recirculation | Cek blanking, tile, daya rak, kamera termal |
| Suhu naik di seluruh ruang | CRAH gagal, CHW hangat, beban naik, kapasitas turun | Cek status CRAH, suhu CHW, chiller |
| Kipas jalan tapi tidak dingin | Katup CHW tidak membuka, CHW hangat, udara di koil, filter tersumbat | Cek posisi katup, suhu air, buang udara, filter |
| Low CHW flow | Strainer tersumbat, katup tertutup, pompa gagal, udara di pipa | Cek ΔP pompa, posisi katup, buang udara |
| ΔT CHW rendah | Katup 3-way/bypass, aliran berlebih, koil kotor | Cek katup kontrol, bersihkan koil, reset kontrol |
| Chiller high head pressure | Kondenser kotor, tower atau kipas bermasalah, aliran CW rendah | Cek tower, aliran CW, kebersihan tube |
| Chiller trip low evaporator / freeze | Aliran CHW rendah, refrigeran kurang, setpoint terlalu rendah | Cek aliran, tekanan, setpoint; panggil teknisi refrigerasi |
| Chiller tidak mau start | Interlock aliran, anti-short-cycle, overload, alarm tersimpan | Baca panel, cek pompa dan flow switch, jangan reset berulang |
| Suhu CW tower tinggi | Kipas rusak, fill kotor, wet-bulb tinggi, recirculation udara tower | Cek kipas, fill, cuaca |
| Pompa bising | Kavitasi, alignment buruk, bearing aus | Cek tekanan hisap, getaran |
| Embun di pipa | Insulasi rusak, kelembapan tinggi, vapor barrier bocor | Perbaiki insulasi dan seal, cek titik embun |
| Kelembapan tinggi | Pintu terbuka, infiltrasi, koil basah | Cek pintu, tekanan ruang, kontrol |
| Kelembapan rendah | Humidifier mati, koil terlalu dingin | Cek humidifier dan setpoint |
| Air di bawah lantai | Pipa, flange, drain pan, pompa kondensat bocor | Lokalisasi, isolasi sumber, amankan listrik terdekat |
| Bau terbakar | Motor, kontaktor, kapasitor, kabel | Matikan sesuai SOP, isolasi, eskalasi segera |

## 6. Metode troubleshooting sistematis

1. **Definisikan masalah:** apa yang tidak normal, sejak kapan, apa yang berubah?
2. **Kumpulkan data:** alarm, tren BMS, log, pengamatan langsung.
3. **Mulai dari yang sederhana dan murah:** daya, saklar, filter, katup tertutup, kabel longgar.
4. **Hipotesis, uji satu hal pada satu waktu.**
5. **Pastikan keselamatan** dan izin kerja.
6. **Verifikasi dan dokumentasikan** penyebab serta tindakan.

**Contoh 5 Whys:** Suhu rak naik → CRAH 3 mati → kontaktor rusak → terminal longgar menimbulkan panas → termografi tahunan belum dilakukan → tidak ada di jadwal PM. **Akar masalah:** PM tidak mencakup termografi. Tindakan: tambahkan ke jadwal.

## 7. Membaca P&ID

- P&ID menampilkan pipa, pompa, katup, dan instrumen dengan simbol dan tag.
- Ikuti **arah aliran** (panah) dan cari **tag** (misalnya CHWP-01 pompa air dingin 1, CH-02 chiller 2).
- Kenali simbol katup (gate, ball, butterfly, check, control), pompa, strainer, dan instrumen (T = suhu, P = tekanan, F = aliran).
- Dokumen lain: as-built, single-line diagram, manual OEM, SOP/MOP/EOP.

## 8. Bahaya HVAC dan pencegahan

| Bahaya | Penjelasan | Pencegahan |
|---|---|---|
| Refrigeran | Cairan menyebabkan frostbite; gas menggantikan oksigen; A2L/A3 mudah terbakar | Teknisi bersertifikat, APD, ventilasi, detektor refrigeran |
| Tekanan tinggi | Pipa dan tangki bisa pecah | Jangan membuka sistem bertekanan |
| Listrik | Panel, motor, VFD (kapasitor menyimpan muatan) | LOTO, alat ukur sesuai kategori, orang kompeten |
| Mesin berputar | Kipas, kopling | Pelindung terpasang, LOTO, pakaian tidak longgar |
| Permukaan panas/dingin | Pipa gas panas, pipa dingin | Sarung tangan, jangan menyentuh |
| Bahan kimia | Biocide, inhibitor | SDS, APD, penyimpanan terpisah, eyewash |
| Legionella | Aerosol cooling tower | Program pengolahan air, masker saat pembersihan |
| Ketinggian | Tower, atap | Harness, izin kerja |
| Ruang terbatas | Basin tower, tangki, pit | Izin, pengukuran gas, pengawas luar |
| Kebisingan | Chiller, genset, tower | Pelindung telinga |

## 9. LOTO untuk peralatan mekanikal

```mermaid
flowchart TD
    A["Beritahu dan dapatkan izin"] --> B["Matikan peralatan secara normal"]
    B --> C["Isolasi semua sumber energi<br/>listrik, tekanan, panas, tersimpan"]
    C --> D["Kunci dan beri tag"]
    D --> E["Lepaskan energi tersimpan"]
    E --> F["Verifikasi benar-benar mati"]
    F --> G["Kerjakan"]
    G --> H["Pasang kembali, lepas kunci,<br/>beritahu, hidupkan sesuai prosedur"]
```

## 10. Keselamatan refrigeran dan air-listrik

- Dilarang melepas refrigeran ke udara; gunakan recovery.
- Ruang mesin besar memakai detektor refrigeran dan ventilasi darurat.
- Jauhkan sumber nyala pada area dengan A2L atau A3.
- Kebocoran besar: evakuasi, ventilasi, jangan menyalakan sumber nyala atau peralatan listrik, laporkan. Baca SDS.
- **Air dan listrik hidup berbahaya.** Jika ada air tumpah atau bocor: jangan menyentuh area basah bila ada listrik hidup, amankan atau isolasi catu daya area itu sesuai SOP, hentikan sumber air, laporkan.

## 11. Checklist sebelum memulai pekerjaan

- [ ] Ada izin kerja dan MOP yang disetujui.
- [ ] Saya memahami langkah dan risiko.
- [ ] APD sesuai dan lengkap.
- [ ] Peralatan sudah di-LOTO dan diverifikasi.
- [ ] Area kerja aman dengan akses keluar.
- [ ] Rekan atau pengawas tahu lokasi saya.
- [ ] Rencana darurat dipahami.

## 12. Latihan soal

1. Apa beda PM, PdM, dan perawatan korektif?
2. Apa indikasi approach kondenser chiller yang naik?
3. Sebutkan enam langkah troubleshooting sistematis.
4. Mengapa mengubah banyak hal sekaligus saat troubleshooting berbahaya?
5. Sebutkan langkah LOTO secara berurutan.
6. Mengapa refrigeran tidak boleh dilepas ke udara?
7. Apa yang harus dilakukan jika ada kebocoran air dekat listrik hidup?

### Kunci ringkas

1. PM: servis terjadwal. PdM: prediksi dari data kondisi. Korektif: perbaikan setelah rusak.
2. Tube kondenser kotor (fouling).
3. Definisikan masalah, kumpulkan data, mulai dari yang sederhana, uji satu hal pada satu waktu, pastikan keselamatan, verifikasi dan dokumentasikan.
4. Sebab sebenarnya tidak diketahui dan masalah bisa bertambah.
5. Beritahu, matikan, isolasi energi, kunci dan tag, lepaskan energi tersimpan, verifikasi, kerjakan, pasang kembali.
6. Merusak lingkungan dan umumnya melanggar aturan; gunakan recovery.
7. Jangan menyentuh area basah, amankan atau isolasi catu daya sesuai SOP, hentikan sumber air, laporkan.

### Interview questions

1. Ceritakan pengalaman atau langkah Anda menangani alarm high temperature.
2. Apa yang Anda cek lebih dulu saat pompa CHW alarm?
3. Bagaimana Anda memastikan peralatan benar-benar aman sebelum dikerjakan?

---

# Module 23 — Thermal Emergency Response dan Case Studies

## 1. Learning objectives

- Memahami tangga respons suhu dan prinsip pengambilan keputusan.
- Memahami ketergantungan cooling dan power saat PLN padam.
- Menerapkan koordinasi HVAC dan sistem pemadam kebakaran.
- Menganalisis kasus HVAC umum.

## 2. Tangga respons suhu (contoh EOP kegagalan pendinginan)

Tiap data center menetapkan ambang sendiri. Contoh untuk belajar:

| Tingkat | Kondisi (suhu inlet rak) | Tindakan umum |
|---|---|---|
| 1. Waspada | Mulai di atas 27 °C atau alarm pendingin | Cek alarm, status CRAH dan chiller, tren; eskalasi ke teknisi senior |
| 2. Gangguan | Sekitar 30 °C atau lebih, kapasitas tidak cukup | Aktifkan pendingin cadangan, pasang kipas bantu, informasikan pemilik layanan |
| 3. Kritis | Mendekati batas perangkat (misalnya 35 °C) dan naik | Kurangi beban atau matikan beban non-kritis secara terencana sesuai prioritas yang disetujui, siap shutdown terkendali, panggil manajemen |
| 4. Darurat | Perangkat throttling atau mati sendiri | Shutdown terkendali sesuai prioritas, lindungi data, eskalasi penuh |

Prinsip: tindakan berdasarkan prosedur dan persetujuan; prioritas **keselamatan manusia, lalu data, lalu layanan**.

## 3. PLN padam: ketergantungan cooling dan power

```mermaid
flowchart TD
    A["PLN padam"] --> B["UPS menanggung beban IT"]
    B --> C["Genset start (detik)"]
    C --> D["ATS memindahkan beban ke genset"]
    D --> E["Pompa CHW dan kipas CRAH<br/>tetap hidup"]
    D --> F["Chiller start ulang<br/>(beberapa menit)"]
    E --> G["Tangki penyangga menyerap panas"]
    F --> H["Pendinginan normal kembali"]
    G --> H
```

Jika pendinginan tertunda terlalu lama, ikuti tangga respons suhu.

## 4. Koordinasi HVAC dan pemadam kebakaran

- Saat **gas clean agent** dilepas, HVAC umumnya harus berhenti dan damper menutup agar konsentrasi bertahan selama *hold time*; ruangan harus kedap dan diuji.
- **Containment** harus jatuh atau terbuka otomatis saat alarm.
- **Fire damper** mencegah penyebaran api dan asap antar zona.
- Setelah pelepasan ada prosedur **purge** (membuang gas dan asap) dengan izin dan aman.
- **Pressure relief vent** mencegah kerusakan ruangan akibat lonjakan tekanan.
- Ikuti desain fire engineer dan SOP lokasi.

## 5. Studi kasus

### Kasus A — Satu CRAH gagal (N+1)

1. Alarm CRAH fail. Cek apakah unit cadangan mengambil alih.
2. Pantau suhu inlet rak di sekitar unit gagal.
3. Periksa penyebab: listrik, katup, kipas, sensor.
4. Laporkan, buat tiket, jangan reset berulang.
5. Setelah diperbaiki, uji dan kembalikan ke standby. Lakukan RCA.

### Kasus B — Chiller trip

1. Pastikan chiller cadangan start otomatis.
2. Pantau suhu CHW supply, aliran, dan beban.
3. Baca dan catat alarm di panel sebelum direset.
4. Eskalasi ke teknisi refrigerasi; jangan memaksa start berulang.
5. Jika cadangan tidak cukup, ikuti tangga respons suhu.

### Kasus C — Kebocoran air di bawah lantai

1. Lokalisasi sensor yang aktif.
2. Jauhi area basah bila ada listrik hidup; amankan atau isolasi catu daya sesuai SOP.
3. Cari sumber (pipa, flange, drain pan, pompa kondensat) dan hentikan (tutup katup isolasi).
4. Keringkan, periksa kerusakan, uji sebelum menghidupkan kembali.

### Kasus D — Hotspot di satu baris rak

1. Ukur suhu inlet bawah, tengah, atas.
2. Periksa blanking panel, tile, penghalang, dan beban rak.
3. Seimbangkan beban atau perbaiki aliran udara.
4. Pertimbangkan containment atau tambahan unit pendingin.

### Kasus E — Alarm kelembapan tinggi

1. Cek pintu ruang dan area bongkar muat.
2. Cek humidifier dan setpoint, adakah konflik antar unit.
3. Cek suhu koil, titik embun, dan kondensasi.
4. Perbaiki sumber (misalnya segel pintu), lalu pantau.

### Kasus F — Low CHW flow

1. Cek status pompa duty dan standby.
2. Cek ΔP strainer dan posisi katup.
3. Cek udara di pipa dan sensor aliran.
4. Jika pompa duty gagal, pastikan standby mengambil alih.
5. Pantau suhu CHW supply dan beban sampai normal.

## 6. Daily HVAC checklist

### Cooling room

- [ ] Dashboard BMS: alarm terbuka, tren suhu, tekanan, aliran.
- [ ] Suhu inlet rak dan kelembapan dalam batas di beberapa titik.
- [ ] Tidak ada kebocoran, genangan, atau embun.
- [ ] CRAH duty berjalan dan unit standby sehat.
- [ ] Tidak ada bunyi, getaran, atau bau tidak wajar.
- [ ] Filter CRAH dalam batas ΔP.
- [ ] Blanking panel lengkap, pintu rak tertutup, lorong bebas hambatan.

### Plant room

- [ ] Chiller: tekanan, suhu, arus, oli, dan alarm sesuai log.
- [ ] Pompa CHW dan CW: tekanan hisap dan tekan normal, seal tidak bocor.
- [ ] Cooling tower: level basin, kipas, kebersihan, kualitas air.
- [ ] Tangki penyangga: level dan suhu normal.
- [ ] Strainer, katup, dan insulasi baik.

### Safety dan reporting

- [ ] Sistem kebakaran normal (tidak ada fault atau disabled).
- [ ] Catat semua temuan dan serahkan ke shift berikutnya.

## 7. Latihan soal

1. Sebutkan prioritas pengambilan keputusan saat kegagalan pendinginan.
2. Mengapa pompa CHW dan kipas CRAH perlu dijaga hidup saat PLN padam?
3. Apa yang terjadi pada HVAC saat gas pemadam dilepas?
4. Apa langkah awal saat alarm chiller trip?
5. Mengapa tidak boleh mereset alarm berulang kali tanpa mencari penyebab?

### Kunci ringkas

1. Keselamatan manusia, lalu data, lalu layanan.
2. Agar tangki penyangga dapat menyerap panas selama chiller start ulang.
3. HVAC umumnya berhenti dan damper menutup agar konsentrasi gas bertahan selama hold time.
4. Pastikan chiller cadangan start, pantau suhu dan aliran, baca dan catat alarm, eskalasi.
5. Penyebab sebenarnya tak diketahui dan reset berulang dapat merusak peralatan atau menyembunyikan gangguan serius.

### Interview questions

1. Jelaskan urutan kejadian saat PLN padam dan dampaknya ke cooling.
2. Bagaimana Anda mengambil keputusan saat suhu rak terus naik?

---

# Lampiran A — Electrical Calculation Primer

Pelengkap Module 07. Rumus dan contoh yang sering dipakai teknisi.

## A1. Besaran dasar

| Besaran | Simbol | Satuan |
|---|---|---|
| Tegangan | V atau U | Volt (V) |
| Arus | I | Ampere (A) |
| Hambatan | R | Ohm (Ω) |
| Daya | P | Watt (W) |
| Energi | E | Wh, kWh |
| Frekuensi | f | Hertz (Hz) |

Awalan: k = 1.000, M = 1.000.000, m = 0,001, µ = 0,000001.

## A2. Hukum Ohm dan daya

```text
V = I × R
P = V × I = I² × R = V² ÷ R
E (kWh) = P (kW) × jam
Efisiensi η = Pkeluar ÷ Pmasuk × 100%
```

Contoh: 12 V pada 4 Ω → I = 3 A. Server 0,5 kW menyala 24 jam → 12 kWh per hari.

Panas pada kabel = I² × R. Arus dua kali berarti panas empat kali.

## A3. Seri dan paralel

- **Seri:** arus sama, tegangan terbagi, `R total = R1 + R2 + ...`
- **Paralel:** tegangan sama, arus terbagi, `R total = (R1 × R2) ÷ (R1 + R2)` untuk dua resistor.

PSU ganda server memakai prinsip paralel sehingga kegagalan satu jalur tidak mematikan semuanya.

## A4. Listrik AC

- Frekuensi Indonesia 50 Hz; periode T = 1 ÷ f = 20 ms.
- **Nilai efektif (RMS)** adalah angka pada label. `Vp = Vrms × 1,414`. 230 V RMS memiliki puncak ± 325 V.
- Tegangan nominal sering ditulis 230/400 V (standar lama 220/380 V).

## A5. Daya aktif, reaktif, semu, dan faktor daya

```text
S (VA)  = V × I                 daya semu
P (W)   = V × I × PF            daya aktif
Q (var) = V × I × sinφ          daya reaktif
S² = P² + Q²                    (jumlah vektor, bukan P + Q)
PF = P ÷ S = cosφ
```

Contoh: P = 1.000 W, PF 0,8 → S = 1.250 VA, Q = 750 var.

UPS dan genset dinilai dalam **kVA** (dan kW). Selalu cek **kW**, bukan hanya kVA.

## A6. Satu fase

```text
P = V × I × PF       I = P ÷ (V × PF)
```

Contoh: 230 V, 10 A, PF 0,9 → P = 2.070 W. Breaker 32 A pada 230 V = 7.360 VA; beban kontinu aman 80% ≈ 5.900 VA.

## A7. Tiga fase

```text
Bintang (Y):    UL = √3 × UP        IL = IP
Segitiga (Δ):   UL = UP             IL = √3 × IP
S = √3 × UL × IL
P = √3 × UL × IL × PF
IL = P ÷ (√3 × UL × PF)
```

- 400 V, 100 A, PF 0,9 → S = 69,3 kVA, **P = 62,4 kW**.
- Beban 30 kW, 400 V, PF 0,9 → **I = 48,1 A** (patokan: ± 1,6 A per kW pada 400 V, PF 0,9).
- **Rack PDU tiga fase 400 V 32 A:** √3 × 400 × 32 ≈ 22,2 kVA; 80% ≈ **17,7 kVA**. Pada 16 A: 11,1 kVA; 80% ≈ 8,9 kVA.

**Ketidakseimbangan fase** (%) = (selisih terbesar dari rata-rata ÷ rata-rata) × 100. Arus 40, 50, 60 A → rata-rata 50, selisih 10 → **20%** (terlalu besar; usahakan di bawah sekitar 10%).

**Urutan fase terbalik** membuat motor tiga fase berputar terbalik; cek dengan phase sequence meter. **Harmonik** dari PSU dan UPS dapat membebani kawat netral.

## A8. Jalur A/B

Server punya dua power supply (jalur A dan B). Jangan membebani tiap jalur melebihi sekitar 40–45% agar saat satu jalur gagal, jalur lain sanggup menanggung semua beban.

Contoh: rak 12 kW. Normal masing-masing PDU 6 kW, tetapi saat jalur A gagal PDU B harus menanggung **12 kW** secara kontinu. Dengan aturan 80%, rating PDU minimal 15 kW.

## A9. Transformator

```text
Vp ÷ Vs = Np ÷ Ns        Is ÷ Ip = Vp ÷ Vs
```

Contoh: trafo 1.000 kVA, 20 kV/400 V → I sekunder = 1.000.000 ÷ (1,732 × 400) = **1.443 A**; I primer = **28,9 A**.

## A10. Kabel dan jatuh tegangan

```text
1 fase : ΔV = 2 × ρ × L × I ÷ A
3 fase : ΔV = √3 × ρ × L × I ÷ A
ρ tembaga ≈ 0,0175 Ω·mm²/m
```

- 1 fase: L 30 m, I 20 A, A 4 mm² → ΔV = **5,25 V** (2,3% dari 230 V).
- 3 fase: L 50 m, I 100 A, A 50 mm² → ΔV = **3,0 V** (0,76% dari 400 V).

Batas wajar jatuh tegangan sekitar 3–5%. KHA kabel harus dari tabel standar dan datasheet (bukan perkiraan).

## A11. UPS, baterai, dan genset

- Energi baterai (Wh) = V × Ah. 40 baterai 12 V seri = 480 V DC.
- **Kebutuhan baterai UPS (perkiraan):** beban 40 kW, 10 menit.

```text
Energi   = 40 × 10/60 = 6,67 kWh
Efisiensi inverter 95% → 6,67 ÷ 0,95 = 7,0 kWh
Faktor penuaan/suhu 25% → 7,0 × 1,25 ≈ 8,8 kWh
Arus DC (480 V) ≈ 40.000 ÷ (0,95 × 480) ≈ 88 A
```

Pada pelepasan cepat kapasitas nyata lebih kecil dari label (efek Peukert); vendor memakai tabel watt per sel. Baterai VRLA sensitif suhu; suhu tinggi mempersingkat umur.

- **UPS N+1:** 3 modul × 100 kW untuk beban 180 kW aman jika satu modul gagal (sisa 200 kW); beban 220 kW akan overload.
- **Genset:** `kW = kVA × PF` (umumnya 0,8). 600 kVA = **480 kW**. Konsumsi solar sekitar 0,25–0,3 L/kWh pada beban ± 75% (500 kW × 8 jam ≈ 1.080 L).

## A12. Latihan soal

1. 24 V pada beban 6 Ω. Berapa arusnya?
2. Beban 1 fase 230 V, 20 A, PF 0,95. Hitung kW dan kVA.
3. Beban 3 fase 400 V, 50 A, PF 0,9. Hitung kVA dan kW.
4. Beban 3 fase 45 kW, 400 V, PF 0,9. Berapa arus per fase?
5. Arus fase 40, 50, 60 A. Berapa ketidakseimbangan?
6. PDU 3 fase 400 V 16 A. Berapa kapasitas total dan aman (80%)?
7. Genset 600 kVA PF 0,8. Berapa kW?
8. Rak 12 kW dengan PDU A/B. Mengapa PDU harus sanggup 12 kW?

### Kunci ringkas

1. 4 A.
2. P = 230 × 20 × 0,95 = **4,37 kW**; S = **4,6 kVA**.
3. S = 1,732 × 400 × 50 = **34,6 kVA**; P = **31,2 kW**.
4. I = 45.000 ÷ (1,732 × 400 × 0,9) ≈ **72,2 A**.
5. **20%**.
6. 11,1 kVA; aman 80% ≈ **8,9 kVA**.
7. **480 kW**.
8. Saat jalur lain gagal, satu PDU menanggung seluruh beban rak.

---

# Lampiran B — Cheat Sheet Rumus

| Topik | Rumus |
|---|---|
| Kalor sensibel | Q = m × c × ΔT |
| Aliran udara | Q (m³/s) = P (kW) ÷ (1,206 × ΔT) |
| Aliran air | Q (L/s) = P (kW) ÷ (4,186 × ΔT) |
| Konversi kapasitas | 1 TR = 3,517 kW = 12.000 BTU/jam; 1 kW = 3.412 BTU/jam |
| COP dan kW/TR | COP = kW dingin ÷ kW masuk; kW/TR = 3,517 ÷ COP |
| Panas dibuang kondenser | Q evaporator + kerja kompresor |
| Superheat | Suhu hisap − suhu jenuh hisap |
| Subcooling | Suhu jenuh cairan − suhu saluran cairan |
| Range tower | Suhu masuk − suhu keluar |
| Approach tower | Suhu keluar tower − wet-bulb |
| Evaporasi tower | ± 1% aliran per 5,6 K range; E ≈ Q panas ÷ 2.400 kJ/kg |
| Make-up | E × COC ÷ (COC − 1) |
| Hukum afinitas | Q ∝ N; H ∝ N²; P ∝ N³ |
| Pipa | A = Q ÷ v; d = √(4A ÷ π) |
| Tangki penyangga | t = V × ρ × 4,186 × ΔT ÷ P |
| PUE | Daya total ÷ Daya IT |
| WUE | Liter air tahunan ÷ kWh IT |
| Ohm dan daya | V = I × R; P = V × I |
| Daya AC | S² = P² + Q²; PF = P ÷ S |
| 3 fase | P = √3 × UL × IL × PF; UL = √3 × UP (bintang) |
| Jatuh tegangan | 1 fase: 2ρLI ÷ A; 3 fase: √3ρLI ÷ A |
| Energi baterai | Wh = V × Ah |
| Genset | kW = kVA × PF |

---

# Lampiran C — Glossary HVAC

| Istilah | Arti |
|---|---|
| AHU | Air Handling Unit, unit pengolah udara besar |
| ASHRAE | Organisasi standar HVAC (TC 9.9 untuk data center) |
| BACnet / Modbus | Protokol komunikasi sistem gedung dan peralatan |
| BMS | Building Management System |
| CAC / HAC | Cold / Hot Aisle Containment |
| CDU | Coolant Distribution Unit |
| CHW / CW | Chilled Water / Condenser Water |
| COP | Coefficient of Performance |
| CRAC / CRAH | Unit AC ruang komputer (DX) / air handler air dingin |
| DX | Direct Expansion |
| Dew point | Titik embun |
| EC fan | Kipas dengan motor elektronik, kecepatan variabel |
| EER | BTU/jam per watt |
| FWS / TCS | Facility Water System / Technology Cooling System |
| GWP | Global Warming Potential |
| HOA | Hand-Off-Auto |
| IPLV / NPLV | Efisiensi chiller pada beban sebagian |
| LOTO | Lock Out Tag Out |
| MOP / SOP / EOP | Prosedur kerja berisiko / baku / darurat |
| N+1 / 2N | Redundansi |
| PICV | Pressure Independent Control Valve |
| PUE / WUE / CUE | Efisiensi listrik / air / karbon |
| RH | Relative Humidity |
| SHR | Sensible Heat Ratio |
| TR | Ton Refrigerasi (3,517 kW) |
| TXV / EEV | Katup ekspansi termostatik / elektronik |
| VFD | Variable Frequency Drive |
| Wet-bulb | Suhu bola basah |
| ΔT | Selisih suhu |

---

# Lampiran D — Interview Questions HVAC

1. **Jelaskan siklus refrigerasi.** Kompresor menaikkan tekanan dan suhu uap, kondenser membuang panas dan mengembunkan, katup ekspansi menurunkan tekanan, evaporator menyerap panas dan menguapkan refrigeran.
2. **Apa beda CRAC dan CRAH?** CRAC memakai refrigeran dan kompresor sendiri (DX); CRAH memakai air dingin dari chiller tanpa kompresor.
3. **Apa itu bypass dan recirculation?** Bypass: udara dingin tidak melewati IT. Recirculation: udara panas terhisap lagi ke inlet.
4. **Mengapa blanking panel penting?** Mencegah udara panas kembali ke depan rak dan menjaga aliran udara dingin ke server.
5. **Apa itu low delta-T?** ΔT air jauh di bawah desain, sehingga pompa bekerja berlebih dan chiller kurang efisien.
6. **Mengapa chiller tidak boleh start tanpa aliran?** Evaporator bisa membeku dan pecah atau kondenser terlalu panas; ada interlock flow switch.
7. **Apa fungsi tangki penyangga?** Menyerap panas selama chiller start ulang saat gangguan listrik, asalkan pompa dan kipas tetap hidup.
8. **Apa itu approach pada cooling tower?** Selisih suhu air keluar tower dan wet-bulb udara luar.
9. **Mengapa VFD menghemat energi?** Daya sebanding kecepatan pangkat tiga (hukum afinitas).
10. **Apa rentang suhu recommended ASHRAE?** 18–27 °C pada inlet peralatan IT.
11. **Mengapa koil kering lebih baik?** Tidak ada energi terbuang untuk pengembunan dan suhu air bisa lebih tinggi.
12. **Apa yang Anda lakukan saat alarm high temperature?** Pastikan keselamatan, cek alarm dan tren, cek unit pendingin dan airflow, eskalasi sesuai SOP, dokumentasikan.
13. **Apa itu LOTO?** Prosedur mengunci dan menandai sumber energi agar peralatan tidak menyala saat dikerjakan.
14. **Mengapa refrigeran tidak boleh dilepas ke udara?** Merusak lingkungan dan melanggar aturan; gunakan recovery.
15. **Apa itu PUE?** Daya total fasilitas dibagi daya IT; semakin dekat 1,0 semakin efisien.

---

# Lampiran E — Rencana Belajar dan Referensi

## Rencana belajar 6 minggu (fokus HVAC)

| Minggu | Materi | Target |
|---|---|---|
| 1 | Module 14, 15 | Menghitung beban panas, aliran udara dan air, memahami psikrometrik dasar |
| 2 | Module 16, 17 | Menjelaskan siklus refrigerasi dan mengelola aliran udara ruang server |
| 3 | Module 18 | Menggambar loop chiller dan tower, menghitung pompa, pipa, dan tangki penyangga |
| 4 | Module 19, 20, 21 | Memahami kontrol, liquid cooling, dan metrik efisiensi |
| 5 | Module 22, 23 | Troubleshooting, keselamatan, respons darurat |
| 6 | Lampiran A–D dan review Module 01–13 | Perhitungan listrik, latihan interview, ujian akhir |

## Latihan praktik

- Observasi plant room (dengan izin): baca nameplate chiller dan pompa, catat log.
- Baca P&ID dan telusuri jalur air dari chiller sampai CRAH.
- Hitung beban salah satu rak atau ruang dari data daya nyata.
- Bandingkan tren suhu inlet dan suhu supply dari BMS.
- Simulasikan insiden dengan rekan: satu orang sebagai NOC, satu sebagai teknisi.

## Referensi yang layak dibaca

- ASHRAE TC 9.9 — *Thermal Guidelines for Data Processing Environments*
- ASHRAE Datacom Series
- TIA-942, EN 50600, ANSI/BICSI 002
- Uptime Institute Tier Standard
- The Green Grid (PUE dan metrik terkait)
- Manual OEM (CRAC/CRAH, chiller, pompa, cooling tower, BMS)

## Contoh sertifikasi dan pelatihan

| Bidang | Contoh |
|---|---|
| Data center umum | CDCP dan CDCS (EPI), Uptime Institute (ATS, AOS), pelatihan BICSI |
| HVAC dan refrigerasi | Sertifikasi penanganan refrigeran sesuai aturan setempat, pelatihan pabrikan |
| Keselamatan | K3 umum, K3 listrik, ruang terbatas, bekerja di ketinggian |
| Jaringan dan server | CompTIA A+ dan Server+, Cisco CCNA |

---

## Penutup

Tiga prinsip utama teknisi data center: **keselamatan lebih dulu, ikuti prosedur, dan dokumentasikan semuanya.** Untuk HVAC, ingat juga: **semua watt menjadi panas, udara harus terkelola (tidak bercampur), dan pendinginan harus tetap hidup saat listrik bermasalah.**

> **Peringatan keselamatan:** Dokumen ini adalah materi belajar. Pekerjaan pada refrigerasi, tekanan, listrik, switching, isolasi, dan pengujian hanya boleh dilakukan personel kompeten dan berwenang dengan permit, LOTO, manual OEM, dan SOP lokasi. Verifikasi setiap angka dan prosedur terhadap standar resmi, desain fasilitas, dan manual pabrikan sebelum dipakai untuk pekerjaan nyata. Diagram dalam dokumen ini bersifat konseptual dan bukan instruksi kerja.
