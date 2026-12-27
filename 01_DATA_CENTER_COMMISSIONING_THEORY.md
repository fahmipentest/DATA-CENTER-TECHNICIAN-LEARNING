01_DATA_CENTER_COMMISSIONING_THEORY.md
DATA CENTER COMMISSIONING
Main Theory & Learning Curriculum
Commissioning Cx1–Cx5 | Mechanical, Electrical, Plumbing & Integrated Systems
Document Type: Learning Module & Technical Knowledge Base
Target Role: Commissioning Technician / Commissioning Engineer
Learning Level: Beginner to Intermediate
Scope: Data Center Infrastructure Commissioning
Discipline: Mechanical, Electrical, Plumbing, Controls & Integrated Systems
DOCUMENT OVERVIEW
1. Tujuan Pembelajaran
Dokumen ini dirancang untuk membangun pemahaman menyeluruh mengenai proses Commissioning pada fasilitas Data Center.

Setelah menyelesaikan seluruh modul, peserta diharapkan mampu:
1. Memahami konsep dan tujuan Commissioning.
2. Memahami lifecycle Commissioning dari tahap perencanaan hingga handover.
3. Memahami hubungan antara Owner, Consultant, Contractor, Vendor, Commissioning Authority, dan Commissioning Technician.
4. Memahami sistem Mechanical, Electrical, dan Plumbing pada Data Center.
5. Memahami fungsi setiap equipment dan hubungannya dengan sistem lain.
6. Memahami filosofi dan tujuan Cx1, Cx2, Cx3, Cx4, dan Cx5.
7. Memahami dokumen yang digunakan dalam proses Commissioning.
8. Memahami konsep inspection, testing, verification, validation, dan acceptance.
9. Memahami hubungan antara Commissioning dan Operational Readiness.
10. Memahami bagaimana Commissioning memastikan fasilitas siap beroperasi sesuai persyaratan proyek.
2. Ruang Lingkup Dokumen
Dokumen ini membahas:
Area	Ruang Lingkup
Commissioning Fundamentals	Konsep, tujuan, prinsip, dan lifecycle
Commissioning Management	Organisasi, tanggung jawab, dan koordinasi
Project Requirements	OPR, BOD, spesifikasi, dan design intent
Commissioning Documents	Cx Plan, ITP, checklist, test procedure, report
Electrical	Arsitektur dan fungsi sistem kelistrikan
Mechanical	Arsitektur dan fungsi sistem pendinginan
Plumbing	Sistem air, drainase, dan distribusi fluida
Controls	BMS, EPMS, monitoring, alarm, dan interlock
Cx1–Cx5	Filosofi, tujuan, dan hasil setiap tahapan
Integrated Commissioning	Hubungan antar-disiplin
Handover	Dokumentasi, acceptance, dan operational readiness
Batasan: Dokumen ini tidak menggantikan dokumen proyek, standar keselamatan, approved method statement, OEM manual, atau prosedur pengujian resmi.
PETA 20 MODUL PEMBELAJARAN
No.	Modul	Fokus Pembelajaran
01	Commissioning Fundamentals	Memahami dasar Commissioning
02	Commissioning Lifecycle	Memahami tahapan Commissioning
03	Commissioning Organization & Responsibility	Memahami pihak yang terlibat
04	Owner Requirements & Design Intent	Memahami kebutuhan Owner dan desain
05	Commissioning Planning	Memahami perencanaan Commissioning
06	Commissioning Documents & Document Control	Memahami dokumen proyek
07	Inspection, Testing & Verification Concepts	Memahami filosofi pemeriksaan dan pengujian
08	MEP Systems Overview	Memahami hubungan sistem MEP
09	Electrical System Architecture	Memahami infrastruktur kelistrikan
10	Mechanical System Architecture	Memahami infrastruktur pendinginan
11	Plumbing & Water System Architecture	Memahami sistem air dan drainase
12	Controls, BMS, EPMS & System Interfaces	Memahami sistem kontrol dan monitoring
13	Cx1 Theory — Factory Verification	Memahami filosofi Cx1
14	Cx2 Theory — Installation Verification	Memahami filosofi Cx2
15	Cx3 Theory — Pre-Commissioning & Startup	Memahami filosofi Cx3
16	Cx4 Theory — Functional Performance Testing	Memahami filosofi Cx4
17	Cx5 Theory — Integrated Systems Testing	Memahami filosofi Cx5
18	Integrated MEP Commissioning	Memahami integrasi seluruh sistem
19	Deficiency, Troubleshooting & Retesting	Memahami pengelolaan masalah
20	Reporting, Handover & Operational Readiness	Memahami pelaporan dan serah terima
MODUL 01 — COMMISSIONING FUNDAMENTALS
1.1 Apa Itu Commissioning?
Commissioning atau Cx adalah proses terencana, sistematis, dan terdokumentasi untuk memastikan bahwa fasilitas, sistem, dan equipment:
- Dirancang sesuai kebutuhan Owner.
- Dipasang sesuai dokumen desain dan spesifikasi.
- Diperiksa dan diuji sesuai persyaratan.
- Beroperasi sesuai fungsi dan performa yang diharapkan.
- Terintegrasi dengan sistem lain.
- Siap diserahkan kepada tim operasional.
Dalam konteks Data Center, Commissioning bukan sekadar menyalakan equipment dan memastikan mesin berjalan.

Commissioning harus membuktikan bahwa seluruh sistem dapat menjalankan fungsi yang dirancang, termasuk ketika terjadi kondisi abnormal atau kegagalan tertentu yang menjadi bagian dari skenario pengujian.
Contoh sederhana
Bayangkan sebuah Data Center memiliki:
- Transformer.
- Generator.
- UPS.
- Battery Bank.
- Cooling System.
- CRAH.
- Chiller.
- Fire Protection.
- BMS.
- EPMS.
Semua equipment tersebut harus bekerja sesuai desain.

Misalnya, ketika sumber listrik utama mengalami gangguan, sistem kelistrikan harus merespons sesuai filosofi desain dan sequence of operation.

Pada saat bersamaan, sistem pendinginan harus tetap mempertahankan kondisi lingkungan sesuai kebutuhan fasilitas.

Commissioning bertujuan memastikan respons tersebut dapat dibuktikan melalui pengujian dan dokumentasi.
1.2 Mengapa Commissioning Penting?
Data Center memiliki karakteristik yang berbeda dari gedung perkantoran biasa.

Data Center harus menyediakan layanan IT secara terus-menerus dan memiliki toleransi yang sangat rendah terhadap gangguan.

Beberapa risiko yang dapat terjadi:
Risiko	Dampak
Power Failure	Server kehilangan suplai listrik
UPS Failure	Gangguan pada kontinuitas suplai listrik
Generator Failure	Backup power tidak tersedia sesuai kebutuhan
Cooling Failure	Temperatur equipment IT meningkat
Pump Failure	Distribusi fluida pendingin terganggu
Control System Failure	Monitoring dan kontrol tidak berjalan sebagaimana mestinya
Fire Protection Failure	Sistem proteksi kebakaran tidak bekerja sesuai desain
Commissioning membantu mengidentifikasi ketidaksesuaian sebelum fasilitas diserahkan untuk dioperasikan.
1.3 Perbedaan Installation, Testing, dan Commissioning
Ketiga istilah ini saling berhubungan, tetapi tidak memiliki arti yang sama.
Aktivitas	Pengertian	Contoh
Installation	Memasang equipment	Memasang UPS di ruang listrik
Inspection	Memeriksa kondisi pemasangan	Memastikan posisi dan identitas equipment
Testing	Menguji parameter atau fungsi	Menguji fungsi alarm
Verification	Membuktikan kesesuaian terhadap persyaratan	Membandingkan hasil dengan acceptance criteria
Commissioning	Proses menyeluruh untuk membuktikan kesiapan fasilitas	Memastikan sistem bekerja sesuai design intent
Kesimpulan: Installation merupakan bagian dari pembangunan fasilitas, sedangkan Commissioning merupakan proses verifikasi dan pembuktian bahwa hasil pembangunan memenuhi persyaratan proyek.
1.4 Commissioning vs Quality Assurance dan Quality Control
Commissioning sering berhubungan dengan QA/QC, tetapi keduanya mempunyai fokus yang berbeda.
Aspek	QA	QC	Commissioning
Fokus	Sistem pencegahan mutu	Pemeriksaan kualitas pekerjaan	Pembuktian fungsi dan performa
Tujuan	Memastikan proses berjalan benar	Memastikan hasil pekerjaan sesuai	Memastikan sistem siap beroperasi
Aktivitas	Audit proses, prosedur	Inspection, material check	Testing, verification, functional test
Hasil	Quality assurance record	Inspection report	Commissioning report
Ketiganya saling melengkapi.

Contoh:
- QC memastikan instalasi kabel sesuai spesifikasi.
- QA memastikan pekerjaan mengikuti sistem mutu proyek.
- Commissioning memastikan sistem kelistrikan yang telah dipasang dapat berfungsi sesuai kebutuhan desain.
1.5 Istilah Penting
Istilah	Penjelasan
Cx	Commissioning
CxA	Commissioning Authority
CxP	Commissioning Provider
Owner	Pemilik fasilitas
OEM	Original Equipment Manufacturer
MEP	Mechanical, Electrical, Plumbing
OPR	Owner's Project Requirements
BOD	Basis of Design
FAT	Factory Acceptance Test
SAT	Site Acceptance Test
FPT	Functional Performance Test
IST	Integrated Systems Test
ITP	Inspection and Test Plan
SOP	Standard Operating Procedure
MOP	Method of Procedure
EOP	Emergency Operating Procedure
O&M	Operations and Maintenance
1.6 Latihan Modul 01
1. Apa yang dimaksud dengan Commissioning?
2. Mengapa Data Center membutuhkan Commissioning?
3. Apa perbedaan Installation dan Commissioning?
4. Apa perbedaan QA, QC, dan Commissioning?
5. Mengapa Commissioning tidak cukup hanya memastikan equipment menyala?
MODUL 02 — COMMISSIONING LIFECYCLE
2.1 Apa Itu Commissioning Lifecycle?
Commissioning Lifecycle adalah rangkaian tahapan yang dilalui sejak kebutuhan fasilitas ditentukan hingga fasilitas siap diserahkan dan dioperasikan.

Commissioning idealnya dimulai sejak tahap awal proyek, bukan baru dilakukan ketika pembangunan selesai.

Alasannya, kesalahan desain atau ketidaksesuaian spesifikasi akan lebih sulit dan mahal diperbaiki apabila baru ditemukan ketika equipment sudah terpasang.
2.2 Gambaran Umum Lifecycle
#chatgpt-mermaid-_r_1oi_{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;fill:rgb(13, 13, 13);}@keyframes edge-animation-frame{from{stroke-dashoffset:0;}}@keyframes dash{to{stroke-dashoffset:0;}}#chatgpt-mermaid-_r_1oi_ .edge-animation-slow{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 50s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-_r_1oi_ .edge-animation-fast{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 20s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-_r_1oi_ .error-icon{fill:rgb(243, 243, 243);}#chatgpt-mermaid-_r_1oi_ .error-text{fill:rgb(13, 13, 13);stroke:rgb(13, 13, 13);}#chatgpt-mermaid-_r_1oi_ .edge-thickness-normal{stroke-width:1px;}#chatgpt-mermaid-_r_1oi_ .edge-thickness-thick{stroke-width:3.5px;}#chatgpt-mermaid-_r_1oi_ .edge-pattern-solid{stroke-dasharray:0;}#chatgpt-mermaid-_r_1oi_ .edge-thickness-invisible{stroke-width:0;fill:none;}#chatgpt-mermaid-_r_1oi_ .edge-pattern-dashed{stroke-dasharray:3;}#chatgpt-mermaid-_r_1oi_ .edge-pattern-dotted{stroke-dasharray:2;}#chatgpt-mermaid-_r_1oi_ .marker{fill:rgb(143, 143, 143);stroke:rgb(143, 143, 143);}#chatgpt-mermaid-_r_1oi_ .marker.cross{stroke:rgb(143, 143, 143);}#chatgpt-mermaid-_r_1oi_ svg{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;}#chatgpt-mermaid-_r_1oi_ p{margin:0;}#chatgpt-mermaid-_r_1oi_ .label{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";color:rgb(13, 13, 13);}#chatgpt-mermaid-_r_1oi_ .cluster-label text{fill:rgb(13, 13, 13);}#chatgpt-mermaid-_r_1oi_ .cluster-label span{color:rgb(13, 13, 13);}#chatgpt-mermaid-_r_1oi_ .cluster-label span p{background-color:transparent;}#chatgpt-mermaid-_r_1oi_ .label text,#chatgpt-mermaid-_r_1oi_ span{fill:rgb(13, 13, 13);color:rgb(13, 13, 13);}#chatgpt-mermaid-_r_1oi_ .node rect,#chatgpt-mermaid-_r_1oi_ .node circle,#chatgpt-mermaid-_r_1oi_ .node ellipse,#chatgpt-mermaid-_r_1oi_ .node polygon,#chatgpt-mermaid-_r_1oi_ .node path{fill:rgb(251, 245, 223);stroke:rgb(248, 212, 93);stroke-width:1px;}#chatgpt-mermaid-_r_1oi_ .rough-node .label text,#chatgpt-mermaid-_r_1oi_ .node .label text,#chatgpt-mermaid-_r_1oi_ .image-shape .label,#chatgpt-mermaid-_r_1oi_ .icon-shape .label{text-anchor:middle;}#chatgpt-mermaid-_r_1oi_ .node .katex path{fill:#000;stroke:#000;stroke-width:1px;}#chatgpt-mermaid-_r_1oi_ .rough-node .label,#chatgpt-mermaid-_r_1oi_ .node .label,#chatgpt-mermaid-_r_1oi_ .image-shape .label,#chatgpt-mermaid-_r_1oi_ .icon-shape .label{text-align:center;}#chatgpt-mermaid-_r_1oi_ .node.clickable{cursor:pointer;}#chatgpt-mermaid-_r_1oi_ .root .anchor path{fill:rgb(143, 143, 143)!important;stroke-width:0;stroke:rgb(143, 143, 143);}#chatgpt-mermaid-_r_1oi_ .arrowheadPath{fill:rgb(143, 143, 143);}#chatgpt-mermaid-_r_1oi_ .edgePath .path{stroke:rgb(143, 143, 143);stroke-width:1px;}#chatgpt-mermaid-_r_1oi_ .flowchart-link{stroke:rgb(143, 143, 143);fill:none;}#chatgpt-mermaid-_r_1oi_ .edgeLabel{background-color:rgb(252, 252, 252);text-align:center;}#chatgpt-mermaid-_r_1oi_ .edgeLabel p{background-color:rgb(252, 252, 252);}#chatgpt-mermaid-_r_1oi_ .edgeLabel rect{opacity:0.5;background-color:rgb(252, 252, 252);fill:rgb(252, 252, 252);}#chatgpt-mermaid-_r_1oi_ .labelBkg{background-color:rgba(252, 252, 252, 0.5);}#chatgpt-mermaid-_r_1oi_ .cluster rect{fill:rgb(243, 243, 243);stroke:rgba(0, 0, 0, 0.1);stroke-width:1px;}#chatgpt-mermaid-_r_1oi_ .cluster text{fill:rgb(13, 13, 13);}#chatgpt-mermaid-_r_1oi_ .cluster span{color:rgb(13, 13, 13);}#chatgpt-mermaid-_r_1oi_ div.mermaidTooltip{position:absolute;text-align:center;max-width:200px;padding:2px;font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:12px;background:rgb(243, 243, 243);border:1px solid rgba(0, 0, 0, 0.1);border-radius:2px;pointer-events:none;z-index:100;}#chatgpt-mermaid-_r_1oi_ .flowchartTitleText{text-anchor:middle;font-size:18px;fill:rgb(13, 13, 13);}#chatgpt-mermaid-_r_1oi_ rect.text{fill:none;stroke-width:0;}#chatgpt-mermaid-_r_1oi_ .icon-shape,#chatgpt-mermaid-_r_1oi_ .image-shape{background-color:rgb(252, 252, 252);text-align:center;}#chatgpt-mermaid-_r_1oi_ .icon-shape p,#chatgpt-mermaid-_r_1oi_ .image-shape p{background-color:rgb(252, 252, 252);padding:2px;}#chatgpt-mermaid-_r_1oi_ .icon-shape .label rect,#chatgpt-mermaid-_r_1oi_ .image-shape .label rect{opacity:0.5;background-color:rgb(252, 252, 252);fill:rgb(252, 252, 252);}#chatgpt-mermaid-_r_1oi_ .label-icon{display:inline-block;height:1em;overflow:visible;vertical-align:-0.125em;}#chatgpt-mermaid-_r_1oi_ .node .label-icon path{fill:currentColor;stroke:revert;stroke-width:revert;}#chatgpt-mermaid-_r_1oi_ .node .neo-node{stroke:rgb(248, 212, 93);}#chatgpt-mermaid-_r_1oi_ [data-look="neo"].node rect,#chatgpt-mermaid-_r_1oi_ [data-look="neo"].cluster rect,#chatgpt-mermaid-_r_1oi_ [data-look="neo"].node polygon{stroke:url(#chatgpt-mermaid-_r_1oi_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_1oi_ [data-look="neo"].swimlane.cluster rect{filter:none;}#chatgpt-mermaid-_r_1oi_ [data-look="neo"].node path{stroke:url(#chatgpt-mermaid-_r_1oi_-gradient);stroke-width:1px;}#chatgpt-mermaid-_r_1oi_ [data-look="neo"].node .outer-path{filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_1oi_ [data-look="neo"].node .neo-line path{stroke:rgb(248, 212, 93);filter:none;}#chatgpt-mermaid-_r_1oi_ [data-look="neo"].node circle{stroke:url(#chatgpt-mermaid-_r_1oi_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_1oi_ [data-look="neo"].node circle .state-start{fill:#000000;}#chatgpt-mermaid-_r_1oi_ [data-look="neo"].icon-shape .icon{fill:url(#chatgpt-mermaid-_r_1oi_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_1oi_ [data-look="neo"].icon-shape .icon-neo path{stroke:url(#chatgpt-mermaid-_r_1oi_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_1oi_ .node text{font-size:14px;font-weight:600;letter-spacing:normal;fill:rgb(110, 84, 0);}#chatgpt-mermaid-_r_1oi_ .edgeLabels text{font-size:13px;font-weight:600;letter-spacing:-0.08px;fill:rgb(110, 84, 0);}#chatgpt-mermaid-_r_1oi_ .node tspan[font-weight="normal"],#chatgpt-mermaid-_r_1oi_ .edgeLabels tspan[font-weight="normal"]{font-weight:600;}#chatgpt-mermaid-_r_1oi_ .edgeLabel .label rect{opacity:1;rx:13px;ry:13px;fill:rgb(255, 251, 237);stroke:rgb(229, 221, 195);stroke-width:1px;}#chatgpt-mermaid-_r_1oi_ .node rect,#chatgpt-mermaid-_r_1oi_ .node circle,#chatgpt-mermaid-_r_1oi_ .node ellipse,#chatgpt-mermaid-_r_1oi_ .node polygon,#chatgpt-mermaid-_r_1oi_ .node path{fill:rgb(255, 246, 217);stroke:rgba(0, 0, 0, 0.1);stroke-width:1px;}#chatgpt-mermaid-_r_1oi_ .node rect{rx:16px;ry:16px;}#chatgpt-mermaid-_r_1oi_ .mermaid-decision .label-container{fill:rgb(255, 251, 237);stroke:rgb(229, 221, 195);stroke-dasharray:2,2;}#chatgpt-mermaid-_r_1oi_ .edgePaths .flowchart-link{stroke:rgb(143, 143, 143);stroke-width:1px;stroke-linecap:round;stroke-linejoin:round;}#chatgpt-mermaid-_r_1oi_ .marker{fill:rgb(143, 143, 143);stroke:rgb(143, 143, 143);}#chatgpt-mermaid-_r_1oi_ :root{--mermaid-font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";}Project RequirementsDesign DevelopmentCommissioning PlanningProcurementFactory VerificationDelivery & InstallationInstallation VerificationPre-CommissioningStartupFunctional Performance TestingIntegrated Systems TestingDeficiency ResolutionFinal DocumentationHandoverOperational Readiness




Diagram tersebut merupakan gambaran umum. Urutan dan kemungkinan aktivitas paralel bergantung pada strategi proyek.
2.3 Tahapan Lifecycle
Tahap	Tujuan
Design	Menentukan kebutuhan dan rancangan sistem
Planning	Menentukan strategi Commissioning
Procurement	Memastikan equipment sesuai persyaratan
Factory Verification	Memeriksa equipment sebelum pengiriman
Installation	Melaksanakan pemasangan
Installation Verification	Memastikan instalasi sesuai persyaratan
Pre-Commissioning	Memastikan prasyarat sebelum startup terpenuhi
Startup	Menjalankan equipment sesuai prosedur
FPT	Membuktikan fungsi dan performa
IST	Membuktikan integrasi antar-sistem
Handover	Menyerahkan fasilitas kepada tim operasional
2.4 Mengapa Commissioning Dimulai Sejak Tahap Design?
Contoh:

Owner membutuhkan Data Center dengan desain redundant power system.

Namun, apabila desain tidak menjelaskan bagaimana sistem harus merespons ketika salah satu jalur listrik mengalami kegagalan, maka proses Commissioning dapat mengalami kesulitan dalam menentukan expected result.

Oleh karena itu, kebutuhan Owner dan design intent harus jelas sejak awal.
2.5 Hubungan Lifecycle dengan Cx1–Cx5
Dalam kurikulum ini digunakan pemetaan pembelajaran berikut:
Level	Nama	Fokus
Cx1	Factory Acceptance Test	Verifikasi equipment di pabrik
Cx2	Installation Verification	Verifikasi instalasi di lokasi
Cx3	Pre-Commissioning & Startup	Kesiapan dan startup equipment
Cx4	Functional Performance Test	Fungsi dan performa sistem
Cx5	Integrated Systems Test	Integrasi antar-sistem
Catatan: Pembagian Cx1–Cx5 bukan nomenklatur universal. Setiap proyek dapat memiliki definisi dan pembagian aktivitas yang berbeda. Commissioning Plan dan dokumen kontrak proyek menjadi acuan utama.
2.6 Latihan Modul 02
1. Mengapa Commissioning sebaiknya dimulai sejak tahap desain?
2. Apa hubungan Procurement dengan Commissioning?
3. Mengapa FAT dilakukan sebelum equipment dikirim?
4. Apa perbedaan FPT dan IST?
5. Mengapa handover merupakan bagian dari lifecycle Commissioning?
MODUL 03 — COMMISSIONING ORGANIZATION & RESPONSIBILITY
3.1 Pihak yang Terlibat
Commissioning merupakan pekerjaan kolaboratif. Tidak ada satu pihak yang bekerja sendiri.

