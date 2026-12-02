# Dashboard KUR - bank bjb syariah

Halaman web dashboard penyaluran KUR (tampilan baca saja untuk pengunjung).

## Isi repository
- `index.html` : halaman dashboard
- `data.json`  : data KUR (dibaca otomatis oleh index.html)
- `ao-status.json` (opsional) : status AO Dedicated / AddHock

## Tayang di GitHub Pages
Settings -> Pages -> Deploy from a branch -> main /(root).

## Memperbarui data (hanya pemilik)
1. Buka `admin.html` dari komputer sendiri (klik dua kali). Jangan unggah file ini ke GitHub.
2. Klik **Perbarui data (Excel)** dan pilih file List Nasabah KUR terbaru.
3. Klik **Unduh data.json**.
4. Di GitHub: Add file -> Upload files -> seret `data.json` (nama sama) -> Commit changes.
5. Tunggu 1-2 menit, muat ulang situs (Ctrl+F5).

## Memperbarui status AO
Di `admin.html` klik **Kelola status AO**, ubah, lalu **Unduh ao-status.json** dan unggah ke repository dengan cara yang sama.
