# 🧑‍💻✨ Belajar Git Pertama

> Dari “folder kosong” sampai “project tampil di GitHub”

---

### 🪄 **Langkah 1 – Bikin Folder Project**

Kita mulai dari hal paling dasar dulu.

```bash
mkdir belajar-git
cd belajar-git
```

> Artinya: Bikin folder bernama `belajar-git` dan masuk ke dalamnya.
> Kayak nyiapin “meja kerja” baru buat ngoding.

---

### 🧱 **Langkah 2 – Kenalin Folder Ini ke Git**

Sekarang kita bilang ke Git:
“Git, tolong awasi semua yang aku kerjain di sini ya.”

```bash
git init
```

> Git langsung bikin folder rahasia bernama `.git`.
> Di situ dia bakal nyimpen semua sejarah projectmu.

---

### 📄 **Langkah 3 – Bikin File Pertama**

Bikin file baru, misalnya `halo.txt`:

```bash
echo "Halo, Git!" > halo.txt
```

> Sekarang kamu punya satu file di folder project.
> Tapi Git belum tahu kamu mau nyimpen file itu.

---

### 🧺 **Langkah 4 – Daftarkan File-nya ke Git**

Kita bilang:

> “Git, catat file ini ya, nanti aku simpen permanen.”

```bash
git add halo.txt
```

Kalau kamu mau semua file di folder dicatat:

```bash
git add .
```

---

### 🗄️ **Langkah 5 – Simpan Versi Pertama (Commit)**

Sekarang kita bilang ke Git:

> “Git, simpen semua perubahan itu dan kasih catatan.”

```bash
git commit -m "Commit pertama: tambah halo.txt"
```

🎉 Selamat!
Kamu baru aja bikin **commit pertama** — versi awal projectmu.

---

### 🔍 **Langkah 6 – Cek Riwayat Commit**

Coba lihat daftar commit yang kamu punya:

```bash
git log
```

Kamu bakal lihat sesuatu kayak:

```
commit 123abc...
Author: Kamu <emailmu>
Date: ...
    Commit pertama: tambah halo.txt
```

---

### 🌿 **Langkah 7 – Bikin Cabang Baru (Branch)**

Sekarang kamu mau coba fitur baru, misal bikin file tambahan, tapi gak mau ganggu versi utama.

```bash
git branch fitur-salam
git checkout fitur-salam
```

> Sekarang kamu pindah ke *branch* `fitur-salam`.
> Semua perubahan di sini gak ngubah branch utama.

Coba ubah file:

```bash
echo "Halo, dunia!" > salam.txt
git add .
git commit -m "Tambah salam.txt di branch fitur-salam"
```

---

### 🧩 **Langkah 8 – Gabungkan (Merge)**

Udah puas di branch baru? Gabungin ke branch utama.

```bash
git checkout main
git merge fitur-salam
```

> Sekarang `salam.txt` ikut masuk ke branch utama (`main`).

---

### ☁️ **Langkah 9 – Hubungkan ke GitHub**

Buka GitHub → buat repo baru (tanpa README, biar gak konflik).
Misal URL-nya:

```
https://github.com/namamu/belajar-git.git
```

Sekarang hubungkan repo lokal ke GitHub:

```bash
git remote add origin https://github.com/namamu/belajar-git.git
```

---

### 🚀 **Langkah 10 – Kirim ke GitHub**

Terakhir, kirim hasil kerjamu ke server GitHub:

```bash
git push -u origin main
```

> 🎉 Sekarang project-mu resmi online di GitHub!
> Bisa dilihat dari mana aja, bahkan bisa dikerjain bareng teman.

---

### 💾 Bonus – Stash (Simpan Sementara)

Kalau kamu udah ubah file tapi belum mau commit, bisa kamu “titip” dulu:

```bash
git stash
```

> Semua perubahan disimpan sementara dan folder kamu balik bersih.

Nanti kalau udah siap lanjut:

```bash
git stash pop
```

> Perubahanmu balik lagi ke folder kerja.
> (Kalau kamu pernah denger orang bilang “git pop”, ini maksudnya 😄)

---

## 🎯 Rangkuman Cepat

| Tahap | Command                   | Fungsi                                    |
| ----- | ------------------------- | ----------------------------------------- |
| 1️⃣   | `git init`                | Mulai repo Git                            |
| 2️⃣   | `git add .`               | Daftarkan file yang mau disimpan          |
| 3️⃣   | `git commit -m`           | Simpan versi baru                         |
| 4️⃣   | `git branch` / `checkout` | Bikin dan pindah cabang                   |
| 5️⃣   | `git merge`               | Gabung cabang                             |
| 6️⃣   | `git remote add origin`   | Hubungkan ke GitHub                       |
| 7️⃣   | `git push`                | Upload ke GitHub                          |
| 🧩    | `git stash pop`           | Simpan dan kembalikan perubahan sementara |

---

### 🧠 Inti dari semua ini:

> “Git itu bukan cuma nyimpen file, tapi nyimpen sejarah.
> Setiap `commit` adalah langkah kecil yang bisa kamu putar balik kapan pun.”

---
