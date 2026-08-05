# PRD: Spice Rack Inventory App

## 1. Ringkasan Produk

**Nama Produk:** Spice Rack Inventory

**Deskripsi:** Aplikasi web single-page untuk membantu pengguna rumahan (home cook) melacak stok bumbu dan rempah yang dimiliki di dapur — sehingga tidak lagi membeli jinten dobel atau baru sadar paprika sudah kedaluwarsa dua tahun lalu.

**Platform:** Web app, client-side only (HTML/CSS/JS), data disimpan di `localStorage` browser. Tanpa backend/server.

**Batasan Teknis:** Total ukuran aplikasi (HTML+CSS+JS dalam satu file) **maksimal 40KB**.

---

## 2. Latar Belakang & Masalah

Pengguna dapur rumahan sering mengalami:
- Membeli ulang bumbu yang sebenarnya masih ada stok
- Tidak sadar bumbu sudah lewat tanggal kedaluwarsa
- Tidak ada catatan kondisi bumbu (misalnya aroma sudah lemah, perlu diganti)
- Kesulitan melihat sekilas bumbu mana yang perlu segera dibeli lagi

---

## 3. Tujuan Produk

1. Memberi visibilitas penuh atas stok bumbu yang dimiliki pengguna.
2. Menyorot (highlight) secara visual bumbu yang **hampir habis** atau **kedaluwarsa/mendekati kedaluwarsa**.
3. Memungkinkan pencarian & penyortiran cepat agar keputusan belanja lebih efisien.
4. Data persisten tanpa perlu akun/login — cukup buka browser yang sama.

---

## 4. Target Pengguna

- Home cook / ibu rumah tangga yang mengelola dapur sendiri
- Pengguna yang punya banyak jenis rempah dan sulit mengingat stok tiap jenis
- Tidak memerlukan literasi teknis tinggi → UI harus sederhana & intuitif

---

## 5. Ruang Lingkup Fitur (Scope)

### 5.1 Data Model — Entry Bumbu
Setiap entri bumbu terdiri dari:

| Field | Tipe | Wajib | Keterangan |
|---|---|---|---|
| `id` | string/uuid | Ya (auto) | Identifier unik internal |
| `name` | string | Ya | Nama bumbu (contoh: "Jinten", "Paprika Bubuk") |
| `fullness` | enum | Ya | Level stok: `Full` / `Half` / `Almost Empty` (skala sederhana, bisa direpresentasikan visual seperti indikator jar) |
| `expiryDate` | date | Opsional | Tanggal kedaluwarsa |
| `notes` | string (textarea) | Opsional | Catatan bebas, contoh: "aromanya sudah lemah, ganti segera" |
| `createdAt` / `updatedAt` | timestamp | Auto | Untuk keperluan sort "terbaru ditambahkan" (opsional) |

### 5.2 CRUD Operasi

**Add (Tambah)**
- Form input (bisa berupa modal atau panel) dengan field: nama, fullness, tanggal kedaluwarsa, catatan
- Validasi: nama wajib diisi, tidak boleh kosong
- Setelah submit, entri baru langsung muncul di list dan tersimpan ke `localStorage`

**Edit (Ubah)**
- Edit dilakukan *in place* — klik entri atau tombol edit membuka form yang sama (pre-filled) tanpa reload halaman
- Perubahan langsung tersimpan ke `localStorage`

**Delete (Hapus)**
- Tombol hapus per entri
- Sebaiknya ada konfirmasi ringan (misal: klik dua kali / tombol konfirmasi kecil) agar tidak terhapus tidak sengaja

**Filter & Sort**
- Filter: tampilkan hanya status tertentu, minimal:
  - Semua
  - Almost Empty saja
  - Expired / mendekati expired saja
- Sort, minimal:
  - Alfabetis (A–Z / Z–A)
  - Berdasarkan tanggal kedaluwarsa (terdekat dulu)
  - Berdasarkan level stok (paling sedikit dulu)
- Search box (nice-to-have) untuk cari nama bumbu secara cepat

### 5.3 Visual Highlight / Indikator

- **Almost Empty** → ditandai visual jelas (misalnya badge warna oranye/merah, atau ikon jar hampir kosong)
- **Expired** (tanggal < hari ini) → ditandai warna merah/tegas, prioritas tertinggi secara visual
- **Mendekati expired** (misal ≤ 30 hari dari sekarang) → ditandai warna kuning/peringatan (nice-to-have, tapi sangat direkomendasikan untuk UX yang baik)
- Idealnya ada ringkasan cepat di atas (misalnya: "3 bumbu hampir habis, 2 bumbu kedaluwarsa") agar pengguna langsung tahu apa yang perlu dibeli

### 5.4 Persistence