Pihak-pihak yang biasanya terlibat:
1. Owner.
2. Owner's Representative.
3. Consultant.
4. Design Engineer.
5. Main Contractor.
6. MEP Contractor.
7. Specialist Contractor.
8. OEM/Vendor.
9. QA/QC Team.
10. Commissioning Authority.
11. Commissioning Engineer.
12. Commissioning Technician.
13. Facility Management / Operations Team.
3.2 Struktur Organisasi Sederhana
#chatgpt-mermaid-_r_1op_{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;fill:rgb(13, 13, 13);}@keyframes edge-animation-frame{from{stroke-dashoffset:0;}}@keyframes dash{to{stroke-dashoffset:0;}}#chatgpt-mermaid-_r_1op_ .edge-animation-slow{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 50s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-_r_1op_ .edge-animation-fast{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 20s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-_r_1op_ .error-icon{fill:rgb(243, 243, 243);}#chatgpt-mermaid-_r_1op_ .error-text{fill:rgb(13, 13, 13);stroke:rgb(13, 13, 13);}#chatgpt-mermaid-_r_1op_ .edge-thickness-normal{stroke-width:1px;}#chatgpt-mermaid-_r_1op_ .edge-thickness-thick{stroke-width:3.5px;}#chatgpt-mermaid-_r_1op_ .edge-pattern-solid{stroke-dasharray:0;}#chatgpt-mermaid-_r_1op_ .edge-thickness-invisible{stroke-width:0;fill:none;}#chatgpt-mermaid-_r_1op_ .edge-pattern-dashed{stroke-dasharray:3;}#chatgpt-mermaid-_r_1op_ .edge-pattern-dotted{stroke-dasharray:2;}#chatgpt-mermaid-_r_1op_ .marker{fill:rgb(143, 143, 143);stroke:rgb(143, 143, 143);}#chatgpt-mermaid-_r_1op_ .marker.cross{stroke:rgb(143, 143, 143);}#chatgpt-mermaid-_r_1op_ svg{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;}#chatgpt-mermaid-_r_1op_ p{margin:0;}#chatgpt-mermaid-_r_1op_ .label{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";color:rgb(13, 13, 13);}#chatgpt-mermaid-_r_1op_ .cluster-label text{fill:rgb(13, 13, 13);}#chatgpt-mermaid-_r_1op_ .cluster-label span{color:rgb(13, 13, 13);}#chatgpt-mermaid-_r_1op_ .cluster-label span p{background-color:transparent;}#chatgpt-mermaid-_r_1op_ .label text,#chatgpt-mermaid-_r_1op_ span{fill:rgb(13, 13, 13);color:rgb(13, 13, 13);}#chatgpt-mermaid-_r_1op_ .node rect,#chatgpt-mermaid-_r_1op_ .node circle,#chatgpt-mermaid-_r_1op_ .node ellipse,#chatgpt-mermaid-_r_1op_ .node polygon,#chatgpt-mermaid-_r_1op_ .node path{fill:rgb(251, 245, 223);stroke:rgb(248, 212, 93);stroke-width:1px;}#chatgpt-mermaid-_r_1op_ .rough-node .label text,#chatgpt-mermaid-_r_1op_ .node .label text,#chatgpt-mermaid-_r_1op_ .image-shape .label,#chatgpt-mermaid-_r_1op_ .icon-shape .label{text-anchor:middle;}#chatgpt-mermaid-_r_1op_ .node .katex path{fill:#000;stroke:#000;stroke-width:1px;}#chatgpt-mermaid-_r_1op_ .rough-node .label,#chatgpt-mermaid-_r_1op_ .node .label,#chatgpt-mermaid-_r_1op_ .image-shape .label,#chatgpt-mermaid-_r_1op_ .icon-shape .label{text-align:center;}#chatgpt-mermaid-_r_1op_ .node.clickable{cursor:pointer;}#chatgpt-mermaid-_r_1op_ .root .anchor path{fill:rgb(143, 143, 143)!important;stroke-width:0;stroke:rgb(143, 143, 143);}#chatgpt-mermaid-_r_1op_ .arrowheadPath{fill:rgb(143, 143, 143);}#chatgpt-mermaid-_r_1op_ .edgePath .path{stroke:rgb(143, 143, 143);stroke-width:1px;}#chatgpt-mermaid-_r_1op_ .flowchart-link{stroke:rgb(143, 143, 143);fill:none;}#chatgpt-mermaid-_r_1op_ .edgeLabel{background-color:rgb(252, 252, 252);text-align:center;}#chatgpt-mermaid-_r_1op_ .edgeLabel p{background-color:rgb(252, 252, 252);}#chatgpt-mermaid-_r_1op_ .edgeLabel rect{opacity:0.5;background-color:rgb(252, 252, 252);fill:rgb(252, 252, 252);}#chatgpt-mermaid-_r_1op_ .labelBkg{background-color:rgba(252, 252, 252, 0.5);}#chatgpt-mermaid-_r_1op_ .cluster rect{fill:rgb(243, 243, 243);stroke:rgba(0, 0, 0, 0.1);stroke-width:1px;}#chatgpt-mermaid-_r_1op_ .cluster text{fill:rgb(13, 13, 13);}#chatgpt-mermaid-_r_1op_ .cluster span{color:rgb(13, 13, 13);}#chatgpt-mermaid-_r_1op_ div.mermaidTooltip{position:absolute;text-align:center;max-width:200px;padding:2px;font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:12px;background:rgb(243, 243, 243);border:1px solid rgba(0, 0, 0, 0.1);border-radius:2px;pointer-events:none;z-index:100;}#chatgpt-mermaid-_r_1op_ .flowchartTitleText{text-anchor:middle;font-size:18px;fill:rgb(13, 13, 13);}#chatgpt-mermaid-_r_1op_ rect.text{fill:none;stroke-width:0;}#chatgpt-mermaid-_r_1op_ .icon-shape,#chatgpt-mermaid-_r_1op_ .image-shape{background-color:rgb(252, 252, 252);text-align:center;}#chatgpt-mermaid-_r_1op_ .icon-shape p,#chatgpt-mermaid-_r_1op_ .image-shape p{background-color:rgb(252, 252, 252);padding:2px;}#chatgpt-mermaid-_r_1op_ .icon-shape .label rect,#chatgpt-mermaid-_r_1op_ .image-shape .label rect{opacity:0.5;background-color:rgb(252, 252, 252);fill:rgb(252, 252, 252);}#chatgpt-mermaid-_r_1op_ .label-icon{display:inline-block;height:1em;overflow:visible;vertical-align:-0.125em;}#chatgpt-mermaid-_r_1op_ .node .label-icon path{fill:currentColor;stroke:revert;stroke-width:revert;}#chatgpt-mermaid-_r_1op_ .node .neo-node{stroke:rgb(248, 212, 93);}#chatgpt-mermaid-_r_1op_ [data-look="neo"].node rect,#chatgpt-mermaid-_r_1op_ [data-look="neo"].cluster rect,#chatgpt-mermaid-_r_1op_ [data-look="neo"].node polygon{stroke:url(#chatgpt-mermaid-_r_1op_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_1op_ [data-look="neo"].swimlane.cluster rect{filter:none;}#chatgpt-mermaid-_r_1op_ [data-look="neo"].node path{stroke:url(#chatgpt-mermaid-_r_1op_-gradient);stroke-width:1px;}#chatgpt-mermaid-_r_1op_ [data-look="neo"].node .outer-path{filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_1op_ [data-look="neo"].node .neo-line path{stroke:rgb(248, 212, 93);filter:none;}#chatgpt-mermaid-_r_1op_ [data-look="neo"].node circle{stroke:url(#chatgpt-mermaid-_r_1op_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_1op_ [data-look="neo"].node circle .state-start{fill:#000000;}#chatgpt-mermaid-_r_1op_ [data-look="neo"].icon-shape .icon{fill:url(#chatgpt-mermaid-_r_1op_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_1op_ [data-look="neo"].icon-shape .icon-neo path{stroke:url(#chatgpt-mermaid-_r_1op_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_1op_ .node text{font-size:14px;font-weight:600;letter-spacing:normal;fill:rgb(110, 84, 0);}#chatgpt-mermaid-_r_1op_ .edgeLabels text{font-size:13px;font-weight:600;letter-spacing:-0.08px;fill:rgb(110, 84, 0);}#chatgpt-mermaid-_r_1op_ .node tspan[font-weight="normal"],#chatgpt-mermaid-_r_1op_ .edgeLabels tspan[font-weight="normal"]{font-weight:600;}#chatgpt-mermaid-_r_1op_ .edgeLabel .label rect{opacity:1;rx:13px;ry:13px;fill:rgb(255, 251, 237);stroke:rgb(229, 221, 195);stroke-width:1px;}#chatgpt-mermaid-_r_1op_ .node rect,#chatgpt-mermaid-_r_1op_ .node circle,#chatgpt-mermaid-_r_1op_ .node ellipse,#chatgpt-mermaid-_r_1op_ .node polygon,#chatgpt-mermaid-_r_1op_ .node path{fill:rgb(255, 246, 217);stroke:rgba(0, 0, 0, 0.1);stroke-width:1px;}#chatgpt-mermaid-_r_1op_ .node rect{rx:16px;ry:16px;}#chatgpt-mermaid-_r_1op_ .mermaid-decision .label-container{fill:rgb(255, 251, 237);stroke:rgb(229, 221, 195);stroke-dasharray:2,2;}#chatgpt-mermaid-_r_1op_ .edgePaths .flowchart-link{stroke:rgb(143, 143, 143);stroke-width:1px;stroke-linecap:round;stroke-linejoin:round;}#chatgpt-mermaid-_r_1op_ .marker{fill:rgb(143, 143, 143);stroke:rgb(143, 143, 143);}#chatgpt-mermaid-_r_1op_ :root{--mermaid-font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";}OwnerOwner RepresentativeCommissioning AuthorityMain ContractorMEP ContractorSpecialist ContractorOEM / VendorCommissioning EngineerCommissioning TechnicianOperations Team




Struktur aktual bergantung pada kontrak dan organisasi proyek.
3.3 Tanggung Jawab Setiap Pihak
A. Owner
Owner merupakan pihak yang memiliki fasilitas.

Tanggung jawab umumnya:
- Menentukan kebutuhan fasilitas.
- Menetapkan target performa.
- Menyetujui persyaratan proyek.
- Menentukan kebutuhan operasional.
- Menerima hasil akhir proyek sesuai kontrak.
B. Consultant / Design Engineer
Bertanggung jawab terhadap aspek desain.

Contohnya:
- Membuat desain kelistrikan.
- Membuat desain HVAC.
- Membuat P&ID.
- Menentukan kapasitas sistem.
- Menentukan design criteria.
- Menjelaskan design intent.
C. Contractor
Bertanggung jawab melaksanakan pekerjaan konstruksi dan instalasi sesuai kontrak.

Contohnya:
- Instalasi transformer.
- Instalasi UPS.
- Instalasi chiller.
- Instalasi piping.
- Instalasi ducting.
- Instalasi cable tray.
D. OEM / Vendor
OEM merupakan produsen equipment.

Tanggung jawabnya dapat meliputi:
- Memberikan manual.
- Memberikan datasheet.
- Memberikan rekomendasi instalasi.
- Memberikan dukungan teknis.
- Melaksanakan atau mendukung FAT.
- Mendukung startup dan troubleshooting.
E. Commissioning Authority
CxA bertanggung jawab mengelola atau mengawasi proses Commissioning sesuai mandat proyek.

Tanggung jawab dapat meliputi:
- Review Commissioning Plan.
- Memastikan aktivitas Commissioning terkoordinasi.
- Meninjau hasil pengujian.
- Memastikan evidence terdokumentasi.
- Mengelola deficiency.
- Mengawasi proses retest.
- Menyusun atau meninjau laporan Commissioning.
F. Commissioning Engineer
Commissioning Engineer bertanggung jawab terhadap aspek teknis dan koordinasi pengujian.

Contohnya:
- Memahami test procedure.
- Menyiapkan test script.
- Mengkoordinasikan aktivitas pengujian.
- Menganalisis hasil pengujian.
- Mengevaluasi temuan.
- Menyusun laporan teknis.
G. Commissioning Technician
Commissioning Technician merupakan personel yang mendukung pelaksanaan aktivitas teknis di lapangan sesuai kompetensi dan kewenangannya.

Tanggung jawab dapat meliputi:
- Memahami equipment.
- Memahami gambar dan dokumen.
- Membantu pemeriksaan lapangan.
- Mengikuti approved test procedure.
- Menggunakan alat ukur sesuai kompetensi.
- Mencatat hasil pengukuran.
- Mengumpulkan evidence.
- Melaporkan ketidaksesuaian.
- Membantu proses retest.
Penting: Commissioning Technician tidak otomatis memiliki kewenangan untuk melakukan switching, energization, perubahan protection setting, atau startup berisiko tinggi. Aktivitas tersebut harus dilakukan oleh personel yang berwenang berdasarkan prosedur dan kontrol keselamatan proyek.
3.4 Latihan Modul 03
1. Apa perbedaan tugas Contractor dan Commissioning Authority?
2. Apa peran OEM dalam Commissioning?
3. Apa tanggung jawab Commissioning Technician?
4. Mengapa Commissioning membutuhkan koordinasi lintas-disiplin?
5. Siapa yang berwenang menyetujui hasil pengujian?
MODUL 04 — OWNER REQUIREMENTS & DESIGN INTENT
4.1 Owner's Project Requirements (OPR)
OPR adalah dokumen yang menjelaskan kebutuhan, tujuan, dan ekspektasi Owner terhadap fasilitas.

OPR menjadi dasar bagi tim desain untuk mengembangkan sistem yang sesuai kebutuhan.

Contoh kebutuhan Owner:
- Data Center harus memiliki kapasitas IT tertentu.
- Fasilitas harus memiliki sistem backup power.
- Sistem pendinginan harus menjaga kondisi lingkungan sesuai kebutuhan equipment IT.
- Sistem monitoring harus mampu memberikan informasi kondisi fasilitas.
- Fasilitas harus memenuhi target availability yang ditetapkan.
4.2 Basis of Design (BOD)
BOD merupakan dokumen yang menjelaskan dasar pemikiran dan pendekatan desain untuk memenuhi kebutuhan Owner.

BOD biasanya menjelaskan:
- Design criteria.
- Kapasitas equipment.
- Filosofi redundancy.
- Pemilihan teknologi.
- Asumsi perhitungan.
- Standar desain.
- Konsep operasi sistem.
4.3 Hubungan OPR dan BOD
#chatgpt-mermaid-_r_1p0_{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;fill:rgb(13, 13, 13);}@keyframes edge-animation-frame{from{stroke-dashoffset:0;}}@keyframes dash{to{stroke-dashoffset:0;}}#chatgpt-mermaid-_r_1p0_ .edge-animation-slow{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 50s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-_r_1p0_ .edge-animation-fast{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 20s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-_r_1p0_ .error-icon{fill:rgb(243, 243, 243);}#chatgpt-mermaid-_r_1p0_ .error-text{fill:rgb(13, 13, 13);stroke:rgb(13, 13, 13);}#chatgpt-mermaid-_r_1p0_ .edge-thickness-normal{stroke-width:1px;}#chatgpt-mermaid-_r_1p0_ .edge-thickness-thick{stroke-width:3.5px;}#chatgpt-mermaid-_r_1p0_ .edge-pattern-solid{stroke-dasharray:0;}#chatgpt-mermaid-_r_1p0_ .edge-thickness-invisible{stroke-width:0;fill:none;}#chatgpt-mermaid-_r_1p0_ .edge-pattern-dashed{stroke-dasharray:3;}#chatgpt-mermaid-_r_1p0_ .edge-pattern-dotted{stroke-dasharray:2;}#chatgpt-mermaid-_r_1p0_ .marker{fill:rgb(143, 143, 143);stroke:rgb(143, 143, 143);}#chatgpt-mermaid-_r_1p0_ .marker.cross{stroke:rgb(143, 143, 143);}#chatgpt-mermaid-_r_1p0_ svg{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;}#chatgpt-mermaid-_r_1p0_ p{margin:0;}#chatgpt-mermaid-_r_1p0_ .label{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";color:rgb(13, 13, 13);}#chatgpt-mermaid-_r_1p0_ .cluster-label text{fill:rgb(13, 13, 13);}#chatgpt-mermaid-_r_1p0_ .cluster-label span{color:rgb(13, 13, 13);}#chatgpt-mermaid-_r_1p0_ .cluster-label span p{background-color:transparent;}#chatgpt-mermaid-_r_1p0_ .label text,#chatgpt-mermaid-_r_1p0_ span{fill:rgb(13, 13, 13);color:rgb(13, 13, 13);}#chatgpt-mermaid-_r_1p0_ .node rect,#chatgpt-mermaid-_r_1p0_ .node circle,#chatgpt-mermaid-_r_1p0_ .node ellipse,#chatgpt-mermaid-_r_1p0_ .node polygon,#chatgpt-mermaid-_r_1p0_ .node path{fill:rgb(251, 245, 223);stroke:rgb(248, 212, 93);stroke-width:1px;}#chatgpt-mermaid-_r_1p0_ .rough-node .label text,#chatgpt-mermaid-_r_1p0_ .node .label text,#chatgpt-mermaid-_r_1p0_ .image-shape .label,#chatgpt-mermaid-_r_1p0_ .icon-shape .label{text-anchor:middle;}#chatgpt-mermaid-_r_1p0_ .node .katex path{fill:#000;stroke:#000;stroke-width:1px;}#chatgpt-mermaid-_r_1p0_ .rough-node .label,#chatgpt-mermaid-_r_1p0_ .node .label,#chatgpt-mermaid-_r_1p0_ .image-shape .label,#chatgpt-mermaid-_r_1p0_ .icon-shape .label{text-align:center;}#chatgpt-mermaid-_r_1p0_ .node.clickable{cursor:pointer;}#chatgpt-mermaid-_r_1p0_ .root .anchor path{fill:rgb(143, 143, 143)!important;stroke-width:0;stroke:rgb(143, 143, 143);}#chatgpt-mermaid-_r_1p0_ .arrowheadPath{fill:rgb(143, 143, 143);}#chatgpt-mermaid-_r_1p0_ .edgePath .path{stroke:rgb(143, 143, 143);stroke-width:1px;}#chatgpt-mermaid-_r_1p0_ .flowchart-link{stroke:rgb(143, 143, 143);fill:none;}#chatgpt-mermaid-_r_1p0_ .edgeLabel{background-color:rgb(252, 252, 252);text-align:center;}#chatgpt-mermaid-_r_1p0_ .edgeLabel p{background-color:rgb(252, 252, 252);}#chatgpt-mermaid-_r_1p0_ .edgeLabel rect{opacity:0.5;background-color:rgb(252, 252, 252);fill:rgb(252, 252, 252);}#chatgpt-mermaid-_r_1p0_ .labelBkg{background-color:rgba(252, 252, 252, 0.5);}#chatgpt-mermaid-_r_1p0_ .cluster rect{fill:rgb(243, 243, 243);stroke:rgba(0, 0, 0, 0.1);stroke-width:1px;}#chatgpt-mermaid-_r_1p0_ .cluster text{fill:rgb(13, 13, 13);}#chatgpt-mermaid-_r_1p0_ .cluster span{color:rgb(13, 13, 13);}#chatgpt-mermaid-_r_1p0_ div.mermaidTooltip{position:absolute;text-align:center;max-width:200px;padding:2px;font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:12px;background:rgb(243, 243, 243);border:1px solid rgba(0, 0, 0, 0.1);border-radius:2px;pointer-events:none;z-index:100;}#chatgpt-mermaid-_r_1p0_ .flowchartTitleText{text-anchor:middle;font-size:18px;fill:rgb(13, 13, 13);}#chatgpt-mermaid-_r_1p0_ rect.text{fill:none;stroke-width:0;}#chatgpt-mermaid-_r_1p0_ .icon-shape,#chatgpt-mermaid-_r_1p0_ .image-shape{background-color:rgb(252, 252, 252);text-align:center;}#chatgpt-mermaid-_r_1p0_ .icon-shape p,#chatgpt-mermaid-_r_1p0_ .image-shape p{background-color:rgb(252, 252, 252);padding:2px;}#chatgpt-mermaid-_r_1p0_ .icon-shape .label rect,#chatgpt-mermaid-_r_1p0_ .image-shape .label rect{opacity:0.5;background-color:rgb(252, 252, 252);fill:rgb(252, 252, 252);}#chatgpt-mermaid-_r_1p0_ .label-icon{display:inline-block;height:1em;overflow:visible;vertical-align:-0.125em;}#chatgpt-mermaid-_r_1p0_ .node .label-icon path{fill:currentColor;stroke:revert;stroke-width:revert;}#chatgpt-mermaid-_r_1p0_ .node .neo-node{stroke:rgb(248, 212, 93);}#chatgpt-mermaid-_r_1p0_ [data-look="neo"].node rect,#chatgpt-mermaid-_r_1p0_ [data-look="neo"].cluster rect,#chatgpt-mermaid-_r_1p0_ [data-look="neo"].node polygon{stroke:url(#chatgpt-mermaid-_r_1p0_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_1p0_ [data-look="neo"].swimlane.cluster rect{filter:none;}#chatgpt-mermaid-_r_1p0_ [data-look="neo"].node path{stroke:url(#chatgpt-mermaid-_r_1p0_-gradient);stroke-width:1px;}#chatgpt-mermaid-_r_1p0_ [data-look="neo"].node .outer-path{filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_1p0_ [data-look="neo"].node .neo-line path{stroke:rgb(248, 212, 93);filter:none;}#chatgpt-mermaid-_r_1p0_ [data-look="neo"].node circle{stroke:url(#chatgpt-mermaid-_r_1p0_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_1p0_ [data-look="neo"].node circle .state-start{fill:#000000;}#chatgpt-mermaid-_r_1p0_ [data-look="neo"].icon-shape .icon{fill:url(#chatgpt-mermaid-_r_1p0_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_1p0_ [data-look="neo"].icon-shape .icon-neo path{stroke:url(#chatgpt-mermaid-_r_1p0_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_1p0_ .node text{font-size:14px;font-weight:600;letter-spacing:normal;fill:rgb(110, 84, 0);}#chatgpt-mermaid-_r_1p0_ .edgeLabels text{font-size:13px;font-weight:600;letter-spacing:-0.08px;fill:rgb(110, 84, 0);}#chatgpt-mermaid-_r_1p0_ .node tspan[font-weight="normal"],#chatgpt-mermaid-_r_1p0_ .edgeLabels tspan[font-weight="normal"]{font-weight:600;}#chatgpt-mermaid-_r_1p0_ .edgeLabel .label rect{opacity:1;rx:13px;ry:13px;fill:rgb(255, 251, 237);stroke:rgb(229, 221, 195);stroke-width:1px;}#chatgpt-mermaid-_r_1p0_ .node rect,#chatgpt-mermaid-_r_1p0_ .node circle,#chatgpt-mermaid-_r_1p0_ .node ellipse,#chatgpt-mermaid-_r_1p0_ .node polygon,#chatgpt-mermaid-_r_1p0_ .node path{fill:rgb(255, 246, 217);stroke:rgba(0, 0, 0, 0.1);stroke-width:1px;}#chatgpt-mermaid-_r_1p0_ .node rect{rx:16px;ry:16px;}#chatgpt-mermaid-_r_1p0_ .mermaid-decision .label-container{fill:rgb(255, 251, 237);stroke:rgb(229, 221, 195);stroke-dasharray:2,2;}#chatgpt-mermaid-_r_1p0_ .edgePaths .flowchart-link{stroke:rgb(143, 143, 143);stroke-width:1px;stroke-linecap:round;stroke-linejoin:round;}#chatgpt-mermaid-_r_1p0_ .marker{fill:rgb(143, 143, 143);stroke:rgb(143, 143, 143);}#chatgpt-mermaid-_r_1p0_ :root{--mermaid-font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";}Owner's Project RequirementsBasis of DesignDetailed Engineering DesignConstructionCommissioning VerificationOperational Acceptance




OPR menjawab:

Apa yang dibutuhkan Owner?

BOD menjawab:

Bagaimana kebutuhan tersebut akan dipenuhi melalui desain?
4.4 Design Intent
Design Intent adalah maksud atau tujuan dari rancangan suatu sistem.

Contoh:

Sistem UPS dirancang untuk mempertahankan suplai listrik ke beban kritis ketika sumber listrik utama mengalami gangguan.

Design Intent tidak hanya menjelaskan bahwa UPS harus menyala, tetapi juga bagaimana UPS seharusnya berperilaku dalam kondisi operasi tertentu.

Contoh lain:

Sistem cooling dirancang untuk mempertahankan kondisi lingkungan ruang IT sesuai batas operasional yang telah ditetapkan.
4.5 Mengapa Design Intent Penting bagi Commissioning?
Commissioning tidak dapat menentukan PASS atau FAIL tanpa mengetahui apa yang seharusnya terjadi.

Misalnya:

Ketika terjadi kehilangan sumber listrik utama, sistem dapat memiliki beberapa kemungkinan respons tergantung desain:
- Beban dipertahankan oleh UPS.
- Generator menerima perintah start.
- Sistem transfer mengalihkan sumber.
- Alarm dikirimkan ke monitoring system.
Commissioning harus mengacu pada sequence of operation yang telah disetujui.
4.6 Latihan Modul 04
1. Apa fungsi OPR?
2. Apa fungsi BOD?
3. Apa perbedaan OPR dan BOD?
4. Apa yang dimaksud Design Intent?
5. Mengapa Commissioning harus memahami Design Intent?
MODUL 05 — COMMISSIONING PLANNING
5.1 Apa Itu Commissioning Planning?
Commissioning Planning adalah proses merencanakan seluruh aktivitas Commissioning agar dapat dilakukan secara terstruktur, aman, dan terdokumentasi.

Perencanaan mencakup:
- Scope pekerjaan.
- Equipment yang masuk Commissioning.
- Pembagian tanggung jawab.
- Tahapan pengujian.
- Jadwal.
- Dokumen.
- Resources.
- Safety requirements.
- Acceptance criteria.
- Witness dan approval.
5.2 Commissioning Plan
Commissioning Plan merupakan dokumen utama yang menjelaskan bagaimana Commissioning akan dilaksanakan dalam suatu proyek.

