# 🧠 Git dan Dunia Simpan-Menyimpan

Bayangin kamu lagi bikin proyek — bisa kode, bisa tulisan, bisa desain — dan kamu pengen semua perubahanmu **bisa disimpan, dibatalkan, atau diulang** kapan aja.
Nah, Git tuh kayak **time machine** buat pekerjaanmu.

---

### ⚙️ A. `git init` — "Mulai Ceritanya di Sini"

Ini langkah pertama kalau kamu bikin proyek baru.

```bash
git init
```

🗣️ “Git, tolong mulai catat semua perubahan di folder ini ya.”

Git akan bikin folder tersembunyi bernama `.git` — itu otaknya Git.
Segala catatan perubahanmu disimpan di situ.

---

### 📸 B. `git add` — "Fotoin dulu"

Setiap kali kamu ubah file, Git belum langsung simpan permanen.
Kamu harus bilang: “Git, ini siap difoto.”

```bash
git add index.html
```

Atau kalau semua mau kamu tambahkan:

```bash
git add .
```

🎞️ Ini kayak kamu *prepare file buat difoto* sebelum dimasukin ke album.

---

### 🧾 C. `git commit` — "Masukin ke Album"

Sekarang kamu siap simpan perubahan itu dengan catatan kecil:

```bash
git commit -m "Tambah halaman utama"
```

Git bakal simpan foto (snapshot) perubahanmu lengkap dengan pesanmu.
🗣️ “Git, catat ya, aku baru nambah halaman utama.”

---

### 🕓 D. `git log` — "Lihat Album"

Kamu bisa lihat semua commit yang pernah kamu buat:

```bash
git log
```

Git akan tampilkan daftar commit dengan nama, tanggal, dan pesan.
Kayak kamu lihat galeri kenangan kerjaanmu 😄

---

### 🧹 E. `git status` — "Cek Kamar"

Kalau kamu pengen tahu file mana yang sudah berubah atau siap di-*commit*:

```bash
git status
```

Git bakal bilang:

* Mana yang belum disimpan
* Mana yang sudah di-*add*
* Dan branch mana kamu lagi berdiri

---

### 🕶️ F. `git diff` — "Bedain Foto Lama vs Baru"

Sebelum commit, kamu bisa lihat apa aja bedanya dengan versi sebelumnya:

```bash
git diff
```

Git bakal tampilkan baris mana yang ditambah (+) dan mana yang dihapus (-).

---

### 🧃 G. `git stash` — “Titip dulu di laci”

Kamu belum mau commit, tapi mau ganti branch atau update dulu.
Gunakan:

```bash
git stash
```

🎒 Git akan simpan semua perubahanmu sementara dan bersihin foldermu.

Lihat daftar simpanan:

```bash
git stash list
```

Ambil lagi yang terakhir disimpan:

```bash
git stash pop
```

> ⚠️ `git pop` aja gak ada, tapi `git stash pop` artinya ambil dari laci dan hapus dari daftar.

Kalau mau ambil tapi tetap simpan:

```bash
git stash apply
```

---

### 🧩 H. `git branch` dan `git checkout` — “Bikin Dunia Paralel”

Kamu bisa bikin cabang dunia kerja (branch) biar eksperimen gak ganggu versi utama.

Bikin branch baru:

```bash
git branch fitur-login
```

Pindah ke branch itu:

```bash
git checkout fitur-login
```

Sekarang kamu kerja di dunia paralel 😎
Kalau udah siap, bisa digabung (merge) ke main nanti.

---
