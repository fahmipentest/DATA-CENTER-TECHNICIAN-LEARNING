# Modul Belajar Commissioning Test Data Center

Modul mandiri untuk technician baru di tim commissioning data center (Cikarang). Isinya gambaran umum industri. **Test procedure, SOP, dan arahan commissioning engineer di tempat Anda selalu lebih utama.**

---

## Cara Memakai Modul

- Pelajari satu modul per sesi, kerjakan latihan, lalu cek jawaban.
- Siapkan buku catatan khusus: istilah baru, pertanyaan, dan angka penting.
- Pelatihan 1 minggu dan 2 minggu onsite adalah masa belajar. Tujuan Anda: mengamati, bertanya, mencatat.
- Tandai bagian yang belum paham, lalu tanyakan ke senior atau ke saya.

**Peta modul**

1. Keselamatan kerja
2. Dasar listrik
3. Membaca SLD dan P&ID
4. Sistem listrik data center
5. Sistem pendingin data center
6. BMS, EPMS, dan DCIM
7. Konsep commissioning L1 sampai L5
8. Alat ukur dan pencatatan data
9. Dokumentasi, punch list, dan laporan
10. Keterampilan non-teknis
11. Rencana belajar 12 minggu
12. Sertifikasi dan jalur karier
13. Kuis latihan dan kunci jawaban
14. Glosarium

---

## Modul 1. Keselamatan Kerja

**Tujuan:** Anda tahu aturan keselamatan dasar sebelum menyentuh apa pun di lapangan.

### 1.1 Prinsip utama

1. **Jangan mengoperasikan breaker, panel, atau switchgear tanpa wewenang dan instruksi langsung** dari engineer yang bertanggung jawab.
2. **Anggap setiap peralatan bertegangan** sampai terbukti aman lewat prosedur resmi.
3. **Berhenti kalau ragu.** Menolak pekerjaan yang belum Anda dilatih untuk melakukannya adalah sikap profesional.
4. **Laporkan semua near miss.** Kejadian nyaris celaka adalah bahan belajar, bukan aib.

### 1.2 LOTO dan PTW

- **PTW (Permit to Work):** izin kerja tertulis. Menjelaskan pekerjaan, lokasi, risiko, dan siapa yang bertanggung jawab. Tidak ada PTW, tidak ada pekerjaan berisiko.
- **LOTO (Lockout-Tagout):** energi diisolasi, dikunci dengan gembok pribadi, dan ditandai. Setiap pekerja memasang gembok sendiri, dan hanya pemilik yang boleh melepasnya.
- **Urutan umum:** identifikasi sumber energi, matikan, isolasi, kunci dan tandai, buang energi sisa, lalu **verifikasi tidak ada tegangan** sebelum bekerja.

Urutan yang tepat mengikuti prosedur LOTO di site Anda.

### 1.3 Bahaya utama di commissioning

| Bahaya | Penjelasan | Pencegahan |
| --- | --- | --- |
| **Sengatan listrik** | Arus melewati tubuh | LOTO, APD, jarak aman, jangan bekerja sendirian di area bertegangan |
| **Arc flash** | Ledakan busur listrik, panas dan tekanan sangat tinggi | Jangan membuka panel bertegangan, ikuti kategori APD sesuai label panel |
| **Peralatan baru** | Salah pasang atau cacat saat pertama dialiri | Patuhi urutan uji, jaga jarak saat energize pertama |
| **Load bank** | Udara buang sangat panas, arus besar | Jaga jarak, jangan menghalangi aliran udara, ikuti arahan |
| **Genset** | Bising, bagian berputar, bahan bakar | Pelindung telinga, jauhi bagian berputar, cegah tumpahan solar |
| **Area proyek** | Kabel terbuka, lubang lantai, kontraktor lain | Perhatikan rambu dan barikade, jangan jalan sambil melihat layar |
| **Baterai** | Gas, asam, arus hubung singkat | Alat berinsulasi, tanpa perhiasan logam, ikuti prosedur |
| **Ketinggian dan ruang terbatas** | Jatuh, kekurangan oksigen | Izin khusus, pendamping, alat pelindung |

### 1.4 APD standar

Helm, sepatu safety, kacamata pelindung, sarung tangan sesuai tugas, pelindung telinga (ruang genset dan chiller), rompi reflektif. Untuk pekerjaan listrik tertentu ada APD khusus (sarung tangan berinsulasi, face shield arc-rated), hanya dipakai sesuai pelatihan dan penugasan.

<img width="1536" height="1024" alt="APD1" src="https://github.com/user-attachments/assets/33f4bed1-a468-40f4-bc74-b2491b8c0c10" />


### 1.5 Latihan

