# ARABIYYAH — Latihan Bahasa Arab MTs

Proyek siap deploy ke GitHub dan Vercel. Dibangun menggunakan React + Vite.

## Deploy langsung melalui GitHub dan Vercel

1. Unduh ZIP proyek ini dan ekstrak di komputer.
2. Buat repository baru di GitHub.
3. Upload **seluruh isi folder** hasil ekstrak ke repository (pastikan `package.json` berada di root repository, bukan di dalam subfolder tambahan).
4. Buka https://vercel.com/ lalu pilih **Add New → Project**.
5. Import repository GitHub yang baru dibuat.
6. Pastikan pengaturan berikut:
   - Framework Preset: `Vite`
   - Build Command: `npm run build`
   - Output Directory: `dist`
   - Install Command: `npm install`
7. Klik **Deploy**. Vercel akan memasang dependensi dan membangun website secara otomatis.

## Menjalankan di komputer (opsional)

Memerlukan Node.js 18 atau lebih baru.

```bash
npm install
npm run dev
```

Untuk menguji build produksi:

```bash
npm run build
npm run preview
```

## Catatan

- Tidak memerlukan database, API key, atau environment variable.
- Progres level disimpan pada browser/perangkat siswa melalui `localStorage`.
- `vercel.json` sudah disertakan untuk mengarahkan route aplikasi ke halaman utama.
- Konten latihan merupakan bank soal awal yang dapat dikembangkan dan divalidasi kembali oleh guru Bahasa Arab.
