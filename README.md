<div align="center">

<img src="assets/banner.svg" alt="Gate handshake update APK INKS" width="100%">

# Gate

**Gerbang kecil buat ngambil update APK INKS. Itu doang, nggak lebih.**

![repo](https://img.shields.io/badge/repo-publik-22c55e?style=for-the-badge)
![fungsi](https://img.shields.io/badge/fungsi-handshake%20update-0f766e?style=for-the-badge)
![platform](https://img.shields.io/badge/platform-Android-3ddc84?style=for-the-badge&logo=android&logoColor=white)

[Unduh APK terbaru](https://github.com/CrackDoom-dev/Gate/releases/latest)

</div>

---

## Ini repo apaan sih?

Repo ini **bukan** kode aplikasi INKS. Isinya cuma **rilis APK** (file `INKS.apk`) yang dicek sama aplikasi INKS tiap kali dia mau nanya:

> "Bro, ada versi baru nggak?"

Anggap aja ini **pos satpam**: INKS dateng, nanya versi, kalau ada yang baru langsung dikasih APK-nya.

<div align="center">
<img src="assets/alur.svg" alt="Alur handshake update" width="100%">
</div>

---

## Kenalan sama INKS

<details>
<summary><b>Klik buat tau INKS itu apa</b></summary>

<br>

<div align="center">
<img src="assets/inks.svg" alt="Kenalan sama INKS" width="100%">
</div>

INKS itu aplikasi chat yang jalan di **server milik sendiri**, dibikin buat yang butuh privasi tinggi.

- Chat pribadi dan grup terenkripsi end to end.
- Panggilan suara dan video multi peserta (SFU), plus share layar.
- Status 24 jam dan pencadangan terenkripsi.
- Database, media, dan retensi pesan dikontrol penuh sama pemilik server.
- Satu satunya yang numpang pihak luar cuma notifikasi lewat Firebase Cloud Messaging.

Kode INKS ada di repo privat. Repo Gate ini cuma pintu buat ngambil APK-nya.

</details>

---

## Pohon proyek INKS

<details>
<summary><b>Klik buat liat struktur proyek dan jalur rilisnya</b></summary>

<br>

<div align="center">
<img src="assets/pohon.svg" alt="Pohon proyek INKS dan jalur rilis APK lewat Gate" width="100%">
</div>

| Bagian | Isinya |
| --- | --- |
| `android-app/` | Klien Android native: Kotlin, Jetpack Compose, Room, DataStore, Koin, kripto E2E, WebRTC |
| `server-rs/` | Backend Rust tunggal: Axum, SQLite, WebSocket, SFU panggilan, sinkronisasi |
| `client/` | Klien web pendamping |
| `scripts/` | Skrip jalanin server di Termux |
| `.github/workflows/inks.yml` | Pipeline yang nge-build dan nyebar `INKS.apk` ke repo Gate |

Cuma `INKS.apk` yang keluar dari repo privat ke sini. Kodenya tetap di dalam.

</details>

---

## Jalan ceritanya

<details>
<summary><b>Klik buat liat alur handshake-nya</b></summary>

<br>

<div align="center">
<img src="assets/jalan.svg" alt="Jalan cerita update INKS lima langkah" width="100%">
</div>

1. **Cek versi.** INKS bandingin versi yang kepasang di HP sama versi minimal yang dibutuhin.
2. **Ambil rilis.** INKS nanya ke GitHub rilis terbaru dari repo ini.
3. **Unduh APK.** Kalau ada yang lebih baru, `INKS.apk` diunduh dari halaman rilis. Kalau terputus, unduhan nyambung lagi dari byte terakhir.
4. **Verifikasi.** Ukuran file, sha256, dan nama paket dicek dulu sebelum tombol Pasang muncul.
5. **Pasang.** Android nampilin installer, kamu tap pasang, terus buka lagi INKS.

Selama update wajib belum kelar, INKS sengaja **nggak ngirim request apa pun ke server chat**. Jadi aman, nggak ada yang nyasar.

</details>

<details>
<summary><b>Cara update buat pengguna biasa</b></summary>

<br>

- Buka INKS, kalau ada update bakal muncul layar **Update wajib**.
- Tap tombol unduh, tunggu kelar, tap pasang.
- Kalau Android nanya izin pasang dari sumber ini, izinin dulu, abis itu balik lagi ke INKS.
- Mau manual? Ambil `INKS.apk` dari [halaman Releases](https://github.com/CrackDoom-dev/Gate/releases/latest), rilis paling atas.

> Pasang APK INKS **cuma** dari halaman Releases repo ini. Jangan dari link random yang dikirim orang.

</details>

---

## Kalau lagi error

<details>
<summary><b>Klik buat liat error yang sering muncul dan solusinya</b></summary>

<br>

<div align="center">
<img src="assets/error.svg" alt="Error saat update INKS dan cara mengatasinya" width="100%">
</div>

| Gejala | Penyebab | Solusi |
| --- | --- | --- |
| Tidak bisa mengambil rilis terbaru | Internet mati, belum ada rilis, atau repo rilis masih private | Buka [Releases](https://github.com/CrackDoom-dev/Gate/releases/latest) di browser HP. Kalau kebuka, GitHub aman. Tunggu hitungan mundur Coba lagi |
| Berkas unduhan rusak atau tidak valid | Ukuran, sha256, atau nama paket tidak cocok | Tekan Coba lagi, file diunduh ulang dari awal |
| Unduhan terhenti terus | Koneksi putus di tengah jalan | Tekan Lanjutkan unduhan, nyambung dari bagian yang udah ada |
| Tombol Pasang tidak membuka installer | Izin pasang dari sumber ini belum aktif | Izinin buat INKS di pengaturan yang kebuka, balik ke INKS, tekan Pasang lagi |
| Update tidak jalan di APK lama | Build lama masih nunjuk ke alamat update yang lama (repo privat) | Unduh `INKS.apk` manual dari Releases dan pasang sekali. Setelah itu update jalan otomatis |

Jeda tombol Coba lagi sengaja makin lama kalau gagal berkali kali: 1, 2, 4, 8, sampai mentok 15 menit. Jedanya kesimpen, jadi nutup lalu buka app nggak ngereset hitungan.

</details>

---

## Kalau ada serangan

<details>
<summary><b>Klik buat liat apa yang jaga INKS</b></summary>

<br>

<div align="center">
<img src="assets/serangan.svg" alt="Jenis serangan dan penjaga yang menahannya" width="100%">
</div>

| Serangan | Yang nahan |
| --- | --- |
| APK palsu dari link random | Unduhan cuma dari Releases repo ini, lalu ukuran, sha256, dan nama paket dicek sebelum Pasang |
| Lalu lintas disadap di tunnel atau proxy | Semua permintaan dibungkus amplop terenkripsi: ECDH P-256, HKDF-SHA256, AES-256-GCM |
| Permintaan lama dikirim ulang | Penjaga replay 120 detik di server |
| Tebak OTP atau banjir login | Batas 5 permintaan per jam, per nomor dan per IP |
| Isi repo Gate dibongkar | Isinya cuma rilis, README, dan banner. Token rilis cuma izin Contents ke repo Gate |
| APK versi lama dipakai | Server bales HTTP 426 plus link rilis, APK ngunci semua permintaan sampai update |

Curiga nemu APK INKS dari sumber lain? Jangan dipasang. Bandingin dulu sama rilis di halaman Releases repo ini.

</details>

---

## Aman nggak?

<div align="center">
<img src="assets/aman.svg" alt="Repo ini cuma gerbangnya INKS" width="100%">
</div>

<details>
<summary><b>Kenapa repo ini publik?</b></summary>

<br>

Biar aplikasi bisa cek rilis **tanpa login**. Makanya isinya sengaja dibikin kosong dari hal sensitif:

- Nggak ada data chat
- Nggak ada nomor atau akun pengguna
- Nggak ada kode server
- Cuma file rilis APK, README ini, dan gambar banner

Kode aslinya ada di repo privat.

</details>

---

## Buat yang ngurus

<details>
<summary><b>Catatan maintainer</b></summary>

<br>

- Rilis di sini dibikin otomatis lewat GitHub Actions dari repo privat INKS, jangan diedit manual.
- Server dan build harus nunjuk ke repo ini: `UPDATEREPO=CrackDoom-dev/Gate`.
- Workflow butuh secret `RELEASETOKEN`: token fine grained, akses cuma ke repo Gate, izin Contents baca dan tulis.
- Nama asset rilis harus tetap `INKS.apk`, soalnya itu yang dicari aplikasi.
- Nama repo ketanam di APK pas build. Kalau repo rilis pindah, build ulang APK-nya.
- Mau tes update? Naikin versi minimal, push, tunggu rilis kelar, terus buka APK versi lama di HP. Balikin angkanya abis tes biar pengguna lain nggak ikut ke-lock.

</details>

---

<div align="center">

Dibikin buat INKS, ngobrol santai tapi update tetap rapi

</div>