1. Jelaskan perbedaan PTW dan LOTO.
2. Anda diminta rekan kontraktor menutup breaker "sebentar saja" tanpa instruksi engineer. Apa yang Anda lakukan?
3. Kenapa peralatan yang baru dipasang justru berisiko tinggi saat pertama dialiri?

---

## Modul 2. Dasar Listrik

**Tujuan:** Anda bisa membaca angka listrik dan paham artinya.

### 2.1 Besaran dasar

| Besaran | Simbol | Satuan | Gambaran |
| --- | --- | --- | --- |
| Tegangan | V | Volt | "Tekanan" listrik |
| Arus | I | Ampere | "Aliran" listrik |
| Hambatan | R | Ohm | Penghambat aliran |
| Daya nyata | P | kW | Daya yang benar-benar bekerja |
| Daya semu | S | kVA | Daya total yang disalurkan |
| Daya reaktif | Q | kVAR | Daya bolak-balik untuk medan magnet |
| Frekuensi | f | Hz | Indonesia 50 Hz |

**Hukum Ohm:** V = I × R

### 2.2 Listrik 3 fasa

Data center memakai sistem 3 fasa. Di Indonesia umumnya 400 V antar fasa (L-L) dan 230 V fasa-netral (L-N).

- **kVA** = √3 × V(L-L) × I / 1000
- **kW** = √3 × V(L-L) × I × PF / 1000
- **Power factor (PF)** = kW / kVA (nilai 0 sampai 1)

**Contoh:** 400 V, 100 A, PF 0,9

- kVA = 1,732 × 400 × 100 / 1000 = **69,3 kVA**
- kW = 69,3 × 0,9 = **62,4 kW**

**Kenapa PF penting:** kapasitas UPS dan genset dinyatakan dalam kVA dan kW. Beban dengan PF buruk menghabiskan kapasitas kVA tanpa memberi kerja berguna. Server modern punya PF mendekati 1, sedangkan load bank resistif PF sekitar 1 (beban reaktif butuh load bank khusus).

### 2.3 Level tegangan

- **MV (medium voltage):** 20 kV dari PLN
- **LV (low voltage):** 400/230 V di dalam gedung
- **Trafo** menurunkan MV ke LV

### 2.4 Proteksi

| Alat | Fungsi |
| --- | --- |
| **MCB** | Pemutus kecil, beban rumah dan rak |
| **MCCB** | Pemutus menengah, feeder |
| **ACB** | Pemutus udara besar, utama LV |
| **VCB** | Pemutus vakum untuk MV |
| **Relay proteksi** | Mendeteksi gangguan (arus lebih, hubung singkat, gangguan tanah) lalu memerintahkan trip |
| **Fuse** | Pengaman sekali pakai |
| **Grounding** | Jalur aman arus gangguan ke bumi |

**Trip** berarti pemutus terputus otomatis karena proteksi. Jangan di-reset tanpa tahu penyebabnya.

<img width="1536" height="1024" alt="Designer" src="https://github.com/user-attachments/assets/dadadc80-5e0a-499e-b253-60995db4d8f3" />

### 2.5 Latihan

1. Hitung kVA dan kW dari 400 V, 150 A, PF 0,95.
2. Apa beda kW dan kVA?
3. Kenapa breaker yang trip tidak boleh langsung dinyalakan lagi?

---

## Modul 3. Membaca SLD dan P&ID

**Tujuan:** Anda bisa menelusuri aliran listrik dan aliran air pendingin di gambar dan di lapangan. Ini keterampilan inti commissioning.

### 3.1 SLD (Single Line Diagram)

SLD menggambarkan sistem listrik 3 fasa dengan **satu garis**. Dibaca dari sumber ke beban.

**Simbol yang umum:** sumber PLN, trafo, breaker (ACB/VCB/MCCB), saklar, busbar, genset (G), UPS, baterai, ATS, beban, titik ukur.

**Cara membaca:**

1. Cari sumber (PLN dan genset).
2. Ikuti garis ke trafo, switchgear, ATS, UPS, PDU, lalu rak.
3. Catat setiap breaker dan namanya (tag).
4. Tentukan jalur A dan jalur B pada desain 2N.
5. Cari titik yang bisa menjadi single point of failure.

**Latihan lapangan:** ambil SLD site Anda, pilih satu rak, lalu telusuri dari rak sampai ke PLN. Tulis semua perangkat yang dilewati.

### 3.2 P&ID (Piping and Instrumentation Diagram)

P&ID menggambarkan sistem pipa pendingin: chiller, pompa, valve, cooling tower, CRAH, sensor.

**Yang dicari:**

- Dua loop: **chilled water** (chiller ke CRAH) dan **condenser water** (chiller ke cooling tower)
- Arah aliran (panah), posisi **valve** (isolasi, check, kontrol), **pompa**, dan instrumen (sensor suhu, tekanan, aliran)
- Unit cadangan dan jalur bypass