Isi Commissioning Plan dapat mencakup:
Bagian	Penjelasan
Project Overview	Informasi proyek
Cx Scope	Batasan pekerjaan
Cx Organization	Struktur personel
Responsibility Matrix	Pembagian tanggung jawab
Equipment List	Daftar equipment
Cx Schedule	Jadwal Commissioning
Cx Procedures	Referensi prosedur
Testing Strategy	Strategi pengujian
Safety Requirements	Persyaratan keselamatan
Documentation	Kebutuhan evidence
Deficiency Management	Pengelolaan temuan
Handover	Persyaratan serah terima
5.3 Commissioning Schedule
Commissioning Schedule adalah jadwal yang mengatur kapan aktivitas Commissioning dilaksanakan.

Contoh sederhana:
Aktivitas	Target
Document Review	Sebelum instalasi
FAT	Sebelum pengiriman
Installation Verification	Setelah instalasi
Pre-Commissioning	Setelah prasyarat instalasi
Startup	Setelah izin dan kesiapan
FPT	Setelah startup
IST	Setelah sistem terkait siap
Handover	Setelah persyaratan penerimaan terpenuhi
5.4 Responsibility Matrix
Responsibility Matrix menjelaskan siapa yang bertanggung jawab atas setiap aktivitas.

Contoh:
Aktivitas	Contractor	OEM	Cx Team	Owner
Equipment Installation	Responsible	Support	Witness/Review	Oversight
FAT	Support	Responsible	Witness	Review
Startup	Support/Execute	Support/Execute	Witness/Verify	Oversight
FPT	Support	Support	Coordinate/Verify	Witness
IST	Support	Support	Coordinate/Verify	Witness/Approval
Matriks di atas hanya ilustrasi. Penetapan tanggung jawab harus mengikuti kontrak dan project RACI.
5.5 Mengapa Planning Penting?
Tanpa perencanaan yang baik, dapat terjadi:
- Equipment belum siap tetapi jadwal test sudah berjalan.
- Dokumen belum disetujui.
- Personel OEM belum tersedia.
- Sistem lain belum siap.
- Test dilakukan tanpa koordinasi.
- Area belum aman.
- Hasil pengujian tidak memiliki evidence memadai.
5.6 Latihan Modul 05
1. Apa fungsi Commissioning Plan?
2. Apa yang dimaksud Commissioning Schedule?
3. Mengapa Responsibility Matrix diperlukan?
4. Mengapa kesiapan equipment harus diverifikasi sebelum test?
5. Apa risiko apabila Commissioning tidak direncanakan?
MODUL 06 — COMMISSIONING DOCUMENTS & DOCUMENT CONTROL
6.1 Mengapa Dokumen Sangat Penting?
Commissioning adalah aktivitas yang harus dapat dibuktikan.

Apabila sebuah equipment dinyatakan PASS, harus terdapat bukti yang menjelaskan:
- Equipment apa yang diuji.
- Kapan pengujian dilakukan.
- Siapa yang melaksanakan.
- Dokumen apa yang digunakan.
- Bagaimana pengujian dilakukan.
- Apa hasil aktualnya.
- Apa acceptance criteria-nya.
- Siapa yang melakukan review dan approval.
Tanpa dokumentasi, hasil pengujian sulit ditelusuri dan diverifikasi.
6.2 Dokumen Utama Commissioning
Dokumen	Fungsi
OPR	Kebutuhan Owner
BOD	Dasar desain
Cx Plan	Strategi Commissioning
SLD	Diagram distribusi listrik
Single Line Diagram	Representasi hubungan sistem tenaga listrik
P&ID	Diagram perpipaan dan instrumentasi
HVAC Schematic	Diagram sistem HVAC
IFC Drawing	Gambar yang diterbitkan untuk konstruksi
Shop Drawing	Gambar kerja kontraktor
As-Built Drawing	Gambar kondisi akhir instalasi
Datasheet	Informasi teknis equipment
OEM Manual	Petunjuk instalasi, operasi, dan pemeliharaan
Method Statement	Metode pelaksanaan pekerjaan
JSA	Analisis bahaya pekerjaan
ITP	Inspection and Test Plan
Checklist	Catatan pemeriksaan
Test Procedure	Prosedur pengujian
Test Report	Hasil pengujian
NCR	Non-Conformance Report
Punch List	Daftar pekerjaan atau defect yang belum selesai
O&M Manual	Dokumen operasi dan pemeliharaan
6.3 SLD — Single Line Diagram
SLD adalah gambar yang menunjukkan hubungan dan distribusi sistem tenaga listrik.

SLD dapat menunjukkan:
- Utility incoming.
- Transformer.
- Generator.
- Main switchgear.
- Circuit breaker.
- UPS.
- PDU.
- Distribution panel.
- Feeder.
- Electrical load.
Contoh sederhana:
#chatgpt-mermaid-_r_1p7_{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;fill:rgb(13, 13, 13);}@keyframes edge-animation-frame{from{stroke-dashoffset:0;}}@keyframes dash{to{stroke-dashoffset:0;}}#chatgpt-mermaid-_r_1p7_ .edge-animation-slow{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 50s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-_r_1p7_ .edge-animation-fast{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 20s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-_r_1p7_ .error-icon{fill:rgb(243, 243, 243);}#chatgpt-mermaid-_r_1p7_ .error-text{fill:rgb(13, 13, 13);stroke:rgb(13, 13, 13);}#chatgpt-mermaid-_r_1p7_ .edge-thickness-normal{stroke-width:1px;}#chatgpt-mermaid-_r_1p7_ .edge-thickness-thick{stroke-width:3.5px;}#chatgpt-mermaid-_r_1p7_ .edge-pattern-solid{stroke-dasharray:0;}#chatgpt-mermaid-_r_1p7_ .edge-thickness-invisible{stroke-width:0;fill:none;}#chatgpt-mermaid-_r_1p7_ .edge-pattern-dashed{stroke-dasharray:3;}#chatgpt-mermaid-_r_1p7_ .edge-pattern-dotted{stroke-dasharray:2;}#chatgpt-mermaid-_r_1p7_ .marker{fill:rgb(143, 143, 143);stroke:rgb(143, 143, 143);}#chatgpt-mermaid-_r_1p7_ .marker.cross{stroke:rgb(143, 143, 143);}#chatgpt-mermaid-_r_1p7_ svg{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;}#chatgpt-mermaid-_r_1p7_ p{margin:0;}#chatgpt-mermaid-_r_1p7_ .label{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";color:rgb(13, 13, 13);}#chatgpt-mermaid-_r_1p7_ .cluster-label text{fill:rgb(13, 13, 13);}#chatgpt-mermaid-_r_1p7_ .cluster-label span{color:rgb(13, 13, 13);}#chatgpt-mermaid-_r_1p7_ .cluster-label span p{background-color:transparent;}#chatgpt-mermaid-_r_1p7_ .label text,#chatgpt-mermaid-_r_1p7_ span{fill:rgb(13, 13, 13);color:rgb(13, 13, 13);}#chatgpt-mermaid-_r_1p7_ .node rect,#chatgpt-mermaid-_r_1p7_ .node circle,#chatgpt-mermaid-_r_1p7_ .node ellipse,#chatgpt-mermaid-_r_1p7_ .node polygon,#chatgpt-mermaid-_r_1p7_ .node path{fill:rgb(251, 245, 223);stroke:rgb(248, 212, 93);stroke-width:1px;}#chatgpt-mermaid-_r_1p7_ .rough-node .label text,#chatgpt-mermaid-_r_1p7_ .node .label text,#chatgpt-mermaid-_r_1p7_ .image-shape .label,#chatgpt-mermaid-_r_1p7_ .icon-shape .label{text-anchor:middle;}#chatgpt-mermaid-_r_1p7_ .node .katex path{fill:#000;stroke:#000;stroke-width:1px;}#chatgpt-mermaid-_r_1p7_ .rough-node .label,#chatgpt-mermaid-_r_1p7_ .node .label,#chatgpt-mermaid-_r_1p7_ .image-shape .label,#chatgpt-mermaid-_r_1p7_ .icon-shape .label{text-align:center;}#chatgpt-mermaid-_r_1p7_ .node.clickable{cursor:pointer;}#chatgpt-mermaid-_r_1p7_ .root .anchor path{fill:rgb(143, 143, 143)!important;stroke-width:0;stroke:rgb(143, 143, 143);}#chatgpt-mermaid-_r_1p7_ .arrowheadPath{fill:rgb(143, 143, 143);}#chatgpt-mermaid-_r_1p7_ .edgePath .path{stroke:rgb(143, 143, 143);stroke-width:1px;}#chatgpt-mermaid-_r_1p7_ .flowchart-link{stroke:rgb(143, 143, 143);fill:none;}#chatgpt-mermaid-_r_1p7_ .edgeLabel{background-color:rgb(252, 252, 252);text-align:center;}#chatgpt-mermaid-_r_1p7_ .edgeLabel p{background-color:rgb(252, 252, 252);}#chatgpt-mermaid-_r_1p7_ .edgeLabel rect{opacity:0.5;background-color:rgb(252, 252, 252);fill:rgb(252, 252, 252);}#chatgpt-mermaid-_r_1p7_ .labelBkg{background-color:rgba(252, 252, 252, 0.5);}#chatgpt-mermaid-_r_1p7_ .cluster rect{fill:rgb(243, 243, 243);stroke:rgba(0, 0, 0, 0.1);stroke-width:1px;}#chatgpt-mermaid-_r_1p7_ .cluster text{fill:rgb(13, 13, 13);}#chatgpt-mermaid-_r_1p7_ .cluster span{color:rgb(13, 13, 13);}#chatgpt-mermaid-_r_1p7_ div.mermaidTooltip{position:absolute;text-align:center;max-width:200px;padding:2px;font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:12px;background:rgb(243, 243, 243);border:1px solid rgba(0, 0, 0, 0.1);border-radius:2px;pointer-events:none;z-index:100;}#chatgpt-mermaid-_r_1p7_ .flowchartTitleText{text-anchor:middle;font-size:18px;fill:rgb(13, 13, 13);}#chatgpt-mermaid-_r_1p7_ rect.text{fill:none;stroke-width:0;}#chatgpt-mermaid-_r_1p7_ .icon-shape,#chatgpt-mermaid-_r_1p7_ .image-shape{background-color:rgb(252, 252, 252);text-align:center;}#chatgpt-mermaid-_r_1p7_ .icon-shape p,#chatgpt-mermaid-_r_1p7_ .image-shape p{background-color:rgb(252, 252, 252);padding:2px;}#chatgpt-mermaid-_r_1p7_ .icon-shape .label rect,#chatgpt-mermaid-_r_1p7_ .image-shape .label rect{opacity:0.5;background-color:rgb(252, 252, 252);fill:rgb(252, 252, 252);}#chatgpt-mermaid-_r_1p7_ .label-icon{display:inline-block;height:1em;overflow:visible;vertical-align:-0.125em;}#chatgpt-mermaid-_r_1p7_ .node .label-icon path{fill:currentColor;stroke:revert;stroke-width:revert;}#chatgpt-mermaid-_r_1p7_ .node .neo-node{stroke:rgb(248, 212, 93);}#chatgpt-mermaid-_r_1p7_ [data-look="neo"].node rect,#chatgpt-mermaid-_r_1p7_ [data-look="neo"].cluster rect,#chatgpt-mermaid-_r_1p7_ [data-look="neo"].node polygon{stroke:url(#chatgpt-mermaid-_r_1p7_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_1p7_ [data-look="neo"].swimlane.cluster rect{filter:none;}#chatgpt-mermaid-_r_1p7_ [data-look="neo"].node path{stroke:url(#chatgpt-mermaid-_r_1p7_-gradient);stroke-width:1px;}#chatgpt-mermaid-_r_1p7_ [data-look="neo"].node .outer-path{filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_1p7_ [data-look="neo"].node .neo-line path{stroke:rgb(248, 212, 93);filter:none;}#chatgpt-mermaid-_r_1p7_ [data-look="neo"].node circle{stroke:url(#chatgpt-mermaid-_r_1p7_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_1p7_ [data-look="neo"].node circle .state-start{fill:#000000;}#chatgpt-mermaid-_r_1p7_ [data-look="neo"].icon-shape .icon{fill:url(#chatgpt-mermaid-_r_1p7_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_1p7_ [data-look="neo"].icon-shape .icon-neo path{stroke:url(#chatgpt-mermaid-_r_1p7_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_1p7_ .node text{font-size:14px;font-weight:600;letter-spacing:normal;fill:rgb(110, 84, 0);}#chatgpt-mermaid-_r_1p7_ .edgeLabels text{font-size:13px;font-weight:600;letter-spacing:-0.08px;fill:rgb(110, 84, 0);}#chatgpt-mermaid-_r_1p7_ .node tspan[font-weight="normal"],#chatgpt-mermaid-_r_1p7_ .edgeLabels tspan[font-weight="normal"]{font-weight:600;}#chatgpt-mermaid-_r_1p7_ .edgeLabel .label rect{opacity:1;rx:13px;ry:13px;fill:rgb(255, 251, 237);stroke:rgb(229, 221, 195);stroke-width:1px;}#chatgpt-mermaid-_r_1p7_ .node rect,#chatgpt-mermaid-_r_1p7_ .node circle,#chatgpt-mermaid-_r_1p7_ .node ellipse,#chatgpt-mermaid-_r_1p7_ .node polygon,#chatgpt-mermaid-_r_1p7_ .node path{fill:rgb(255, 246, 217);stroke:rgba(0, 0, 0, 0.1);stroke-width:1px;}#chatgpt-mermaid-_r_1p7_ .node rect{rx:16px;ry:16px;}#chatgpt-mermaid-_r_1p7_ .mermaid-decision .label-container{fill:rgb(255, 251, 237);stroke:rgb(229, 221, 195);stroke-dasharray:2,2;}#chatgpt-mermaid-_r_1p7_ .edgePaths .flowchart-link{stroke:rgb(143, 143, 143);stroke-width:1px;stroke-linecap:round;stroke-linejoin:round;}#chatgpt-mermaid-_r_1p7_ .marker{fill:rgb(143, 143, 143);stroke:rgb(143, 143, 143);}#chatgpt-mermaid-_r_1p7_ :root{--mermaid-font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";}UtilityTransformerMain SwitchgearUPSPDUIT LoadGenerator




Diagram ini hanya ilustrasi sederhana, bukan desain sistem redundant yang dapat langsung diterapkan.
6.4 P&ID — Piping and Instrumentation Diagram
P&ID merupakan gambar yang menunjukkan hubungan equipment, jalur pipa, valve, instrumentasi, dan komponen terkait.

Biasanya digunakan untuk memahami:
- Pump.
- Chiller.
- Heat exchanger.
- Valve.
- Flow meter.
- Pressure transmitter.
- Temperature sensor.
- Drain.
- Vent.
- Bypass.
Contoh sederhana:
#chatgpt-mermaid-_r_1pe_{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;fill:rgb(13, 13, 13);}@keyframes edge-animation-frame{from{stroke-dashoffset:0;}}@keyframes dash{to{stroke-dashoffset:0;}}#chatgpt-mermaid-_r_1pe_ .edge-animation-slow{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 50s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-_r_1pe_ .edge-animation-fast{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 20s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-_r_1pe_ .error-icon{fill:rgb(243, 243, 243);}#chatgpt-mermaid-_r_1pe_ .error-text{fill:rgb(13, 13, 13);stroke:rgb(13, 13, 13);}#chatgpt-mermaid-_r_1pe_ .edge-thickness-normal{stroke-width:1px;}#chatgpt-mermaid-_r_1pe_ .edge-thickness-thick{stroke-width:3.5px;}#chatgpt-mermaid-_r_1pe_ .edge-pattern-solid{stroke-dasharray:0;}#chatgpt-mermaid-_r_1pe_ .edge-thickness-invisible{stroke-width:0;fill:none;}#chatgpt-mermaid-_r_1pe_ .edge-pattern-dashed{stroke-dasharray:3;}#chatgpt-mermaid-_r_1pe_ .edge-pattern-dotted{stroke-dasharray:2;}#chatgpt-mermaid-_r_1pe_ .marker{fill:rgb(143, 143, 143);stroke:rgb(143, 143, 143);}#chatgpt-mermaid-_r_1pe_ .marker.cross{stroke:rgb(143, 143, 143);}#chatgpt-mermaid-_r_1pe_ svg{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;}#chatgpt-mermaid-_r_1pe_ p{margin:0;}#chatgpt-mermaid-_r_1pe_ .label{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";color:rgb(13, 13, 13);}#chatgpt-mermaid-_r_1pe_ .cluster-label text{fill:rgb(13, 13, 13);}#chatgpt-mermaid-_r_1pe_ .cluster-label span{color:rgb(13, 13, 13);}#chatgpt-mermaid-_r_1pe_ .cluster-label span p{background-color:transparent;}#chatgpt-mermaid-_r_1pe_ .label text,#chatgpt-mermaid-_r_1pe_ span{fill:rgb(13, 13, 13);color:rgb(13, 13, 13);}#chatgpt-mermaid-_r_1pe_ .node rect,#chatgpt-mermaid-_r_1pe_ .node circle,#chatgpt-mermaid-_r_1pe_ .node ellipse,#chatgpt-mermaid-_r_1pe_ .node polygon,#chatgpt-mermaid-_r_1pe_ .node path{fill:rgb(251, 245, 223);stroke:rgb(248, 212, 93);stroke-width:1px;}#chatgpt-mermaid-_r_1pe_ .rough-node .label text,#chatgpt-mermaid-_r_1pe_ .node .label text,#chatgpt-mermaid-_r_1pe_ .image-shape .label,#chatgpt-mermaid-_r_1pe_ .icon-shape .label{text-anchor:middle;}#chatgpt-mermaid-_r_1pe_ .node .katex path{fill:#000;stroke:#000;stroke-width:1px;}#chatgpt-mermaid-_r_1pe_ .rough-node .label,#chatgpt-mermaid-_r_1pe_ .node .label,#chatgpt-mermaid-_r_1pe_ .image-shape .label,#chatgpt-mermaid-_r_1pe_ .icon-shape .label{text-align:center;}#chatgpt-mermaid-_r_1pe_ .node.clickable{cursor:pointer;}#chatgpt-mermaid-_r_1pe_ .root .anchor path{fill:rgb(143, 143, 143)!important;stroke-width:0;stroke:rgb(143, 143, 143);}#chatgpt-mermaid-_r_1pe_ .arrowheadPath{fill:rgb(143, 143, 143);}#chatgpt-mermaid-_r_1pe_ .edgePath .path{stroke:rgb(143, 143, 143);stroke-width:1px;}#chatgpt-mermaid-_r_1pe_ .flowchart-link{stroke:rgb(143, 143, 143);fill:none;}#chatgpt-mermaid-_r_1pe_ .edgeLabel{background-color:rgb(252, 252, 252);text-align:center;}#chatgpt-mermaid-_r_1pe_ .edgeLabel p{background-color:rgb(252, 252, 252);}#chatgpt-mermaid-_r_1pe_ .edgeLabel rect{opacity:0.5;background-color:rgb(252, 252, 252);fill:rgb(252, 252, 252);}#chatgpt-mermaid-_r_1pe_ .labelBkg{background-color:rgba(252, 252, 252, 0.5);}#chatgpt-mermaid-_r_1pe_ .cluster rect{fill:rgb(243, 243, 243);stroke:rgba(0, 0, 0, 0.1);stroke-width:1px;}#chatgpt-mermaid-_r_1pe_ .cluster text{fill:rgb(13, 13, 13);}#chatgpt-mermaid-_r_1pe_ .cluster span{color:rgb(13, 13, 13);}#chatgpt-mermaid-_r_1pe_ div.mermaidTooltip{position:absolute;text-align:center;max-width:200px;padding:2px;font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:12px;background:rgb(243, 243, 243);border:1px solid rgba(0, 0, 0, 0.1);border-radius:2px;pointer-events:none;z-index:100;}#chatgpt-mermaid-_r_1pe_ .flowchartTitleText{text-anchor:middle;font-size:18px;fill:rgb(13, 13, 13);}#chatgpt-mermaid-_r_1pe_ rect.text{fill:none;stroke-width:0;}#chatgpt-mermaid-_r_1pe_ .icon-shape,#chatgpt-mermaid-_r_1pe_ .image-shape{background-color:rgb(252, 252, 252);text-align:center;}#chatgpt-mermaid-_r_1pe_ .icon-shape p,#chatgpt-mermaid-_r_1pe_ .image-shape p{background-color:rgb(252, 252, 252);padding:2px;}#chatgpt-mermaid-_r_1pe_ .icon-shape .label rect,#chatgpt-mermaid-_r_1pe_ .image-shape .label rect{opacity:0.5;background-color:rgb(252, 252, 252);fill:rgb(252, 252, 252);}#chatgpt-mermaid-_r_1pe_ .label-icon{display:inline-block;height:1em;overflow:visible;vertical-align:-0.125em;}#chatgpt-mermaid-_r_1pe_ .node .label-icon path{fill:currentColor;stroke:revert;stroke-width:revert;}#chatgpt-mermaid-_r_1pe_ .node .neo-node{stroke:rgb(248, 212, 93);}#chatgpt-mermaid-_r_1pe_ [data-look="neo"].node rect,#chatgpt-mermaid-_r_1pe_ [data-look="neo"].cluster rect,#chatgpt-mermaid-_r_1pe_ [data-look="neo"].node polygon{stroke:url(#chatgpt-mermaid-_r_1pe_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_1pe_ [data-look="neo"].swimlane.cluster rect{filter:none;}#chatgpt-mermaid-_r_1pe_ [data-look="neo"].node path{stroke:url(#chatgpt-mermaid-_r_1pe_-gradient);stroke-width:1px;}#chatgpt-mermaid-_r_1pe_ [data-look="neo"].node .outer-path{filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_1pe_ [data-look="neo"].node .neo-line path{stroke:rgb(248, 212, 93);filter:none;}#chatgpt-mermaid-_r_1pe_ [data-look="neo"].node circle{stroke:url(#chatgpt-mermaid-_r_1pe_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_1pe_ [data-look="neo"].node circle .state-start{fill:#000000;}#chatgpt-mermaid-_r_1pe_ [data-look="neo"].icon-shape .icon{fill:url(#chatgpt-mermaid-_r_1pe_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_1pe_ [data-look="neo"].icon-shape .icon-neo path{stroke:url(#chatgpt-mermaid-_r_1pe_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_1pe_ .node text{font-size:14px;font-weight:600;letter-spacing:normal;fill:rgb(110, 84, 0);}#chatgpt-mermaid-_r_1pe_ .edgeLabels text{font-size:13px;font-weight:600;letter-spacing:-0.08px;fill:rgb(110, 84, 0);}#chatgpt-mermaid-_r_1pe_ .node tspan[font-weight="normal"],#chatgpt-mermaid-_r_1pe_ .edgeLabels tspan[font-weight="normal"]{font-weight:600;}#chatgpt-mermaid-_r_1pe_ .edgeLabel .label rect{opacity:1;rx:13px;ry:13px;fill:rgb(255, 251, 237);stroke:rgb(229, 221, 195);stroke-width:1px;}#chatgpt-mermaid-_r_1pe_ .node rect,#chatgpt-mermaid-_r_1pe_ .node circle,#chatgpt-mermaid-_r_1pe_ .node ellipse,#chatgpt-mermaid-_r_1pe_ .node polygon,#chatgpt-mermaid-_r_1pe_ .node path{fill:rgb(255, 246, 217);stroke:rgba(0, 0, 0, 0.1);stroke-width:1px;}#chatgpt-mermaid-_r_1pe_ .node rect{rx:16px;ry:16px;}#chatgpt-mermaid-_r_1pe_ .mermaid-decision .label-container{fill:rgb(255, 251, 237);stroke:rgb(229, 221, 195);stroke-dasharray:2,2;}#chatgpt-mermaid-_r_1pe_ .edgePaths .flowchart-link{stroke:rgb(143, 143, 143);stroke-width:1px;stroke-linecap:round;stroke-linejoin:round;}#chatgpt-mermaid-_r_1pe_ .marker{fill:rgb(143, 143, 143);stroke:rgb(143, 143, 143);}#chatgpt-mermaid-_r_1pe_ :root{--mermaid-font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";}ChillerPumpSupply HeaderCooling EquipmentReturn Header




6.5 Document Control
Document Control adalah proses pengendalian dokumen agar semua personel menggunakan dokumen yang benar dan berlaku.

