# 🧭 Tips Survival Git — Reset, Revert, Log, dan Recovery

> (alias: “cara nggak panik pas ngelakuin kesalahan di Git 😅”)

---

### ⚠️ A. `git log` — “Kotak Hitam Pesawat”

Sebelum ngomong soal kesalahan, kamu harus tahu dulu:
Git **selalu nyimpen sejarah.**
Setiap commit itu kayak “checkpoint” dalam game.

Lihat semua commit:

```bash
git log
```

Kalau pengen ringkas:

```bash
git log --oneline
```

Output-nya biasanya:

```
a5f2b1a Tambah fitur login
d1e3c6e Update tampilan homepage
7c8b9af Inisialisasi project
```

Kode di depan (`a5f2b1a`) itu semacam **ID waktu perjalanan** kamu.

---

### ⏪ B. `git checkout <commit>` — “Waktu Mundur Sementara”

Kalau kamu pengen **lihat versi lama**, tapi gak mau ubah sejarah:

```bash
git checkout 7c8b9af
```

🧠 Artinya:

> “Git, tunjukin proyek seperti saat commit ini dulu.”

Tapi kamu *keluar dari branch aktif*, jadi kalau udah selesai dan mau balik:

```bash
git checkout main
```

---

### 🧨 C. `git reset` — “Undo yang Beneran Balik”

Kadang kamu udah commit tapi sadar “Aduh, salah versi 😭”

Tergantung seberapa jauh kamu mau “menghapus jejak”:

#### 1️⃣ Hapus commit tapi simpan perubahan di file

```bash
git reset --soft HEAD~1
```

> “Git, undo commit terakhir, tapi jangan hapus editanku.”

#### 2️⃣ Hapus commit dan buang perubahan juga

```bash
git reset --hard HEAD~1
```

> “Git, pura-pura commit terakhir gak pernah ada.”

💣 Hati-hati, ini bisa hapus kerjaanmu kalau belum di-push ke remote!

---

### 🧯 D. `git revert` — “Undo Aman di Depan Umum”

Kalau commit udah di-*push* ke GitHub dan kamu mau membatalkan tanpa ngacauin sejarah, gunakan:

```bash
git revert a5f2b1a
```

Git akan bikin commit baru yang membalikkan perubahan dari commit itu.
🗣️ “Git, bikin commit baru yang nyetabilin kesalahan kemarin.”

Jadi sejarah tetap aman, gak bikin tim bingung.

---

### 🕵️‍♂️ E. `git reflog` — “Mode Detektif”

Pernah gak, kamu panik karena ngerasa commit hilang?
Padahal cuma salah reset atau checkout?

Git punya log rahasia buat nyimpen semua gerakanmu:

```bash
git reflog
```

Contoh hasilnya:

```
7c8b9af HEAD@{0}: reset: moving to HEAD~1
d1e3c6e HEAD@{1}: commit: Update tampilan homepage
a5f2b1a HEAD@{2}: commit: Tambah fitur login
```

Dari situ kamu bisa “lompat balik” ke titik mana pun:

```bash
git checkout a5f2b1a
```

🧙 Git itu kayak punya *undo multi-level* bahkan setelah kamu pikir udah kacau.

---

### 🧠 F. Cheat Sheet Survival Git

| Kondisi                                  | Command                   | Efek                     |
| ---------------------------------------- | ------------------------- | ------------------------ |
| Lihat semua commit                       | `git log --oneline`       | Ringkasan sejarah commit |
| Lihat semua aksi, bahkan yang “terhapus” | `git reflog`              | Mode detektif            |
| Undo commit terakhir (file aman)         | `git reset --soft HEAD~1` | Balik ke sebelum commit  |
| Undo commit terakhir (hapus file juga)   | `git reset --hard HEAD~1` | Seolah gak pernah commit |
| Undo aman (buat publik)                  | `git revert <id>`         | Bikin commit pembatal    |
| Kembali ke versi lama sementara          | `git checkout <id>`       | Time travel mode         |

---

### 🧩 G. Filosofi Git:

Git itu **tidak pernah benar-benar lupa.**
Bahkan saat kamu merasa “semuanya hilang,” Git cuma nyembunyiin jejaknya — dan kamu bisa *detektifin* balik.

> 🔑 Kuncinya cuma satu: jangan panik, buka `git log` atau `git reflog`, dan Git akan kasih jalan pulang. 😄

---