### 3.3 Tag dan penomoran

Setiap peralatan punya kode unik (misalnya "GEN-01", "UPS-A1", "CH-02"). Pelajari penamaan di site Anda, karena semua form uji merujuk ke tag ini.

<img width="1536" height="1024" alt="modul3" src="https://github.com/user-attachments/assets/47ef5eab-21c7-4b79-b781-995b1611f93f" />


### 3.4 Latihan

1. Telusuri jalur listrik satu rak dari PLN sampai server, tulis urutannya.
2. Pada P&ID, tandai dua loop air dan arah alirannya.
3. Sebutkan tiga single point of failure yang mungkin ada kalau sistem hanya N.

---

## Modul 4. Sistem Listrik Data Center

**Tujuan:** Anda memahami fungsi setiap komponen dan cara kerjanya saat normal maupun saat gagal.

### 4.1 Alur listrik

```
PLN (MV 20 kV) → Trafo → ATS ← Genset
                          ↓
                 Switchgear / MDP (LV)
                          ↓
                 UPS (+ baterai)
                          ↓
                    PDU / RPP
                          ↓
                    Rak → Server
```

**Desain 2N:** dua jalur lengkap (A dan B) dari sumber sampai rak. Server dengan dua power supply terhubung ke keduanya, sehingga satu jalur bisa mati atau dirawat tanpa mematikan server.

### 4.2 Komponen

**Trafo.** Menurunkan 20 kV ke 400 V. Hal yang dicek: suhu, kondisi minyak atau isolasi kering, bunyi, pembumian.

**Switchgear.** Panel distribusi dengan breaker dan proteksi. Di commissioning, diuji urutan operasi, interlock (pengaman agar dua breaker tidak menutup bersamaan secara berbahaya), dan relay proteksi.

**ATS (Automatic Transfer Switch).** Memindahkan beban dari PLN ke genset saat PLN hilang, lalu kembali. Parameter uji: waktu deteksi, waktu transfer, waktu retransfer, penundaan (delay) pendinginan genset.

**Genset.** Mesin diesel penggerak alternator.

- Sistem: bahan bakar (tangki harian, tangki utama, pompa), pendingin, pelumas, starter, kontrol (AVR dan governor).
- Start otomatis biasanya dalam 10 sampai 15 detik setelah PLN hilang.
- Genset bisa **paralel** (beberapa genset bekerja bersama pada satu busbar), butuh sinkronisasi dan load sharing.

**UPS (Uninterruptible Power Supply).**

- **Double conversion:** AC ke DC (rectifier), DC ke AC (inverter). Beban selalu disuplai inverter sehingga daya bersih dan tanpa jeda saat PLN hilang.
- **Bypass:** jalur yang melewati UPS, dipakai untuk perawatan atau saat UPS gagal.
- **Mode ECO:** efisien tapi dengan risiko jeda sangat singkat, tidak semua site memakainya.
- **Paralel:** beberapa modul UPS berbagi beban untuk redundansi.

**Baterai.**

- **VRLA** (lead-acid tertutup): umum, umur sekitar 5 sampai 10 tahun.
- **Lithium-ion:** lebih ringkas, umur lebih panjang, butuh sistem manajemen baterai (BMS).
- Fungsi: menjembatani jeda sampai genset siap, **bukan** bertahan lama. Runtime umumnya beberapa menit pada beban penuh.
- Pengecekan: tegangan per string dan per sel, suhu, kondisi fisik (menggembung, bocor), kekencangan terminal.

**STS (Static Transfer Switch).** Pemindah cepat antar dua sumber (hitungan milidetik), dekat beban.

**PDU / RPP / Busway.** Pembagi listrik di ruang server menuju rak.

### 4.3 Skenario yang harus Anda pahami

| Skenario | Yang terjadi |
| --- | --- |
| Normal | PLN ke trafo ke ATS ke UPS ke beban |
| PLN hilang | UPS ke baterai tanpa jeda, genset start, ATS pindah ke genset, UPS mengisi ulang dari genset |
| PLN kembali | ATS retransfer setelah sumber stabil, genset mendingin lalu berhenti |
| Genset gagal start | Baterai UPS terus terkuras, sisa waktu terbatas, harus eskalasi segera |
| UPS gagal | Beban pindah ke bypass atau ke UPS paralel pada desain redundan |
| Satu jalur (A) mati pada 2N | Server tetap hidup lewat jalur B |


<img width="1536" height="1024" alt="Sistem Listrik Data Center" src="https://github.com/user-attachments/assets/8e73a58c-958a-4205-926e-cbff73b67440" />


### 4.4 Latihan

1. Jelaskan kenapa baterai UPS tidak dirancang untuk bertahan lama.
2. Beda ATS dan STS?
3. Pada desain 2N, apa yang terjadi kalau jalur A dimatikan untuk perawatan?
4. Sebutkan lima hal yang diperiksa dari genset saat startup.

