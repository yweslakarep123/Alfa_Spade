## Sistem Multi Agen (SMA) — Rangkuman Teknis

Dokumen ini menjelaskan arsitektur agen, protokol komunikasi/koordinasi yang digunakan, dan formula utilitas untuk pengambilan keputusan di dalam sistem multi agen (SMA) yang terdiri dari Manager Agent (MA) dan Worker Agent (WA), serta komponen pendukung seperti Trust System, Fault-Tolerance & Deadline Coordinator, dan Logging & Monitor.

---

## 1) Arsitektur

### Komponen Inti
- **Manager Agent (MA)**
  - Peran: orkestrator tugas end-to-end.
  - Tanggung jawab: dekomposisi tugas, penjadwalan, pemilihan WA, koordinasi eksekusi, agregasi hasil, retry/redispatch, update reputasi, dan penutupan.
  - Perilaku: diatur oleh Finite State Machine (FSM) yang memastikan alur deterministik dari perencanaan hingga penyelesaian.

- **Worker Agent (WA)**
  - Peran: eksekutor unit kerja granular.
  - Tanggung jawab: menerima/menolak tugas, menjalankan pekerjaan, melaporkan progres/hasil, melakukan checkpointing, dan menangani pembatalan/kompensasi.
  - Perilaku: behaviour reaktif dengan state sederhana (idle → executing → reporting), dilengkapi heartbeat untuk kesehatan.

### Komponen Pendukung
- **Trust/Reputation Service (Trust System)**
  - Menyimpan skor kepercayaan tiap WA berdasarkan riwayat: keberhasilan, ketepatan waktu, kualitas, keandalan.
  - Menyediakan API untuk query skor dan update pasca-eksekusi.

- **Fault-Tolerance & Deadline Coordinator**
  - Mengelola retry, replikasi selektif, timeouts, dan takeover jika WA gagal.
  - Menegakkan kebijakan deadline (mis. EDF scheduling, penalti keterlambatan) dan eskalasi.

- **Logging & Monitor**
  - Logging terstruktur (append-only) untuk setiap event penting beserta correlation ID.
  - Telemetri: metrik kinerja, kesehatan agen, waktu respons, tingkat keberhasilan, utilisasi.

- **Message Bus/ACL Layer**
  - Kanal komunikasi antar agen (mis. ACL berbasis JSON/Protobuf di atas gRPC/AMQP/HTTP).
  - Menjamin pola komunikasi request/response, publish/subscribe, dan eventing.

### Aliran Kerja Tinggi
1. MA menerima task, mendekomposisi menjadi subtugas.
2. MA memilih WA berdasarkan utilitas (trust, kecepatan, biaya, beban, reliabilitas).
3. MA mendistribusikan subtugas; WA mengeksekusi dan mengirim progres/hasil.
4. Coordinator menegakkan deadline dan fault-tolerance (retry/reassign bila perlu).
5. MA mengagregasi hasil, memutuskan selesai/gagal, memperbarui reputasi WA, dan mencatat log.

---

## 2) Protokol yang Digunakan

### FSM Behaviour Manager (MA)
- **State utama (contoh)**:
  - `Idle` → `Plan` → `Dispatch` → `AwaitResponses` → `Aggregate` → `Complete`
  - Cabang penanganan kesalahan: `AwaitResponses` → `Retry`/`Reassign` → kembali ke `AwaitResponses`
- **Event kunci**: task_received, wa_accepted, partial_result, timeout, wa_failed, all_done.
- **Kontrak**: setiap transisi mengemisi log, memperbarui monitor, dan bila relevan memicu update trust.

### Behaviour Worker (WA)
- **State utama**: `Idle` → `Accept/Reject` → `Execute` → `Report` → `Ack/Done`.
- **Heartbeat**: periodik ke Monitor untuk kesehatan dan estimasi remaining time.
- **Checkpoint**: opsional, untuk melanjutkan setelah retry/replica takeover.

