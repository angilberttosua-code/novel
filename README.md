# Landing Page Novel

Landing page sederhana untuk novel — sinopsis, sampul, dan tombol baca/unduh.

## Cara pakai
1. Buka `index.html` di browser untuk cek tampilan.
2. Edit teks placeholder (judul, tagline, sinopsis, kutipan, bio penulis) langsung di `index.html`.
3. Ganti gambar cover dan foto penulis (lihat komentar `<!-- Ganti dengan: ... -->` di file).

## Deploy ke GitHub Pages
1. Buat repo baru di GitHub (public), jangan centang "Add README".
2. Di terminal, dalam folder ini, jalankan:
   ```
   git remote add origin https://github.com/USERNAME/NAMA-REPO.git
   git push -u origin main
   ```
3. Buka repo di GitHub → Settings → Pages.
4. Di "Build and deployment" → Source, pilih **Deploy from a branch**.
5. Branch pilih **main**, folder **/ (root)**, lalu Save.
6. Tunggu 1-2 menit, situs akan aktif di:
   `https://USERNAME.github.io/NAMA-REPO/`