---

## Modul 5. Sistem Pendingin Data Center

**Tujuan:** Anda memahami bagaimana panas dibuang dan apa yang diuji pada sistem pendingin.

### 5.1 Prinsip

Semua daya listrik yang dipakai server berubah menjadi panas. **1 kW beban IT menghasilkan sekitar 1 kW panas** yang harus dibuang.

### 5.2 Alur pendingin (water-cooled)

```
Server (panas) → udara panas ke CRAH → panas pindah ke chilled water
→ chilled water return ke Chiller → panas pindah ke condenser water
→ Cooling Tower membuang panas ke atmosfer
```

**Dua loop:**

- **Chilled water:** chiller ↔ CRAH (membawa dingin ke ruangan)
- **Condenser water:** chiller ↔ cooling tower (membuang panas keluar)

### 5.3 Komponen

| Komponen | Fungsi |
| --- | --- |
| **Chiller** | Membuat air dingin lewat siklus refrigerasi (kompresor, kondenser, katup ekspansi, evaporator) |
| **Cooling tower** | Melepaskan panas condenser water ke udara lewat penguapan |
| **Pompa** | Menggerakkan air; biasanya dengan VFD untuk mengatur kecepatan |
| **CRAH** | Penukar panas udara-air di data hall dengan kipas |
| **CRAC** | Pendingin berrefrigeran langsung (tanpa chilled water) |
| **Valve** | Isolasi, pengatur aliran, pencegah aliran balik |
| **Containment** | Penyekat hot/cold aisle agar udara tidak bercampur |
| **Sensor** | Suhu, kelembapan, tekanan, aliran, deteksi kebocoran |

### 5.4 Perhitungan dasar

**Panas yang dibuang air:** Q (kW) ≈ aliran (L/detik) × 4,18 × ΔT (°C)

**Contoh:** aliran 10 L/detik, ΔT 6 °C → Q ≈ 10 × 4,18 × 6 = **251 kW**

**Konversi:** 1 Ton Refrigerasi (TR) ≈ 3,517 kW

**ΔT (delta T)** adalah selisih suhu supply dan return. ΔT rendah berarti air tidak bekerja efisien.

**PUE** = total daya fasilitas / daya IT. Contoh: 1.500 kW / 1.000 kW = **1,5**. Makin mendekati 1, makin efisien.

### 5.5 Standar suhu

ASHRAE TC 9.9 merekomendasikan suhu inlet server sekitar **18 sampai 27 °C**. Banyak site menargetkan suhu supply di rentang atas ini untuk efisiensi, tergantung desain dan kontrak.

### 5.6 Yang diuji pada pendingin

- Urutan start chiller, pompa, dan cooling tower
- Kapasitas pendinginan pada beban panas (heat load)
- **Redundansi:** satu chiller atau pompa dimatikan, unit cadangan harus mengambil alih tanpa suhu naik melewati batas
- Respons setelah PLN hilang dan genset naik: apakah chiller restart otomatis dan berapa lama
- Kontrol: setpoint, alarm, VFD, kontrol tekanan diferensial
- Deteksi kebocoran

Catatan: pada gangguan listrik, pendingin yang lambat naik membuat suhu data hall naik cepat. Karena itu waktu restart chiller termasuk data penting.

<img width="1536" height="1024" alt="Sistem Pendingin Data Center" src="https://github.com/user-attachments/assets/62c411ad-9c4e-418e-b501-896361591d07" />

# Chiller
<img width="1024" height="1536" alt="5  Chiller" src="https://github.com/user-attachments/assets/bd092ccc-9b9a-4f50-97a5-48ec0f86fbd5" />

# Cooling Tower
<img width="1024" height="1536" alt="5  CoolingTower" src="https://github.com/user-attachments/assets/0604b733-4b9d-489e-9daa-571c660bd0eb" />

# Pompa
<img width="1024" height="1536" alt="5  Pompa" src="https://github.com/user-attachments/assets/9d835342-375d-438b-a722-8c82a6e81cdb" />

# CRAH
<img width="832" height="1248" alt="5  CRAH1" src="https://github.com/user-attachments/assets/42f16428-e6f3-4cd1-bd25-bd274ff727e7" />




### 5.7 Latihan

1. Hitung Q dari aliran 8 L/detik dan ΔT 5 °C.
2. Sebutkan dua loop air dan fungsinya.
3. Mengapa waktu restart chiller setelah PLN padam penting?

---

## Modul 6. BMS, EPMS, dan DCIM

**Tujuan:** Anda tahu sistem apa yang memantau dan mengontrol fasilitas.

