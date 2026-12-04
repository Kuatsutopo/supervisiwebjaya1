# SIM Supervisi Guru — SDN 1 Tinggarjaya

Sistem Informasi Manajemen Supervisi Guru untuk **SDN 1 Tinggarjaya**.
Wadah bagi kepala sekolah & pengawas untuk menilai kinerja guru, dan bagi guru
untuk mengunggah administrasi serta mencantumkan link Google Drive — semua lewat
satu aplikasi web modern.

> Dibangun ulang dari microsite Google lama menjadi aplikasi web siap-deploy ke
> **Vercel** dan dapat di-push ke **GitHub** sebagai proyek pribadi Anda.

---

## ✨ Fitur Utama

### Untuk Guru
- **Dashboard pribadi** — statistik administrasi, jumlah supervisi diterima, rata-rata skor, kategori terakhir.
- **Upload administrasi** — unggah file (PDF/Word/Excel/gambar, maks 1,5 MB) **atau** cantumkan **link Google Drive** untuk file besar.
- **8 jenis administrasi**: RPP/Modul Ajar, Silabus, Prota/Promes, KKTP/Penilaian, Jurnal Mengajar, Daftar Hadir Siswa, Dokumentasi KBM, Lainnya.
- **Lihat hasil supervisi** — skor rubrik, kategori, dan catatan/umpan balik dari kepala sekolah & pengawas.

### Untuk Kepala Sekolah & Pengawas
- **Dashboard penilai** — total guru, administrasi masuk, total supervisi, guru belum disupervisi semester ini.
- **Peringkat skor guru** (bar chart animasi) & **distribusi kategori** (donut chart).
- **Penilaian rubrik 6 kriteria** (skor 1–4, total maks 24):
  1. Perencanaan Pembelajaran
  2. Penguasaan Materi
  3. Pelaksanaan & Aktivitas Siswa
  4. Pengelolaan Kelas & Media
  5. Penilaian Autentik
  6. Kepribadian & Keteladanan
- **Kategori otomatis**: Sangat Baik (22–24), Baik (17–21), Cukup (12–16), Kurang (<12).
- **Catatan/umpan balik** per penilaian, **riwayat supervisi** per guru.
- **Buat pengumuman** (Kedinasan / Info / Kelulusan) ke seluruh guru.

### Pengaturan
- Edit identitas sekolah (nama, tahun ajaran, semester, telepon).
- Manajemen guru (tambah / hapus).
- Ubah profil & kata sandi sendiri.
- **Ekspor / Impor data JSON** — cadangkan dan pindahkan antar perangkat.
- Reset data ke kondisi awal.

---

## 🔑 Akun Default (otomatis dibuat saat pertama dibuka)

| Peran            | Username        | Kata Sandi   |
|------------------|-----------------|--------------|
| Kepala Sekolah   | `kepsek`        | `kepsek123`  |
| Pengawas Dinas   | `pengawas`      | `pengawas123`|
| Guru (9 akun)    | slug nama guru  | `guru123`    |

Contoh login guru: pilih **"Suharno, S.Pd."** di dropdown, kata sandi `guru123`.
**Ganti semua kata sandi setelah login pertama** lewat menu Pengaturan.

---

## 🖥️ Menjalankan Secara Lokal

Tidak butuh build apa pun — ini aplikasi HTML statis.

```bash
# opsi 1: buka langsung di browser
open index.html        # macOS
xdg-open index.html    # Linux
start index.html       # Windows

# opsi 2: jalankan server statis (disarankan)
python3 -m http.server 8000
# lalu buka http://localhost:8000
```

---

## 🚀 Deploy ke Vercel

### Cara A — Import dari GitHub (paling praktis, auto-deploy setiap push)

1. Buat repo baru di GitHub (mis. `sim-supervisi-sdn1`).
2. Push seluruh isi folder ini ke repo tersebut (lihat **📤 Push ke GitHub** di bawah).
3. Buka <https://vercel.com/new>, login dengan akun GitHub Anda.
4. Pilih repo `sim-supervisi-sdn1` → klik **Import**.
5. Vercel mendeteksi ini sebagai **Static site** secara otomatis (tidak perlu Framework Preset).
6. Klik **Deploy**. Selesai — Anda dapat URL `https://sim-supervisi-sdn1.vercel.app`.