Hal yang harus diperhatikan:
- Document number.
- Revision.
- Issue date.
- Approval status.
- Document owner.
- Distribution.
- Superseded revision.
Prinsip penting: Jangan menggunakan drawing atau test procedure yang sudah tidak berlaku.
6.6 Latihan Modul 06
1. Apa fungsi SLD?
2. Apa fungsi P&ID?
3. Apa perbedaan IFC Drawing dan As-Built Drawing?
4. Mengapa revision control penting?
5. Apa fungsi ITP?
6. Mengapa test report harus mencantumkan equipment tag?
MODUL 07 — INSPECTION, TESTING & VERIFICATION CONCEPTS
7.1 Inspection
Inspection merupakan kegiatan pemeriksaan untuk memastikan kondisi atau karakteristik suatu equipment sesuai persyaratan.

Inspection dapat mencakup pemeriksaan:
- Kondisi fisik.
- Identifikasi equipment.
- Posisi dan orientasi.
- Kondisi instalasi.
- Kelengkapan.
- Label.
- Dokumentasi.
Inspection tidak selalu melibatkan pengukuran.
7.2 Testing
Testing merupakan kegiatan pengujian untuk mengetahui karakteristik, kondisi, atau respons suatu equipment maupun sistem.

Contoh kategori pengujian:
- Electrical testing.
- Mechanical testing.
- Pressure testing.
- Functional testing.
- Performance testing.
- Integrated systems testing.
Jenis dan tahap pengujian harus ditentukan berdasarkan ITP, prosedur, dan dokumen proyek.
7.3 Verification
Verification adalah pembuktian bahwa hasil atau kondisi memenuhi persyaratan yang ditentukan.

Contoh:

Apabila spesifikasi proyek menetapkan persyaratan tertentu untuk sebuah equipment, hasil aktual harus dibandingkan dengan persyaratan tersebut.
7.4 Validation
Validation berfokus pada apakah fasilitas atau sistem memenuhi kebutuhan penggunaan yang dimaksud.

Contoh:

Sebuah sistem cooling mungkin berhasil menjalankan fungsi dasar, tetapi harus tetap dievaluasi apakah kapasitas dan responsnya memenuhi kebutuhan operasional Data Center.
7.5 Acceptance Criteria
Acceptance Criteria adalah persyaratan atau batas yang digunakan untuk menentukan apakah hasil inspeksi atau pengujian dapat diterima.

Sumbernya dapat berasal dari:
1. Project Specification.
2. Approved Test Procedure.
3. OEM Requirements.
4. Applicable Codes and Standards.
5. Contract Requirements.
6. Approved Design Documents.
Commissioning Technician tidak boleh membuat acceptance criteria berdasarkan perkiraan pribadi.
7.6 Status Hasil
Status	Arti
PASS	Memenuhi acceptance criteria
FAIL	Tidak memenuhi acceptance criteria
HOLD	Belum dapat dilanjutkan atau dinilai
N/A	Tidak berlaku, dengan alasan dan approval sesuai prosedur
7.7 Evidence
Evidence adalah bukti yang mendukung hasil inspeksi atau pengujian.

Contohnya:
- Inspection checklist.
- Test sheet.
- Measurement record.
- Foto.
- Video.
- Instrument record.
- Calibration certificate.
- Approved drawing.
- Witness signature.
7.8 Latihan Modul 07
1. Apa perbedaan Inspection dan Testing?
2. Apa perbedaan Verification dan Validation?
3. Apa fungsi Acceptance Criteria?
4. Mengapa hasil test harus memiliki evidence?
5. Apa perbedaan PASS, FAIL, HOLD, dan N/A?
MODUL 08 — MEP SYSTEMS OVERVIEW
8.1 Apa Itu MEP?
MEP adalah singkatan dari:
- Mechanical.
- Electrical.
- Plumbing.
Ketiganya merupakan disiplin utama yang membangun dan mendukung operasional fasilitas.

Dalam Data Center, sistem MEP saling berhubungan.
8.2 Mechanical
Mechanical berhubungan dengan sistem mekanikal, terutama sistem HVAC dan pendinginan.

Contoh equipment:
- Chiller.
- Cooling Tower.
- CRAH.
- CRAC.
- AHU.
- Pump.
- Heat Exchanger.
- Chilled Water System.
- Condenser Water System.
Fungsi utamanya adalah menjaga kondisi termal fasilitas sesuai kebutuhan desain.
8.3 Electrical
Electrical berhubungan dengan penyediaan, konversi, distribusi, proteksi, dan monitoring energi listrik.

Contoh equipment:
- Transformer.
- Generator.
- ATS.
- Switchgear.
- UPS.
- Battery Bank.
- PDU.
- RPP.
- Busbar.
- Distribution Panel.
Fungsi utamanya adalah menyediakan suplai listrik yang sesuai kebutuhan beban.
8.4 Plumbing
Plumbing berhubungan dengan distribusi air, sistem pembuangan, dan sistem perpipaan tertentu sesuai pembagian scope proyek.

Contoh equipment:
- Water Tank.
- Water Pump.
- Drainage.
- Sump Pump.
- Domestic Water System.
- Sanitary System.
- Fire Protection Piping, apabila masuk dalam pembagian scope proyek.
Perlu diperhatikan bahwa pembagian chilled water, condenser water, fire protection, dan sistem fluida lain dapat berbeda antarproyek.
8.5 Hubungan MEP
#chatgpt-mermaid-_r_1pl_{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;fill:rgb(13, 13, 13);}@keyframes edge-animation-frame{from{stroke-dashoffset:0;}}@keyframes dash{to{stroke-dashoffset:0;}}#chatgpt-mermaid-_r_1pl_ .edge-animation-slow{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 50s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-_r_1pl_ .edge-animation-fast{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 20s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-_r_1pl_ .error-icon{fill:rgb(243, 243, 243);}#chatgpt-mermaid-_r_1pl_ .error-text{fill:rgb(13, 13, 13);stroke:rgb(13, 13, 13);}#chatgpt-mermaid-_r_1pl_ .edge-thickness-normal{stroke-width:1px;}#chatgpt-mermaid-_r_1pl_ .edge-thickness-thick{stroke-width:3.5px;}#chatgpt-mermaid-_r_1pl_ .edge-pattern-solid{stroke-dasharray:0;}#chatgpt-mermaid-_r_1pl_ .edge-thickness-invisible{stroke-width:0;fill:none;}#chatgpt-mermaid-_r_1pl_ .edge-pattern-dashed{stroke-dasharray:3;}#chatgpt-mermaid-_r_1pl_ .edge-pattern-dotted{stroke-dasharray:2;}#chatgpt-mermaid-_r_1pl_ .marker{fill:rgb(143, 143, 143);stroke:rgb(143, 143, 143);}#chatgpt-mermaid-_r_1pl_ .marker.cross{stroke:rgb(143, 143, 143);}#chatgpt-mermaid-_r_1pl_ svg{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;}#chatgpt-mermaid-_r_1pl_ p{margin:0;}#chatgpt-mermaid-_r_1pl_ .label{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";color:rgb(13, 13, 13);}#chatgpt-mermaid-_r_1pl_ .cluster-label text{fill:rgb(13, 13, 13);}#chatgpt-mermaid-_r_1pl_ .cluster-label span{color:rgb(13, 13, 13);}#chatgpt-mermaid-_r_1pl_ .cluster-label span p{background-color:transparent;}#chatgpt-mermaid-_r_1pl_ .label text,#chatgpt-mermaid-_r_1pl_ span{fill:rgb(13, 13, 13);color:rgb(13, 13, 13);}#chatgpt-mermaid-_r_1pl_ .node rect,#chatgpt-mermaid-_r_1pl_ .node circle,#chatgpt-mermaid-_r_1pl_ .node ellipse,#chatgpt-mermaid-_r_1pl_ .node polygon,#chatgpt-mermaid-_r_1pl_ .node path{fill:rgb(251, 245, 223);stroke:rgb(248, 212, 93);stroke-width:1px;}#chatgpt-mermaid-_r_1pl_ .rough-node .label text,#chatgpt-mermaid-_r_1pl_ .node .label text,#chatgpt-mermaid-_r_1pl_ .image-shape .label,#chatgpt-mermaid-_r_1pl_ .icon-shape .label{text-anchor:middle;}#chatgpt-mermaid-_r_1pl_ .node .katex path{fill:#000;stroke:#000;stroke-width:1px;}#chatgpt-mermaid-_r_1pl_ .rough-node .label,#chatgpt-mermaid-_r_1pl_ .node .label,#chatgpt-mermaid-_r_1pl_ .image-shape .label,#chatgpt-mermaid-_r_1pl_ .icon-shape .label{text-align:center;}#chatgpt-mermaid-_r_1pl_ .node.clickable{cursor:pointer;}#chatgpt-mermaid-_r_1pl_ .root .anchor path{fill:rgb(143, 143, 143)!important;stroke-width:0;stroke:rgb(143, 143, 143);}#chatgpt-mermaid-_r_1pl_ .arrowheadPath{fill:rgb(143, 143, 143);}#chatgpt-mermaid-_r_1pl_ .edgePath .path{stroke:rgb(143, 143, 143);stroke-width:1px;}#chatgpt-mermaid-_r_1pl_ .flowchart-link{stroke:rgb(143, 143, 143);fill:none;}#chatgpt-mermaid-_r_1pl_ .edgeLabel{background-color:rgb(252, 252, 252);text-align:center;}#chatgpt-mermaid-_r_1pl_ .edgeLabel p{background-color:rgb(252, 252, 252);}#chatgpt-mermaid-_r_1pl_ .edgeLabel rect{opacity:0.5;background-color:rgb(252, 252, 252);fill:rgb(252, 252, 252);}#chatgpt-mermaid-_r_1pl_ .labelBkg{background-color:rgba(252, 252, 252, 0.5);}#chatgpt-mermaid-_r_1pl_ .cluster rect{fill:rgb(243, 243, 243);stroke:rgba(0, 0, 0, 0.1);stroke-width:1px;}#chatgpt-mermaid-_r_1pl_ .cluster text{fill:rgb(13, 13, 13);}#chatgpt-mermaid-_r_1pl_ .cluster span{color:rgb(13, 13, 13);}#chatgpt-mermaid-_r_1pl_ div.mermaidTooltip{position:absolute;text-align:center;max-width:200px;padding:2px;font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:12px;background:rgb(243, 243, 243);border:1px solid rgba(0, 0, 0, 0.1);border-radius:2px;pointer-events:none;z-index:100;}#chatgpt-mermaid-_r_1pl_ .flowchartTitleText{text-anchor:middle;font-size:18px;fill:rgb(13, 13, 13);}#chatgpt-mermaid-_r_1pl_ rect.text{fill:none;stroke-width:0;}#chatgpt-mermaid-_r_1pl_ .icon-shape,#chatgpt-mermaid-_r_1pl_ .image-shape{background-color:rgb(252, 252, 252);text-align:center;}#chatgpt-mermaid-_r_1pl_ .icon-shape p,#chatgpt-mermaid-_r_1pl_ .image-shape p{background-color:rgb(252, 252, 252);padding:2px;}#chatgpt-mermaid-_r_1pl_ .icon-shape .label rect,#chatgpt-mermaid-_r_1pl_ .image-shape .label rect{opacity:0.5;background-color:rgb(252, 252, 252);fill:rgb(252, 252, 252);}#chatgpt-mermaid-_r_1pl_ .label-icon{display:inline-block;height:1em;overflow:visible;vertical-align:-0.125em;}#chatgpt-mermaid-_r_1pl_ .node .label-icon path{fill:currentColor;stroke:revert;stroke-width:revert;}#chatgpt-mermaid-_r_1pl_ .node .neo-node{stroke:rgb(248, 212, 93);}#chatgpt-mermaid-_r_1pl_ [data-look="neo"].node rect,#chatgpt-mermaid-_r_1pl_ [data-look="neo"].cluster rect,#chatgpt-mermaid-_r_1pl_ [data-look="neo"].node polygon{stroke:url(#chatgpt-mermaid-_r_1pl_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_1pl_ [data-look="neo"].swimlane.cluster rect{filter:none;}#chatgpt-mermaid-_r_1pl_ [data-look="neo"].node path{stroke:url(#chatgpt-mermaid-_r_1pl_-gradient);stroke-width:1px;}#chatgpt-mermaid-_r_1pl_ [data-look="neo"].node .outer-path{filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_1pl_ [data-look="neo"].node .neo-line path{stroke:rgb(248, 212, 93);filter:none;}#chatgpt-mermaid-_r_1pl_ [data-look="neo"].node circle{stroke:url(#chatgpt-mermaid-_r_1pl_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_1pl_ [data-look="neo"].node circle .state-start{fill:#000000;}#chatgpt-mermaid-_r_1pl_ [data-look="neo"].icon-shape .icon{fill:url(#chatgpt-mermaid-_r_1pl_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_1pl_ [data-look="neo"].icon-shape .icon-neo path{stroke:url(#chatgpt-mermaid-_r_1pl_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_1pl_ .node text{font-size:14px;font-weight:600;letter-spacing:normal;fill:rgb(110, 84, 0);}#chatgpt-mermaid-_r_1pl_ .edgeLabels text{font-size:13px;font-weight:600;letter-spacing:-0.08px;fill:rgb(110, 84, 0);}#chatgpt-mermaid-_r_1pl_ .node tspan[font-weight="normal"],#chatgpt-mermaid-_r_1pl_ .edgeLabels tspan[font-weight="normal"]{font-weight:600;}#chatgpt-mermaid-_r_1pl_ .edgeLabel .label rect{opacity:1;rx:13px;ry:13px;fill:rgb(255, 251, 237);stroke:rgb(229, 221, 195);stroke-width:1px;}#chatgpt-mermaid-_r_1pl_ .node rect,#chatgpt-mermaid-_r_1pl_ .node circle,#chatgpt-mermaid-_r_1pl_ .node ellipse,#chatgpt-mermaid-_r_1pl_ .node polygon,#chatgpt-mermaid-_r_1pl_ .node path{fill:rgb(255, 246, 217);stroke:rgba(0, 0, 0, 0.1);stroke-width:1px;}#chatgpt-mermaid-_r_1pl_ .node rect{rx:16px;ry:16px;}#chatgpt-mermaid-_r_1pl_ .mermaid-decision .label-container{fill:rgb(255, 251, 237);stroke:rgb(229, 221, 195);stroke-dasharray:2,2;}#chatgpt-mermaid-_r_1pl_ .edgePaths .flowchart-link{stroke:rgb(143, 143, 143);stroke-width:1px;stroke-linecap:round;stroke-linejoin:round;}#chatgpt-mermaid-_r_1pl_ .marker{fill:rgb(143, 143, 143);stroke:rgb(143, 143, 143);}#chatgpt-mermaid-_r_1pl_ :root{--mermaid-font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";}Electrical SystemPower Supply to MechanicalEquipmentMechanical Cooling SystemCooling for IT EquipmentPlumbing / Water SystemControls / BMSIT EquipmentData Center Operation




8.6 Mengapa MEP Harus Terintegrasi?
Contoh:

Chiller membutuhkan energi listrik untuk bekerja.

Pump membutuhkan energi listrik untuk mengalirkan air.

CRAH membutuhkan suplai listrik dan aliran chilled water untuk menjalankan fungsi pendinginan sesuai desain.

Apabila suplai listrik terganggu, sistem pendinginan dapat ikut terpengaruh.

Karena itu, Commissioning harus memahami hubungan antara sistem, bukan hanya equipment secara individual.
8.7 Latihan Modul 08
1. Apa yang dimaksud MEP?
2. Sebutkan contoh equipment Mechanical.
3. Sebutkan contoh equipment Electrical.
4. Sebutkan contoh equipment Plumbing.
5. Mengapa MEP harus diuji secara terintegrasi?
MODUL 09 — ELECTRICAL SYSTEM ARCHITECTURE
9.1 Pengertian Electrical Infrastructure
Electrical Infrastructure merupakan keseluruhan sistem yang menyediakan dan mendistribusikan energi listrik kepada seluruh beban Data Center.

Sistem ini sangat penting karena equipment IT membutuhkan suplai listrik yang stabil dan sesuai persyaratan.
9.2 Alur Distribusi Listrik
Contoh arsitektur sederhana:
#chatgpt-mermaid-_r_1ps_{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;fill:rgb(13, 13, 13);}@keyframes edge-animation-frame{from{stroke-dashoffset:0;}}@keyframes dash{to{stroke-dashoffset:0;}}#chatgpt-mermaid-_r_1ps_ .edge-animation-slow{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 50s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-_r_1ps_ .edge-animation-fast{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 20s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-_r_1ps_ .error-icon{fill:rgb(243, 243, 243);}#chatgpt-mermaid-_r_1ps_ .error-text{fill:rgb(13, 13, 13);stroke:rgb(13, 13, 13);}#chatgpt-mermaid-_r_1ps_ .edge-thickness-normal{stroke-width:1px;}#chatgpt-mermaid-_r_1ps_ .edge-thickness-thick{stroke-width:3.5px;}#chatgpt-mermaid-_r_1ps_ .edge-pattern-solid{stroke-dasharray:0;}#chatgpt-mermaid-_r_1ps_ .edge-thickness-invisible{stroke-width:0;fill:none;}#chatgpt-mermaid-_r_1ps_ .edge-pattern-dashed{stroke-dasharray:3;}#chatgpt-mermaid-_r_1ps_ .edge-pattern-dotted{stroke-dasharray:2;}#chatgpt-mermaid-_r_1ps_ .marker{fill:rgb(143, 143, 143);stroke:rgb(143, 143, 143);}#chatgpt-mermaid-_r_1ps_ .marker.cross{stroke:rgb(143, 143, 143);}#chatgpt-mermaid-_r_1ps_ svg{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;}#chatgpt-mermaid-_r_1ps_ p{margin:0;}#chatgpt-mermaid-_r_1ps_ .label{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";color:rgb(13, 13, 13);}#chatgpt-mermaid-_r_1ps_ .cluster-label text{fill:rgb(13, 13, 13);}#chatgpt-mermaid-_r_1ps_ .cluster-label span{color:rgb(13, 13, 13);}#chatgpt-mermaid-_r_1ps_ .cluster-label span p{background-color:transparent;}#chatgpt-mermaid-_r_1ps_ .label text,#chatgpt-mermaid-_r_1ps_ span{fill:rgb(13, 13, 13);color:rgb(13, 13, 13);}#chatgpt-mermaid-_r_1ps_ .node rect,#chatgpt-mermaid-_r_1ps_ .node circle,#chatgpt-mermaid-_r_1ps_ .node ellipse,#chatgpt-mermaid-_r_1ps_ .node polygon,#chatgpt-mermaid-_r_1ps_ .node path{fill:rgb(251, 245, 223);stroke:rgb(248, 212, 93);stroke-width:1px;}#chatgpt-mermaid-_r_1ps_ .rough-node .label text,#chatgpt-mermaid-_r_1ps_ .node .label text,#chatgpt-mermaid-_r_1ps_ .image-shape .label,#chatgpt-mermaid-_r_1ps_ .icon-shape .label{text-anchor:middle;}#chatgpt-mermaid-_r_1ps_ .node .katex path{fill:#000;stroke:#000;stroke-width:1px;}#chatgpt-mermaid-_r_1ps_ .rough-node .label,#chatgpt-mermaid-_r_1ps_ .node .label,#chatgpt-mermaid-_r_1ps_ .image-shape .label,#chatgpt-mermaid-_r_1ps_ .icon-shape .label{text-align:center;}#chatgpt-mermaid-_r_1ps_ .node.clickable{cursor:pointer;}#chatgpt-mermaid-_r_1ps_ .root .anchor path{fill:rgb(143, 143, 143)!important;stroke-width:0;stroke:rgb(143, 143, 143);}#chatgpt-mermaid-_r_1ps_ .arrowheadPath{fill:rgb(143, 143, 143);}#chatgpt-mermaid-_r_1ps_ .edgePath .path{stroke:rgb(143, 143, 143);stroke-width:1px;}#chatgpt-mermaid-_r_1ps_ .flowchart-link{stroke:rgb(143, 143, 143);fill:none;}#chatgpt-mermaid-_r_1ps_ .edgeLabel{background-color:rgb(252, 252, 252);text-align:center;}#chatgpt-mermaid-_r_1ps_ .edgeLabel p{background-color:rgb(252, 252, 252);}#chatgpt-mermaid-_r_1ps_ .edgeLabel rect{opacity:0.5;background-color:rgb(252, 252, 252);fill:rgb(252, 252, 252);}#chatgpt-mermaid-_r_1ps_ .labelBkg{background-color:rgba(252, 252, 252, 0.5);}#chatgpt-mermaid-_r_1ps_ .cluster rect{fill:rgb(243, 243, 243);stroke:rgba(0, 0, 0, 0.1);stroke-width:1px;}#chatgpt-mermaid-_r_1ps_ .cluster text{fill:rgb(13, 13, 13);}#chatgpt-mermaid-_r_1ps_ .cluster span{color:rgb(13, 13, 13);}#chatgpt-mermaid-_r_1ps_ div.mermaidTooltip{position:absolute;text-align:center;max-width:200px;padding:2px;font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:12px;background:rgb(243, 243, 243);border:1px solid rgba(0, 0, 0, 0.1);border-radius:2px;pointer-events:none;z-index:100;}#chatgpt-mermaid-_r_1ps_ .flowchartTitleText{text-anchor:middle;font-size:18px;fill:rgb(13, 13, 13);}#chatgpt-mermaid-_r_1ps_ rect.text{fill:none;stroke-width:0;}#chatgpt-mermaid-_r_1ps_ .icon-shape,#chatgpt-mermaid-_r_1ps_ .image-shape{background-color:rgb(252, 252, 252);text-align:center;}#chatgpt-mermaid-_r_1ps_ .icon-shape p,#chatgpt-mermaid-_r_1ps_ .image-shape p{background-color:rgb(252, 252, 252);padding:2px;}#chatgpt-mermaid-_r_1ps_ .icon-shape .label rect,#chatgpt-mermaid-_r_1ps_ .image-shape .label rect{opacity:0.5;background-color:rgb(252, 252, 252);fill:rgb(252, 252, 252);}#chatgpt-mermaid-_r_1ps_ .label-icon{display:inline-block;height:1em;overflow:visible;vertical-align:-0.125em;}#chatgpt-mermaid-_r_1ps_ .node .label-icon path{fill:currentColor;stroke:revert;stroke-width:revert;}#chatgpt-mermaid-_r_1ps_ .node .neo-node{stroke:rgb(248, 212, 93);}#chatgpt-mermaid-_r_1ps_ [data-look="neo"].node rect,#chatgpt-mermaid-_r_1ps_ [data-look="neo"].cluster rect,#chatgpt-mermaid-_r_1ps_ [data-look="neo"].node polygon{stroke:url(#chatgpt-mermaid-_r_1ps_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_1ps_ [data-look="neo"].swimlane.cluster rect{filter:none;}#chatgpt-mermaid-_r_1ps_ [data-look="neo"].node path{stroke:url(#chatgpt-mermaid-_r_1ps_-gradient);stroke-width:1px;}#chatgpt-mermaid-_r_1ps_ [data-look="neo"].node .outer-path{filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_1ps_ [data-look="neo"].node .neo-line path{stroke:rgb(248, 212, 93);filter:none;}#chatgpt-mermaid-_r_1ps_ [data-look="neo"].node circle{stroke:url(#chatgpt-mermaid-_r_1ps_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_1ps_ [data-look="neo"].node circle .state-start{fill:#000000;}#chatgpt-mermaid-_r_1ps_ [data-look="neo"].icon-shape .icon{fill:url(#chatgpt-mermaid-_r_1ps_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_1ps_ [data-look="neo"].icon-shape .icon-neo path{stroke:url(#chatgpt-mermaid-_r_1ps_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_1ps_ .node text{font-size:14px;font-weight:600;letter-spacing:normal;fill:rgb(110, 84, 0);}#chatgpt-mermaid-_r_1ps_ .edgeLabels text{font-size:13px;font-weight:600;letter-spacing:-0.08px;fill:rgb(110, 84, 0);}#chatgpt-mermaid-_r_1ps_ .node tspan[font-weight="normal"],#chatgpt-mermaid-_r_1ps_ .edgeLabels tspan[font-weight="normal"]{font-weight:600;}#chatgpt-mermaid-_r_1ps_ .edgeLabel .label rect{opacity:1;rx:13px;ry:13px;fill:rgb(255, 251, 237);stroke:rgb(229, 221, 195);stroke-width:1px;}#chatgpt-mermaid-_r_1ps_ .node rect,#chatgpt-mermaid-_r_1ps_ .node circle,#chatgpt-mermaid-_r_1ps_ .node ellipse,#chatgpt-mermaid-_r_1ps_ .node polygon,#chatgpt-mermaid-_r_1ps_ .node path{fill:rgb(255, 246, 217);stroke:rgba(0, 0, 0, 0.1);stroke-width:1px;}#chatgpt-mermaid-_r_1ps_ .node rect{rx:16px;ry:16px;}#chatgpt-mermaid-_r_1ps_ .mermaid-decision .label-container{fill:rgb(255, 251, 237);stroke:rgb(229, 221, 195);stroke-dasharray:2,2;}#chatgpt-mermaid-_r_1ps_ .edgePaths .flowchart-link{stroke:rgb(143, 143, 143);stroke-width:1px;stroke-linecap:round;stroke-linejoin:round;}#chatgpt-mermaid-_r_1ps_ .marker{fill:rgb(143, 143, 143);stroke:rgb(143, 143, 143);}#chatgpt-mermaid-_r_1ps_ :root{--mermaid-font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";}Utility GridMV SwitchgearTransformerLV Main SwitchgearUPSPDURPP / BuswayIT RackGenerator