| Sistem | Fungsi |
| --- | --- |
| **BMS** | Memantau dan mengontrol pendingin, pompa, katup, kondisi ruangan |
| **EPMS** | Memantau sistem listrik: breaker, UPS, genset, meter daya |
| **DCIM** | Gabungan data kapasitas (ruang, daya, pendingin) per rak |
| **SCADA** | Sistem kontrol terawasi skala luas, sering jadi bagian BMS/EPMS |

**Protokol umum:** Modbus (listrik dan peralatan), BACnet (HVAC dan bangunan), SNMP (jaringan dan UPS).

**Yang diuji di commissioning:**

- **Point-to-point check:** apakah setiap titik (status breaker, suhu, alarm) di layar sesuai kondisi fisik
- Setpoint dan batas alarm
- Notifikasi alarm sampai ke operator
- Tren data tersimpan dengan benar

**Keamanan:** sistem ini adalah bagian dari OT (Operational Technology). Jaringannya sebaiknya dipisah dari jaringan IT biasa dan diakses seperlunya. Latar IT Anda berguna untuk memahami sisi ini.

<img width="864" height="1152" alt="Gambar6_Cx" src="https://github.com/user-attachments/assets/aba0dcb9-1456-4185-9cd5-f9b39d839cc7" />




### Latihan

1. Apa itu point-to-point check?
2. Beda BMS dan EPMS?
3. Kenapa jaringan BMS sebaiknya dipisah dari jaringan kantor?

---

## Modul 7. Konsep Commissioning L1 sampai L5

**Tujuan:** Anda memahami tujuan commissioning dan peran Anda di tiap tahap.

### 7.1 Apa itu commissioning

Proses sistematis untuk **membuktikan** bahwa sistem listrik dan pendingin terpasang benar, berfungsi sesuai desain, dan tetap bekerja saat terjadi kegagalan, sebelum diserahkan ke operasi.

### 7.2 Lima level

| Level | Nama | Tujuan | Peran Anda |
| --- | --- | --- | --- |
| **L1** | Factory Acceptance Test (FAT) | Uji peralatan di pabrik vendor | Pelajari laporan, biasanya engineer yang hadir |
| **L2** | Installation Verification (static) | Pemasangan sesuai gambar dan spesifikasi, belum dialiri | Cek fisik, label, torsi, grounding, kebersihan, foto, isi checklist |
| **L3** | Start-up / Functional Test | Hidupkan pertama kali dan uji fungsi | Dampingi vendor, catat pembacaan awal, uji alarm dan interlock |
| **L4** | Performance / Load Test | Buktikan kapasitas dengan load bank dan heat load | Atur dan pantau load bank, catat data interval, awasi suhu |
| **L5** | Integrated System Test (IST) | Uji semua sistem bersama dengan skenario kegagalan | Jadi pengamat dan pencatat di titik tugas |

### 7.3 Contoh skenario IST

- Kehilangan PLN penuh
- Kehilangan satu UPS atau satu jalur
- Genset gagal start
- Trip chiller saat beban penuh
- Kehilangan sistem kontrol
- Kombinasi (misalnya PLN hilang saat satu chiller dirawat)

Tujuan IST: membuktikan desain redundan (N+1, 2N) benar-benar bekerja, tanpa ada beban pelanggan yang dikorbankan.

### 7.4 Contoh pengujian genset (konsep)

1. Cek pra-uji: bahan bakar, oli, coolant, aki, tidak ada kebocoran, jalur load bank terpasang benar.
2. Start dan catat waktu start sampai tegangan dan frekuensi stabil.
3. Naikkan beban bertahap (misalnya 25, 50, 75, 100 persen) sambil mencatat data pada tiap langkah dan interval yang ditentukan.
4. Amati suhu, tekanan oli, getaran, asap, bau, dan konsumsi solar.
5. Uji respons transient (beban naik atau turun mendadak) sesuai prosedur.
6. Turunkan beban bertahap dan beri waktu pendinginan sebelum dimatikan.
7. Bandingkan hasil dengan acceptance criteria dan catat penyimpangan.

Detail langkah, persentase, dan durasi ditentukan oleh test procedure proyek Anda.

### 7.5 Contoh pengujian ATS dan UPS (konsep)

**ATS:** simulasi kehilangan PLN, ukur waktu deteksi, waktu start genset, waktu transfer, lalu uji retransfer dan interlock.

**UPS:** uji transfer ke baterai, runtime pada beban tertentu, transfer ke bypass dan kembali, uji paralel dan load sharing, uji alarm.


<img width="864" height="1152" alt="Gambar7_Cx" src="https://github.com/user-attachments/assets/f7b02c51-2a68-42a1-8bc1-476310643ecb" />


### 7.6 Latihan

1. Apa beda L2 dan L3?
2. Kenapa IST dilakukan sebelum ada beban pelanggan?
3. Apa itu acceptance criteria dan kenapa harus jelas sebelum uji dimulai?

