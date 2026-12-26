SNAKE CLASSIC 1999 — BUILD APK VIA GITHUB ACTIONS
=================================================

ZIP ini sudah berisi project Android dan workflow otomatis untuk membangun APK di GitHub Actions.
APK belum berada di dalam ZIP ini. GitHub Actions akan membangunnya di runner cloud setelah project diunggah ke repository GitHub.

CARA PALING SINGKAT
-------------------
1. Ekstrak ZIP ini di HP atau komputer.
2. Buat repository BARU di https://github.com/new. Beri nama misalnya Snake-Classic dan pilih Private atau Public.
3. Unggah ISI folder hasil ekstrak ke root repository (bukan ZIP-nya). Pastikan file/folder ini terlihat di root:
   - .github/workflows/build-apk.yml
   - app/
   - build.gradle
   - settings.gradle
   - gradle.properties
4. Commit perubahan ke branch main.
5. Buka tab Actions pada repository. Workflow "Build Snake Classic APK" akan berjalan otomatis.
6. Setelah status workflow hijau (Success), buka run terbaru dan unduh artifact bernama "Snake-Classic-APK".
7. Ekstrak artifact yang diunduh. Di dalamnya ada app-debug.apk. Buka file APK di Android untuk memasang. Android mungkin meminta izin "Install unknown apps" untuk aplikasi/browser yang digunakan mengunduh.

JIKA WORKFLOW TIDAK MULAI
-------------------------
- Buka tab Actions dan aktifkan GitHub Actions jika diminta.
- Pilih workflow "Build Snake Classic APK" lalu tekan Run workflow.
- Tunggu sampai status Success, lalu unduh artifact.

DETAIL BUILD
------------
- Application ID: com.nero.snakeclassic
- Minimum Android: Android 6.0 (API 23)
- Compile SDK: 35
- Target SDK: 34
- Java: 17
- Gradle: 8.9
- Android Gradle Plugin: 8.7.3
- Game offline, tidak meminta izin internet.

Catatan: APK yang dihasilkan adalah debug APK untuk instalasi/pratinjau pribadi, belum ditandatangani sebagai rilis distribusi Play Store.