Diagram tersebut hanya contoh konseptual. Konfigurasi aktual dapat menggunakan beberapa jalur distribusi, transformer, UPS, dan generator sesuai desain proyek.
9.3 Utility Supply
Utility Supply adalah sumber energi listrik dari penyedia tenaga listrik.

Sumber ini menjadi suplai normal bagi fasilitas, sesuai konfigurasi proyek.
9.4 Transformer
Transformer merupakan equipment yang mengubah tingkat tegangan listrik melalui prinsip induksi elektromagnetik.

Dalam Data Center, transformer dapat digunakan untuk menurunkan tegangan dari distribusi menengah ke tegangan rendah.
9.5 Generator
Generator menyediakan sumber listrik alternatif ketika sumber normal mengalami gangguan atau ketika dibutuhkan berdasarkan filosofi operasi.

Generator merupakan bagian penting dari sistem backup power.
9.6 ATS — Automatic Transfer Switch
ATS merupakan perangkat yang mengalihkan sumber suplai listrik sesuai logika dan konfigurasi yang dirancang.

Contohnya, sistem dapat mengalihkan sumber dari utility ke generator.

Tidak semua konfigurasi menggunakan ATS dengan cara yang sama. Beberapa proyek menggunakan switchgear dan sistem kontrol transfer yang lebih kompleks.
9.7 UPS — Uninterruptible Power Supply
UPS merupakan sistem yang dirancang untuk menyediakan suplai listrik tanpa jeda yang tidak dapat diterima oleh beban ketika terjadi gangguan sumber normal.

Fungsi utama UPS:
- Menjaga kontinuitas suplai listrik.
- Menyediakan energi dari baterai ketika sumber normal terganggu.
- Mengondisikan kualitas daya sesuai desain.
- Mendukung perpindahan sumber energi sesuai filosofi sistem.
9.8 Battery Bank
Battery Bank menyediakan energi DC untuk mendukung UPS atau sistem lain sesuai desain.

Pada UPS, baterai menjadi sumber energi sementara ketika suplai normal tidak tersedia.
9.9 Switchgear
Switchgear merupakan perangkat untuk switching, proteksi, isolasi, dan pengendalian distribusi tenaga listrik.

Contohnya:
- Circuit breaker.
- Protection relay.
- Busbar.
- Isolating device.
- Metering device.
9.10 PDU — Power Distribution Unit
PDU merupakan equipment yang mendistribusikan daya listrik ke beban downstream.

Dalam Data Center, PDU dapat memiliki fungsi monitoring dan pengukuran sesuai tipe dan desainnya.
9.11 Redundancy
Redundancy merupakan konsep menyediakan kapasitas atau jalur alternatif untuk mengurangi dampak kegagalan.

Contoh:
- N.
- N+1.
- 2N.
- Distributed Redundant.
Konfigurasi redundancy tidak otomatis menjamin availability. Hasilnya juga bergantung pada independensi jalur, common points of failure, proteksi, kontrol, pemeliharaan, dan prosedur operasi.
9.12 Latihan Modul 09
1. Apa fungsi transformer?
2. Apa fungsi generator?
3. Apa fungsi ATS?
4. Mengapa Data Center menggunakan UPS?
5. Apa perbedaan N+1 dan 2N?
6. Apa fungsi PDU?
MODUL 10 — MECHANICAL SYSTEM ARCHITECTURE
10.1 Pengertian Mechanical Infrastructure
Mechanical Infrastructure dalam Data Center terutama berkaitan dengan pengendalian temperatur dan kondisi lingkungan.

Server menghasilkan panas ketika beroperasi.

Apabila panas tidak dibuang secara efektif, temperatur equipment dapat meningkat dan memengaruhi keandalan operasional.
10.2 Tujuan Cooling System
Cooling System bertujuan:
1. Mengambil panas dari ruang IT.
2. Memindahkan panas melalui media pendingin.
3. Membuang panas ke lingkungan atau sistem heat rejection.
4. Menjaga kondisi termal sesuai design criteria.
5. Mendukung kontinuitas operasi Data Center.
10.3 Komponen Utama
Equipment	Fungsi
Chiller	Menghasilkan chilled water
Cooling Tower	Membantu membuang panas pada sistem yang menggunakannya
Pump	Mengalirkan fluida
CRAH	Mengolah udara menggunakan chilled water coil
CRAC	Unit pendingin ruang yang umumnya menggunakan siklus refrigerasi langsung
AHU	Mengolah dan mendistribusikan udara
Heat Exchanger	Memindahkan panas antar-media
Pipework	Menyalurkan fluida
Cooling Coil	Memindahkan panas antara udara dan fluida
10.4 Gambaran Chilled Water System
#chatgpt-mermaid-_r_1q3_{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;fill:rgb(13, 13, 13);}@keyframes edge-animation-frame{from{stroke-dashoffset:0;}}@keyframes dash{to{stroke-dashoffset:0;}}#chatgpt-mermaid-_r_1q3_ .edge-animation-slow{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 50s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-_r_1q3_ .edge-animation-fast{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 20s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-_r_1q3_ .error-icon{fill:rgb(243, 243, 243);}#chatgpt-mermaid-_r_1q3_ .error-text{fill:rgb(13, 13, 13);stroke:rgb(13, 13, 13);}#chatgpt-mermaid-_r_1q3_ .edge-thickness-normal{stroke-width:1px;}#chatgpt-mermaid-_r_1q3_ .edge-thickness-thick{stroke-width:3.5px;}#chatgpt-mermaid-_r_1q3_ .edge-pattern-solid{stroke-dasharray:0;}#chatgpt-mermaid-_r_1q3_ .edge-thickness-invisible{stroke-width:0;fill:none;}#chatgpt-mermaid-_r_1q3_ .edge-pattern-dashed{stroke-dasharray:3;}#chatgpt-mermaid-_r_1q3_ .edge-pattern-dotted{stroke-dasharray:2;}#chatgpt-mermaid-_r_1q3_ .marker{fill:rgb(143, 143, 143);stroke:rgb(143, 143, 143);}#chatgpt-mermaid-_r_1q3_ .marker.cross{stroke:rgb(143, 143, 143);}#chatgpt-mermaid-_r_1q3_ svg{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;}#chatgpt-mermaid-_r_1q3_ p{margin:0;}#chatgpt-mermaid-_r_1q3_ .label{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";color:rgb(13, 13, 13);}#chatgpt-mermaid-_r_1q3_ .cluster-label text{fill:rgb(13, 13, 13);}#chatgpt-mermaid-_r_1q3_ .cluster-label span{color:rgb(13, 13, 13);}#chatgpt-mermaid-_r_1q3_ .cluster-label span p{background-color:transparent;}#chatgpt-mermaid-_r_1q3_ .label text,#chatgpt-mermaid-_r_1q3_ span{fill:rgb(13, 13, 13);color:rgb(13, 13, 13);}#chatgpt-mermaid-_r_1q3_ .node rect,#chatgpt-mermaid-_r_1q3_ .node circle,#chatgpt-mermaid-_r_1q3_ .node ellipse,#chatgpt-mermaid-_r_1q3_ .node polygon,#chatgpt-mermaid-_r_1q3_ .node path{fill:rgb(251, 245, 223);stroke:rgb(248, 212, 93);stroke-width:1px;}#chatgpt-mermaid-_r_1q3_ .rough-node .label text,#chatgpt-mermaid-_r_1q3_ .node .label text,#chatgpt-mermaid-_r_1q3_ .image-shape .label,#chatgpt-mermaid-_r_1q3_ .icon-shape .label{text-anchor:middle;}#chatgpt-mermaid-_r_1q3_ .node .katex path{fill:#000;stroke:#000;stroke-width:1px;}#chatgpt-mermaid-_r_1q3_ .rough-node .label,#chatgpt-mermaid-_r_1q3_ .node .label,#chatgpt-mermaid-_r_1q3_ .image-shape .label,#chatgpt-mermaid-_r_1q3_ .icon-shape .label{text-align:center;}#chatgpt-mermaid-_r_1q3_ .node.clickable{cursor:pointer;}#chatgpt-mermaid-_r_1q3_ .root .anchor path{fill:rgb(143, 143, 143)!important;stroke-width:0;stroke:rgb(143, 143, 143);}#chatgpt-mermaid-_r_1q3_ .arrowheadPath{fill:rgb(143, 143, 143);}#chatgpt-mermaid-_r_1q3_ .edgePath .path{stroke:rgb(143, 143, 143);stroke-width:1px;}#chatgpt-mermaid-_r_1q3_ .flowchart-link{stroke:rgb(143, 143, 143);fill:none;}#chatgpt-mermaid-_r_1q3_ .edgeLabel{background-color:rgb(252, 252, 252);text-align:center;}#chatgpt-mermaid-_r_1q3_ .edgeLabel p{background-color:rgb(252, 252, 252);}#chatgpt-mermaid-_r_1q3_ .edgeLabel rect{opacity:0.5;background-color:rgb(252, 252, 252);fill:rgb(252, 252, 252);}#chatgpt-mermaid-_r_1q3_ .labelBkg{background-color:rgba(252, 252, 252, 0.5);}#chatgpt-mermaid-_r_1q3_ .cluster rect{fill:rgb(243, 243, 243);stroke:rgba(0, 0, 0, 0.1);stroke-width:1px;}#chatgpt-mermaid-_r_1q3_ .cluster text{fill:rgb(13, 13, 13);}#chatgpt-mermaid-_r_1q3_ .cluster span{color:rgb(13, 13, 13);}#chatgpt-mermaid-_r_1q3_ div.mermaidTooltip{position:absolute;text-align:center;max-width:200px;padding:2px;font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:12px;background:rgb(243, 243, 243);border:1px solid rgba(0, 0, 0, 0.1);border-radius:2px;pointer-events:none;z-index:100;}#chatgpt-mermaid-_r_1q3_ .flowchartTitleText{text-anchor:middle;font-size:18px;fill:rgb(13, 13, 13);}#chatgpt-mermaid-_r_1q3_ rect.text{fill:none;stroke-width:0;}#chatgpt-mermaid-_r_1q3_ .icon-shape,#chatgpt-mermaid-_r_1q3_ .image-shape{background-color:rgb(252, 252, 252);text-align:center;}#chatgpt-mermaid-_r_1q3_ .icon-shape p,#chatgpt-mermaid-_r_1q3_ .image-shape p{background-color:rgb(252, 252, 252);padding:2px;}#chatgpt-mermaid-_r_1q3_ .icon-shape .label rect,#chatgpt-mermaid-_r_1q3_ .image-shape .label rect{opacity:0.5;background-color:rgb(252, 252, 252);fill:rgb(252, 252, 252);}#chatgpt-mermaid-_r_1q3_ .label-icon{display:inline-block;height:1em;overflow:visible;vertical-align:-0.125em;}#chatgpt-mermaid-_r_1q3_ .node .label-icon path{fill:currentColor;stroke:revert;stroke-width:revert;}#chatgpt-mermaid-_r_1q3_ .node .neo-node{stroke:rgb(248, 212, 93);}#chatgpt-mermaid-_r_1q3_ [data-look="neo"].node rect,#chatgpt-mermaid-_r_1q3_ [data-look="neo"].cluster rect,#chatgpt-mermaid-_r_1q3_ [data-look="neo"].node polygon{stroke:url(#chatgpt-mermaid-_r_1q3_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_1q3_ [data-look="neo"].swimlane.cluster rect{filter:none;}#chatgpt-mermaid-_r_1q3_ [data-look="neo"].node path{stroke:url(#chatgpt-mermaid-_r_1q3_-gradient);stroke-width:1px;}#chatgpt-mermaid-_r_1q3_ [data-look="neo"].node .outer-path{filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_1q3_ [data-look="neo"].node .neo-line path{stroke:rgb(248, 212, 93);filter:none;}#chatgpt-mermaid-_r_1q3_ [data-look="neo"].node circle{stroke:url(#chatgpt-mermaid-_r_1q3_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_1q3_ [data-look="neo"].node circle .state-start{fill:#000000;}#chatgpt-mermaid-_r_1q3_ [data-look="neo"].icon-shape .icon{fill:url(#chatgpt-mermaid-_r_1q3_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_1q3_ [data-look="neo"].icon-shape .icon-neo path{stroke:url(#chatgpt-mermaid-_r_1q3_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_1q3_ .node text{font-size:14px;font-weight:600;letter-spacing:normal;fill:rgb(110, 84, 0);}#chatgpt-mermaid-_r_1q3_ .edgeLabels text{font-size:13px;font-weight:600;letter-spacing:-0.08px;fill:rgb(110, 84, 0);}#chatgpt-mermaid-_r_1q3_ .node tspan[font-weight="normal"],#chatgpt-mermaid-_r_1q3_ .edgeLabels tspan[font-weight="normal"]{font-weight:600;}#chatgpt-mermaid-_r_1q3_ .edgeLabel .label rect{opacity:1;rx:13px;ry:13px;fill:rgb(255, 251, 237);stroke:rgb(229, 221, 195);stroke-width:1px;}#chatgpt-mermaid-_r_1q3_ .node rect,#chatgpt-mermaid-_r_1q3_ .node circle,#chatgpt-mermaid-_r_1q3_ .node ellipse,#chatgpt-mermaid-_r_1q3_ .node polygon,#chatgpt-mermaid-_r_1q3_ .node path{fill:rgb(255, 246, 217);stroke:rgba(0, 0, 0, 0.1);stroke-width:1px;}#chatgpt-mermaid-_r_1q3_ .node rect{rx:16px;ry:16px;}#chatgpt-mermaid-_r_1q3_ .mermaid-decision .label-container{fill:rgb(255, 251, 237);stroke:rgb(229, 221, 195);stroke-dasharray:2,2;}#chatgpt-mermaid-_r_1q3_ .edgePaths .flowchart-link{stroke:rgb(143, 143, 143);stroke-width:1px;stroke-linecap:round;stroke-linejoin:round;}#chatgpt-mermaid-_r_1q3_ .marker{fill:rgb(143, 143, 143);stroke:rgb(143, 143, 143);}#chatgpt-mermaid-_r_1q3_ :root{--mermaid-font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";}ChillerChilled Water SupplyCRAH Cooling CoilAir Cooled for IT RoomChilled Water Return




Diagram ini merupakan penyederhanaan. Sistem aktual dapat memiliki primary/secondary pump, buffer tank, bypass, heat exchanger, dan konfigurasi lain.
10.5 CRAH
CRAH merupakan singkatan dari Computer Room Air Handler.

CRAH umumnya menggunakan chilled water coil untuk mendinginkan udara.

Prinsip sederhananya:
1. Udara panas dari ruang IT masuk ke unit.
2. Udara melewati cooling coil.
3. Panas berpindah ke chilled water.
4. Udara yang lebih dingin didistribusikan kembali ke ruang IT.
10.6 CRAC
CRAC merupakan singkatan dari Computer Room Air Conditioner.

CRAC umumnya menggunakan sistem refrigerasi langsung atau Direct Expansion (DX), meskipun konfigurasi produk dapat berbeda.

Perbedaan utama CRAH dan CRAC secara umum:
Aspek	CRAH	CRAC
Media pendingin coil	Chilled water	Refrigerant pada DX
Sumber pendinginan	Chiller plant	Refrigeration circuit
Komponen terkait	Chiller, pump, piping	Compressor, condenser, evaporator
Fungsi	Mengolah udara ruang IT	Mengolah udara ruang IT
10.7 Airflow Management
Airflow Management merupakan pengelolaan aliran udara dalam ruang Data Center.

Konsep yang sering digunakan:
- Hot Aisle.
- Cold Aisle.
- Hot Aisle Containment.
- Cold Aisle Containment.
- Raised Floor.
- Overhead Cooling Distribution.
Tujuannya adalah mengurangi pencampuran udara panas dan dingin serta meningkatkan efektivitas pendinginan.
10.8 Latihan Modul 10
1. Mengapa Data Center membutuhkan cooling system?
2. Apa fungsi chiller?
3. Apa perbedaan CRAH dan CRAC?
4. Apa fungsi cooling tower?
5. Apa yang dimaksud Hot Aisle dan Cold Aisle?
6. Mengapa airflow management penting?
MODUL 11 — PLUMBING & WATER SYSTEM ARCHITECTURE
11.1 Pengertian Plumbing Infrastructure
Plumbing Infrastructure merupakan sistem perpipaan yang berkaitan dengan penyediaan, distribusi, dan pembuangan air maupun fluida sesuai scope proyek.

Dalam Data Center, sistem ini dapat mencakup:
- Domestic water.
- Drainage.
- Sanitary system.
- Sump system.
- Water storage.
- Water supply.
- Fire protection piping, sesuai pembagian scope.
11.2 Water Supply System
Water Supply System merupakan sistem penyediaan dan distribusi air.

Komponen yang dapat ditemukan:
- Water tank.
- Transfer pump.
- Booster pump.
- Distribution piping.
- Valve.
- Pressure control equipment.
11.3 Drainage System
Drainage System berfungsi mengalirkan air buangan dari area tertentu menuju titik pembuangan yang dirancang.

Komponen yang dapat ditemukan:
- Floor drain.
- Drainage pipe.
- Sump pit.
- Sump pump.
- Discharge piping.
11.4 Sump Pump
Sump Pump merupakan pompa yang digunakan untuk memindahkan air yang terkumpul di sump pit menuju titik pembuangan.

Equipment ini penting untuk membantu mengendalikan akumulasi air pada area yang dilindungi oleh sistem drainase.
11.5 Hubungan Plumbing dan Mechanical
Pada sebagian desain Data Center, sistem mechanical menggunakan distribusi chilled water.

Sistem tersebut melibatkan:
- Piping.
- Pump.
- Valve.
- Flow meter.
- Pressure instrument.
- Heat exchanger.
Pembagian tanggung jawab antara Mechanical dan Plumbing harus mengikuti scope proyek. Jangan menganggap semua sistem air otomatis masuk satu disiplin.
11.6 Latihan Modul 11
1. Apa fungsi water supply system?
2. Apa fungsi drainage system?
3. Apa fungsi sump pump?
4. Mengapa sistem drainase penting di Data Center?
5. Apa hubungan sistem perpipaan dengan cooling system?
MODUL 12 — CONTROLS, BMS, EPMS & SYSTEM INTERFACES
12.1 Pengertian Control System
Control System merupakan sistem yang digunakan untuk memantau, mengendalikan, dan mengatur operasi equipment.

Dalam Data Center, control system berperan penting karena banyak equipment harus bekerja secara otomatis berdasarkan kondisi dan logika tertentu.
12.2 BMS — Building Management System
BMS digunakan untuk memantau dan mengelola sistem fasilitas gedung.

Dalam Data Center, BMS dapat memantau:
- HVAC.
- Temperature.
- Humidity.
- Pump status.
- Fan status.
- Water leak detection.
- Alarm.
- Equipment status.
Scope BMS bergantung pada arsitektur proyek.
12.3 EPMS — Electrical Power Monitoring System
EPMS digunakan untuk memantau kondisi sistem kelistrikan.

Informasi yang dapat dipantau:
- Voltage.
- Current.
- Frequency.
- Power.
- Power factor.
- Energy consumption.
- Breaker status.
- Electrical alarm.
12.4 BMS vs EPMS
Aspek	BMS	EPMS
Fokus	Building/facility systems	Electrical power systems
Monitoring	HVAC dan fasilitas	Distribusi listrik
Data	Temperature, humidity, status	Voltage, current, power
Alarm	HVAC/facility alarm	Electrical alarm
12.5 Sensor dan Actuator
Sensor merupakan perangkat yang mendeteksi kondisi fisik atau proses.

Contoh:
- Temperature sensor.
- Pressure transmitter.
- Flow meter.
- Humidity sensor.
- Water leak detector.
Actuator merupakan perangkat yang menghasilkan tindakan berdasarkan sinyal kontrol.

Contoh:
- Motorized valve.
- Damper actuator.
- Control valve.
- Motor starter.
12.6 Interlock
Interlock merupakan logika atau mekanisme yang mencegah atau mengatur suatu tindakan berdasarkan kondisi tertentu.

Contoh:

Sistem dapat dirancang agar suatu equipment tidak dapat beroperasi ketika prasyarat keselamatan atau kondisi operasional tertentu belum terpenuhi.
12.7 Sequence of Operation
Sequence of Operation menjelaskan urutan tindakan dan respons sistem dalam kondisi operasi tertentu.

