# 🪄 copasKode: Anti-Rata-Kiri Club!

Pernah nggak sih lagi asyik-asyik bikin *cheatsheet* Python, pas *copy* kode dari VSCode terus di-*paste* ke WPS Writer, eh malah jadi **rata kiri semua**? Indentasi hilang, warna *syntax highlighting* lenyap, dan kode Python yang tadinya estetik mendadak berubah jadi teks biasa yang bikin sakit mata. 

Daripada capek benerin spasi satu-satu secara manual, lahirlah **`copasKode`** sebagai skrip penyelamat hidup! Skrip ini bertugas menyulap isi *clipboard* dari VSCode supaya pas di-*paste* ke WPS, **indentasi dan warna *syntax highlighting*-nya tetap utuh** seperti aslinya.

> ⚠️ **Catatan Backup Pribadi:** Repo ini memang sengaja saya buat untuk nyimpen data pribadi. Kalau kamu nge-clone dan nemu kendala atau error, **do it with your own risk** ya.

---

## 🖼️ Preview

Intip hasil paste kode di aplikasi wps:

<details>
  <summary><b>Klik buat lihat pratinjau Dashboard</b></summary>
  <br>
  <a href="preview/copas_kode" target="_blank">
    <img src="preview/copas_kode" alt="tampilan paste kode di wps" width="100%">
  </a>
</details>

## 🛠️ Persiapan & Instalasi (Khusus Pengguna Linux)

Biar skrip `copasKode` bisa dipanggil dari mana saja tanpa ribet, simpan di direktori lokal sistem linux:

1. Letakkan file **`copasKode`** ke dalam folder:
   ```text
   ~/.local/bin/
   ```
2. Jangan lupa kasih izin eksekusi biar skripnya nggak ngambek pas dipanggil:
   ```bash
   chmod +x ~/.local/bin/copasKode
   ```

---

## ⚡ Bikin Shortcut Biar Makin Sat-Set

Biar nggak perlu buka terminal tiap mau *copy-paste* kode, kita bikinin jalan pintas (*custom shortcut*) di pengaturan kde plasma:

1. Buka **Settings** (Pengaturan) > masuk ke menu **Keyboard / Shortcuts**.
2. Klik **Add New** > pilih **Command or Script**.
3. Pada kolom *Command* yang muncul, *paste* jalur lengkap lokasi file `copasKode` tadi (contoh: `/home/username/.local/bin/copasKode`).
4. Set kombinasi tombolnya ke:
   ```text
   Shift + Alt + C
   ```
   > **Kenapa `Shift + Alt + C`?** Karena kombinasi ini aman dan nggak bentrok sama *shortcut* bawaan di VSCode. Jadi jari tetap nyaman tanpa drama salah pencet!

---

## 🚀 Cara Pakai (Cuma 3 Langkah!)

Kalau semuanya sudah siap, ritual *copy-paste* kode ke WPS sekarang sesimpel ini:

1. **Block & Copy** kode Python di VSCode pakai `Ctrl + C` seperti biasa.
2. **Jalankan `copasKode`** dengan menekan `Shift + Alt + C` (tunggu sedetik sampai skrip selesai memproses *clipboard*).
3. **Buka WPS** dan tekan `Ctrl + V`. 

*Voila!* Kode Python kamu langsung mendarat dengan mulus lengkap beserta indentasi dan warna-warni *syntax*-nya. Selamat bikin *cheatsheet* tanpa emosi! 🎉

## 🤲 Puji dan Syukur
Segala puji bagi Alloh SWT, Tuhan Semesta Alam, atas limpahan rahmat dan kemudahan-Nya sehingga perancangan lingkungan kerja ini bisa selesai dengan baik. Segala bentuk pencapaian, kemudahan, dan kelancaran dalam proses pengembangan konfigurasi ini tidak terlepas dari pertolongan-Nya.
