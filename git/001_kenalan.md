# Kenalan

---

## 🧑‍💻✨ Sesi Kenalan: "Hai, Aku Git!"

### 👋 Siapa Git itu?

Halo! Namaku **Git**.
Aku tuh semacam **mesin waktu buat kode**.
Aku bisa bantu kamu **nyimpen setiap versi** dari project-mu — jadi kalau kamu salah ubah atau pengen balik ke versi sebelumnya, tinggal *“klik rewind”* aja.

Bayangin aja aku kayak:

> “Temen yang rajin nyatet semua perubahan kamu, tapi gak pernah ngeluh.”

---

### 🗃️ Apa yang Aku Lakuin?

Kalau kamu lagi ngoding, biasanya file berubah-ubah, kan?
Nah, aku bantu kamu buat:

1. **Nyatet semua perubahan.**
   Setiap kali kamu bilang “Git, simpen ya!”, aku buatin catatan di sejarah projectmu.

2. **Balikin versi lama.**
   Salah edit? Gak panik. Aku bisa bawa kamu balik ke versi yang aman.

3. **Kerja bareng teman.**
   Mau kerja bareng 5 orang? Gak masalah. Aku bisa bantu gabungin semua perubahan kalian (asal gak berantem di baris kode yang sama 😆).

4. **Nyimpen project di internet (GitHub, GitLab, dll).**
   Biar project kamu bisa diakses dari mana aja, dan orang lain bisa bantu juga.

---

### 🧱 Cara Aku Bekerja (Sederhananya)

Kita akan sering ketemu 3 tempat penting:

| Tempat           | Nama Git-nya        | Artinya                                |
| ---------------- | ------------------- | -------------------------------------- |
| 🖥️ Folder kerja | *Working Directory* | Tempat kamu ngoding                    |
| 🧺 Tempat nunggu | *Staging Area*      | Tempat file siap disimpan              |
| 🗄️ Arsip besar  | *Repository (Repo)* | Tempat versi-versi tersimpan selamanya |

---

### 🚦 Alur Dasar Git (Langkah demi Langkah)

1. **`git init`** → “Git, mulai catat project ini ya.”
2. **`git add .`** → “Yang ini aku mau simpen.”
3. **`git commit -m "pesan"`** → “Simpan ya, kasih catatan: ‘nambah fitur login’.”
4. **`git log`** → “Tunjukin daftar simpananku.”
5. **`git checkout`** → “Balik ke versi sebelumnya dulu ah.”

Dan kalau mau kerja bareng:

6. **`git push`** → “Kirim hasil kerjaku ke GitHub.”
7. **`git pull`** → “Ambil update terbaru dari temenku.”

---

### 🌿 Bonus: Branch

Git juga jago bikin “dunia paralel” versi kode kamu.

> Misalnya kamu lagi di *branch utama* (`main`), tapi pengen nyoba bikin fitur baru tanpa ganggu versi utama.

Kamu bisa bilang:

```bash
git branch fitur-login
git checkout fitur-login
```

Sekarang kamu ada di jalur baru!
Kalau udah beres, tinggal:

```bash
git merge fitur-login
```

Biar hasilnya digabung ke versi utama.

---

### 💾 Stash: Simpen Dulu, Nanti Lanjut

Kadang kamu lagi ngoding tapi harus pindah branch. Belum sempat commit?
Bilang aja ke Git:

```bash
git stash
```

Nanti kalau udah siap lanjut:

```bash
git stash pop
```

Git akan balikin semua perubahanmu yang disimpan tadi.

---

### 🎉 Kesimpulan

Git itu bukan sekadar alat, tapi kayak **partner ngoding yang disiplin banget**.
Dia inget semua yang kamu lakuin, bisa balik ke masa lalu, dan bantu kamu kerja tim tanpa berantakan.

---

🧩 Jadi, ringkasnya:

> 🔹 **Git itu mesin waktu buat kode.**
> 🔹 **Commit itu titik sejarah.**
> 🔹 **Branch itu dunia paralel.**
> 🔹 **Push dan pull itu kerja bareng.**
> 🔹 **Stash itu tempat nyimpen sementara.**

---
