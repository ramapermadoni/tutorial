# Tutorial PM2 untuk Next.js 15 dengan TypeScript: Instalasi, Monitoring, dan Management

PM2 adalah process manager yang powerful untuk aplikasi Node.js. Dalam tutorial ini, kita akan mempelajari cara menggunakan PM2 untuk mengelola aplikasi Next.js 15 dengan TypeScript.

## Prerequisites

- Node.js dan npm/npm sudah terinstall
- Project Next.js 15 dengan TypeScript

## 1. Instalasi PM2

**Jalankan command ini di terminal/command prompt global:**

```bash
npm install -g pm2
# atau
yarn global add pm2
```

## 2. Build Project Next.js

**Jalankan di root directory project Anda:**

Sebelum menggunakan PM2, pastikan project Next.js sudah dibuild:

```bash
npm run build
# atau
yarn build
```

## 3. Menjalankan Aplikasi dengan PM2

**Jalankan di root directory project Anda:**

```bash
pm2 start npm --name "nextjs-app" -- run start
```

Penjelasan parameter:
- `--name "nextjs-app"`: Memberikan nama untuk process
- `-- run start`: Menjalankan script `start` dari package.json

**Alternatif menggunakan ecosystem file:**

Buat file `ecosystem.config.js` di root project:

```javascript
module.exports = {
  apps: [{
    name: 'nextjs-app',
    script: 'npm',
    args: 'start',
    instances: 'max',
    exec_mode: 'cluster',
    env: {
      NODE_ENV: 'production',
      PORT: 3000
    }
  }]
};
```

Kemudian jalankan dengan:
```bash
pm2 start ecosystem.config.js
```

## 4. Melihat Processes yang Sedang Berjalan

**Jalankan di mana saja setelah PM2 diinstall:**

```bash
pm2 list
# atau
pm2 status
```

Output akan menampilkan daftar semua aplikasi yang dikelola oleh PM2.

## 5. Monitoring Resources

**Jalankan di mana saja setelah PM2 diinstall:**

```bash
pm2 monit
```

Command ini menampilkan dashboard real-time untuk monitoring CPU, memory, dan resource lainnya.

## 6. Melihat Logs Application

**Jalankan di mana saja setelah PM2 diinstall:**

```bash
# Melihat logs terbaru
pm2 logs

# Melihat logs dengan lebih detail
pm2 logs --lines 100

# Melihat logs untuk app tertentu
pm2 logs nextjs-app
```

## 7. Memberhentikan Application

**Jalankan di mana saja setelah PM2 diinstall:**

```bash
# Memberhentikan aplikasi tertentu
pm2 stop nextjs-app

# Memberhentikan semua aplikasi
pm2 stop all
```

## 8. Memulai Kembali Application

**Jalankan di mana saja setelah PM2 diinstall:**

```bash
# Memulai aplikasi tertentu
pm2 start nextjs-app

# Memulai semua aplikasi
pm2 start all
```

## 9. Restart Application

**Jalankan di mana saja setelah PM2 diinstall:**

```bash
# Restart aplikasi tertentu
pm2 restart nextjs-app

# Restart semua aplikasi
pm2 restart all
```

## 10. Menghapus Application dari PM2

**Jalankan di mana saja setelah PM2 diinstall:**

```bash
# Menghapus aplikasi tertentu
pm2 delete nextjs-app

# Menghapus semua aplikasi
pm2 delete all
```

## 11. Startup Script (Auto-start pada boot)

**Jalankan di mana saja setelah PM2 diinstall:**

Untuk memastikan aplikasi berjalan otomatis ketika server restart:

```bash
# Generate startup script
pm2 startup

# Save current process list
pm2 save
```

## Tips untuk Next.js dengan TypeScript

1. **Pastikan build selalu updated:** Setiap ada perubahan code, rebuild project sebelum restart PM2:
   ```bash
   npm run build && pm2 restart nextjs-app
   ```

2. **Gunakan ecosystem file** untuk konfigurasi yang lebih kompleks seperti environment variables.

3. **Setup log rotation** untuk mencegah log files menjadi terlalu besar:
   ```bash
   pm2 install pm2-logrotate
   ```

## Kesimpulan

PM2 adalah tool essential untuk mengelola aplikasi Next.js di production environment. Dengan PM2, Anda dapat memastikan aplikasi tetap running, melakukan monitoring, dan mengelola processes dengan mudah.

Untuk informasi lebih lanjut, kunjungi [dokumentasi resmi PM2](https://pm2.keymetrics.io/docs/usage/quick-start/).