---

## Modul 8. Alat Ukur dan Pencatatan Data

**Tujuan:** Data yang Anda catat akurat dan dapat dipercaya.

### 8.1 Alat umum

| Alat | Fungsi |
| --- | --- |
| **Multimeter** | Tegangan, arus kecil, hambatan, kontinuitas |
| **Clamp meter** | Arus tanpa memutus kabel |
| **Thermal camera** | Titik panas pada kabel, terminal, breaker |
| **Insulation tester (megger)** | Hambatan isolasi kabel dan belitan |
| **Power quality analyzer** | Tegangan, arus, harmonik, PF |
| **Tachometer / vibration meter** | Putaran dan getaran mesin |
| **Phase rotation meter** | Urutan fasa |
| **Manometer / flow meter** | Tekanan dan aliran air |
| **Thermometer / data logger** | Suhu dan kelembapan |

Pengoperasian alat uji pada sistem bertegangan hanya dilakukan oleh yang berwenang dan terlatih. Pastikan kategori alat (CAT) sesuai lingkungan ukur.

### 8.2 Aturan pencatatan

1. **Satuan selalu ditulis** (V, A, kW, °C, bar).
2. **Waktu dicatat** pada setiap pembacaan.
3. Catat **kondisi** (beban persen, mode, siapa yang hadir).
4. Ikuti **interval** yang diminta, tidak dikira-kira.
5. Kalau salah tulis, **coret satu garis, beri paraf**, jangan dihapus.
6. Kalau angka janggal, **tulis apa adanya** dan beri tahu engineer, jangan disesuaikan.
7. Foto papan nama (nameplate), layar, dan tag alat sebagai bukti.
8. Cek kalibrasi alat (tanggal kalibrasi masih berlaku).

### 8.3 Contoh tabel pencatatan genset

| Waktu | Beban (%) | kW | V L-L | I (A) | Hz | Suhu coolant (°C) | Tek. oli (bar) | Catatan |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 10:00 | 25 |  |  |  |  |  |  |  |
| 10:15 | 25 |  |  |  |  |  |  |  |
| 10:30 | 50 |  |  |  |  |  |  |  |


<img width="864" height="1152" alt="Gambar8_Cx" src="https://github.com/user-attachments/assets/6e697c10-ec14-41ec-bcb6-3ec8026cc364" />



### 8.4 Latihan

1. Kenapa angka janggal tidak boleh "diperbaiki" sendiri di form?
2. Sebutkan lima informasi yang wajib ada dalam satu baris data uji.

---

## Modul 9. Dokumentasi, Punch List, dan Laporan

### 9.1 Dokumen yang akan Anda temui

- **Test procedure / MOP / FPT** (langkah uji tertulis)
- **Checklist L2** (instalasi) dan **form uji** L3 sampai L5
- **Punch list / deficiency log**
- **As-built drawing**
- **Laporan uji** dan **handover document**

### 9.2 Menulis temuan (punch list) yang baik

Setiap temuan memuat:

1. **ID** temuan
2. **Lokasi dan tag alat**
3. **Deskripsi jelas** (apa yang tidak sesuai, bukan sekadar "rusak")
4. **Bukti** (foto, data)
5. **Tingkat keparahan** (kritis, mayor, minor)
6. **Penanggung jawab** perbaikan dan target tanggal
7. **Status** (open, in progress, closed) dan verifikasi penutupan

**Contoh buruk:** "Panel UPS aneh." **Contoh baik:** "UPS-A1, modul 3: alarm 'DC bus overvoltage' muncul pada 75% beban pukul 10:42. Foto layar terlampir. Dihentikan atas arahan engineer. Perlu pengecekan vendor."

### 9.3 Tips Excel

- Rumus dasar: SUM, AVERAGE, MIN, MAX, IF
- Grafik garis untuk tren suhu atau tegangan terhadap waktu
- Format tabel konsisten, kolom satuan jelas
- Freeze panes dan filter untuk data panjang


<img width="864" height="1152" alt="Gambar9_Cx" src="https://github.com/user-attachments/assets/5ca6751d-4c85-4655-9c77-f7cd78c415b1" />



### 9.4 Latihan

Tulis satu temuan punch list untuk skenario: label kabel di panel tidak sesuai gambar SLD.

---

## Modul 10. Keterampilan Non-Teknis

- **Komunikasi radio:** singkat, jelas, ulangi instruksi (read-back). Contoh: "UPS-A1 transfer ke bypass, konfirmasi?"
- **Briefing dan toolbox meeting:** dengarkan risiko hari ini dan tugas Anda.
- **Disiplin prosedur:** ikuti langkah tertulis, jangan melompat.
- **Kejujuran melapor:** laporkan kesalahan sendiri sedini mungkin.
- **Belajar aktif:** tanyakan "kenapa" setiap langkah uji.
- **Stamina:** uji panjang butuh tidur, makan, dan hidrasi yang cukup.
- **Etika dan kerahasiaan:** desain dan data data center bersifat sensitif. Jangan mengambil foto atau membagikan gambar tanpa izin.


