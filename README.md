# MONO — Task Tracker

Dashboard statis tanpa backend/build tools.

## Fitur
- Tambah data; nomor urut otomatis
- Edit langsung di tabel dan auto-save
- Status `Rilis` atau `Done` otomatis menghapus baris dari daftar aktif
- Sorting ascending/descending pada setiap kolom
- Pencarian dan date picker
- Export/import backup JSON
- Tampilan responsif desktop dan mobile

## Penyimpanan
Data disimpan di localStorage browser/perangkat. Data **tidak tersinkron otomatis** antarperangkat atau antar-browser. Gunakan Export JSON lalu Import JSON untuk memindahkan data.

## Deploy ke GitHub Pages
1. Buat repository baru di GitHub.
2. Upload `index.html` ke root repository.
3. Buka Settings → Pages.
4. Pada Build and deployment pilih Deploy from a branch.
5. Pilih branch `main` dan folder `/ (root)`, lalu Save.
6. Tunggu deployment; URL website akan muncul di halaman Pages.

## Catatan
Baris dengan status Rilis/Done langsung dihapus dari daftar aktif. Ekspor backup sebelum menandai selesai jika ingin menyimpan salinannya. Jangan jadikan localStorage satu-satunya tempat menyimpan data penting/sensitif.
