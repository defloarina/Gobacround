<div align="center">

# Gobacround — Pro Video Player

**Pemutar video modern untuk file lokal dan streaming URL secara langsung di browser.**

[![Buka Pemutar](https://img.shields.io/badge/▶_Buka-Pemutar-e50914?style=for-the-badge)](https://github.com/defloarina/Gobacround/blob/main/player.html)
[![HTML](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](player.html)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](player.html)
[![CSS](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)](player.html)

</div>

## Tentang

**Gobacround** adalah aplikasi pemutar video berbasis web yang ringan dan responsif. Dibangun dengan HTML, CSS, dan JavaScript murni, program ini dapat memutar video dari perangkat maupun tautan video online tanpa instalasi tambahan.

## Fitur

- **Playlist dinamis** — tambahkan banyak video sekaligus
- **Video offline** — putar file video langsung dari perangkat
- **Video online** — tambahkan video melalui URL
- **Picture-in-Picture** — tetap menonton sambil membuka aplikasi lain
- **Kontrol pemutaran** — navigasi, volume, dan layar penuh bawaan browser
- **Kelola playlist** — hapus satu video atau kosongkan seluruh daftar
- **Antarmuka gelap** — desain bertema gelap yang nyaman untuk menonton
- **Tanpa dependensi** — tidak membutuhkan framework atau library eksternal

## Memulai

### Jalankan langsung

1. Unduh atau clone repositori:

```bash
git clone https://github.com/defloarina/Gobacround.git
cd Gobacround
```

2. Buka `player.html` melalui browser.

### Jalankan dengan server lokal

```bash
python -m http.server 8000
```

Kemudian kunjungi:

```text
http://localhost:8000/player.html
```

> Server lokal opsional, tetapi direkomendasikan agar browser dapat melayani berkas dengan lebih konsisten.

## Cara Penggunaan

### Tambah video dari perangkat

1. Klik **Pilih File Video**.
2. Pilih satu atau beberapa berkas video.
3. Video akan muncul pada daftar playlist.

### Tambah video dari URL

1. Masukkan URL video pada kolom **Tambah Video Online**.
2. Klik **Tambah URL**.
3. Pilih video pada playlist untuk memutar.

Format dan pemutaran video online bergantung pada dukungan format browser serta kebijakan CORS sumber video.

### Picture-in-Picture

Klik tombol **Picture in Picture** saat video sedang dimuat. Browser mendukung fitur ini pada viewport yang kompatibel.

## Struktur Proyek

```text
Gobacround/
├── player.html    # Antarmuka, gaya, dan logika pemutar
└── README.md      # Dokumentasi proyek
```

## Teknologi

- HTML5
- CSS3
- JavaScript
- HTML5 `<video>` API
- Picture-in-Picture API
- `URL.createObjectURL()` untuk berkas lokal

## Browser

Gunakan versi browser modern seperti:

- Google Chrome
- Microsoft Edge
- Mozilla Firefox
- Safari

Dukungan Picture-in-Picture dapat berbeda antar browser.

## Kontribusi

Kontribusi sangat terbuka.

1. Fork repositori ini.
2. Buat branch fitur:

```bash
git checkout -b fitur/nama-fitur
```

3. Commit perubahan:

```bash
git commit -m "Menambahkan fitur baru"
```

4. Push branch dan buka Pull Request.

## Lisensi

Lisensi belum ditentukan.

## Pembuat

Dibuat oleh [defloarina](https://github.com/defloarina).

---

<div align="center">

Jika proyek ini berguna, jangan lupa beri **bintang** pada repositori ini.

</div>
