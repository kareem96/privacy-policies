# Privacy Policy — Tova

**Last updated:** December 7, 2026
**App:** Tova (`com.kdev.lab.tova`)

Tova ("the App") is an offline-first English learning application for Android. This Privacy Policy explains what information the App processes and how it is handled.

## Summary

**Your learning details stay on your device.** Tova does not require an account or login, does not sell personal data, and does not include advertising SDKs or collect the Android Advertising ID (`AD_ID`) in version 1.0.0. To detect crashes quickly and measure aggregate feature usage (such as screen views, session completion rates, and share actions), Tova uses **Firebase Crashlytics** and **Firebase Analytics** (with Advertising ID collection disabled).

## Data stored locally on your device

To provide adaptive spaced repetition (FSRS) and progress tracking, Tova stores the following data locally in the app's private SQLite database on your device:

- Learning preferences (selected source language, UI language, theme mode, daily new-word target, sound effects toggle, and local reminder schedule).
- Vocabulary review states (FSRS scheduling intervals), practice logs, streaks, and daily session progress.

All data above remains on your device and is permanently removed when you clear app storage or uninstall the App. (If you enable Android system backup on your device, Android may back up standard app settings/database according to your device's backup settings; temporary content pack staging files and optional downloaded pronunciation model files are stored in Android's internal no-backup directory.)

## Crash Reporting & Aggregate Analytics (Firebase)

Tova uses **Firebase Crashlytics** and **Firebase Analytics** (provided by Google LLC, acting as a service provider) solely to diagnose crashes, improve stability, and measure aggregate feature usage (such as which learning modes are started, completed, or shared). Version 1.0.0 contains **no ads** and **Advertising ID (`AD_ID`) collection is disabled**:

- **Data collected automatically:** crash stack traces, technical device/OS diagnostics (such as OS version, device model, app version/environment), anonymous Firebase/Crashlytics app-instance UUIDs, and aggregate feature-usage/completion counts.
- **What is NOT sent:** your name, email, account credentials, Advertising ID, typed/spoken learning answers, vocabulary words, or audio recordings.
- **Security & use:** data is encrypted in transit (HTTPS/TLS) and is never sold or shared for advertising.

## Permissions we use and why

- **Microphone (`RECORD_AUDIO`):** Requested **only** when you choose to use Pronunciation Practice or voice input in Daily Speaking / Mini-Dialogues.
  - **Default mode (Android Speech Recognition):** Uses your device's built-in speech recognition service under your OS provider's privacy policy. Tova does not store or upload your voice recordings.
  - **Optional Offline Phoneme Mode:** Audio is recorded temporarily on your device, evaluated 100% locally via an on-device ONNX model, and discarded immediately after scoring. No audio leaves your device.
- **Notifications (`POST_NOTIFICATIONS`) & Boot Receiver (`RECEIVE_BOOT_COMPLETED`):** Used **only** if you enable Daily Reminder or Evening Reminder in Settings, to schedule local on-device reminders and restore schedules after a device restart or timezone change.
- **Internet (`INTERNET`) & Network State (`ACCESS_NETWORK_STATE`):** Used for three purposes:
  1. Downloading your chosen language curriculum pack (~700 KB–850 KB compressed) during initial setup, additional languages you choose in Settings, and periodic curriculum updates from static CDN files (Cloudflare Pages) via read-only `GET` requests. No account, identity, or learning progress is sent; once downloaded, all daily study sessions run **100% offline**. `ACCESS_NETWORK_STATE` is used only to check Wi-Fi vs. metered mobile connections so small updates (<2 MB) can apply quietly on Wi-Fi while larger or cellular updates wait for your tap.
  2. Sending encrypted crash logs, stability diagnostics, and aggregate feature-usage events to **Firebase Crashlytics** and **Firebase Analytics** (with `AD_ID` disabled).
  3. Downloading the optional Offline Pronunciation Package (~361 MB) from static file hosts (Hugging Face for the ONNX phoneme model and GitHub for the CMU Pronouncing Dictionary) only when you explicitly tap Download. No learning progress or audio are transmitted.

The App does **not** request access to contacts, location, camera, SMS, or external shared storage.

## Share Cards

When you tap "Share" on a session summary card, Tova renders the image locally on your device and opens Android's system share sheet so you choose where to share it. Nothing is shared automatically.

## Children's Privacy

Tova is a general-audience English learning app and does not knowingly collect personal information from children or any other users.

## Contact

Questions about this Privacy Policy can be sent to: **karimdev96@gmail.com**

## Policy Updates

This policy may be updated if future versions introduce optional features such as cloud sync or advertising. Any changes will be reflected in the "Last updated" date above.

---

# Kebijakan Privasi — Tova (Bahasa Indonesia)

