# Tutorial PM2 untuk Next.js 15 dengan TypeScript: Melihat Port yang Digunakan

Ya, PM2 memiliki beberapa cara untuk melihat port mana yang digunakan oleh aplikasi Anda. Berikut adalah berbagai metode untuk melihat port yang digunakan oleh aplikasi Next.js 15 yang berjalan di PM2.

## 1. Melihat Informasi Detail Process

**Jalankan command ini di mana saja setelah PM2 diinstall:**

```bash
pm2 show nextjs-app
```

Ganti `nextjs-app` dengan nama aplikasi Anda. Command ini akan menampilkan informasi detail termasuk port yang digunakan.

## 2. Menggunakan PM2 List dengan Format Detail

```bash
pm2 list --format
```

Command ini akan menampilkan informasi yang lebih detail tentang semua processes yang berjalan di PM2.

## 3. Melalui Logs Application

**Jalankan di mana saja setelah PM2 diinstall:**

```bash
pm2 logs nextjs-app --lines 20
```

Pada logs aplikasi Next.js, biasanya akan tercatat port yang digunakan saat aplikasi startup, seperti:
```
ready - started server on 0.0.0.0:3000, url: http://localhost:3000
```

## 4. Menggunakan Netstat atau SS Command

**Jalankan di terminal (Linux/Mac):**

```bash
# Cari process Node.js
netstat -tulpn | grep node
# atau
ss -tulpn | grep node

# Jika Anda tahu PID processnya (dapat dari pm2 list)
netstat -tulpn | grep <PID>
```

**Untuk Windows:**

```bash
netstat -ano | findstr :3000
```

## 5. Melalui Monitor PM2

```bash
pm2 monit
```

Kemudian pilih aplikasi yang ingin dimonitor, informasi connection akan ditampilkan.

## 6. Membuat Ecosystem Config yang Explicit

Dalam file `ecosystem.config.js`, Anda bisa explicitly mendefinisikan port:

```javascript
module.exports = {
  apps: [{
    name: 'nextjs-app',
    script: 'npm',
    args: 'start',
    instances: 1,
    exec_mode: 'fork',
    env: {
      NODE_ENV: 'production',
      PORT: 3000  // Secara explicit mendefinisikan port
    },
    env_development: {
      NODE_ENV: 'development',
      PORT: 3000
    }
  }]
};
```

## 7. Melalui Informasi Environment Process

```bash
# Menampilkan environment variables dari process
pm2 env nextjs-app
```

Cari variabel `PORT` dalam output yang dihasilkan.

## 8. Menggunakan lsof Command (Linux/Mac)

```bash
# Mencari port yang digunakan oleh Node.js
lsof -i -P -n | grep node

# Mencari port tertentu
lsof -i :3000
```

## Tips Penting:

1. Next.js secara default berjalan pada port 3000 di development, tetapi di production bisa berbeda tergantung konfigurasi.

2. Jika menggunakan Next.js dengan custom server, pastikan untuk explicitly menyetel port:

```javascript
// server.js atau main server file
const port = process.env.PORT || 3000;
server.listen(port, () => {
  console.log(`Server running on port ${port}`);
});
```

3. Anda bisa memeriksa environment variables yang digunakan oleh process melalui PM2:

```bash
pm2 show nextjs-app
```

Dan cari bagian "environment variables" untuk melihat apakah PORT sudah disetel.

Dengan metode-metode di atas, Anda dapat dengan mudah mengetahui port mana yang digunakan oleh aplikasi Next.js 15 Anda yang berjalan di PM2.