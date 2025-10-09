# 🤝✨ Ngoding Bareng Tim

> Belajar cara sinkronisasi, update, dan mengatasi konflik

---

### 🎯 Tujuan Sesi Ini

Setelah sesi ini kamu bakal ngerti cara:

1. Bikin repo kolaborasi bareng tim
2. Update project biar gak ketinggalan
3. Gabungin perubahan dari orang lain
4. Mengatasi konflik (kalau dua orang ngedit hal yang sama)

---

## 🧑‍💻 1️⃣ Clone Project Tim

Biasanya, project tim udah ada di GitHub.
Jadi kamu tinggal ambil project-nya:

```bash
git clone https://github.com/temanmu/nama-project.git
cd nama-project
```

> Kamu udah punya salinan project lengkap — termasuk seluruh sejarahnya.
> Bayangin kayak “copy project, tapi plus mesin waktu-nya”.

---

## 🔄 2️⃣ Sinkronisasi ke Server (GitHub)

Sebelum mulai kerja, **pastikan project-mu up to date** biar gak bentrok sama orang lain.

```bash
git pull origin main
```

> Artinya: ambil semua commit terbaru dari server (remote), lalu gabungkan ke lokal.
> Kalau ada file yang berubah di GitHub, kamu otomatis dapat versi terbarunya.

---

## 🌿 3️⃣ Bikin Branch Sendiri

Jangan ngedit langsung di `main`, itu kebiasaan buruk 😅
Bikin branch khusus biar kerjaanmu gak ganggu orang lain.

```bash
git checkout -b fitur-navbar
```

> Sekarang kamu kerja di jalur `fitur-navbar`.
> Semua perubahanmu aman di branch itu.

---

## 🧺 4️⃣ Tambah & Commit Perubahanmu

Misal kamu ubah file `index.html` buat nambah navbar baru:

```bash
git add .
git commit -m "Tambah navbar responsive"
```

> File udah disimpan di riwayat branch `fitur-navbar`.

---

## ☁️ 5️⃣ Kirim Branch ke GitHub

Supaya temanmu bisa lihat hasil kerjamu:

```bash
git push -u origin fitur-navbar
```

> Branch barumu sekarang nongol di GitHub!
> Temanmu bisa review, kasih komentar, atau merge ke `main` lewat *Pull Request*.

---

## 🔁 6️⃣ Gabungkan ke Main (Merge)

Kalau semua udah oke, kamu bisa gabungkan ke branch utama:

```bash
git checkout main
git merge fitur-navbar
```

Atau di GitHub via **Pull Request**.

---

## ⚔️ 7️⃣ Mengatasi Konflik (Merge Conflict)

Kadang kamu dan temanmu **ngedit file yang sama di baris yang sama**.
Git bakal bingung dan kasih tanda kayak gini di file:

```txt
<<<<<<< HEAD
<h1>Navbar Lama</h1>
=======
<h1>Navbar Baru dari Teman</h1>
>>>>>>> fitur-navbar
```

Artinya:

* Bagian atas = versi kamu
* Bagian bawah = versi temanmu

Kamu harus **pilih atau gabungkan secara manual**, lalu simpan.

Setelah beres:

```bash
git add .
git commit -m "Selesai perbaiki konflik"
```

---

## 🧃 8️⃣ Ambil Update Rutin

Biar branch kamu gak ketinggalan dari `main`, biasakan sebelum push:

```bash
git pull origin main
```

> Ini kayak “sinkronisasi harian” biar gak bentrok nanti waktu merge.

---

## 🎯 9️⃣ Workflow Tim yang Disarankan

| Langkah | Command                         | Keterangan                         |
| ------- | ------------------------------- | ---------------------------------- |
| 🆕      | `git clone`                     | Ambil project dari GitHub          |
| 🌿      | `git checkout -b fitur-baru`    | Bikin cabang baru untuk fitur      |
| 💾      | `git add .` + `git commit -m`   | Simpan perubahan                   |
| ☁️      | `git push -u origin fitur-baru` | Upload branch ke GitHub            |
| 🔁      | `git pull origin main`          | Update project sebelum merge       |
| ⚔️      | (resolve conflict)              | Kalau ada bentrok, perbaiki manual |
| ✅       | `git merge fitur-baru`          | Gabungkan ke main                  |
| 🚀      | `git push`                      | Upload hasil merge ke GitHub       |

---

## 🧠 Tips Profesional

1. **Satu branch = satu fitur.**
   Jangan kerja banyak hal di satu branch, biar gampang review dan merge.

2. **Commit sering, tapi jelas.**
   Pesan commit yang baik = `kata kerja + penjelasan singkat`
   Contoh: `Tambah validasi email di form registrasi`

3. **Pull sebelum push.**
   Supaya kode kamu selalu paling baru sebelum dikirim ke GitHub.

4. **Pakai `.gitignore`.**
   Supaya file sensitif (misal `.env`, `node_modules`) gak ikut ke GitHub.

---

## 🎉 Kesimpulan

> Git itu bukan cuma alat versi kontrol, tapi sistem kolaborasi cerdas.
> Dengan branch, pull, dan merge — kamu bisa kerja bareng tim tanpa injak-injakan.

---