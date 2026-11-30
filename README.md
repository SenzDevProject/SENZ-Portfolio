# SENZ Portfolio

Website portfolio statis dengan HTML, CSS, dan JavaScript murni.

## Menjalankan secara lokal
Buka `index.html` langsung di browser, atau jalankan:
```bash
npx serve .
```

## Deploy ke Vercel
1. Ekstrak ZIP ini.
2. Upload folder project ke repository GitHub.
3. Masuk ke https://vercel.com lalu pilih **Add New → Project**.
4. Import repository tersebut.
5. Framework Preset pilih **Other**.
6. Build Command dan Output Directory bisa dikosongkan.
7. Klik **Deploy**.

Website akan langsung online. Tidak perlu database atau environment variables.

## Kustomisasi
- Ubah teks profil dan deskripsi di `index.html`.
- Ganti URL sosial media pada bagian `id="social"`.
- Ubah nama proyek, judul, dan deskripsinya di bagian `id="projects"`.
- Ganti warna melalui variabel CSS di bagian `:root`.
