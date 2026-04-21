# GovSync 🏛️
> **Arsitektur Participatory Budgeting dan Audit Trail Berbasis Asymmetric Access Control**  
> Guna Mengakselerasi Tata Kelola Birokrasi Menuju Indonesia Emas 2045

---

## 📋 Tentang Proyek

GovSync adalah prototype antarmuka **Government Technology (GovTech)** yang dirancang sebagai solusi inovatif atas permasalahan transparansi anggaran dan rendahnya partisipasi publik dalam tata kelola pemerintahan daerah Indonesia.

Diajukan untuk **SEMAR Essay Competition — Festival Ilmiah Mahasiswa 2026**  
Studi Ilmiah Mahasiswa, Universitas Sebelas Maret.

---

## 👥 Tim Pengembang

| Nama | Jurusan | Tahun |
|---|---|---|
| Nindya Aliyah Maulidian | Akuntansi | 2024 |
| Icha Leona Ardianti | Sistem Informasi | 2024 |
| Kaka Dimas Soehendra Putra | Sistem Informasi | 2024 |

**Universitas Pembangunan Nasional Veteran Jawa Timur — Surabaya**

---

## 🚀 Fitur Utama

### 1. 🗺️ Halaman Landing — Open Data Dashboard
- Ringkasan total APBD terkelola (Rp 87,4 Triliun)
- Jumlah partisipasi warga real-time (248K+ terverifikasi)
- Status integritas blockchain (98.7%)
- Floating info cards dengan animasi

### 2. 📊 Dashboard Visualisasi Anggaran
- **Bar chart interaktif** alokasi dana per sektor (Jan–Des)
- **Geo-map** sebaran proyek aktif Jawa Timur (Heatmap dot)
- **Donut chart** distribusi sektor prioritas
- **Realisasi progress bars** per sektor (Pendidikan, Kesehatan, dll.)
- Live Audit Feed sidebar

### 3. 🗳️ Portal Partisipasi & Voting (Closed-Option Voting)
- Daftar proyek hasil kurasi Bappeda (selaras SDGs)
- Filter by kategori (Kesehatan, Pendidikan, Infrastruktur, Pertanian)
- Progress bar dukungan publik real-time
- Modal konfirmasi vote dengan simulasi blockchain lock
- Asymmetric Access Control via geo-fencing domisili KTP

### 4. 👤 Profil Personal & Civic Rewards
- Status verifikasi NIK/KTP via API Dukcapil
- Hak pantau (nasional) vs hak suara (domisili)
- Civic Rewards — sistem poin & tier (Emas → Berlian)
- Achievement badges (8 badge dengan lock/unlock system)
- Riwayat partisipasi + poin per aktivitas

### 5. 🔍 Halaman Audit & Keamanan (Immutable Audit Trail)
- Log transaksi blockchain lengkap dengan cryptographic hash
- Search filter real-time di log audit
- Integrity score ring (98.7%) dengan animasi
- Security checks (Hash, Consensus, Anomaly Detection, Geo-Fence)
- Block Explorer — timeline blok blockchain

---

## 🛠️ Teknologi

- **Frontend**: Pure HTML5, CSS3 (Vanilla), JavaScript (ES6+)
- **Font**: Plus Jakarta Sans (Google Fonts)
- **Icons**: SVG inline
- **Avatars**: DiceBear API
- **Arsitektur Backend (Konsep)**: Blockchain, Cryptographic Hash (SHA-256), Asymmetric Access Control
- **Integrasi (Konsep)**: API Dukcapil, SIPD Permendagri 70/2019

---

## 🌟 Cara Menjalankan

Tidak memerlukan instalasi apapun — cukup buka file:

```bash
# Opsi 1: Buka langsung di browser
Klik 2x pada index.html

# Opsi 2: Jalankan local server
python -m http.server 8080
# Buka http://localhost:8080
```

---

## 📚 Landasan Teori & Referensi

- Transparency International (2024) — CPI Score Indonesia 34/100
- Kang et al. (2025) — Visualisasi data anggaran meningkatkan pemahaman publik 47%
- Zahra et al. (2025) — Outcome Expectancy berkontribusi 68.5% pada adopsi e-voting
- Rezazadeh et al. (2025) — Asymmetric Access Control pada multi-user system
- Fan et al. (2025) — Blame Avoidance Strategy pemerintah daerah
- Savveli et al. (2025) — Faktor kepercayaan publik pada e-government
- Brinnardo et al. (2025) — Blockchain dalam mereduksi risiko korupsi infrastruktur
- Permendagri No. 70 Tahun 2019 — Sistem Informasi Pemerintahan Daerah
- BPS (2025) — Indeks Pembangunan TIK Nasional: 6.55

---

## 🎯 Relevansi dengan Kebijakan Nasional

| Kerangka | Relevansi GovSync |
|---|---|
| **Asta Cita ke-7** | Reformasi birokrasi dan sistem hukum |
| **SDG 16** | Kelembagaan yang tangguh, transparan, akuntabel |
| **Visi Indonesia Digital 2045** | Pilar Masyarakat Digital |
| **Indonesia Emas 2045** | Fondasi tata kelola digital bersih |

---

© 2026 GovSync Indonesia · UPN Veteran Jawa Timur · SEMAR Essay Competition FIM 2026
