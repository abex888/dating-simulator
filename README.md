# Dating Simulator — GitHub Pages

Aplikasi statis HTML/CSS/JavaScript. Tidak membutuhkan Google Apps Script, Node.js, database, atau backend tambahan. Gemini API dipanggil langsung dari browser.

## Fitur
- Tiga karakter dewasa dibuat AI saat game baru dimulai.
- Narasi per giliran melalui Gemini Interactions API.
- Statistik pemain dan seluruh karakter dikirim ke Gemini pada setiap giliran.
- Ringkasan kontinuitas cerita diperbarui oleh Gemini dan disimpan bersama progres, sehingga AI dapat melanjutkan cerita tanpa mengirim seluruh riwayat panjang.
- Menu tindakan dinamis: Gemini menyusun 3–5 rekomendasi berdasarkan adegan, karakter aktif, hubungan, dan statistik; rekomendasi diperbarui setiap giliran.
- Tindakan sendiri tetap tersedia untuk memasukkan aksi bebas hingga 500 karakter.
- Statistik relasi dan pilihan tindakan.
- Save game di `localStorage` browser.
- Gemini API key dimasukkan oleh pengguna dan disimpan hanya di `sessionStorage` tab aktif.

## Jalankan lokal
Buka `index.html` di browser modern. Jika browser membatasi request dari `file://`, jalankan server statis lokal (misalnya ekstensi Live Server di VS Code) atau deploy ke GitHub Pages.

## Deploy ke GitHub Pages
1. Buat repository baru di GitHub, misalnya `dating-simulator`.
2. Upload `index.html`, `.nojekyll`, `.gitignore`, dan `README.md` ke root repository.
3. Buka **Settings → Pages**.
4. Pada **Build and deployment**, pilih **Deploy from a branch**.
5. Pilih branch `main` dan folder `/ (root)`, lalu **Save**.
6. Tunggu proses deployment dan buka URL yang diberikan GitHub.

## Menggunakan Gemini API
1. Buat API key di https://aistudio.google.com/app/apikey.
2. Buka webapp, klik **API Key**, tempel key, lalu klik **Simpan di sesi ini**.
3. Klik **Game Baru**.

Model default: `gemini-3.1-flash-lite`. Jika model tidak tersedia untuk project/kuota akun, ubah konstanta `GEMINI_MODEL` di dalam `index.html` ke model yang tersedia di akunmu.

## Batasan keamanan penting
GitHub Pages tidak memiliki server-side secret. Karena itu, API key yang dipakai browser **tidak bisa dirahasiakan dari pengguna perangkat**. Jangan menanam API key di source code, jangan menyimpan key di repository, dan jangan membagikan key. Simpan key di sesi browser saja, gunakan key khusus Gemini API, pantau kuota/pemakaian, dan hapus key setelah selesai. Untuk webapp publik yang memakai satu API key milik pemilik, diperlukan backend/proxy server; GitHub Pages saja tidak dapat memenuhi kebutuhan itu dengan aman.

## Penyimpanan
Progres disimpan lokal di browser/perangkat yang digunakan. Progres tidak otomatis tersinkron ke perangkat lain dan dapat hilang jika data situs dibersihkan. API key tidak ikut disimpan dalam save game.