Setiap `git push` ke `main` akan otomatis di-deploy ulang.

### Cara B — Vercel CLI

```bash
npm i -g vercel        # sekali saja
cd sim-supervisi-sdn1
vercel                 # deploy preview
vercel --prod          # deploy production
```

### File konfigurasi yang disertakan
- `vercel.json` — clean URLs + header keamanan (X-Content-Type-Options, X-Frame-Options, Referrer-Policy, Permissions-Policy).
- `.gitignore` — mengabaikan `node_modules`, `.vercel`, `.env`, file sistem.

---

## 📤 Push ke GitHub

Dari dalam folder proyek ini:

```bash
git init
git add .
git commit -m "Inisialisasi SIM Supervisi SDN 1 Tinggarjaya"
git branch -M main
git remote add origin https://github.com/<username>/sim-supervisi-sdn1.git
git push -u origin main
```

> Ganti `<username>` dengan username GitHub Anda, dan `sim-supervisi-sdn1`
> dengan nama repo yang Anda buat.

---

## 🗂️ Struktur Proyek

```
.
├── index.html       # Aplikasi SIM Supervisi (single-file, inline CSS+JS)
├── publik.html      # Website publik sekolah (versi lama yang sudah dirombak)
├── vercel.json      # Konfigurasi deploy Vercel + header keamanan
├── .gitignore
└── README.md        # Dokumen ini
```

---

## 💾 Catatan Penting soal Penyimpanan Data

Aplikasi ini **statis** (tanpa server/database). Semua data — akun, administrasi,
hasil supervisi, pengumuman — disimpan di **localStorage browser** perangkat
tempat guru/penilai mengakses.

**Implikasi:**
- ✅ Cocok untuk **satu perangkat utama** (mis. komputer kepala sekolah) sebagai
  pusat pengelolaan.
- ✅ **Ekspor data JSON** (Pengaturan → Ekspor) untuk cadangan atau untuk
  dipindahkan ke perangkat lain via Impor.
- ⚠️ **Tidak otomatis tersinkron antar perangkat**. Jika kepala sekolah menilai
  di laptop-nya, guru tidak akan otomatis melihat hasilnya di HP mereka —
  kecuali data diimpor/diekspor secara manual.

### 🔧 Upgrade ke Multi-Perangkat Realtime (opsional)

Untuk agar **semua guru & penilai melihat data yang sama secara langsung** dari
perangkat apa pun, tambahkan backend gratis. Rekomendasi:

- **Supabase** (gratis, PostgreSQL + Auth + Storage) — <https://supabase.com>
- **Firebase** (gratis, Firestore + Auth) — <https://firebase.google.com>

Titik integrasi di kode sudah terstruktur pada lapisan `muat()` / `simpan()`
di dalam `<script>` `index.html`. Cukup ganti fungsi tersebut untuk
membaca/menulis ke database online, sisanya tetap. Penulis skill dapat
membantukan migrasi ini bila dibutuhkan.

---

## 🔒 Keamanan

- Semua input ditampilkan melakui fungsi `esc()` (HTML-escape) mencegah injeksi script.
- Gate sesi: setiap rute terproteksi, redirect otomatis ke login bila belum masuk.
- Akses berbasis peran: guru hanya melihat data sendiri; kepsek/pengawas melihat semua.
- Header keamanan HTTP diaktifkan via `vercel.json`.
- ⚠️ Karena autentikasi sisi-klien, **jangan simpan data sensitif sungguhan**
  sebelum ditambah backend dengan autentikasi server (lihat bagian Upgrade).

---

## 🧭 Roadmap Singkat (bila ingin dikembangkan)

- [ ] Integrasi Supabase/Firebase untuk multi-perangkat.
- [ ] Export laporan supervisi per guru ke PDF.
- [ ] Notifikasi email ke guru saat dinilai.
- [ ] Kalender jadwal supervisi.
- [ ] Filter & pencarian lanjutan administrasi.

---

© SDN 1 Tinggarjaya — TA 2025/2026 · Tim Jaya 1