### Reputasi (Trust System)
- **Input**: outcome eksekusi (sukses/gagal), ketepatan waktu (laten vs deadline), kualitas hasil, reliabilitas (frekuensi kegagalan), dan pelanggaran kontrak.
- **Output**: skor kepercayaan WA dan interval keyakinan (opsional) untuk pemilihan di masa depan.
- **Update**: langsung setelah `Complete` atau setelah tiap subtugas.

### Fault-Tolerance dan Deadline
- **Mekanisme**:
  - Timeout berbasis SLA/deadline per subtugas.
  - Retry bertingkat (exponential backoff) dan reassign ke WA alternatif.
  - Replikasi selektif untuk subtugas kritis atau dekat deadline.
  - Takeover berbasis checkpoint bila WA mati (deteksi via heartbeat/timeout).
  - Penjadwalan: EDF/priority-aware di MA.

### Logging dan Monitor
- **Logging**: event immutabel dengan `correlation_id`, `task_id`, `wa_id`, `state`, `timestamp`, `latency_ms`, `status`.
- **Monitoring**: dasbor metrik (availability, p95 latency, success rate, utilisation), alarm untuk SLA breach.

---

## 3) Formula Utility

### 3.1. Utilitas Pemilihan Worker (untuk setiap kandidat WA)
\[
U_{worker}(i) = \beta_1\,T_i + \beta_2\,R_i + \beta_3\,S_i - \beta_4\,C_i - \beta_5\,L_i
\]
- **T_i**: skor trust WA i \(0..1\)
- **R_i**: reliabilitas historis (success rate, 0..1)
- **S_i**: kecepatan/throughput normalisasi (lebih tinggi lebih baik, 0..1)
- **C_i**: biaya normalisasi (lebih rendah lebih baik, 0..1)
- **L_i**: beban saat ini (utilisasi, 0..1)
- **\(\beta_k\)**: bobot kebijakan (non-negatif), disetel sesuai prioritas sistem

WA dengan \(U_{worker}\) tertinggi dipilih. Untuk replikasi, pilih top-k.

### 3.2. Utilitas Subtugas relatif terhadap Deadline
\[
U_{deadline} = \exp\!\Big(-\alpha\,\frac{\text{lateness}}{\max(\text{deadline},\varepsilon)}\Big)
\]
- **lateness**: \(\max(0, t_{finish} - t_{deadline})\)
- **\(\alpha\)**: sensitivitas penalti keterlambatan

### 3.3. Utilitas Kualitas/Keberhasilan
\[
U_{quality} = q \cdot s
\]
- **q**: skor kualitas hasil (0..1)
- **s**: indikator keberhasilan biner/probabilistik (0..1)

### 3.4. Biaya (dinormalisasi)
\[
U_{cost} = 1 - C_{norm}
\]

### 3.5. Utilitas Tugas Komposit
\[
U_{task} = w_t\,U_{deadline} + w_q\,U_{quality} + w_c\,U_{cost} + w_r\,R + w_{tr}\,T - w_p\,\text{penalty}
\]
- **R**: reliabilitas agregat jalur eksekusi
- **T**: trust WA utama/kolaboratif
- **penalty**: akumulasi pelanggaran (timeout, gagal permanen, rollback)
- Bobot \(w_\*\) memenuhi \(\sum w_\* = 1\) atau diskalakan sesuai kebijakan

### 3.6. Pembaruan Trust (EMA)
\[
T_{new} = (1-\lambda)\,T_{old} + \lambda\,O
\]
- **\(\lambda\)**: laju pembelajaran (0..1)
- **O**: skor outcome (gabungan ketepatan waktu, kualitas, keberhasilan)

Alternatif Bayesian (Beta): simpan \((a,b)\) sebagai sukses/gagal; \(\mathbb{E}[T] = \frac{a}{a+b}\); update \(a\leftarrow a+\text{success},\ b\leftarrow b+\text{fail}\).

---

## Catatan Implementasi Singkat
- Normalisasi semua metrik ke 0..1 agar bobot konsisten.
- Gunakan correlation ID end-to-end pada setiap pesan/event.
- Pastikan semua formula dan bobot diekspos sebagai konfigurasi agar mudah dituning.