Contoh sederhana:
#chatgpt-mermaid-_r_1qa_{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;fill:rgb(13, 13, 13);}@keyframes edge-animation-frame{from{stroke-dashoffset:0;}}@keyframes dash{to{stroke-dashoffset:0;}}#chatgpt-mermaid-_r_1qa_ .edge-animation-slow{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 50s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-_r_1qa_ .edge-animation-fast{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 20s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-_r_1qa_ .error-icon{fill:rgb(243, 243, 243);}#chatgpt-mermaid-_r_1qa_ .error-text{fill:rgb(13, 13, 13);stroke:rgb(13, 13, 13);}#chatgpt-mermaid-_r_1qa_ .edge-thickness-normal{stroke-width:1px;}#chatgpt-mermaid-_r_1qa_ .edge-thickness-thick{stroke-width:3.5px;}#chatgpt-mermaid-_r_1qa_ .edge-pattern-solid{stroke-dasharray:0;}#chatgpt-mermaid-_r_1qa_ .edge-thickness-invisible{stroke-width:0;fill:none;}#chatgpt-mermaid-_r_1qa_ .edge-pattern-dashed{stroke-dasharray:3;}#chatgpt-mermaid-_r_1qa_ .edge-pattern-dotted{stroke-dasharray:2;}#chatgpt-mermaid-_r_1qa_ .marker{fill:rgb(143, 143, 143);stroke:rgb(143, 143, 143);}#chatgpt-mermaid-_r_1qa_ .marker.cross{stroke:rgb(143, 143, 143);}#chatgpt-mermaid-_r_1qa_ svg{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;}#chatgpt-mermaid-_r_1qa_ p{margin:0;}#chatgpt-mermaid-_r_1qa_ .label{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";color:rgb(13, 13, 13);}#chatgpt-mermaid-_r_1qa_ .cluster-label text{fill:rgb(13, 13, 13);}#chatgpt-mermaid-_r_1qa_ .cluster-label span{color:rgb(13, 13, 13);}#chatgpt-mermaid-_r_1qa_ .cluster-label span p{background-color:transparent;}#chatgpt-mermaid-_r_1qa_ .label text,#chatgpt-mermaid-_r_1qa_ span{fill:rgb(13, 13, 13);color:rgb(13, 13, 13);}#chatgpt-mermaid-_r_1qa_ .node rect,#chatgpt-mermaid-_r_1qa_ .node circle,#chatgpt-mermaid-_r_1qa_ .node ellipse,#chatgpt-mermaid-_r_1qa_ .node polygon,#chatgpt-mermaid-_r_1qa_ .node path{fill:rgb(251, 245, 223);stroke:rgb(248, 212, 93);stroke-width:1px;}#chatgpt-mermaid-_r_1qa_ .rough-node .label text,#chatgpt-mermaid-_r_1qa_ .node .label text,#chatgpt-mermaid-_r_1qa_ .image-shape .label,#chatgpt-mermaid-_r_1qa_ .icon-shape .label{text-anchor:middle;}#chatgpt-mermaid-_r_1qa_ .node .katex path{fill:#000;stroke:#000;stroke-width:1px;}#chatgpt-mermaid-_r_1qa_ .rough-node .label,#chatgpt-mermaid-_r_1qa_ .node .label,#chatgpt-mermaid-_r_1qa_ .image-shape .label,#chatgpt-mermaid-_r_1qa_ .icon-shape .label{text-align:center;}#chatgpt-mermaid-_r_1qa_ .node.clickable{cursor:pointer;}#chatgpt-mermaid-_r_1qa_ .root .anchor path{fill:rgb(143, 143, 143)!important;stroke-width:0;stroke:rgb(143, 143, 143);}#chatgpt-mermaid-_r_1qa_ .arrowheadPath{fill:rgb(143, 143, 143);}#chatgpt-mermaid-_r_1qa_ .edgePath .path{stroke:rgb(143, 143, 143);stroke-width:1px;}#chatgpt-mermaid-_r_1qa_ .flowchart-link{stroke:rgb(143, 143, 143);fill:none;}#chatgpt-mermaid-_r_1qa_ .edgeLabel{background-color:rgb(252, 252, 252);text-align:center;}#chatgpt-mermaid-_r_1qa_ .edgeLabel p{background-color:rgb(252, 252, 252);}#chatgpt-mermaid-_r_1qa_ .edgeLabel rect{opacity:0.5;background-color:rgb(252, 252, 252);fill:rgb(252, 252, 252);}#chatgpt-mermaid-_r_1qa_ .labelBkg{background-color:rgba(252, 252, 252, 0.5);}#chatgpt-mermaid-_r_1qa_ .cluster rect{fill:rgb(243, 243, 243);stroke:rgba(0, 0, 0, 0.1);stroke-width:1px;}#chatgpt-mermaid-_r_1qa_ .cluster text{fill:rgb(13, 13, 13);}#chatgpt-mermaid-_r_1qa_ .cluster span{color:rgb(13, 13, 13);}#chatgpt-mermaid-_r_1qa_ div.mermaidTooltip{position:absolute;text-align:center;max-width:200px;padding:2px;font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:12px;background:rgb(243, 243, 243);border:1px solid rgba(0, 0, 0, 0.1);border-radius:2px;pointer-events:none;z-index:100;}#chatgpt-mermaid-_r_1qa_ .flowchartTitleText{text-anchor:middle;font-size:18px;fill:rgb(13, 13, 13);}#chatgpt-mermaid-_r_1qa_ rect.text{fill:none;stroke-width:0;}#chatgpt-mermaid-_r_1qa_ .icon-shape,#chatgpt-mermaid-_r_1qa_ .image-shape{background-color:rgb(252, 252, 252);text-align:center;}#chatgpt-mermaid-_r_1qa_ .icon-shape p,#chatgpt-mermaid-_r_1qa_ .image-shape p{background-color:rgb(252, 252, 252);padding:2px;}#chatgpt-mermaid-_r_1qa_ .icon-shape .label rect,#chatgpt-mermaid-_r_1qa_ .image-shape .label rect{opacity:0.5;background-color:rgb(252, 252, 252);fill:rgb(252, 252, 252);}#chatgpt-mermaid-_r_1qa_ .label-icon{display:inline-block;height:1em;overflow:visible;vertical-align:-0.125em;}#chatgpt-mermaid-_r_1qa_ .node .label-icon path{fill:currentColor;stroke:revert;stroke-width:revert;}#chatgpt-mermaid-_r_1qa_ .node .neo-node{stroke:rgb(248, 212, 93);}#chatgpt-mermaid-_r_1qa_ [data-look="neo"].node rect,#chatgpt-mermaid-_r_1qa_ [data-look="neo"].cluster rect,#chatgpt-mermaid-_r_1qa_ [data-look="neo"].node polygon{stroke:url(#chatgpt-mermaid-_r_1qa_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_1qa_ [data-look="neo"].swimlane.cluster rect{filter:none;}#chatgpt-mermaid-_r_1qa_ [data-look="neo"].node path{stroke:url(#chatgpt-mermaid-_r_1qa_-gradient);stroke-width:1px;}#chatgpt-mermaid-_r_1qa_ [data-look="neo"].node .outer-path{filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_1qa_ [data-look="neo"].node .neo-line path{stroke:rgb(248, 212, 93);filter:none;}#chatgpt-mermaid-_r_1qa_ [data-look="neo"].node circle{stroke:url(#chatgpt-mermaid-_r_1qa_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_1qa_ [data-look="neo"].node circle .state-start{fill:#000000;}#chatgpt-mermaid-_r_1qa_ [data-look="neo"].icon-shape .icon{fill:url(#chatgpt-mermaid-_r_1qa_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_1qa_ [data-look="neo"].icon-shape .icon-neo path{stroke:url(#chatgpt-mermaid-_r_1qa_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_1qa_ .node text{font-size:14px;font-weight:600;letter-spacing:normal;fill:rgb(110, 84, 0);}#chatgpt-mermaid-_r_1qa_ .edgeLabels text{font-size:13px;font-weight:600;letter-spacing:-0.08px;fill:rgb(110, 84, 0);}#chatgpt-mermaid-_r_1qa_ .node tspan[font-weight="normal"],#chatgpt-mermaid-_r_1qa_ .edgeLabels tspan[font-weight="normal"]{font-weight:600;}#chatgpt-mermaid-_r_1qa_ .edgeLabel .label rect{opacity:1;rx:13px;ry:13px;fill:rgb(255, 251, 237);stroke:rgb(229, 221, 195);stroke-width:1px;}#chatgpt-mermaid-_r_1qa_ .node rect,#chatgpt-mermaid-_r_1qa_ .node circle,#chatgpt-mermaid-_r_1qa_ .node ellipse,#chatgpt-mermaid-_r_1qa_ .node polygon,#chatgpt-mermaid-_r_1qa_ .node path{fill:rgb(255, 246, 217);stroke:rgba(0, 0, 0, 0.1);stroke-width:1px;}#chatgpt-mermaid-_r_1qa_ .node rect{rx:16px;ry:16px;}#chatgpt-mermaid-_r_1qa_ .mermaid-decision .label-container{fill:rgb(255, 251, 237);stroke:rgb(229, 221, 195);stroke-dasharray:2,2;}#chatgpt-mermaid-_r_1qa_ .edgePaths .flowchart-link{stroke:rgb(143, 143, 143);stroke-width:1px;stroke-linecap:round;stroke-linejoin:round;}#chatgpt-mermaid-_r_1qa_ .marker{fill:rgb(143, 143, 143);stroke:rgb(143, 143, 143);}#chatgpt-mermaid-_r_1qa_ :root{--mermaid-font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";}Normal OperationUtility Available?Continue Normal SupplyUPS Supports Critical LoadGenerator Start CommandGenerator Available?Transfer According to DesignAlarm / Defined FailureResponseYesNoYesNo




Diagram ini merupakan ilustrasi konsep, bukan prosedur switching. Respons sebenarnya harus mengikuti sequence of operation proyek.
12.8 Latihan Modul 12
1. Apa fungsi BMS?
2. Apa fungsi EPMS?
3. Apa perbedaan sensor dan actuator?
4. Apa yang dimaksud interlock?
5. Mengapa Sequence of Operation penting dalam Commissioning?
MODUL 13 — CX1 THEORY: FACTORY VERIFICATION
13.1 Apa Itu Cx1?
Dalam kerangka pembelajaran dokumen ini, Cx1 difokuskan pada Factory Acceptance Test (FAT) dan verifikasi equipment di pabrik.

FAT merupakan proses pemeriksaan dan pengujian equipment sebelum dikirim ke lokasi proyek.
13.2 Tujuan Cx1
Tujuan utama:
- Memastikan equipment sesuai spesifikasi pembelian.
- Memastikan karakteristik utama sesuai persyaratan.
- Memverifikasi fungsi yang disyaratkan untuk FAT.
- Mengidentifikasi ketidaksesuaian sebelum pengiriman.
- Mengurangi risiko masalah ketika equipment tiba di lokasi.
13.3 Equipment yang Dapat Menjalani FAT
Discipline	Contoh Equipment
Electrical	UPS, Transformer, Switchgear, Generator Control Panel
Mechanical	Chiller, CRAH, Pump, Cooling Tower
Plumbing	Pump Package, Water Treatment Package, Tank Package
Controls	BMS Panel, PLC Panel, Control Panel
13.4 Mengapa FAT Penting?
Bayangkan sebuah UPS sudah dikirim dan dipasang di Data Center.

Setelah tiba di lokasi, ditemukan bahwa konfigurasi atau karakteristiknya tidak sesuai persyaratan.

Kondisi tersebut dapat menyebabkan:
- Pekerjaan ulang.
- Keterlambatan proyek.
- Biaya tambahan.
- Penggantian equipment.
- Penjadwalan ulang Commissioning.
FAT bertujuan mengurangi risiko tersebut dengan memverifikasi equipment sebelum pengiriman.
13.5 FAT Tidak Sama dengan SAT
FAT	SAT
Dilaksanakan di pabrik	Dilaksanakan di lokasi
Memeriksa equipment sebelum dikirim	Memeriksa equipment setelah tiba atau terpasang sesuai scope
Fokus pada kesesuaian equipment dan factory test	Fokus pada penerimaan dan kondisi equipment di site
Menggunakan konfigurasi dan fasilitas test pabrik	Menggunakan kondisi dan persyaratan site
Definisi SAT dapat berbeda antarproyek. Scope dan prosedurnya harus diperiksa pada dokumen kontrak dan Commissioning Plan.
13.6 Output Cx1
Contoh dokumen:
- FAT Procedure.
- FAT Checklist.
- FAT Report.
- Equipment Datasheet.
- Factory Inspection Report.
- Deficiency List.
- FAT Approval Record.
13.7 Latihan Modul 13
1. Apa tujuan FAT?
2. Mengapa FAT dilakukan sebelum pengiriman?
3. Apa perbedaan FAT dan SAT?
4. Apakah FAT membuktikan instalasi di site sudah benar?
5. Apa output utama FAT?
MODUL 14 — CX2 THEORY: INSTALLATION VERIFICATION
14.1 Apa Itu Cx2?
Dalam kerangka pembelajaran ini, Cx2 difokuskan pada Installation Verification.

Tahap ini bertujuan memastikan bahwa equipment dan sistem telah diterima serta dipasang sesuai persyaratan proyek.
14.2 Tujuan Cx2
- Memastikan equipment yang diterima sesuai identitas dan spesifikasi.
- Memastikan pemasangan sesuai approved drawing.
- Memastikan instalasi memenuhi persyaratan proyek.
- Memastikan equipment tidak mengalami kerusakan yang belum ditangani.
- Memastikan dokumen dan prasyarat untuk tahapan selanjutnya tersedia.
14.3 Konsep Installation Verification
Installation Verification tidak hanya melihat apakah equipment sudah berada di tempatnya.

Commissioning perlu memahami hubungan antara:
1. Approved drawing.
2. Equipment datasheet.
3. OEM installation manual.
4. Project specification.
5. Installation requirements.
6. ITP dan inspection record.
14.4 Hubungan dengan QA/QC
Banyak aktivitas Cx2 beririsan dengan aktivitas QA/QC.

Contohnya:
- Pemeriksaan instalasi.
- Verifikasi identitas equipment.
- Verifikasi kesesuaian material.
- Pemeriksaan dokumentasi.
- Pemeriksaan status pekerjaan.
Namun, pembagian aktivitas dan tanggung jawab harus ditentukan dalam project Commissioning Plan dan ITP.
14.5 Konsep Readiness
Sebelum masuk tahap berikutnya, perlu dipastikan bahwa kondisi equipment dan instalasi telah memenuhi prasyarat yang disetujui.

Contohnya:
- Instalasi selesai sesuai scope.
- Dokumen tersedia.
- Defect kritis telah ditangani.
- Safety requirements terpenuhi.
- Prasyarat pengujian tersedia.
14.6 Output Cx2
Contoh output:
- Installation Checklist.
- Inspection Report.
- Equipment Receiving Record.
- Redline Drawing.
- Installation Deficiency Log.
- Installation Verification Report.
14.7 Latihan Modul 14
1. Apa tujuan Installation Verification?
2. Mengapa drawing revision harus diperiksa?
3. Apa hubungan Cx2 dan QA/QC?
4. Apakah equipment yang sudah terpasang otomatis siap di-start?
5. Apa output utama Cx2?
MODUL 15 — CX3 THEORY: PRE-COMMISSIONING & STARTUP
15.1 Apa Itu Cx3?
Dalam kerangka pembelajaran ini, Cx3 difokuskan pada Pre-Commissioning dan Startup.

Tahap ini bertujuan memastikan bahwa equipment telah memenuhi prasyarat untuk mulai dioperasikan dan dapat menjalani proses startup sesuai prosedur.
15.2 Pre-Commissioning
Pre-Commissioning adalah kumpulan aktivitas untuk mempersiapkan equipment atau sistem sebelum operasi awal.

Tujuannya memastikan:
- Pekerjaan instalasi telah siap.
- Prasyarat teknis telah terpenuhi.
- Pemeriksaan yang diwajibkan telah selesai.
- Sistem pendukung tersedia.
- Safety requirements terpenuhi.
- Dokumentasi tersedia.
15.3 Startup
Startup merupakan proses menjalankan equipment untuk pertama kalinya atau menjalankan equipment sesuai prosedur setelah kondisi siap.

Startup harus dilakukan oleh personel yang berwenang dan kompeten sesuai prosedur proyek serta OEM.
15.4 Mengapa Startup Penting?
Equipment yang sudah terpasang belum tentu dapat langsung dijalankan.

Contoh:

Sebuah pump telah dipasang, tetapi sistem pendukungnya mungkin belum siap.

Apabila equipment dioperasikan sebelum prasyarat terpenuhi, dapat terjadi:
- Kerusakan mechanical seal.
- Overheating.
- Abnormal vibration.
- Kegagalan bearing.
- Kerusakan motor.
- Gangguan pada sistem downstream.
15.5 Perbedaan Pre-Commissioning dan Startup
Pre-Commissioning	Startup
Memastikan kesiapan	Menjalankan equipment
Fokus pada prasyarat	Fokus pada operasi awal
Memastikan sistem siap	Membuktikan equipment dapat mulai beroperasi
Mengidentifikasi kondisi yang belum siap	Mengamati respons awal equipment
15.6 Output Cx3
Contoh:
- Pre-Commissioning Checklist.
- Startup Procedure.
- Startup Report.
- Initial Operating Data.
- Deficiency Record.
- Readiness Approval.
15.7 Latihan Modul 15
1. Apa yang dimaksud Pre-Commissioning?
2. Apa tujuan Startup?
3. Mengapa equipment tidak boleh langsung dioperasikan setelah instalasi?
4. Siapa yang berwenang melakukan startup?
5. Apa output utama Cx3?
MODUL 16 — CX4 THEORY: FUNCTIONAL PERFORMANCE TESTING
16.1 Apa Itu Cx4?
Dalam kerangka pembelajaran ini, Cx4 difokuskan pada Functional Performance Testing (FPT).

FPT bertujuan membuktikan bahwa equipment atau sistem menjalankan fungsi dan performa sesuai design intent dan persyaratan proyek.
16.2 Tujuan FPT
- Membuktikan fungsi equipment.
- Membuktikan respons terhadap kondisi operasi.
- Membuktikan performa sesuai persyaratan.
- Memverifikasi alarm dan interlock.
- Memverifikasi control sequence.
- Mengidentifikasi kekurangan sebelum IST.
16.3 Contoh FPT Electrical
Contoh fungsi yang dapat menjadi bagian dari FPT:
- UPS operating mode.
- Battery operation.
- Alarm response.
- Transfer operation.
- Generator operation.
- Protection and monitoring functions.
Pengujian aktual harus mengikuti test procedure dan safety requirements yang disetujui.
16.4 Contoh FPT Mechanical
Contoh fungsi yang dapat menjadi bagian dari FPT:
- Chiller operating mode.
- Pump operation.
- CRAH operation.
- Temperature control.
- Pressure control.
- Alarm response.
- Equipment sequencing.
16.5 Contoh FPT Plumbing
Contoh fungsi yang dapat menjadi bagian dari FPT:
- Pump operation.
- Water level control.
- Sump pump operation.
- Alarm response.
- Drainage-related controls.
16.6 Expected Result
Setiap FPT harus memiliki expected result.

Expected Result adalah kondisi atau respons yang seharusnya terjadi berdasarkan design intent, sequence of operation, dan approved procedure.

Hasil aktual dibandingkan dengan expected result.
16.7 Output Cx4
- Approved FPT Procedure.
- Functional Test Sheet.
- Actual Reading.
- Alarm and Event Record.
- Test Evidence.
- Deficiency Log.
- FPT Report.
16.8 Latihan Modul 16
1. Apa tujuan FPT?
2. Apa perbedaan FPT dan Startup?
3. Apa yang dimaksud Expected Result?
4. Mengapa alarm dan interlock perlu diverifikasi?
5. Mengapa FPT dilakukan sebelum IST?
MODUL 17 — CX5 THEORY: INTEGRATED SYSTEMS TESTING
17.1 Apa Itu Cx5?
Dalam kerangka pembelajaran ini, Cx5 difokuskan pada Integrated Systems Testing (IST).

IST merupakan pengujian untuk membuktikan bahwa beberapa sistem dapat bekerja bersama sesuai design intent dalam skenario operasi tertentu.
17.2 Mengapa IST Penting?
Setiap equipment dapat bekerja dengan baik ketika diuji sendiri.

Namun, hal tersebut belum membuktikan bahwa semua sistem dapat bekerja dengan baik ketika terjadi kondisi yang memengaruhi beberapa sistem sekaligus.

Contoh:
- Utility mengalami gangguan.
- UPS mempertahankan suplai beban kritis.
- Generator menerima perintah start.
- Sistem transfer melakukan respons sesuai desain.
- Cooling system mempertahankan operasi sesuai filosofi desain.
- BMS dan EPMS memberikan informasi status yang sesuai.
IST menguji respons sistem secara keseluruhan sesuai skenario yang telah disetujui.
17.3 Individual Test vs Integrated Test
Individual Functional Test	Integrated Systems Test
Menguji equipment atau sistem secara individual	Menguji hubungan antar-sistem
Fokus pada fungsi lokal	Fokus pada respons terintegrasi
Contoh: fungsi UPS	Contoh: respons power system ketika utility failure
Membuktikan fungsi equipment	Membuktikan koordinasi sistem
17.4 Contoh Skenario IST
Contoh konseptual:

Skenario: Kehilangan Utility Supply

Sistem yang mungkin terlibat:
1. Utility Supply.
2. Generator.
3. ATS atau sistem transfer.
4. UPS.
5. Electrical Distribution.
6. Cooling System.
7. BMS.
8. EPMS.
Expected response harus diambil dari sequence of operation yang disetujui.
17.5 Failure Scenario
IST dapat menggunakan skenario kondisi abnormal atau kegagalan yang telah direncanakan.

Contoh kategori:
- Loss of utility.
- Generator unavailable.
- UPS module fault.
- Cooling equipment failure.
- Pump failure.
- Control communication failure.
- Alarm communication failure.
Pengujian failure scenario harus melalui risk assessment, approved procedure, izin kerja, koordinasi, dan persetujuan pihak berwenang. Tidak semua skenario boleh disimulasikan pada fasilitas live.
17.6 Output Cx5
- IST Plan.
- Approved IST Scenario.
- Sequence of Operation.
- Test Script.
- Event Timeline.
- Alarm Record.
- Actual Response.
- Evidence.
- Deficiency Log.
- IST Report.
17.7 Latihan Modul 17
1. Apa tujuan IST?
2. Mengapa equipment yang lulus FPT masih membutuhkan IST?
3. Apa perbedaan FPT dan IST?
4. Apa yang dimaksud failure scenario?
5. Mengapa IST membutuhkan koordinasi lintas-disiplin?
MODUL 18 — INTEGRATED MEP COMMISSIONING
18.1 Pengertian Integrated MEP Commissioning
Integrated MEP Commissioning adalah proses memastikan bahwa sistem Mechanical, Electrical, dan Plumbing bekerja secara terkoordinasi sesuai kebutuhan fasilitas.

Tujuan utamanya bukan sekadar memastikan setiap disiplin berhasil menjalankan test sendiri-sendiri.

Tujuannya adalah membuktikan bahwa sistem secara keseluruhan mampu memenuhi kebutuhan operasi Data Center.
18.2 Contoh Integrasi Electrical dan Mechanical
Cooling equipment membutuhkan energi listrik.

Apabila suplai listrik ke cooling equipment mengalami gangguan, maka sistem pendinginan dapat terpengaruh.