- Semua data CRUD tersimpan otomatis ke `localStorage` (tanpa tombol "save" terpisah — auto-save tiap perubahan)
- Data harus tetap ada setelah refresh/tutup-buka browser
- Struktur data di localStorage disimpan sebagai JSON array of entries di bawah satu key (contoh: `spice-rack-inventory`)

---

## 6. Kebutuhan Non-Fungsional

| Aspek | Kebutuhan |
|---|---|
| **Ukuran file** | Total (HTML+CSS+JS) ≤ 40KB, single file, tanpa dependency eksternal besar |
| **Performa** | Render list instan meski berisi ratusan entri (client-side, tanpa lag terasa) |
| **Kompatibilitas** | Berjalan baik di browser modern (Chrome, Safari, Firefox) desktop & mobile |
| **Responsif** | Layout menyesuaikan baik di desktop maupun mobile (dapur = sering pakai HP) |
| **Aksesibilitas dasar** | Kontras warna cukup, label form jelas, ukuran tap target nyaman disentuh |
| **Tanpa backend** | 100% client-side, tidak ada request ke server, tidak butuh internet setelah dimuat |

---

## 7. Desain & UX (Arahan Visual)

**Mood:** Terasa seperti alat dapur asli — hangat, bersih, mudah dipindai sekilas (scannable).

Arahan gaya:
- **Palet warna:** warna hangat bernuansa dapur — terracotta, krem, cokelat kayu, hijau daun rempah, aksen oranye/kunyit — hindari palet "SaaS generik" biru-ungu
- **Tipografi:** font yang hangat dan mudah dibaca; heading bisa sedikit berkarakter (serif/rounded), body tetap sangat legible
- **Layout list:** bentuk kartu (card) per bumbu atau baris tabel ringkas dengan indikator visual level stok (misal ikon jar terisi sebagian)
- **Highlight state:** hampir habis & kedaluwarsa harus langsung "tertangkap mata" tanpa perlu dibaca teks — gunakan warna & ikon
- **Empty state:** saat rak masih kosong, tampilkan pesan ramah + ajakan tambah bumbu pertama
- **Interaksi:** tambah/edit sebaiknya pakai modal atau slide-panel ringan agar tetap terasa "single page", bukan pindah layar

---

## 8. User Flow Utama

1. Pengguna membuka app → melihat daftar bumbu yang sudah tersimpan (atau empty state jika baru pertama kali)
2. Pengguna klik "Tambah Bumbu" → isi form → simpan → entri muncul di list
3. Pengguna scan list → langsung melihat mana yang hampir habis/kedaluwarsa (highlight warna)
4. Pengguna filter "Almost Empty" → dapat daftar belanja instan
5. Pengguna klik entri untuk edit (misal update level stok setelah dipakai masak) atau catatan
6. Pengguna hapus entri bumbu yang sudah habis dibuang

---

## 9. Kriteria Sukses / Acceptance Criteria

- [ ] Bisa tambah, edit, hapus entri bumbu tanpa reload halaman
- [ ] Semua field (nama, fullness, expiry, notes) tersimpan dan tampil dengan benar
- [ ] Data bertahan setelah refresh browser (localStorage berfungsi)
- [ ] Filter minimal berdasarkan "Almost Empty" berfungsi
- [ ] Sort minimal alfabetis dan berdasarkan tanggal kedaluwarsa berfungsi
- [ ] Bumbu hampir habis & kedaluwarsa jelas tersorot secara visual
- [ ] UI responsif di mobile & desktop
- [ ] Total ukuran file ≤ 40KB
- [ ] Tidak ada dependency backend/server

---

## 10. Out of Scope (Non-Goals)

- Tidak ada sinkronisasi multi-device / akun pengguna
- Tidak ada integrasi resep atau saran belanja otomatis (di luar highlight sederhana)
- Tidak ada upload foto bumbu (untuk menjaga ukuran file tetap kecil)
- Tidak ada notifikasi push/reminder di luar aplikasi

---

## 11. Rencana Teknis Singkat

- **Struktur:** Satu file HTML dengan `<style>` dan `<script>` inline (agar mudah dijaga di bawah 40KB dan tidak butuh build step)
- **State management:** Array of objects di JS, disinkronkan ke `localStorage.setItem('spice-rack-inventory', JSON.stringify(data))` setiap ada perubahan
- **Rendering:** Re-render list secara efisien tiap ada perubahan data (vanilla JS, tanpa framework agar ukuran tetap ringan)
- **Tidak menggunakan library eksternal besar** (no React/Vue via CDN) untuk menjaga budget 40KB

---

## 12. Langkah Selanjutnya

Setelah PRD ini disetujui, langkah berikutnya adalah membangun aplikasi single-file (HTML/CSS/JS) sesuai spesifikasi di atas.
