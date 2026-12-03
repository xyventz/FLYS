# FLYS — GitHub Actions rebuild package

Package ini berisi APK yang sebelumnya sudah diberi perubahan teks branding dan workflow GitHub Actions untuk mencoba decode, rebuild, align, lalu sign ulang APK.

## Cara pakai
1. Buat repository GitHub baru.
2. Ekstrak seluruh isi ZIP ini ke root repository (pastikan folder `.github/workflows/` ikut terunggah).
3. Commit dan push file-file tersebut.
4. Buka tab **Actions** di repository.
5. Pilih workflow **Rebuild and sign FLYS APK**, lalu klik **Run workflow**.
6. Setelah selesai, buka hasil run dan unduh artifact **FLYS-APK**.

## Penting
- Ini bukan source code Android asli. Input-nya adalah APK hasil modifikasi, bukan project Gradle/Kotlin/Java.
- Workflow menggunakan Apktool untuk mencoba membongkar dan membangun ulang APK. APK yang kompleks atau memakai resource/obfuscation tertentu bisa gagal dibangun ulang; bila gagal, dibutuhkan project sumber asli atau penyesuaian manual.
- APK hasil workflow ditandatangani dengan debug/test key yang dibuat sementara di runner. Jangan gunakan key ini sebagai kunci rilis permanen. Untuk distribusi resmi, gunakan keystore milik sendiri yang disimpan sebagai GitHub Secrets dan jaga kerahasiaannya.
- Karena ditandatangani dengan key baru, APK ini tidak bisa dipasang sebagai update di atas aplikasi asli yang memakai signature lama. Biasanya perlu uninstall versi lama terlebih dahulu (backup data penting), lalu instal APK baru.
- Package/application ID tidak diubah; perubahan yang dilakukan pada file input sebelumnya hanya branding `Auralys` → `FLYS` dan teks `DAPZ.DEV` → `FACHRY`.
