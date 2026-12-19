<div align="center">

<img src="assets/banner.svg" alt="Gate handshake update APK INKS" width="100%">

# 🚪 Gate

**Gerbang kecil buat ngambil update APK INKS. Itu doang, nggak lebih.**

![repo](https://img.shields.io/badge/repo-publik-22c55e?style=for-the-badge)
![fungsi](https://img.shields.io/badge/fungsi-handshake%20update-0f766e?style=for-the-badge)
![platform](https://img.shields.io/badge/platform-Android-3ddc84?style=for-the-badge&logo=android&logoColor=white)

[⬇️ Unduh APK terbaru](https://github.com/CrackDoom-dev/Gate/releases/latest)

</div>

---

## 🤔 Ini repo apaan sih?

Santai, repo ini **bukan** kode aplikasi INKS. Isinya cuma **rilis APK** (file `INKS.apk`) yang dicek sama aplikasi INKS tiap kali dia mau nanya:

> "Bro, ada versi baru nggak?"

Jadi anggap aja ini **pos satpam**: INKS dateng, nanya versi, kalau ada yang baru langsung dikasih APK-nya. Udah, gitu aja.

<div align="center">
<img src="assets/alur.svg" alt="Alur handshake update" width="100%">
</div>

---

## 🧭 Jalan ceritanya

<details>
<summary><b>👀 Klik buat liat alur handshake-nya</b></summary>

<br>

1. **Cek versi.** INKS bandingin versi yang kepasang di HP kamu sama versi minimal yang dibutuhin.
2. **Ambil rilis.** INKS nanya ke GitHub rilis terbaru dari repo ini.
3. **Unduh APK.** Kalau ada yang lebih baru, file `INKS.apk` diunduh dari halaman rilis.
4. **Pasang.** Android nampilin installer, kamu tap pasang, terus buka lagi INKS.

Selama update wajib belum kelar, INKS sengaja **nggak ngirim request apa pun ke server chat**. Jadi aman, nggak ada yang nyasar.

</details>

<details>
<summary><b>📲 Cara update buat pengguna biasa</b></summary>

<br>

- Buka INKS, kalau ada update bakal muncul layar **Update wajib**.
- Tap tombol unduh, tunggu kelar, tap pasang.
- Kalau Android nanya izin pasang dari sumber ini, izinin dulu, abis itu balik lagi ke INKS.
- Mau manual? Ambil dari [halaman Releases](https://github.com/CrackDoom-dev/Gate/releases/latest), ambil file `INKS.apk` dari rilis paling atas.

> ⚠️ Pasang APK INKS **cuma** dari halaman Releases repo ini. Jangan dari link random yang dikirim orang.

</details>

---

## 🔒 Aman nggak?

<div align="center">
<img src="assets/aman.svg" alt="Repo ini cuma gerbangnya INKS" width="100%">
</div>

<details>
<summary><b>🛡️ Kenapa repo ini publik?</b></summary>

<br>

Biar aplikasi bisa cek rilis **tanpa login**. Makanya isinya sengaja dibikin kosong dari hal sensitif:

- ❌ Nggak ada data chat
- ❌ Nggak ada nomor atau akun pengguna
- ❌ Nggak ada kode server
- ✅ Cuma file rilis APK dan README ini

Kode aslinya ada di repo privat.

</details>

---

## 🛠️ Kalau lagi error

<details>
<summary><b>😵 "Tidak bisa mengambil rilis terbaru" muncul terus</b></summary>

<br>

Cek dulu hal-hal gampang ini:

- Internet kamu nyala dan stabil nggak?
- Coba buka halaman [Releases](https://github.com/CrackDoom-dev/Gate/releases/latest) di browser HP. Kalau kebuka, berarti GitHub aman.
- Tunggu hitungan mundur **"Coba lagi dalam ..."**. Itu normal, jedanya sengaja dibikin makin lama kalau gagal berkali-kali biar nggak nyepam.

</details>

<details>
<summary><b>🧓 Aku masih pake APK lama dan update nggak mau jalan</b></summary>

<br>

APK yang dibuild **sebelum repo Gate ada** masih nunjuk ke alamat update yang lama (repo privat), jadi nggak bisa ngambil rilis dari sini. Ini bukan salah kamu.

Solusinya sekali aja: unduh `INKS.apk` manual dari [Releases](https://github.com/CrackDoom-dev/Gate/releases/latest) terus pasang. Setelah itu update berikutnya jalan otomatis.

</details>

---

## 👨‍💻 Buat yang ngurus

<details>
<summary><b>🔧 Catatan maintainer</b></summary>

<br>

- Rilis di sini dibikin otomatis lewat GitHub Actions dari repo privat INKS, jangan diedit manual.
- Server dan build harus nunjuk ke repo ini: `UPDATEREPO=CrackDoom-dev/Gate`.
- Nama asset rilis harus tetap `INKS.apk`, soalnya itu yang dicari aplikasi.
- Mau tes update? Naikin versi, push, tunggu rilis kelar, terus buka APK versi lama di HP.

</details>

---

<div align="center">

Dibikin buat INKS, ngobrol santai tapi update tetap rapi 😎

</div>
