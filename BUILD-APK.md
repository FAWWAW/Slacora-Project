# Cara build APK Slacora via GitHub Actions

1. Buat repo baru di GitHub (private/public), lalu upload SEMUA isi folder ini
   (termasuk folder tersembunyi `.github`). Cara mudah: install GitHub Desktop atau pakai git:
   git init && git add . && git commit -m "Slacora" && git branch -M main
   git remote add origin <URL-REPO> && git push -u origin main
2. Buka tab **Actions** > **Build Slacora APK** > **Run workflow**.
3. Tunggu 20-40 menit. Download APK di bagian **Artifacts** (Slacora-APK).

Opsional (supaya APK bisa diupdate menimpa versi lama): buat keystore sendiri lalu isi
Settings > Secrets and variables > Actions:
- SLACORA_KEYSTORE_BASE64  (isi: base64 file .jks)
- SLACORA_KEYSTORE_PASSWORD
- SLACORA_KEY_ALIAS
