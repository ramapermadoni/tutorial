# 🪄 Git di Dunia Nyata — Main, Merge, dan Konflik

---

### 🌿 A. `main` dan `branch`: Dunia Paralel yang Damai

Di Git, kamu biasanya punya **branch utama** bernama `main` (dulu namanya `master`).

Kamu bisa bikin cabang (branch) lain buat coba-coba fitur baru:

```bash
git branch fitur-login
git checkout fitur-login
```

Atau langsung:

```bash
git checkout -b fitur-login
```

🎯 Artinya:

> “Git, aku mau bikin dunia baru namanya `fitur-login`, biar aku bisa eksperimen tanpa ganggu dunia utama (`main`).”

---

### 🧩 B. `git merge` — “Satukan Dunia”

Setelah fiturmu beres dan kamu pengen balikin ke `main`, kamu tinggal:

1️⃣ Pindah dulu ke branch utama:

```bash
git checkout main
```

2️⃣ Lalu gabungkan (merge) hasil kerjaanmu:

```bash
git merge fitur-login
```

🗣️ Git akan bilang:

> “Oke, aku gabungkan semua perubahan dari `fitur-login` ke `main`.”

Kalau Git bisa paham semua perubahannya (tidak saling tumpang tindih), merge bakal **otomatis** tanpa masalah.

---

### 💥 C. Konflik: Saat Dua Dunia Bertabrakan

Masalah muncul kalau **dua branch mengubah baris yang sama di file yang sama.**

Contoh:

* Di branch `main`, kamu ubah `index.html` jadi:

  ```html
  <h1>Halo Dunia</h1>
  ```
* Di branch `fitur-login`, kamu ubah baris yang sama jadi:

  ```html
  <h1>Selamat Datang, User!</h1>
  ```

Nah pas kamu `git merge fitur-login`, Git bingung 😵:

> “Yang benar yang mana nih? ‘Halo Dunia’ atau ‘Selamat Datang, User!’?”

Git gak berani milih, jadi dia kasih tanda konflik di file:

```html
<<<<<<< HEAD
<h1>Halo Dunia</h1>
=======
<h1>Selamat Datang, User!</h1>
>>>>>>> fitur-login
```

---

### 🧠 D. Cara Menyelesaikan Konflik

1️⃣ Buka file yang ada tanda konflik
2️⃣ Pilih versi yang kamu mau, atau kombinasikan
Misalnya:

```html
<h1>Selamat Datang di Dunia!</h1>
```

3️⃣ Hapus semua tanda `<<<<<<<`, `=======`, `>>>>>>>`
4️⃣ Lalu:

```bash
git add index.html
git commit
```

Git akan paham kamu sudah jadi penengah damai 🤝

---

### 🧹 E. Kalau Bingung, Bisa Mundur

Kalau merge-nya berantakan, jangan panik! Kamu bisa batalkan:

```bash
git merge --abort
```

Git akan balikin semuanya ke sebelum merge dimulai.
(*Kayak bilang, “Udah deh, kita pura-pura belum ribut aja ya.” 😅*)

---

### 🎨 F. Ilustrasi Sederhana

| Situasi                  | Analogi                                          |
| ------------------------ | ------------------------------------------------ |
| `git branch fitur-login` | Kamu buka cabang toko baru buat coba desain baru |
| `git merge fitur-login`  | Kamu bawa desain dari cabang ke toko utama       |
| Konflik merge            | Dua desainer ubah etalase yang sama              |
| Resolve conflict         | Kamu pilih tampilan terbaik dari keduanya        |
| `git merge --abort`      | Kamu bilang “Udah ah, batalin dulu.”             |

---
