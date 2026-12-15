# Ruang Otomata

Simulator interaktif **DFA (Deterministic Finite Automata)** dan **NFA (Nondeterministic Finite Automata)** berbasis browser. Aplikasi dibuat sebagai satu file HTML mandiri dan dapat dijalankan langsung maupun diunggah ke GitHub Pages, Vercel, atau Netlify.

[Lihat aplikasi](./index.html)

## Daftar Isi

- [Fitur](#fitur)
- [Teknologi](#teknologi)
- [Menjalankan Secara Lokal](#menjalankan-secara-lokal)
- [Cara Menggunakan](#cara-menggunakan)
- [Format Definisi Mesin](#format-definisi-mesin)
- [Mengelola Transisi](#mengelola-transisi)
- [Menentukan DFA atau NFA](#menentukan-dfa-atau-nfa)
- [Menggunakan Simulator](#menggunakan-simulator)
- [Contoh Pengujian](#contoh-pengujian)
- [Struktur Project](#struktur-project)
- [Deploy ke GitHub Pages](#deploy-ke-github-pages)
- [Deploy ke Vercel](#deploy-ke-vercel)
- [Deploy ke Netlify](#deploy-ke-netlify)
- [Pembatasan](#pembatasan)
- [Lisensi](#lisensi)

## Fitur

### Definisi mesin

- Entri manual untuk:
  - Himpunan state `Q`
  - State awal
  - Himpunan state akhir `F`
  - Alfabet input `Σ`
  - Fungsi transisi `δ`
- Sinkronisasi otomatis dari format transisi teks ke tabel interaktif.
- Validasi state, alfabet, state awal, state akhir, dan format transisi.
- Pesan keberhasilan atau pesan kesalahan yang mudah dibaca.
- Deteksi otomatis apakah mesin merupakan DFA atau NFA.

### Visualisasi

- Diagram otomata berupa SVG responsif.
- State biasa ditampilkan sebagai lingkaran.
- State akhir ditampilkan sebagai lingkaran ganda.
- Panah state awal ditampilkan secara jelas.
- State dapat digeser atau dipindahkan dengan drag.
- Transisi dua arah menggunakan kurva terpisah.
- Self-loop ditampilkan dengan lengkung di atas node.
- Label simbol digabungkan jika beberapa simbol menghubungkan pasangan state yang sama.
- State aktif, diterima, dan ditolak diberi warna yang berbeda.

### Simulator

- Pengujian string berisi satu atau beberapa karakter.
- Dukungan string kosong menggunakan `ε`.
- Kontrol:
  - Mulai / Reset
  - Langkah Mundur
  - Langkah Maju
  - Jalankan Semua
  - Hentikan jalannya animasi
- Penghitungan ε-closure untuk NFA.
- Riwayat langkah lengkap beserta himpunan state aktif.
- Tampilan status `ACCEPTED` atau `REJECTED`.
- Pengaturan jeda animasi cepat, normal, atau lambat.

## Teknologi

Project ini menggunakan teknologi yang tersedia pada browser modern:

- HTML5
- CSS3
- Vanilla JavaScript
- SVG untuk diagram automata

Tidak ada:

- Framework frontend
- Package manager
- Node.js
- Dependency eksternal
- Proses build
- CDN
- Jalur aset lokal yang relatif

Keseluruhan kode aplikasi berada dalam `index.html`.

## Menjalankan Secara Lokal

### Cara termudah

1. Unduh atau klon repositori.
2. Buka file `index.html` langsung menggunakan browser.

Tidak diperlukan instalasi atau server. Namun, server lokal dapat digunakan untuk pengujian yang lebih nyaman.

### Menggunakan Python

Pastikan Python terpasang, kemudian jalankan:

```bash
cd nama-repositori
python -m http.server 8000
```

Buka:

```text
http://localhost:8000
```

### Menggunakan Node.js

Tanpa menginstal package:

```bash
npx serve .
```

Atau gunakan ekstensi **Live Server** pada VS Code.

## Cara Menggunakan

1. Pilih preset DFA atau NFA, atau isi definisi mesin secara manual.
2. Tekan **Terapkan Mesin**.
3. Pastikan pesan validasi berwarna hijau dan indikator mesin menampilkan `DFA` atau `NFA`.
4. Geser node pada diagram jika diperlukan.
5. Masukkan string pada kolom **String uji**.
6. Tekan **Mulai / Reset**.
7. Gunakan **Langkah →** atau **Jalankan Semua** untuk menjalankan simulasi.
8. Gunakan **Mundur** untuk kembali ke langkah sebelumnya.

Untuk menguji string kosong, tekan tombol **ε kosong** atau kosongkan kolom string uji.

## Format Definisi Mesin

### Himpunan state

Masukkan nama state dengan pemisah koma atau spasi.

```text
q0, q1, q2
```

Nama state akan dibaca sebagai teks. Hindari nama state yang sama persis, karena nama state bersifat unik.

### State awal

Masukkan tepat satu state yang terdapat pada `Q`.

```text
q0
```

### State akhir

Masukkan satu atau beberapa state yang terdapat pada `Q`. Pisahkan dengan koma atau spasi.

```text
q1, q2
```

### Alfabet

Masukkan setiap simbol dengan pemisah koma atau spasi. Setiap simbol harus berupa satu karakter.

```text
a, b
```

Contoh lain:

```text
0, 1
```

`ε` atau `eps` tidak boleh dimasukkan ke alfabet karena keduanya merupakan penanda transisi epsilon, bukan simbol input biasa.

### Format transisi

Format satu baris transisi:

```text
state,simbol->tujuan
```

Contoh DFA:

```text
q0,a->q1
q0,b->q0
q1,a->q0
q1,b->q1
```

Contoh NFA dengan beberapa tujuan:

```text
q0,a->q0,q1
q0,b->q0
q1,b->q2
```

Contoh transisi epsilon:

```text
q0,eps->q1
q1,ε->q2
```

Penulisan epsilon yang didukung:

- `eps`
- `epsilon`
- `ε`

Semua notasi epsilon tersebut dikonversi menjadi simbol internal `ε`.

## Mengelola Transisi

### Dari bentuk teks

Ubah isi textarea `Transisi δ`, lalu tekan **Terapkan Mesin**.

### Dari tabel transisi

Setelah mesin diterapkan, bagian tabel menampilkan transisi dalam bentuk kolom:

- **Dari**: state asal
- **Simbol**: simbol input atau `ε`
- **Ke**: satu atau beberapa state tujuan

Untuk tujuan NFA, pisahkan state tujuan dengan koma:

```text
q0,q1
```

Perubahan pada tabel diperbarui ke textarea transisi saat pengguna mengubah atau menyelesaikan penyuntingan input tabel.

Untuk menambah transisi baru, tekan **Tambah Transisi**. Untuk menghapus transisi, tekan tombol **Hapus** pada baris yang bersangkutan.

## Menentukan DFA atau NFA

Mesin akan diklasifikasikan sebagai **NFA** bila terdapat satu atau lebih kondisi berikut:

- Ada satu atau beberapa transisi epsilon.
- Satu pasangan state-simbol memiliki lebih dari satu tujuan.
- Ada state dan simbol tanpa transisi.

Jika setiap kombinasi state dan simbol memiliki tepat satu tujuan dan tidak ada epsilon, mesin diklasifikasikan sebagai **DFA**.

Mesin DFA yang belum lengkap secara teknis akan dibaca sebagai NFA oleh deteksi program karena ketidakhadirannya dianggap sebagai keadaan tanpa transisi. Namun, untuk hasil yang jelas, disarankan mendefinisikan transisi untuk seluruh pasangan state-simbol DFA atau menambahkan state penolak.

## Menggunakan Simulator

### Mulai / Reset

Mengembalikan simulator ke posisi awal.

- DFA: state aktif hanya berisi state awal.
- NFA: state aktif berisi ε-closure dari state awal.
- String kosong: pengecekan hasil dilakukan tanpa membaca karakter.

### Langkah Mundur

Mengembalikan simulator ke state aktif dan posisi karakter sebelum langkah maju terakhir.

Saat mundur, hasil akhir dan highlight hasil dihapus sebelum kondisi sebelumnya ditampilkan kembali.

### Langkah Maju

Membaca satu karakter berikutnya.

Untuk DFA:

```text
S_active = δ(S_sebelumnya, simbol)
```

Untuk NFA:

```text
S_target = gabungan δ(S_active, simbol)
S_active = ε-closure(S_target)
```

### Jalankan Semua

Memproses seluruh karakter secara otomatis menggunakan jeda yang dipilih pada **Jeda Animasi**.

Selama berjalan:

- Tombol berubah menjadi **Hentikan**
- State aktif diberi highlight biru
- Riwayat langkah diperbarui setiap pembacaan karakter

### Status akhir

**ACCEPTED** bila setidaknya satu state aktif merupakan state akhir.

**REJECTED** bila:

- Tidak ada state aktif, atau
- Tidak ada state aktif yang termasuk dalam state akhir.

## Contoh Pengujian

### 1. DFA: Jumlah karakter `a` genap

Definisi:

```text
Q: q0, q1
Awal: q0
Akhir: q0
Σ: a, b
```

Transisi:

```text
q0,a->q1
q0,b->q0
q1,a->q0
q1,b->q1
```

Pengujian:

| String | Hasil |
|---|---|
| `ε` | ACCEPTED |
| `b` | ACCEPTED |
| `abba` | ACCEPTED |
| `aba` | REJECTED |
| `aaab` | REJECTED |

### 2. NFA: Mengandung substring `ab`

Definisi:

```text
Q: q0, q1, q2
Awal: q0
Akhir: q2
Σ: a, b
```

Transisi:

```text
q0,a->q0,q1
q0,b->q0
q1,b->q2
```

Pengujian:

| String | Hasil |
|---|---|
| `aab` | ACCEPTED |
| `ab` | ACCEPTED |
| `bbabbb` | ACCEPTED |
| `bbb` | REJECTED |
| `ε` | REJECTED |

### 3. NFA: Transisi epsilon

Definisi:

```text
Q: s, p, f
Awal: s
Akhir: f
Σ: a, b
```

Transisi:

```text
s,eps->p
p,a->p
p,b->f
```

Pengujian:

| String | Hasil |
|---|---|
| `b` | ACCEPTED |
| `ab` | ACCEPTED |
| `aaab` | ACCEPTED |
| `a` | REJECTED |
| `ε` | REJECTED |

Pada awal simulasi, string kosong akan menghasilkan ε-closure `{s, p}`. Setelah membaca `b`, state aktif berpindah ke `{f}`.

## Struktur Project

```text
nama-repositori/
├── index.html
└── README.md
```

Kedua file dapat ditempatkan pada branch utama repositori. Tidak ada proses build atau struktur folder tambahan.

## Deploy ke GitHub Pages

### Melalui antarmuka GitHub

1. Buat repositori GitHub baru.
2. Unggah `index.html` dan `README.md` ke branch `main`.
3. Buka halaman repositori.
4. Masuk ke **Settings**.
5. Pilih **Pages** pada menu sebelah kiri.
6. Pada **Build and deployment**, pilih:
   - Source: **Deploy from a branch**
7. Pada bagian branch, pilih:
   - Branch: `main`
   - Folder: `/ (root)`
8. Tekan **Save**.
9. Tunggu beberapa saat hingga GitHub menampilkan URL Pages.

Format alamat hasil deployment:

```text
https://username.github.io/nama-repositori/
```

### Menggunakan Git

```bash
git init
git add index.html README.md
git commit -m "feat: add DFA and NFA simulator"
git branch -M main
git remote add origin https://github.com/username/nama-repositori.git
git push -u origin main
```

Kemudian aktifkan GitHub Pages melalui **Settings → Pages**.

## Deploy ke Vercel

1. Masuk ke akun Vercel.
2. Pilih **Add New Project**.
3. Impor repositori GitHub yang berisi project ini.
4. Konfigurasi project:
   - Framework Preset: `Other`
   - Build Command: dikosongkan
   - Output Directory: dikosongkan atau `.`
5. Tekan **Deploy**.

Karena project terdiri dari satu `index.html`, Vercel dapat menyajikannya sebagai situs statis.

## Deploy ke Netlify

### Melalui dashboard

1. Masuk ke Netlify.
2. Pilih **Add new site**.
3. Pilih **Import an existing project**.
4. Pilih provider GitHub dan repositori project.
5. Konfigurasi:
   - Base directory: dikosongkan
   - Build command: dikosongkan
   - Publish directory: `.` atau dikosongkan
6. Tekan **Deploy site**.

### Menggunakan Netlify Drop

1. Buka Netlify Drop.
2. Seret folder project atau file `index.html` ke area upload.
3. Netlify akan menampilkan URL situs sementara.

## Pembatasan

- Simulator memproses input sebagai karakter Unicode.
- Setiap simbol alfabet sebaiknya menggunakan satu karakter.
- Nama state sebaiknya tidak mengandung koma, spasi, atau tanda `->`.
- Untuk representasi epsilon, gunakan `eps`, `epsilon`, atau `ε`.
- Penyimpanan definisi mesin tidak dilakukan ke `localStorage`; reload halaman akan mengembalikan preset awal.
- Posisi node yang dipindahkan tidak disimpan permanen.
- Untuk DFA yang lengkap, hasil yang tidak terdefinisi sebaiknya diarahkan ke state penolak.

## Lisensi

Project ini dapat digunakan untuk pembelajaran, demonstrasi, presentasi, dan pengembangan akademik.