Karena itu, perlu dipahami hubungan:
#chatgpt-mermaid-_r_1qh_{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;fill:rgb(13, 13, 13);}@keyframes edge-animation-frame{from{stroke-dashoffset:0;}}@keyframes dash{to{stroke-dashoffset:0;}}#chatgpt-mermaid-_r_1qh_ .edge-animation-slow{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 50s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-_r_1qh_ .edge-animation-fast{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 20s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-_r_1qh_ .error-icon{fill:rgb(243, 243, 243);}#chatgpt-mermaid-_r_1qh_ .error-text{fill:rgb(13, 13, 13);stroke:rgb(13, 13, 13);}#chatgpt-mermaid-_r_1qh_ .edge-thickness-normal{stroke-width:1px;}#chatgpt-mermaid-_r_1qh_ .edge-thickness-thick{stroke-width:3.5px;}#chatgpt-mermaid-_r_1qh_ .edge-pattern-solid{stroke-dasharray:0;}#chatgpt-mermaid-_r_1qh_ .edge-thickness-invisible{stroke-width:0;fill:none;}#chatgpt-mermaid-_r_1qh_ .edge-pattern-dashed{stroke-dasharray:3;}#chatgpt-mermaid-_r_1qh_ .edge-pattern-dotted{stroke-dasharray:2;}#chatgpt-mermaid-_r_1qh_ .marker{fill:rgb(143, 143, 143);stroke:rgb(143, 143, 143);}#chatgpt-mermaid-_r_1qh_ .marker.cross{stroke:rgb(143, 143, 143);}#chatgpt-mermaid-_r_1qh_ svg{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;}#chatgpt-mermaid-_r_1qh_ p{margin:0;}#chatgpt-mermaid-_r_1qh_ .label{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";color:rgb(13, 13, 13);}#chatgpt-mermaid-_r_1qh_ .cluster-label text{fill:rgb(13, 13, 13);}#chatgpt-mermaid-_r_1qh_ .cluster-label span{color:rgb(13, 13, 13);}#chatgpt-mermaid-_r_1qh_ .cluster-label span p{background-color:transparent;}#chatgpt-mermaid-_r_1qh_ .label text,#chatgpt-mermaid-_r_1qh_ span{fill:rgb(13, 13, 13);color:rgb(13, 13, 13);}#chatgpt-mermaid-_r_1qh_ .node rect,#chatgpt-mermaid-_r_1qh_ .node circle,#chatgpt-mermaid-_r_1qh_ .node ellipse,#chatgpt-mermaid-_r_1qh_ .node polygon,#chatgpt-mermaid-_r_1qh_ .node path{fill:rgb(251, 245, 223);stroke:rgb(248, 212, 93);stroke-width:1px;}#chatgpt-mermaid-_r_1qh_ .rough-node .label text,#chatgpt-mermaid-_r_1qh_ .node .label text,#chatgpt-mermaid-_r_1qh_ .image-shape .label,#chatgpt-mermaid-_r_1qh_ .icon-shape .label{text-anchor:middle;}#chatgpt-mermaid-_r_1qh_ .node .katex path{fill:#000;stroke:#000;stroke-width:1px;}#chatgpt-mermaid-_r_1qh_ .rough-node .label,#chatgpt-mermaid-_r_1qh_ .node .label,#chatgpt-mermaid-_r_1qh_ .image-shape .label,#chatgpt-mermaid-_r_1qh_ .icon-shape .label{text-align:center;}#chatgpt-mermaid-_r_1qh_ .node.clickable{cursor:pointer;}#chatgpt-mermaid-_r_1qh_ .root .anchor path{fill:rgb(143, 143, 143)!important;stroke-width:0;stroke:rgb(143, 143, 143);}#chatgpt-mermaid-_r_1qh_ .arrowheadPath{fill:rgb(143, 143, 143);}#chatgpt-mermaid-_r_1qh_ .edgePath .path{stroke:rgb(143, 143, 143);stroke-width:1px;}#chatgpt-mermaid-_r_1qh_ .flowchart-link{stroke:rgb(143, 143, 143);fill:none;}#chatgpt-mermaid-_r_1qh_ .edgeLabel{background-color:rgb(252, 252, 252);text-align:center;}#chatgpt-mermaid-_r_1qh_ .edgeLabel p{background-color:rgb(252, 252, 252);}#chatgpt-mermaid-_r_1qh_ .edgeLabel rect{opacity:0.5;background-color:rgb(252, 252, 252);fill:rgb(252, 252, 252);}#chatgpt-mermaid-_r_1qh_ .labelBkg{background-color:rgba(252, 252, 252, 0.5);}#chatgpt-mermaid-_r_1qh_ .cluster rect{fill:rgb(243, 243, 243);stroke:rgba(0, 0, 0, 0.1);stroke-width:1px;}#chatgpt-mermaid-_r_1qh_ .cluster text{fill:rgb(13, 13, 13);}#chatgpt-mermaid-_r_1qh_ .cluster span{color:rgb(13, 13, 13);}#chatgpt-mermaid-_r_1qh_ div.mermaidTooltip{position:absolute;text-align:center;max-width:200px;padding:2px;font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:12px;background:rgb(243, 243, 243);border:1px solid rgba(0, 0, 0, 0.1);border-radius:2px;pointer-events:none;z-index:100;}#chatgpt-mermaid-_r_1qh_ .flowchartTitleText{text-anchor:middle;font-size:18px;fill:rgb(13, 13, 13);}#chatgpt-mermaid-_r_1qh_ rect.text{fill:none;stroke-width:0;}#chatgpt-mermaid-_r_1qh_ .icon-shape,#chatgpt-mermaid-_r_1qh_ .image-shape{background-color:rgb(252, 252, 252);text-align:center;}#chatgpt-mermaid-_r_1qh_ .icon-shape p,#chatgpt-mermaid-_r_1qh_ .image-shape p{background-color:rgb(252, 252, 252);padding:2px;}#chatgpt-mermaid-_r_1qh_ .icon-shape .label rect,#chatgpt-mermaid-_r_1qh_ .image-shape .label rect{opacity:0.5;background-color:rgb(252, 252, 252);fill:rgb(252, 252, 252);}#chatgpt-mermaid-_r_1qh_ .label-icon{display:inline-block;height:1em;overflow:visible;vertical-align:-0.125em;}#chatgpt-mermaid-_r_1qh_ .node .label-icon path{fill:currentColor;stroke:revert;stroke-width:revert;}#chatgpt-mermaid-_r_1qh_ .node .neo-node{stroke:rgb(248, 212, 93);}#chatgpt-mermaid-_r_1qh_ [data-look="neo"].node rect,#chatgpt-mermaid-_r_1qh_ [data-look="neo"].cluster rect,#chatgpt-mermaid-_r_1qh_ [data-look="neo"].node polygon{stroke:url(#chatgpt-mermaid-_r_1qh_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_1qh_ [data-look="neo"].swimlane.cluster rect{filter:none;}#chatgpt-mermaid-_r_1qh_ [data-look="neo"].node path{stroke:url(#chatgpt-mermaid-_r_1qh_-gradient);stroke-width:1px;}#chatgpt-mermaid-_r_1qh_ [data-look="neo"].node .outer-path{filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_1qh_ [data-look="neo"].node .neo-line path{stroke:rgb(248, 212, 93);filter:none;}#chatgpt-mermaid-_r_1qh_ [data-look="neo"].node circle{stroke:url(#chatgpt-mermaid-_r_1qh_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_1qh_ [data-look="neo"].node circle .state-start{fill:#000000;}#chatgpt-mermaid-_r_1qh_ [data-look="neo"].icon-shape .icon{fill:url(#chatgpt-mermaid-_r_1qh_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_1qh_ [data-look="neo"].icon-shape .icon-neo path{stroke:url(#chatgpt-mermaid-_r_1qh_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_1qh_ .node text{font-size:14px;font-weight:600;letter-spacing:normal;fill:rgb(110, 84, 0);}#chatgpt-mermaid-_r_1qh_ .edgeLabels text{font-size:13px;font-weight:600;letter-spacing:-0.08px;fill:rgb(110, 84, 0);}#chatgpt-mermaid-_r_1qh_ .node tspan[font-weight="normal"],#chatgpt-mermaid-_r_1qh_ .edgeLabels tspan[font-weight="normal"]{font-weight:600;}#chatgpt-mermaid-_r_1qh_ .edgeLabel .label rect{opacity:1;rx:13px;ry:13px;fill:rgb(255, 251, 237);stroke:rgb(229, 221, 195);stroke-width:1px;}#chatgpt-mermaid-_r_1qh_ .node rect,#chatgpt-mermaid-_r_1qh_ .node circle,#chatgpt-mermaid-_r_1qh_ .node ellipse,#chatgpt-mermaid-_r_1qh_ .node polygon,#chatgpt-mermaid-_r_1qh_ .node path{fill:rgb(255, 246, 217);stroke:rgba(0, 0, 0, 0.1);stroke-width:1px;}#chatgpt-mermaid-_r_1qh_ .node rect{rx:16px;ry:16px;}#chatgpt-mermaid-_r_1qh_ .mermaid-decision .label-container{fill:rgb(255, 251, 237);stroke:rgb(229, 221, 195);stroke-dasharray:2,2;}#chatgpt-mermaid-_r_1qh_ .edgePaths .flowchart-link{stroke:rgb(143, 143, 143);stroke-width:1px;stroke-linecap:round;stroke-linejoin:round;}#chatgpt-mermaid-_r_1qh_ .marker{fill:rgb(143, 143, 143);stroke:rgb(143, 143, 143);}#chatgpt-mermaid-_r_1qh_ :root{--mermaid-font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";}Electrical SupplyCooling EquipmentChilled Water / AirflowIT Room CoolingIT Equipment




18.3 Contoh Integrasi Electrical dan Plumbing
Pump membutuhkan energi listrik.

Apabila sumber listrik terganggu, pump dapat berhenti beroperasi, kecuali terdapat konfigurasi backup atau respons lain sesuai desain.

Hal ini dapat memengaruhi distribusi air dan sistem terkait.
18.4 Contoh Integrasi Mechanical dan Controls
Sistem cooling dapat dikendalikan berdasarkan:
- Temperature.
- Pressure.
- Flow.
- Equipment status.
- Setpoint.
- Alarm.
- Control sequence.
BMS dapat digunakan untuk monitoring dan kontrol sesuai arsitektur proyek.
18.5 Integrated System Thinking
Seorang Commissioning Technician harus mampu melihat hubungan sebab-akibat antar-sistem.

Contoh pertanyaan:
- Apabila chiller berhenti, sistem apa yang terdampak?
- Apabila pump gagal, bagaimana respons cooling system?
- Apabila utility hilang, apa respons UPS dan generator?
- Apabila sensor temperature gagal, apa respons control system?
- Apabila komunikasi BMS terganggu, apakah equipment tetap memiliki kontrol lokal?
Pertanyaan tersebut membantu memahami design intent dan skenario pengujian.
18.6 Latihan Modul 18
1. Apa yang dimaksud Integrated MEP Commissioning?
2. Mengapa Electrical dan Mechanical saling bergantung?
3. Apa hubungan pump dengan cooling system?
4. Apa peran BMS dalam integrasi sistem?
5. Berikan tiga contoh kemungkinan dampak kegagalan satu equipment terhadap sistem lain.
MODUL 19 — DEFICIENCY, TROUBLESHOOTING & RETESTING
19.1 Apa Itu Deficiency?
Deficiency merupakan ketidaksesuaian, kekurangan, atau masalah yang ditemukan selama proses Commissioning.

Deficiency dapat ditemukan pada:
- Dokumentasi.
- Instalasi.
- Equipment.
- Kontrol.
- Fungsi.
- Performa.
- Integrasi sistem.
19.2 Contoh Deficiency
Area	Contoh Temuan
Electrical	Label equipment tidak sesuai drawing
Electrical	Hasil pengujian tidak memenuhi acceptance criteria
Mechanical	Abnormal vibration
Mechanical	Kebocoran pada sistem piping
Plumbing	Drainage tidak bekerja sesuai desain
Controls	Alarm tidak muncul sesuai expected result
Documentation	Test report belum lengkap
Contoh tersebut bersifat ilustratif, bukan acceptance criteria.
19.3 Deficiency Management
Deficiency Management merupakan proses pencatatan, evaluasi, penugasan, perbaikan, dan verifikasi terhadap setiap temuan.

Alur umum:
#chatgpt-mermaid-_r_1qo_{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;fill:rgb(13, 13, 13);}@keyframes edge-animation-frame{from{stroke-dashoffset:0;}}@keyframes dash{to{stroke-dashoffset:0;}}#chatgpt-mermaid-_r_1qo_ .edge-animation-slow{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 50s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-_r_1qo_ .edge-animation-fast{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 20s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-_r_1qo_ .error-icon{fill:rgb(243, 243, 243);}#chatgpt-mermaid-_r_1qo_ .error-text{fill:rgb(13, 13, 13);stroke:rgb(13, 13, 13);}#chatgpt-mermaid-_r_1qo_ .edge-thickness-normal{stroke-width:1px;}#chatgpt-mermaid-_r_1qo_ .edge-thickness-thick{stroke-width:3.5px;}#chatgpt-mermaid-_r_1qo_ .edge-pattern-solid{stroke-dasharray:0;}#chatgpt-mermaid-_r_1qo_ .edge-thickness-invisible{stroke-width:0;fill:none;}#chatgpt-mermaid-_r_1qo_ .edge-pattern-dashed{stroke-dasharray:3;}#chatgpt-mermaid-_r_1qo_ .edge-pattern-dotted{stroke-dasharray:2;}#chatgpt-mermaid-_r_1qo_ .marker{fill:rgb(143, 143, 143);stroke:rgb(143, 143, 143);}#chatgpt-mermaid-_r_1qo_ .marker.cross{stroke:rgb(143, 143, 143);}#chatgpt-mermaid-_r_1qo_ svg{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;}#chatgpt-mermaid-_r_1qo_ p{margin:0;}#chatgpt-mermaid-_r_1qo_ .label{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";color:rgb(13, 13, 13);}#chatgpt-mermaid-_r_1qo_ .cluster-label text{fill:rgb(13, 13, 13);}#chatgpt-mermaid-_r_1qo_ .cluster-label span{color:rgb(13, 13, 13);}#chatgpt-mermaid-_r_1qo_ .cluster-label span p{background-color:transparent;}#chatgpt-mermaid-_r_1qo_ .label text,#chatgpt-mermaid-_r_1qo_ span{fill:rgb(13, 13, 13);color:rgb(13, 13, 13);}#chatgpt-mermaid-_r_1qo_ .node rect,#chatgpt-mermaid-_r_1qo_ .node circle,#chatgpt-mermaid-_r_1qo_ .node ellipse,#chatgpt-mermaid-_r_1qo_ .node polygon,#chatgpt-mermaid-_r_1qo_ .node path{fill:rgb(251, 245, 223);stroke:rgb(248, 212, 93);stroke-width:1px;}#chatgpt-mermaid-_r_1qo_ .rough-node .label text,#chatgpt-mermaid-_r_1qo_ .node .label text,#chatgpt-mermaid-_r_1qo_ .image-shape .label,#chatgpt-mermaid-_r_1qo_ .icon-shape .label{text-anchor:middle;}#chatgpt-mermaid-_r_1qo_ .node .katex path{fill:#000;stroke:#000;stroke-width:1px;}#chatgpt-mermaid-_r_1qo_ .rough-node .label,#chatgpt-mermaid-_r_1qo_ .node .label,#chatgpt-mermaid-_r_1qo_ .image-shape .label,#chatgpt-mermaid-_r_1qo_ .icon-shape .label{text-align:center;}#chatgpt-mermaid-_r_1qo_ .node.clickable{cursor:pointer;}#chatgpt-mermaid-_r_1qo_ .root .anchor path{fill:rgb(143, 143, 143)!important;stroke-width:0;stroke:rgb(143, 143, 143);}#chatgpt-mermaid-_r_1qo_ .arrowheadPath{fill:rgb(143, 143, 143);}#chatgpt-mermaid-_r_1qo_ .edgePath .path{stroke:rgb(143, 143, 143);stroke-width:1px;}#chatgpt-mermaid-_r_1qo_ .flowchart-link{stroke:rgb(143, 143, 143);fill:none;}#chatgpt-mermaid-_r_1qo_ .edgeLabel{background-color:rgb(252, 252, 252);text-align:center;}#chatgpt-mermaid-_r_1qo_ .edgeLabel p{background-color:rgb(252, 252, 252);}#chatgpt-mermaid-_r_1qo_ .edgeLabel rect{opacity:0.5;background-color:rgb(252, 252, 252);fill:rgb(252, 252, 252);}#chatgpt-mermaid-_r_1qo_ .labelBkg{background-color:rgba(252, 252, 252, 0.5);}#chatgpt-mermaid-_r_1qo_ .cluster rect{fill:rgb(243, 243, 243);stroke:rgba(0, 0, 0, 0.1);stroke-width:1px;}#chatgpt-mermaid-_r_1qo_ .cluster text{fill:rgb(13, 13, 13);}#chatgpt-mermaid-_r_1qo_ .cluster span{color:rgb(13, 13, 13);}#chatgpt-mermaid-_r_1qo_ div.mermaidTooltip{position:absolute;text-align:center;max-width:200px;padding:2px;font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:12px;background:rgb(243, 243, 243);border:1px solid rgba(0, 0, 0, 0.1);border-radius:2px;pointer-events:none;z-index:100;}#chatgpt-mermaid-_r_1qo_ .flowchartTitleText{text-anchor:middle;font-size:18px;fill:rgb(13, 13, 13);}#chatgpt-mermaid-_r_1qo_ rect.text{fill:none;stroke-width:0;}#chatgpt-mermaid-_r_1qo_ .icon-shape,#chatgpt-mermaid-_r_1qo_ .image-shape{background-color:rgb(252, 252, 252);text-align:center;}#chatgpt-mermaid-_r_1qo_ .icon-shape p,#chatgpt-mermaid-_r_1qo_ .image-shape p{background-color:rgb(252, 252, 252);padding:2px;}#chatgpt-mermaid-_r_1qo_ .icon-shape .label rect,#chatgpt-mermaid-_r_1qo_ .image-shape .label rect{opacity:0.5;background-color:rgb(252, 252, 252);fill:rgb(252, 252, 252);}#chatgpt-mermaid-_r_1qo_ .label-icon{display:inline-block;height:1em;overflow:visible;vertical-align:-0.125em;}#chatgpt-mermaid-_r_1qo_ .node .label-icon path{fill:currentColor;stroke:revert;stroke-width:revert;}#chatgpt-mermaid-_r_1qo_ .node .neo-node{stroke:rgb(248, 212, 93);}#chatgpt-mermaid-_r_1qo_ [data-look="neo"].node rect,#chatgpt-mermaid-_r_1qo_ [data-look="neo"].cluster rect,#chatgpt-mermaid-_r_1qo_ [data-look="neo"].node polygon{stroke:url(#chatgpt-mermaid-_r_1qo_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_1qo_ [data-look="neo"].swimlane.cluster rect{filter:none;}#chatgpt-mermaid-_r_1qo_ [data-look="neo"].node path{stroke:url(#chatgpt-mermaid-_r_1qo_-gradient);stroke-width:1px;}#chatgpt-mermaid-_r_1qo_ [data-look="neo"].node .outer-path{filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_1qo_ [data-look="neo"].node .neo-line path{stroke:rgb(248, 212, 93);filter:none;}#chatgpt-mermaid-_r_1qo_ [data-look="neo"].node circle{stroke:url(#chatgpt-mermaid-_r_1qo_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_1qo_ [data-look="neo"].node circle .state-start{fill:#000000;}#chatgpt-mermaid-_r_1qo_ [data-look="neo"].icon-shape .icon{fill:url(#chatgpt-mermaid-_r_1qo_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_1qo_ [data-look="neo"].icon-shape .icon-neo path{stroke:url(#chatgpt-mermaid-_r_1qo_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_1qo_ .node text{font-size:14px;font-weight:600;letter-spacing:normal;fill:rgb(110, 84, 0);}#chatgpt-mermaid-_r_1qo_ .edgeLabels text{font-size:13px;font-weight:600;letter-spacing:-0.08px;fill:rgb(110, 84, 0);}#chatgpt-mermaid-_r_1qo_ .node tspan[font-weight="normal"],#chatgpt-mermaid-_r_1qo_ .edgeLabels tspan[font-weight="normal"]{font-weight:600;}#chatgpt-mermaid-_r_1qo_ .edgeLabel .label rect{opacity:1;rx:13px;ry:13px;fill:rgb(255, 251, 237);stroke:rgb(229, 221, 195);stroke-width:1px;}#chatgpt-mermaid-_r_1qo_ .node rect,#chatgpt-mermaid-_r_1qo_ .node circle,#chatgpt-mermaid-_r_1qo_ .node ellipse,#chatgpt-mermaid-_r_1qo_ .node polygon,#chatgpt-mermaid-_r_1qo_ .node path{fill:rgb(255, 246, 217);stroke:rgba(0, 0, 0, 0.1);stroke-width:1px;}#chatgpt-mermaid-_r_1qo_ .node rect{rx:16px;ry:16px;}#chatgpt-mermaid-_r_1qo_ .mermaid-decision .label-container{fill:rgb(255, 251, 237);stroke:rgb(229, 221, 195);stroke-dasharray:2,2;}#chatgpt-mermaid-_r_1qo_ .edgePaths .flowchart-link{stroke:rgb(143, 143, 143);stroke-width:1px;stroke-linecap:round;stroke-linejoin:round;}#chatgpt-mermaid-_r_1qo_ .marker{fill:rgb(143, 143, 143);stroke:rgb(143, 143, 143);}#chatgpt-mermaid-_r_1qo_ :root{--mermaid-font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";}Deficiency IdentifiedRecord FindingAssign Responsible PartyRoot Cause InvestigationCorrective ActionReview CorrectionApproved RetestMeets Criteria?Close DeficiencyYesNo




19.4 Deficiency Report
Informasi yang sebaiknya dicatat:
- Deficiency ID.
- Project.
- Area.
- Equipment tag.
- Tanggal.
- Cx level.
- Deskripsi temuan.
- Referensi dokumen.
- Bukti foto atau hasil test.
- Tingkat prioritas.
- Responsible party.
- Corrective action.
- Retest status.
- Closure approval.
19.5 Root Cause Analysis
Root Cause Analysis adalah proses mencari penyebab utama masalah.

Contoh:

Sebuah pump menunjukkan abnormal vibration.

Jangan langsung menyimpulkan bahwa pump rusak.

Penyebabnya dapat berkaitan dengan:
- Alignment.
- Foundation.
- Bearing.
- Pipe stress.
- Cavitation.
- Flow condition.
- Installation issue.
Investigasi harus dilakukan oleh personel yang kompeten sesuai scope dan prosedur.
19.6 Retesting
Retesting merupakan pengujian ulang setelah tindakan koreksi dilakukan.

Retest harus:
1. Mengacu pada deficiency ID.
2. Menggunakan prosedur yang berlaku.
3. Memastikan corrective action telah selesai.
4. Memastikan prasyarat terpenuhi.
5. Mendokumentasikan hasil aktual.
6. Mendapatkan review dan sign-off.
19.7 Latihan Modul 19
1. Apa yang dimaksud deficiency?
2. Mengapa setiap deficiency harus memiliki ID?
3. Apa fungsi Root Cause Analysis?
4. Apa yang dimaksud corrective action?
5. Mengapa retest harus memiliki evidence?
6. Kapan deficiency dapat ditutup?
MODUL 20 — REPORTING, HANDOVER & OPERATIONAL READINESS
20.1 Commissioning Reporting
Commissioning Reporting merupakan proses mendokumentasikan seluruh aktivitas dan hasil Commissioning.

Laporan menjadi bukti bahwa proses telah dilaksanakan sesuai persyaratan proyek.
20.2 Daily Commissioning Report
Laporan harian dapat berisi:
Informasi	Penjelasan
Project Name	Nama proyek
Date	Tanggal pekerjaan
Area	Lokasi pekerjaan
Shift	Shift kerja
Equipment Tag	Identitas equipment
Cx Level	Tahapan Commissioning
Activity	Aktivitas yang dilakukan
Personnel	Personel pelaksana
Witness	Personel witness
Procedure Revision	Referensi prosedur
Instrument ID	Identitas alat ukur
Actual Reading	Hasil aktual
Acceptance Criteria	Referensi kriteria penerimaan
Status	PASS/FAIL/HOLD/N/A
Deficiency ID	Nomor temuan
Evidence	Bukti pekerjaan
Next Action	Tindakan berikutnya
20.3 Commissioning Report
Commissioning Report dapat mencakup:
- Executive Summary.
- Project Information.
- Scope.
- Equipment List.
- Commissioning Activities.
- Test Results.
- Deficiency Summary.
- Retest Results.
- Outstanding Issues.
- Recommendations.
- Final Status.
20.4 Handover
Handover merupakan proses penyerahan fasilitas, equipment, dan dokumentasi kepada pihak yang akan mengoperasikan atau mengelolanya.

Handover bukan sekadar menyerahkan kunci atau dokumen.

Handover harus memastikan bahwa tim operasi memiliki informasi dan sumber daya yang dibutuhkan untuk menjalankan fasilitas.
20.5 Handover Documentation
Contoh dokumen yang dapat termasuk dalam handover package:
Dokumen	Fungsi
As-Built Drawing	Gambar kondisi akhir
O&M Manual	Panduan operasi dan pemeliharaan
Equipment Datasheet	Informasi equipment
OEM Manual	Panduan produsen
FAT Report	Bukti factory test
SAT Report	Bukti site acceptance test
Installation Checklist	Bukti pemeriksaan instalasi
Pre-Commissioning Report	Bukti kesiapan
Startup Report	Bukti startup
FPT Report	Bukti functional test
IST Report	Bukti integrated test
Calibration Certificate	Bukti kalibrasi alat
Protection Test Record	Catatan pengujian proteksi
Training Record	Catatan pelatihan operator
Spare Parts List	Daftar suku cadang
Warranty Document	Dokumen garansi
Deficiency Log	Status temuan
Daftar final harus mengikuti kontrak dan persyaratan Owner.
20.6 Operational Readiness
Operational Readiness merupakan kondisi ketika fasilitas dan tim operasional siap menjalankan fasilitas sesuai kebutuhan.

