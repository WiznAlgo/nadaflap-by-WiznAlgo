# NadaFlap 🎤
Game latihan nyanyi ala Flappy Bird. Upload/rekam audio referensi -> melodi diekstrak -> nyanyi biar burung lewat di jalur nada.

## Build APK lewat GitHub
1. Buat repo baru, push semua isi folder ini ke branch `main`.
2. Buka tab **Actions** -> workflow **Build APK** (jalan otomatis tiap push).
3. Setelah hijau, buka run-nya -> **Artifacts** -> download `nadaflap-apk` -> unzip -> install `app-debug.apk`.

## Tips
- Pakai headset/earphone kalau nada pemandu aktif, biar mic nggak nangkep suara speaker.
- Audio referensi terbaik: vokal solo / acapella.

## Rekaman
Saat main, suara mic direkam otomatis (nada pemandu TIDAK ikut). Di layar hasil: putar ulang atau "Simpan rekaman"
(di APK muncul menu Share: simpan ke Drive/WhatsApp/dll; format .webm/opus).

## Autotune + instrumental
- Tombol **Instrumental**: upload musik pengiring (tanpa vokal). Diputar saat main dan dicampur ke hasil akhir.
- Setelah main, suara mic dikoreksi ke nada target (PSOLA). Hasil bisa dibandingkan: Autotune vs Suara asli.
- Slider **Sinkron vokal** menggeser vokal lebih awal untuk menutup jeda mic/speaker. Hasil disimpan sebagai WAV mono.
