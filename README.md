# Bikin video motion dari HTML

Tutorial pemula, bahasa Indonesia. Kamu akan menjalankan satu contoh, mengubahnya, lalu merendernya jadi MP4.

![Hasil akhir contoh: kalimat, timeline, lalu layar penuh warna oranye](hasil/contoh.gif)

Video 9 detik di atas dibuat dari satu file: [`contoh/index.html`](contoh/index.html). Versi MP4-nya ada di [`hasil/contoh.mp4`](hasil/contoh.mp4).

Alat yang dipakai adalah [HyperFrames](https://github.com/heygen-com/hyperframes), gratis dan open source (Apache 2.0). Kamu menulis halaman HTML, HyperFrames memotretnya frame demi frame, lalu menyusunnya jadi video.

## 1. Pasang alatnya

Kamu butuh Node.js 22.19 ke atas dan FFmpeg.

**Mac** (pakai [Homebrew](https://brew.sh))

```bash
brew install node ffmpeg
```

**Windows** (PowerShell)

```powershell
winget install OpenJS.NodeJS.LTS
winget install Gyan.FFmpeg
```

Tutup terminal, buka lagi, lalu cek:

```bash
node -v
ffmpeg -version
```

Kalau dua-duanya menampilkan nomor versi, lanjut.

## 2. Jalankan contohnya

Klik **Code → Download ZIP** di halaman repo ini, ekstrak, lalu buka terminal di folder `contoh`.

```bash
npm run dev
```

Perintah pertama agak lama karena mengunduh HyperFrames. Setelah itu preview terbuka di browser. Kalau tidak terbuka sendiri, salin alamat yang tampil di terminal, utuh sampai ujungnya.

Biarkan terminal itu menyala. Setiap kali `index.html` disimpan, preview ikut berubah.

## 3. Kenali tiga bagian file

Buka `contoh/index.html` di editor teks. Isinya tiga bagian, sudah ditandai komentar bernomor.

| Bagian | Menjawab | Contoh |
| --- | --- | --- |
| Tampilan (`<style>`) | Di mana, sebesar apa, warna apa | `font-size: 150px` |
| Isi (`<div id="root">`) | Apa yang tampil, dari detik berapa, berapa lama | `data-start="6.2" data-duration="2.8"` |
| Gerakan (`<script>`) | Berubah dari apa ke apa | `tl.fromTo(...)` |

Baris gerakan dibaca seperti ini:

```js
tl.fromTo("#teks3", { opacity: 0, scale: 1.15 }, { opacity: 1, scale: 1, duration: 0.5, ease: "expo.out" }, 6.3);
//         siapa     keadaan awal                 keadaan akhir           lama           rasa gerak           mulai detik ke-
```

`ease` menentukan rasa geraknya. Tiga ini cukup untuk mulai:

| Ease | Rasanya | Pakai untuk |
| --- | --- | --- |
| `expo.out` | Cepat di awal, mendarat halus | Elemen masuk |
| `power3.in` | Pelan di awal, makin cepat | Elemen keluar |
| `none` | Kecepatan tetap | Progress bar, playhead |

## 4. Ubah sendiri

Kerjakan berurutan. Simpan file setelah tiap langkah dan lihat preview.

**a. Ganti teks dan warna.** Di bagian paling atas file, ubah nilai `default`:

```json
{"id":"teks3","type":"string","label":"Teks 3","default":"Halo, Budi."},
```

```json
{"id":"aksen","type":"color","label":"Warna aksen","default":"#FFB000"}
```

**b. Ganti rasa gerak.** Cari baris `#titik` di Adegan 1, lalu ganti jadi:

```js
tl.fromTo("#titik", { scale: 0 }, { scale: 1, duration: 1, ease: "elastic.out(1, 0.4)" }, 0.6);
```

Titiknya sekarang memantul seperti karet.

**c. Tambah elemen baru.** Tiga tempelan, satu untuk tiap bagian file.

Di `<style>`, sebelum `#jalur`:

```css
#nama { position: absolute; left: 252px; top: 780px; z-index: 5; font-family: "Inter", sans-serif; font-size: 44px; color: var(--tinta); }
```

Di bawah baris `<p id="perintah" ...>`:

```html
<p id="nama" class="clip" data-start="6.8" data-duration="2.2" data-track-index="4">Dibuat oleh Budi</p>
```

Di `<script>`, sebelum `window.__timelines["main"] = tl;`:

```js
tl.fromTo("#nama", { opacity: 0, x: -40 }, { opacity: 1, x: 0, duration: 0.5, ease: "power4.out" }, 6.8);
```

## 5. Cek, lalu render

```bash
npm run check
npm run render
```

`check` mencari kesalahan seperti teks keluar layar atau kontras terlalu rendah. Contoh ini memunculkan dua peringatan (`⚠`) soal kerapian file. Keduanya boleh diabaikan. Tanda `✗` harus dibereskan dulu.

`render` menyimpan MP4 di folder `contoh/renders/`. Contoh 9 detik ini butuh sekitar 20 detik di MacBook Intel dengan RAM 8 GB.

## 6. Bikin video baru

```bash
npx hyperframes init video-ku
```

Untuk Reels, TikTok, atau Shorts, minta kanvas tegak 1080x1920:

```bash
npx hyperframes init video-ku --resolution portrait
```

## 7. Pakai Claude Code (opsional)

HyperFrames punya skill untuk AI coding agent. Pasang sekali:

```bash
npx hyperframes skills update
```

Buka Claude Code di folder videomu, lalu minta dengan detail. Contoh prompt:

```text
Pakai /hyperframes. Buat video 12 detik, 1080x1920, untuk promo kopi susu.
Adegan 1 (0-3 dtk): "Ngantuk jam 2 siang?" tampil sejak frame pertama.
Adegan 2 (3-8 dtk): foto assets/kopi.jpg, zoom pelan, harga Rp18.000 masuk dari kiri.
Adegan 3 (8-12 dtk): nama toko dan alamat, diam minimal 2 detik.
Warna: cokelat tua #3B2417 dan krem #F2E3CF. Tanpa suara.
Tunjukkan preview dulu, jangan render sebelum saya setuju.
```

Durasi, teks, dan warna yang jelas mengurangi bolak-balik revisi.

## Kalau macet

| Gejala | Coba |
| --- | --- |
| `command not found` setelah pasang | Tutup semua jendela terminal, buka lagi |
| Chrome tidak ditemukan | `npx hyperframes browser ensure` |
| Elemen tidak muncul | Cek `class="clip"`, `data-start`, dan `data-duration` |
| Video terpotong | Naikkan `data-duration` di `<div id="root">` |
| Gerakan tidak jalan | Nama di `tl.fromTo("#nama")` harus sama dengan `id="nama"` |
| Penyebabnya belum jelas | `npx hyperframes doctor` |

HyperFrames mengirim data pemakaian ke pembuatnya. Matikan dengan `npx hyperframes telemetry disable`.

## Lanjut belajar

- [Dokumentasi HyperFrames](https://hyperframes.heygen.com/introduction)
- [Contoh video dan kodenya](https://hyperframes.heygen.com/examples)
- [Daftar ease GSAP, bisa dicoba langsung](https://gsap.com/docs/v3/Eases/)

## Alat pihak lain

Teks tutorial dan kode contoh di repo ini ditulis khusus untuk tutorial ini. Repo ini tidak menyertakan kode, font, gambar, atau musik milik pihak lain.

Alat berikut diunduh terpisah saat kamu menjalankan contohnya, dengan lisensi masing-masing: [HyperFrames](https://github.com/heygen-com/hyperframes) (Apache 2.0), [GSAP](https://gsap.com/standard-license) (Standard License), serta font Archivo Black, Inter, dan JetBrains Mono (SIL Open Font License).
