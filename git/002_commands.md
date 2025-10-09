# Commands
---

## 🧠 Dasar-dasar Git (versi santai tapi paham)

### 1. `git init`

> “Git, tolong jagain folder ini ya, aku mau mulai ngoding serius.”
> Bikin repository Git baru di folder itu. Mulai dari sini semua perubahan bakal dicatat.

---

### 2. `git status`

> “Git, aku udah ngapain aja nih? Aman gak?”
> Ngecek file mana yang diubah, ditambah, atau siap disimpan.

---

### 3. `git add <file>` atau `git add .`

> “Git, catat dulu perubahan ini ya, nanti aku simpen sekalian.”
> Masukin file yang diubah ke *staging area* (daftar tunggu sebelum disimpan permanen).

---

### 4. `git commit -m "pesan"`

> “Oke Git, simpen ya. Ini perubahan penting, catet pesannya biar inget.”
> Nyimpen versi terbaru kode + pesan perubahan (commit = titik sejarah projectmu).

---

### 5. `git log`

> “Coba liat deh, aku udah bikin apa aja dari dulu sampai sekarang.”
> Lihat daftar commit yang udah dibuat.

---

## 🌿 Branching (Bikin Jalur Percabangan)

### 6. `git branch`

> “Git, ada berapa jalur pengembangan sih di project ini?”
> Lihat semua branch yang ada.

### 7. `git branch fitur-login`

> “Aku mau bikin jalur baru buat nambah fitur login.”
> Bikin branch baru bernama `fitur-login`.

### 8. `git checkout fitur-login`

> “Sekarang aku pindah ke jalur login dulu, biar gak ganggu yang utama.”
> Pindah kerja ke branch `fitur-login`.

### 9. `git merge fitur-login`

> “Oke Git, gabungin hasil kerjaan login ke branch utama ya.”
> Menggabungkan perubahan dari branch lain ke branch aktif.

---

## ☁️ Remote (Main Bareng GitHub)

### 10. `git clone <url>`

> “Aku mau download project orang (atau punyaku di GitHub) ke laptop.”
> Nyalin repo dari internet ke lokal.

### 11. `git remote -v`

> “Git, server aku yang nyimpen repo ini di mana aja sih?”
> Lihat daftar remote repository.

### 12. `git pull`

> “Git, tolong ambil update terbaru dari GitHub biar kodenya kekinian.”
> Ambil perubahan dari remote dan gabungin ke lokal.

### 13. `git push`

> “Git, kirim hasil kerjaanku ke GitHub ya, biar orang lain bisa lihat.”
> Upload commit dari lokal ke remote (misal GitHub).

---

## 🧩 Bandingin & Balikin

### 14. `git diff`

> “Tunjukin dong Git, apa yang beda antara kode lama sama yang sekarang.”
> Lihat baris-baris yang berubah di file.

### 15. `git reset --hard <commit>`

> “Oops, tadi salah langkah. Balikin ke titik commit itu aja deh.”
> Kembali ke keadaan project di commit tertentu (hati-hati, ini bisa hapus perubahan lokal!).

---

## 🎒 Stash (Simpan Sementara)

### 16. `git stash`

> “Git, simpen dulu perubahan ini di saku, nanti aku lanjut lagi.”
> Nyimpen perubahan sementara tanpa di-commit. Folder kerja jadi bersih lagi.

### 17. `git stash list`

> “Git, simpananku yang di saku ada apa aja?”
> Menampilkan daftar semua *stash* yang tersimpan.

### 18. `git stash apply`

> “Git, keluarin perubahan dari stash ini ya, tapi jangan hapus dari daftar.”
> Menerapkan stash tertentu tanpa menghapusnya dari list.

### 19. `git stash pop` *(alias yang sering salah disebut sebagai “git pop”)*

> “Git, keluarkan perubahan terakhir dari saku dan hapus dari daftar stash sekalian.”
> Mengembalikan perubahan yang disimpan terakhir, lalu menghapus stash tersebut dari daftar.
> (*`git stash pop` = `git stash apply` + `git stash drop` sekaligus.*)

### 20. `git stash drop`

> “Yang tadi di saku udah gak kepake, hapus aja.”
> Menghapus stash tertentu dari daftar.

---

## 🧠 Ringkasan Cepat (biar gampang ingat)

| Kategori  | Command           | Fungsi Singkat                   |
| --------- | ----------------- | -------------------------------- |
| 🪄 Dasar  | `git init`        | Mulai repo Git baru              |
|           | `git add .`       | Siapkan perubahan                |
|           | `git commit -m`   | Simpan versi baru                |
|           | `git status`      | Cek kondisi file                 |
| 🌿 Branch | `git branch`      | Lihat/buat cabang                |
|           | `git checkout`    | Pindah cabang                    |
|           | `git merge`       | Gabung cabang                    |
| ☁️ Remote | `git clone`       | Ambil repo dari server           |
|           | `git pull`        | Ambil update terbaru             |
|           | `git push`        | Kirim commit ke server           |
| 💾 Stash  | `git stash`       | Simpan sementara                 |
|           | `git stash pop`   | Ambil simpanan & hapus dari list |
|           | `git stash apply` | Ambil simpanan tanpa hapus       |
|           | `git stash list`  | Lihat semua simpanan             |

---

Kalimat ringkasnya:

> Kalau kamu mau “nyimpen sebentar”, pakai `git stash`.
> Kalau mau “balikin yang disimpen”, pakai `git stash pop`.
> Dan jangan ketik `git pop` — Git bakal bilang: *“eh, itu gak ada commandnya 😅”*.

---
