# Antrean Render

Aplikasi web satu berkas untuk memantau antrean proyek video:
naskah yang menunggu persetujuan, proyek yang siap render di
laptop, yang sedang render, yang sudah jadi, dan yang ditahan.

## Cara pakai

Buka `index.html` di browser — tidak perlu server, tidak perlu
pasang apa pun. Atau aktifkan GitHub Pages dari repo ini
(Settings → Pages → branch `main`) untuk membukanya dari HP.

- **Filter status** di bagian atas menyaring kartu proyek.
- **Pindah status** pada tiap kartu memindahkan proyek ke tahap
  berikutnya begitu render selesai atau naskah disetujui.
- **+ Proyek baru** menambah proyek beserta format, perkiraan
  waktu render, dan catatan langkah berikutnya.
- Data tersimpan di `localStorage` browser masing-masing,
  jadi antreanmu tetap ada saat halaman dibuka lagi.

Data awal berisi contoh antrean proyek video vertikal
(stickman Blender, drama desa, Segment Zero) — hapus atau
ubah sesuai kebutuhanmu.

## Aturan antrean

Satu render dalam satu waktu: GPU dan RAM laptop dipakai
bersama, render bersamaan hanya membuat keduanya lambat.
Render yang terputus di tengah adegan diulang dari adegan itu.