Aspek yang perlu diperhatikan:
1. Equipment telah diterima sesuai persyaratan.
2. Sistem telah melalui pengujian yang diwajibkan.
3. Deficiency telah ditangani sesuai kriteria penerimaan.
4. Dokumen operasi tersedia.
5. Tim operasi telah mendapatkan pelatihan.
6. SOP, MOP, dan EOP tersedia sesuai kebutuhan.
7. Spare parts tersedia sesuai strategi operasional.
8. Monitoring dan alarm telah siap.
9. Tanggung jawab operasional telah ditetapkan.
20.7 Latihan Modul 20
1. Mengapa Commissioning Report penting?
2. Apa saja informasi yang harus ada dalam laporan harian?
3. Apa fungsi As-Built Drawing?
4. Apa perbedaan Commissioning Completion dan Operational Readiness?
5. Mengapa tim operasi harus dilibatkan dalam handover?
LAMPIRAN A — COMMISSIONING KNOWLEDGE MAP
A.1 Hubungan Seluruh Sistem
#chatgpt-mermaid-_r_1qv_{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;fill:rgb(13, 13, 13);}@keyframes edge-animation-frame{from{stroke-dashoffset:0;}}@keyframes dash{to{stroke-dashoffset:0;}}#chatgpt-mermaid-_r_1qv_ .edge-animation-slow{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 50s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-_r_1qv_ .edge-animation-fast{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 20s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-_r_1qv_ .error-icon{fill:rgb(243, 243, 243);}#chatgpt-mermaid-_r_1qv_ .error-text{fill:rgb(13, 13, 13);stroke:rgb(13, 13, 13);}#chatgpt-mermaid-_r_1qv_ .edge-thickness-normal{stroke-width:1px;}#chatgpt-mermaid-_r_1qv_ .edge-thickness-thick{stroke-width:3.5px;}#chatgpt-mermaid-_r_1qv_ .edge-pattern-solid{stroke-dasharray:0;}#chatgpt-mermaid-_r_1qv_ .edge-thickness-invisible{stroke-width:0;fill:none;}#chatgpt-mermaid-_r_1qv_ .edge-pattern-dashed{stroke-dasharray:3;}#chatgpt-mermaid-_r_1qv_ .edge-pattern-dotted{stroke-dasharray:2;}#chatgpt-mermaid-_r_1qv_ .marker{fill:rgb(143, 143, 143);stroke:rgb(143, 143, 143);}#chatgpt-mermaid-_r_1qv_ .marker.cross{stroke:rgb(143, 143, 143);}#chatgpt-mermaid-_r_1qv_ svg{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;}#chatgpt-mermaid-_r_1qv_ p{margin:0;}#chatgpt-mermaid-_r_1qv_ .label{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";color:rgb(13, 13, 13);}#chatgpt-mermaid-_r_1qv_ .cluster-label text{fill:rgb(13, 13, 13);}#chatgpt-mermaid-_r_1qv_ .cluster-label span{color:rgb(13, 13, 13);}#chatgpt-mermaid-_r_1qv_ .cluster-label span p{background-color:transparent;}#chatgpt-mermaid-_r_1qv_ .label text,#chatgpt-mermaid-_r_1qv_ span{fill:rgb(13, 13, 13);color:rgb(13, 13, 13);}#chatgpt-mermaid-_r_1qv_ .node rect,#chatgpt-mermaid-_r_1qv_ .node circle,#chatgpt-mermaid-_r_1qv_ .node ellipse,#chatgpt-mermaid-_r_1qv_ .node polygon,#chatgpt-mermaid-_r_1qv_ .node path{fill:rgb(251, 245, 223);stroke:rgb(248, 212, 93);stroke-width:1px;}#chatgpt-mermaid-_r_1qv_ .rough-node .label text,#chatgpt-mermaid-_r_1qv_ .node .label text,#chatgpt-mermaid-_r_1qv_ .image-shape .label,#chatgpt-mermaid-_r_1qv_ .icon-shape .label{text-anchor:middle;}#chatgpt-mermaid-_r_1qv_ .node .katex path{fill:#000;stroke:#000;stroke-width:1px;}#chatgpt-mermaid-_r_1qv_ .rough-node .label,#chatgpt-mermaid-_r_1qv_ .node .label,#chatgpt-mermaid-_r_1qv_ .image-shape .label,#chatgpt-mermaid-_r_1qv_ .icon-shape .label{text-align:center;}#chatgpt-mermaid-_r_1qv_ .node.clickable{cursor:pointer;}#chatgpt-mermaid-_r_1qv_ .root .anchor path{fill:rgb(143, 143, 143)!important;stroke-width:0;stroke:rgb(143, 143, 143);}#chatgpt-mermaid-_r_1qv_ .arrowheadPath{fill:rgb(143, 143, 143);}#chatgpt-mermaid-_r_1qv_ .edgePath .path{stroke:rgb(143, 143, 143);stroke-width:1px;}#chatgpt-mermaid-_r_1qv_ .flowchart-link{stroke:rgb(143, 143, 143);fill:none;}#chatgpt-mermaid-_r_1qv_ .edgeLabel{background-color:rgb(252, 252, 252);text-align:center;}#chatgpt-mermaid-_r_1qv_ .edgeLabel p{background-color:rgb(252, 252, 252);}#chatgpt-mermaid-_r_1qv_ .edgeLabel rect{opacity:0.5;background-color:rgb(252, 252, 252);fill:rgb(252, 252, 252);}#chatgpt-mermaid-_r_1qv_ .labelBkg{background-color:rgba(252, 252, 252, 0.5);}#chatgpt-mermaid-_r_1qv_ .cluster rect{fill:rgb(243, 243, 243);stroke:rgba(0, 0, 0, 0.1);stroke-width:1px;}#chatgpt-mermaid-_r_1qv_ .cluster text{fill:rgb(13, 13, 13);}#chatgpt-mermaid-_r_1qv_ .cluster span{color:rgb(13, 13, 13);}#chatgpt-mermaid-_r_1qv_ div.mermaidTooltip{position:absolute;text-align:center;max-width:200px;padding:2px;font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:12px;background:rgb(243, 243, 243);border:1px solid rgba(0, 0, 0, 0.1);border-radius:2px;pointer-events:none;z-index:100;}#chatgpt-mermaid-_r_1qv_ .flowchartTitleText{text-anchor:middle;font-size:18px;fill:rgb(13, 13, 13);}#chatgpt-mermaid-_r_1qv_ rect.text{fill:none;stroke-width:0;}#chatgpt-mermaid-_r_1qv_ .icon-shape,#chatgpt-mermaid-_r_1qv_ .image-shape{background-color:rgb(252, 252, 252);text-align:center;}#chatgpt-mermaid-_r_1qv_ .icon-shape p,#chatgpt-mermaid-_r_1qv_ .image-shape p{background-color:rgb(252, 252, 252);padding:2px;}#chatgpt-mermaid-_r_1qv_ .icon-shape .label rect,#chatgpt-mermaid-_r_1qv_ .image-shape .label rect{opacity:0.5;background-color:rgb(252, 252, 252);fill:rgb(252, 252, 252);}#chatgpt-mermaid-_r_1qv_ .label-icon{display:inline-block;height:1em;overflow:visible;vertical-align:-0.125em;}#chatgpt-mermaid-_r_1qv_ .node .label-icon path{fill:currentColor;stroke:revert;stroke-width:revert;}#chatgpt-mermaid-_r_1qv_ .node .neo-node{stroke:rgb(248, 212, 93);}#chatgpt-mermaid-_r_1qv_ [data-look="neo"].node rect,#chatgpt-mermaid-_r_1qv_ [data-look="neo"].cluster rect,#chatgpt-mermaid-_r_1qv_ [data-look="neo"].node polygon{stroke:url(#chatgpt-mermaid-_r_1qv_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_1qv_ [data-look="neo"].swimlane.cluster rect{filter:none;}#chatgpt-mermaid-_r_1qv_ [data-look="neo"].node path{stroke:url(#chatgpt-mermaid-_r_1qv_-gradient);stroke-width:1px;}#chatgpt-mermaid-_r_1qv_ [data-look="neo"].node .outer-path{filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_1qv_ [data-look="neo"].node .neo-line path{stroke:rgb(248, 212, 93);filter:none;}#chatgpt-mermaid-_r_1qv_ [data-look="neo"].node circle{stroke:url(#chatgpt-mermaid-_r_1qv_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_1qv_ [data-look="neo"].node circle .state-start{fill:#000000;}#chatgpt-mermaid-_r_1qv_ [data-look="neo"].icon-shape .icon{fill:url(#chatgpt-mermaid-_r_1qv_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_1qv_ [data-look="neo"].icon-shape .icon-neo path{stroke:url(#chatgpt-mermaid-_r_1qv_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_1qv_ .node text{font-size:14px;font-weight:600;letter-spacing:normal;fill:rgb(110, 84, 0);}#chatgpt-mermaid-_r_1qv_ .edgeLabels text{font-size:13px;font-weight:600;letter-spacing:-0.08px;fill:rgb(110, 84, 0);}#chatgpt-mermaid-_r_1qv_ .node tspan[font-weight="normal"],#chatgpt-mermaid-_r_1qv_ .edgeLabels tspan[font-weight="normal"]{font-weight:600;}#chatgpt-mermaid-_r_1qv_ .edgeLabel .label rect{opacity:1;rx:13px;ry:13px;fill:rgb(255, 251, 237);stroke:rgb(229, 221, 195);stroke-width:1px;}#chatgpt-mermaid-_r_1qv_ .node rect,#chatgpt-mermaid-_r_1qv_ .node circle,#chatgpt-mermaid-_r_1qv_ .node ellipse,#chatgpt-mermaid-_r_1qv_ .node polygon,#chatgpt-mermaid-_r_1qv_ .node path{fill:rgb(255, 246, 217);stroke:rgba(0, 0, 0, 0.1);stroke-width:1px;}#chatgpt-mermaid-_r_1qv_ .node rect{rx:16px;ry:16px;}#chatgpt-mermaid-_r_1qv_ .mermaid-decision .label-container{fill:rgb(255, 251, 237);stroke:rgb(229, 221, 195);stroke-dasharray:2,2;}#chatgpt-mermaid-_r_1qv_ .edgePaths .flowchart-link{stroke:rgb(143, 143, 143);stroke-width:1px;stroke-linecap:round;stroke-linejoin:round;}#chatgpt-mermaid-_r_1qv_ .marker{fill:rgb(143, 143, 143);stroke:rgb(143, 143, 143);}#chatgpt-mermaid-_r_1qv_ :root{--mermaid-font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";}DATA CENTERELECTRICALMECHANICALPLUMBINGCONTROLSUtility / Generator /Transformer / UPSChiller / CRAH / CRAC / PumpWater Supply / Drainage /SumpBMS / EPMS / Sensors / AlarmIT Load




A.2 Hubungan Cx1–Cx5
#chatgpt-mermaid-_r_1r6_{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;fill:rgb(13, 13, 13);}@keyframes edge-animation-frame{from{stroke-dashoffset:0;}}@keyframes dash{to{stroke-dashoffset:0;}}#chatgpt-mermaid-_r_1r6_ .edge-animation-slow{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 50s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-_r_1r6_ .edge-animation-fast{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 20s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-_r_1r6_ .error-icon{fill:rgb(243, 243, 243);}#chatgpt-mermaid-_r_1r6_ .error-text{fill:rgb(13, 13, 13);stroke:rgb(13, 13, 13);}#chatgpt-mermaid-_r_1r6_ .edge-thickness-normal{stroke-width:1px;}#chatgpt-mermaid-_r_1r6_ .edge-thickness-thick{stroke-width:3.5px;}#chatgpt-mermaid-_r_1r6_ .edge-pattern-solid{stroke-dasharray:0;}#chatgpt-mermaid-_r_1r6_ .edge-thickness-invisible{stroke-width:0;fill:none;}#chatgpt-mermaid-_r_1r6_ .edge-pattern-dashed{stroke-dasharray:3;}#chatgpt-mermaid-_r_1r6_ .edge-pattern-dotted{stroke-dasharray:2;}#chatgpt-mermaid-_r_1r6_ .marker{fill:rgb(143, 143, 143);stroke:rgb(143, 143, 143);}#chatgpt-mermaid-_r_1r6_ .marker.cross{stroke:rgb(143, 143, 143);}#chatgpt-mermaid-_r_1r6_ svg{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;}#chatgpt-mermaid-_r_1r6_ p{margin:0;}#chatgpt-mermaid-_r_1r6_ .label{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";color:rgb(13, 13, 13);}#chatgpt-mermaid-_r_1r6_ .cluster-label text{fill:rgb(13, 13, 13);}#chatgpt-mermaid-_r_1r6_ .cluster-label span{color:rgb(13, 13, 13);}#chatgpt-mermaid-_r_1r6_ .cluster-label span p{background-color:transparent;}#chatgpt-mermaid-_r_1r6_ .label text,#chatgpt-mermaid-_r_1r6_ span{fill:rgb(13, 13, 13);color:rgb(13, 13, 13);}#chatgpt-mermaid-_r_1r6_ .node rect,#chatgpt-mermaid-_r_1r6_ .node circle,#chatgpt-mermaid-_r_1r6_ .node ellipse,#chatgpt-mermaid-_r_1r6_ .node polygon,#chatgpt-mermaid-_r_1r6_ .node path{fill:rgb(251, 245, 223);stroke:rgb(248, 212, 93);stroke-width:1px;}#chatgpt-mermaid-_r_1r6_ .rough-node .label text,#chatgpt-mermaid-_r_1r6_ .node .label text,#chatgpt-mermaid-_r_1r6_ .image-shape .label,#chatgpt-mermaid-_r_1r6_ .icon-shape .label{text-anchor:middle;}#chatgpt-mermaid-_r_1r6_ .node .katex path{fill:#000;stroke:#000;stroke-width:1px;}#chatgpt-mermaid-_r_1r6_ .rough-node .label,#chatgpt-mermaid-_r_1r6_ .node .label,#chatgpt-mermaid-_r_1r6_ .image-shape .label,#chatgpt-mermaid-_r_1r6_ .icon-shape .label{text-align:center;}#chatgpt-mermaid-_r_1r6_ .node.clickable{cursor:pointer;}#chatgpt-mermaid-_r_1r6_ .root .anchor path{fill:rgb(143, 143, 143)!important;stroke-width:0;stroke:rgb(143, 143, 143);}#chatgpt-mermaid-_r_1r6_ .arrowheadPath{fill:rgb(143, 143, 143);}#chatgpt-mermaid-_r_1r6_ .edgePath .path{stroke:rgb(143, 143, 143);stroke-width:1px;}#chatgpt-mermaid-_r_1r6_ .flowchart-link{stroke:rgb(143, 143, 143);fill:none;}#chatgpt-mermaid-_r_1r6_ .edgeLabel{background-color:rgb(252, 252, 252);text-align:center;}#chatgpt-mermaid-_r_1r6_ .edgeLabel p{background-color:rgb(252, 252, 252);}#chatgpt-mermaid-_r_1r6_ .edgeLabel rect{opacity:0.5;background-color:rgb(252, 252, 252);fill:rgb(252, 252, 252);}#chatgpt-mermaid-_r_1r6_ .labelBkg{background-color:rgba(252, 252, 252, 0.5);}#chatgpt-mermaid-_r_1r6_ .cluster rect{fill:rgb(243, 243, 243);stroke:rgba(0, 0, 0, 0.1);stroke-width:1px;}#chatgpt-mermaid-_r_1r6_ .cluster text{fill:rgb(13, 13, 13);}#chatgpt-mermaid-_r_1r6_ .cluster span{color:rgb(13, 13, 13);}#chatgpt-mermaid-_r_1r6_ div.mermaidTooltip{position:absolute;text-align:center;max-width:200px;padding:2px;font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:12px;background:rgb(243, 243, 243);border:1px solid rgba(0, 0, 0, 0.1);border-radius:2px;pointer-events:none;z-index:100;}#chatgpt-mermaid-_r_1r6_ .flowchartTitleText{text-anchor:middle;font-size:18px;fill:rgb(13, 13, 13);}#chatgpt-mermaid-_r_1r6_ rect.text{fill:none;stroke-width:0;}#chatgpt-mermaid-_r_1r6_ .icon-shape,#chatgpt-mermaid-_r_1r6_ .image-shape{background-color:rgb(252, 252, 252);text-align:center;}#chatgpt-mermaid-_r_1r6_ .icon-shape p,#chatgpt-mermaid-_r_1r6_ .image-shape p{background-color:rgb(252, 252, 252);padding:2px;}#chatgpt-mermaid-_r_1r6_ .icon-shape .label rect,#chatgpt-mermaid-_r_1r6_ .image-shape .label rect{opacity:0.5;background-color:rgb(252, 252, 252);fill:rgb(252, 252, 252);}#chatgpt-mermaid-_r_1r6_ .label-icon{display:inline-block;height:1em;overflow:visible;vertical-align:-0.125em;}#chatgpt-mermaid-_r_1r6_ .node .label-icon path{fill:currentColor;stroke:revert;stroke-width:revert;}#chatgpt-mermaid-_r_1r6_ .node .neo-node{stroke:rgb(248, 212, 93);}#chatgpt-mermaid-_r_1r6_ [data-look="neo"].node rect,#chatgpt-mermaid-_r_1r6_ [data-look="neo"].cluster rect,#chatgpt-mermaid-_r_1r6_ [data-look="neo"].node polygon{stroke:url(#chatgpt-mermaid-_r_1r6_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_1r6_ [data-look="neo"].swimlane.cluster rect{filter:none;}#chatgpt-mermaid-_r_1r6_ [data-look="neo"].node path{stroke:url(#chatgpt-mermaid-_r_1r6_-gradient);stroke-width:1px;}#chatgpt-mermaid-_r_1r6_ [data-look="neo"].node .outer-path{filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_1r6_ [data-look="neo"].node .neo-line path{stroke:rgb(248, 212, 93);filter:none;}#chatgpt-mermaid-_r_1r6_ [data-look="neo"].node circle{stroke:url(#chatgpt-mermaid-_r_1r6_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_1r6_ [data-look="neo"].node circle .state-start{fill:#000000;}#chatgpt-mermaid-_r_1r6_ [data-look="neo"].icon-shape .icon{fill:url(#chatgpt-mermaid-_r_1r6_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_1r6_ [data-look="neo"].icon-shape .icon-neo path{stroke:url(#chatgpt-mermaid-_r_1r6_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_1r6_ .node text{font-size:14px;font-weight:600;letter-spacing:normal;fill:rgb(110, 84, 0);}#chatgpt-mermaid-_r_1r6_ .edgeLabels text{font-size:13px;font-weight:600;letter-spacing:-0.08px;fill:rgb(110, 84, 0);}#chatgpt-mermaid-_r_1r6_ .node tspan[font-weight="normal"],#chatgpt-mermaid-_r_1r6_ .edgeLabels tspan[font-weight="normal"]{font-weight:600;}#chatgpt-mermaid-_r_1r6_ .edgeLabel .label rect{opacity:1;rx:13px;ry:13px;fill:rgb(255, 251, 237);stroke:rgb(229, 221, 195);stroke-width:1px;}#chatgpt-mermaid-_r_1r6_ .node rect,#chatgpt-mermaid-_r_1r6_ .node circle,#chatgpt-mermaid-_r_1r6_ .node ellipse,#chatgpt-mermaid-_r_1r6_ .node polygon,#chatgpt-mermaid-_r_1r6_ .node path{fill:rgb(255, 246, 217);stroke:rgba(0, 0, 0, 0.1);stroke-width:1px;}#chatgpt-mermaid-_r_1r6_ .node rect{rx:16px;ry:16px;}#chatgpt-mermaid-_r_1r6_ .mermaid-decision .label-container{fill:rgb(255, 251, 237);stroke:rgb(229, 221, 195);stroke-dasharray:2,2;}#chatgpt-mermaid-_r_1r6_ .edgePaths .flowchart-link{stroke:rgb(143, 143, 143);stroke-width:1px;stroke-linecap:round;stroke-linejoin:round;}#chatgpt-mermaid-_r_1r6_ .marker{fill:rgb(143, 143, 143);stroke:rgb(143, 143, 143);}#chatgpt-mermaid-_r_1r6_ :root{--mermaid-font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";}Cx1 - Factory VerificationCx2 - Installation VerificationCx3 - Pre-Commissioning &StartupCx4 - Functional PerformanceTestingCx5 - Integrated SystemsTestingHandover & OperationalReadiness




Diagram ini menggambarkan urutan konseptual pembelajaran. Pelaksanaan proyek dapat memiliki aktivitas paralel, tahapan tambahan, dan pembagian tanggung jawab yang berbeda.
LAMPIRAN B — 5W + 1H COMMISSIONING THINKING FRAMEWORK
Setiap aktivitas Commissioning harus dipahami menggunakan kerangka 5W + 1H.
Elemen	Pertanyaan
What	Apa yang diperiksa atau diuji?
Why	Mengapa aktivitas ini dilakukan?
Who	Siapa pelaksana dan penanggung jawabnya?
Where	Di mana aktivitas dilakukan?
When	Kapan aktivitas dilakukan dan apa prasyaratnya?
How	Bagaimana aktivitas dilakukan sesuai prosedur?
Contoh penerapan pada pembelajaran:

What: UPS Functional Performance Test.
Why: Membuktikan fungsi UPS sesuai persyaratan desain.
Who: Personel yang berwenang, OEM bila diperlukan, Commissioning Team, dan witness proyek.
Where: Lokasi UPS sesuai batas pengujian.
When: Setelah prasyarat dan approval terpenuhi.
How: Mengikuti approved test procedure, safety control, dan acceptance criteria proyek.
LAMPIRAN C — GLOSSARY
Istilah	Kepanjangan / Arti
Cx	Commissioning
CxA	Commissioning Authority
CxP	Commissioning Provider
MEP	Mechanical, Electrical, Plumbing
OPR	Owner's Project Requirements
BOD	Basis of Design
FAT	Factory Acceptance Test
SAT	Site Acceptance Test
FPT	Functional Performance Test
IST	Integrated Systems Test
ITP	Inspection and Test Plan
SLD	Single Line Diagram
P&ID	Piping and Instrumentation Diagram
IFC	Issued for Construction
OEM	Original Equipment Manufacturer
QA	Quality Assurance
QC	Quality Control
NCR	Non-Conformance Report
SOP	Standard Operating Procedure
MOP	Method of Procedure
EOP	Emergency Operating Procedure
O&M	Operations and Maintenance
BMS	Building Management System
EPMS	Electrical Power Monitoring System
UPS	Uninterruptible Power Supply
ATS	Automatic Transfer Switch
PDU	Power Distribution Unit
CRAH	Computer Room Air Handler
CRAC	Computer Room Air Conditioner
HVAC	Heating, Ventilation, and Air Conditioning
AHU	Air Handling Unit
DX	Direct Expansion
IT	Information Technology
RPP	Remote Power Panel
JSA	Job Safety Analysis
LOTO	Lockout/Tagout
PIC	Person in Charge
LAMPIRAN D — FINAL KNOWLEDGE ASSESSMENT
Bagian 1 — Fundamental
1. Jelaskan pengertian Commissioning.
2. Mengapa Commissioning penting untuk Data Center?
3. Apa perbedaan QA, QC, dan Commissioning?
4. Apa hubungan OPR dan BOD?
5. Mengapa Commissioning harus memahami Design Intent?
Bagian 2 — MEP
6. Jelaskan alur distribusi listrik secara umum.
7. Apa fungsi UPS?
8. Apa fungsi generator?
9. Apa perbedaan CRAH dan CRAC?
10. Apa fungsi chiller?
11. Apa fungsi pump?
12. Apa fungsi sump pump?
13. Apa fungsi BMS dan EPMS?
Bagian 3 — Cx1 sampai Cx5
14. Apa tujuan FAT?
15. Apa tujuan Installation Verification?
16. Apa perbedaan Pre-Commissioning dan Startup?
17. Apa tujuan FPT?
18. Apa tujuan IST?
19. Mengapa FPT harus dilakukan sebelum IST?
20. Mengapa setiap test harus memiliki acceptance criteria?
Bagian 4 — Field Knowledge
21. Apa yang harus diperiksa sebelum aktivitas Commissioning dimulai?
22. Mengapa revision drawing harus diverifikasi?
23. Mengapa alat ukur harus memiliki status kalibrasi yang sesuai?
24. Apa yang harus dilakukan ketika hasil pengujian tidak memenuhi kriteria?
25. Mengapa Commissioning Technician tidak boleh melakukan aktivitas di luar kewenangannya?
Bagian 5 — Reporting & Handover
26. Apa fungsi Daily Commissioning Report?
27. Apa fungsi Deficiency Log?
28. Apa yang dimaksud Retesting?
29. Apa saja dokumen yang masuk dalam Handover Package?
30. Apa yang dimaksud Operational Readiness?
LAMPIRAN E — REFERENSI PEMBELAJARAN
Referensi berikut dapat digunakan untuk memperdalam teori. Persyaratan yang mengikat tetap harus mengikuti edisi standar, kontrak, regulasi, dan dokumen proyek yang berlaku.
1. ASHRAE Guideline 0 — The Commissioning Process
   Kerangka umum proses Commissioning.
2. ASHRAE Standard 202 — Commissioning Process for Buildings and Systems
   Persyaratan proses Commissioning untuk bangunan dan sistem.
3. ANSI/TIA-942 — Telecommunications Infrastructure Standard for Data Centers
   Infrastruktur dan persyaratan terkait Data Center.
4. Uptime Institute — Data Center Tier Standard
   Konsep klasifikasi Tier dan topologi infrastruktur Data Center.
5. IEC 60364 — Low-Voltage Electrical Installations
   Prinsip instalasi listrik tegangan rendah.
6. IEC 61439 — Low-Voltage Switchgear and Controlgear Assemblies
   Persyaratan untuk rakitan switchgear dan controlgear tegangan rendah.
7. IEC 62040 Series — Uninterruptible Power Systems (UPS)
   Standar terkait sistem UPS.
8. NFPA 70 — National Electrical Code
   Ketentuan instalasi listrik yang berlaku dalam yurisdiksi yang mengadopsinya.
9. NFPA 72 — National Fire Alarm and Signaling Code
   Persyaratan sistem fire alarm dan signaling.
10. Manufacturer Installation, Operation & Maintenance Manuals
    Panduan OEM untuk setiap equipment.
Catatan referensi: Jangan menganggap semua standar di atas berlaku otomatis untuk setiap proyek di Indonesia. Periksa edisi, adopsi nasional, yurisdiksi, kontrak, dan daftar standar proyek.
PENUTUP
Commissioning merupakan proses pembuktian bahwa fasilitas Data Center telah dirancang, dipasang, diuji, dan diintegrasikan sesuai kebutuhan Owner serta persyaratan proyek.

Seorang Commissioning Technician tidak cukup hanya mengetahui nama equipment atau cara mengoperasikannya.

Ia juga harus memahami:
- Fungsi equipment.
- Prinsip kerja equipment.
- Hubungan antar-equipment.
- Alur energi dan fluida.
- Dokumen proyek.
- Design intent.
- Filosofi Cx1–Cx5.
- Acceptance criteria.
- Safety requirements.
- Evidence dan reporting.
- Deficiency dan retesting.
Prinsip utama Commissioning:
Do not assume. Verify, test, document, and prove.

Setiap hasil harus memiliki dasar, bukti, dan persetujuan sesuai tanggung jawab proyek.