<img width="864" height="1152" alt="Gambar10_Cx" src="https://github.com/user-attachments/assets/bafb6a4f-0a33-41ac-8dd8-8e08acc2a193" />


---

## Modul 11. Rencana Belajar 12 Minggu

| Minggu | Fokus | Target |
| --- | --- | --- |
| 1 | Modul 1 dan 2 | Paham LOTO, PTW, APD; hitung kVA/kW |
| 2 | Modul 3 | Bisa telusuri satu jalur di SLD dan P&ID |
| 3 | Modul 4 (listrik) | Jelaskan alur PLN sampai rak dan skenario PLN padam |
| 4 | Modul 5 (pendingin) | Jelaskan dua loop air dan hitung Q |
| 5 | Modul 6 dan 7 | Hafal L1 sampai L5 dan peran Anda |
| 6 | Modul 8 | Terbiasa mencatat data dengan rapi |
| 7 | Modul 9 | Tulis 5 contoh punch list |
| 8 | Review | Kerjakan kuis, perbaiki kelemahan |
| 9 to 10 | Praktik lapangan | Ikut uji L3/L4, dokumentasikan satu uji lengkap |
| 11 | K3 listrik dan persiapan CDCP | Daftar dan mulai materi |
| 12 | Evaluasi | Catat pencapaian, tentukan fokus berikutnya |

**Kebiasaan harian (15 sampai 30 menit):** baca satu istilah, telusuri satu bagian SLD/P&ID, tulis tiga hal yang dipelajari hari ini.

---

## Modul 12. Sertifikasi dan Jalur Karier

### 12.1 Urutan sertifikasi

1. **K3 listrik / kompetensi listrik (BNSP/Kemnaker)**: dasar legal dan keselamatan
2. **CDCP (EPI)**: pengantar seluruh aspek data center
3. **CDCS (EPI)** atau **Uptime AOS**: lanjutan operasi atau desain
4. **Uptime ATD**: desain dan Tier
5. **NFPA 70E**: keselamatan listrik
6. **Pelatihan commissioning** (CxA atau CCP) untuk jenjang lanjut
7. **Pelatihan vendor** (genset, UPS, chiller)
8. Opsional: **ICS/SCADA Cybersecurity** untuk jalur OT security

### 12.2 Jalur karier

| Jalur | Gambaran |
| --- | --- |
| **Commissioning Technician ke Commissioning Engineer** | Jalur langsung, makin senior memimpin uji |
| **Critical Facilities Technician ke Engineer** | Pindah ke operasi setelah site live |
| **Project / Construction MEP Engineer** | Mengawasi pembangunan |
| **BMS/EPMS Engineer** | Integrasi dan sistem kontrol |
| **OT/ICS Security** | Titik temu dengan latar IT dan pentesting Anda |
| **Vendor / OEM field service** | Spesialis genset, UPS, atau chiller |

### 12.3 Portofolio akhir kontrak

Catat: jenis dan kapasitas sistem yang pernah diuji (misalnya genset 2 MVA, UPS 1 MVA), level uji yang Anda ikuti, peran Anda, temuan yang Anda laporkan, dan sertifikasi yang didapat. Mulai melamar 2 sampai 3 bulan sebelum kontrak habis.

---

## Modul 13. Kuis Latihan

Jawab dulu tanpa melihat kunci.

1. Apa kepanjangan dan fungsi **ATS**?
2. Jelaskan perbedaan **PTW** dan **LOTO**.
3. Hitung kVA dan kW: 400 V, 120 A, PF 0,9.
4. Apa fungsi baterai pada UPS?
5. Sebutkan dua loop air pada sistem pendingin water-cooled.
6. Apa tujuan **L5 (IST)**?
7. Hitung Q: aliran 12 L/detik, ΔT 5 °C.
8. Berapa kW 1 TR?
9. Apa arti **2N**?
10. Apa yang dilakukan kalau angka uji tampak janggal?
11. Apa itu **load bank**?
12. Apa itu **concurrent maintainability**?
13. Apa beda **BMS** dan **EPMS**?
14. Sebutkan tiga komponen sebuah temuan punch list.
15. Apa yang Anda lakukan kalau ragu saat diminta mengoperasikan breaker?

### Kunci jawaban