**Terakhir diperbarui:** 7 Desember 2026
**Aplikasi:** Tova (`com.kdev.lab.tova`)

Tova ("Aplikasi") adalah aplikasi belajar bahasa Inggris offline-first untuk Android. Kebijakan privasi ini menjelaskan data apa saja yang diproses Aplikasi dan bagaimana data tersebut ditangani.

## Ringkasan

**Data belajar Anda tetap tersimpan di perangkat Anda.** Tova tidak memerlukan akun atau login, tidak menjual data pribadi, tidak memuat iklan, dan menonaktifkan pengambilan Advertising ID (`AD_ID`) pada versi 1.0.0. Untuk mendeteksi error dengan cepat serta memahami penggunaan fitur secara agregat (misalnya layar yang dibuka, tingkat penyelesaian sesi, dan klik Bagikan), Tova menggunakan **Firebase Crashlytics** dan **Firebase Analytics** (tanpa `AD_ID`, teks jawaban, maupun rekaman suara) secara terenkripsi (HTTPS/TLS).

## Data yang diproses secara lokal (tidak dikirim ke luar perangkat)

- **Pengaturan Aplikasi:** bahasa penjelas, bahasa tampilan, tema terang/gelap, target kata harian, efek suara, dan jadwal pengingat lokal.
- **Riwayat & progres belajar:** jadwal review FSRS, log latihan, streak harian, dan posisi sesi harian.

Seluruh data tersebut tersimpan di database lokal perangkat Anda dan terhapus permanen saat Anda menghapus data aplikasi atau meng-uninstall Aplikasi.

## Laporan Crash & Analitik Agregat (Firebase)

Tova menggunakan **Firebase Crashlytics** dan **Firebase Analytics** (Google LLC sebagai penyedia layanan) semata-mata untuk mendiagnosis crash, meningkatkan stabilitas, dan mengukur pemakaian & ketuntasan fitur secara agregat (tanpa iklan dan dengan Advertising ID `AD_ID` dinonaktifkan di `v1.0.0`):

- **Data teknis yang dikumpulkan:** stack trace crash, diagnostik perangkat/OS (versi OS, model perangkat, versi/environment aplikasi), UUID instance aplikasi Firebase/Crashlytics anonim, serta hitungan agregat fitur yang dipakai atau diselesaikan.
- **Yang tidak pernah dikirim:** nama, email, akun, Advertising ID, jawaban latihan yang diketik/diucapkan, kata kosakata yang dipelajari, maupun rekaman suara.
- **Keamanan:** seluruh data dikirim terenkripsi (HTTPS/TLS) dan tidak pernah dijual atau dipakai untuk iklan.

## Izin yang digunakan

- **Mikrofon (`RECORD_AUDIO`):** Hanya diminta saat Anda memakai latihan Pengucapan (Pronunciation) atau input suara di Daily Speaking / Mini-Dialog. Pada mode bawaan, pengenalan suara menggunakan layanan sistem Android sesuai kebijakan penyedia perangkat Anda. Pada mode Paket Fonem Offline opsional, audio dinilai 100% di perangkat dan langsung dihapus setelah penilaian.
- **Notifikasi (`POST_NOTIFICATIONS`) & Restart otomatis setelah reboot (`RECEIVE_BOOT_COMPLETED`):** Hanya dipakai jika Anda mengaktifkan Pengingat Harian atau Pengingat Malam di Setelan untuk menjadwalkan pengingat lokal.
- **Internet (`INTERNET`) & Status Jaringan (`ACCESS_NETWORK_STATE`):** Dipakai untuk: (1) mengunduh paket bahasa kurikulum pilihan (~700–850 KB terkompresi) saat persiapan awal, bahasa tambahan di Setelan, serta pembaruan konten berkala dari file statis CDN (Cloudflare Pages) lewat permintaan `GET` baca-saja tanpa mengirim identitas atau progres belajar — setelah terunduh, seluruh sesi belajar harian berjalan **100% offline** (`ACCESS_NETWORK_STATE` hanya mengecek Wi-Fi vs seluler agar pembaruan besar/seluler menunggu persetujuan Anda); (2) mengirim laporan crash/diagnostik dan event pemakaian fitur agregat terenkripsi ke Firebase Crashlytics & Firebase Analytics (tanpa `AD_ID` maupun teks jawaban); dan (3) mengunduh Paket Pengucapan Offline opsional (~361 MB) dari host file statis (Hugging Face dan GitHub untuk CMU Pronouncing Dictionary) hanya saat Anda menekan Unduh. Riwayat belajar terperinci dan rekaman suara tidak pernah dikirim.

Aplikasi **tidak meminta** izin lokasi, kamera, kontak, maupun penyimpanan file eksternal.

## Kontak

Pertanyaan seputar kebijakan privasi ini dapat dikirim ke: **karimdev96@gmail.com**