1. Automatic Transfer Switch: memindahkan beban otomatis antara PLN dan genset.
2. PTW adalah izin kerja tertulis; LOTO adalah isolasi dan penguncian energi agar aman dikerjakan.
3. kVA = 1,732 × 400 × 120 / 1000 = **83,1 kVA**; kW = 83,1 × 0,9 = **74,8 kW**.
4. Menjembatani jeda sampai genset siap, bukan bertahan lama.
5. Chilled water (chiller ke CRAH) dan condenser water (chiller ke cooling tower).
6. Membuktikan semua sistem bekerja bersama, termasuk saat skenario kegagalan, sesuai desain redundansi.
7. Q ≈ 12 × 4,18 × 5 = **251 kW**.
8. Sekitar **3,517 kW**.
9. Dua sistem penuh yang independen; satu boleh gagal tanpa menghentikan beban.
10. Catat apa adanya, jangan disesuaikan, dan segera beri tahu engineer.
11. Beban buatan (umumnya resistif) untuk menguji kapasitas genset, UPS, atau sistem lain.
12. Kemampuan merawat atau mengganti komponen tanpa mematikan beban kritis.
13. BMS memantau dan mengontrol bangunan/pendingin; EPMS memantau sistem listrik.
14. Contoh: ID, lokasi/tag, deskripsi, bukti, tingkat keparahan, penanggung jawab, status.
15. Berhenti, jangan lakukan tanpa instruksi dan wewenang, lalu tanya engineer.

**Kunci latihan modul 2:** soal 1: kVA = 1,732 × 400 × 150 / 1000 = 103,9 kVA; kW = 103,9 × 0,95 = 98,7 kW. **Modul 5, soal 1:** Q ≈ 8 × 4,18 × 5 = 167 kW.

**Skor:** 13 sampai 15 siap; 9 sampai 12 ulangi bagian lemah; di bawah 9 ulangi modul terkait.

---

## Modul 14. Glosarium

| Istilah | Arti |
| --- | --- |
| **ACB / MCCB / MCB / VCB** | Jenis pemutus sirkuit |
| **ASHRAE** | Standar pendingin dan suhu data center |
| **ATS** | Pemindah sumber otomatis |
| **As-built** | Gambar sesuai kondisi terpasang |
| **BMS** | Building Management System |
| **Bypass** | Jalur melewati UPS atau alat |
| **CHW** | Chilled water, air dingin |
| **Chiller** | Mesin penghasil air dingin |
| **CRAH / CRAC** | Pendingin ruang (air dingin / refrigeran langsung) |
| **Commissioning (Cx)** | Pengujian dan pembuktian sistem sebelum serah terima |
| **Containment** | Penyekat hot/cold aisle |
| **Cooling tower** | Menara pembuang panas |
| **DCIM** | Manajemen infrastruktur data center |
| **Delta T** | Selisih suhu supply dan return |
| **EPMS** | Electrical Power Monitoring System |
| **FAT** | Uji pabrik |
| **FPT** | Functional Performance Test |
| **Genset** | Generator diesel |
| **Grounding** | Pembumian |
| **Heat load** | Beban panas buatan untuk uji pendingin |
| **IST** | Integrated System Test |
| **Interlock** | Pengunci logika agar operasi berbahaya tidak bisa terjadi |
| **Load bank** | Beban buatan untuk uji kapasitas |
| **LOTO** | Lockout-Tagout |
| **MDP** | Main Distribution Panel |
| **MOP** | Method of Procedure |
| **N / N+1 / 2N** | Tingkat redundansi |
| **Near miss** | Kejadian nyaris celaka |
| **P&ID** | Diagram pipa dan instrumen |
| **PDU / RPP** | Pembagi listrik ke rak |
| **PF** | Power factor |
| **PTW** | Permit to Work |
| **PUE** | Power Usage Effectiveness |
| **Punch list** | Daftar temuan yang harus diperbaiki |
| **SLD** | Single Line Diagram |
| **SPOF** | Single point of failure |
| **STS** | Static Transfer Switch |
| **Tier I sampai IV** | Klasifikasi ketahanan data center (Uptime Institute) |
| **TR** | Ton refrigerasi, sekitar 3,517 kW |
| **UPS** | Penyedia daya tanpa putus |
| **VFD** | Pengatur kecepatan motor |

---

## Daftar Pertanyaan untuk Hari Pertama

1. Jabatan resmi saya dan siapa commissioning engineer yang mengawasi?
2. Saat ini fase L berapa dan sistem apa yang diuji?
3. Estimasi durasi proyek dan peluang pindah ke tim operasi?
4. Jam kerja, lembur, dan shift malam saat uji besar?
5. Dokumen apa yang boleh saya pelajari (SLD, P&ID, test procedure)?
6. Batas wewenang saya: apa yang boleh dan tidak boleh saya operasikan?
7. Apakah ada pelatihan atau sertifikasi yang dibiayai?

---

*Selamat belajar. Terus catat, terus bertanya, dan utamakan keselamatan di setiap langkah.*
