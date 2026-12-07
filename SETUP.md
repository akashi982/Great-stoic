# Great Stoic v2 — Panduan

## A. Perbarui aplikasi di GitHub (sekali)
1. Ekstrak `Great-Stoic-v2.zip` di aplikasi Files.
2. Buka repository `Great-stoic` di github.com → **Add file → Upload files**.
3. Pilih SEMUA file hasil ekstrak (index.html, sw.js, manifest.json, icon-180.png, icon-512.png), lalu **Commit changes**. File lama otomatis tertimpa.
4. Tunggu 1-3 menit. Buka aplikasi dari ikon layar utama, tutup, lalu buka lagi (dua kali) supaya versi baru aktif.
Data versi 1 (jadwal, visi, misi) otomatis dipindahkan.

## B. Aktifkan sinkron iPhone, iPad, MacBook (gratis, sekali)
1. Buka supabase.com → **Start your project** → daftar (gratis).
2. **New project**: isi nama bebas, buat password database, pilih region **Southeast Asia (Singapore)**, lalu **Create**. Tunggu sampai siap.
3. Menu **SQL Editor → New query**. Di aplikasi: ⚙ Pengaturan → **Salin SQL tabel**. Tempel di Supabase lalu tekan **Run**. Harus muncul "Success".
4. **Authentication → Sign In / Providers → Email**: matikan **Confirm email**, lalu Save (supaya bisa langsung masuk).
5. **Project Settings → API**: salin **Project URL** dan **anon public key**.
6. Di aplikasi: ⚙ Pengaturan → tempel URL dan key, isi email dan kata sandi, tekan **Daftar akun baru**.
7. Di iPad dan MacBook: buka alamat aplikasi di Safari, isi URL, key, dan email yang SAMA, lalu tekan **Masuk**.
   Di MacBook: Safari → File → **Add to Dock**.

Catatan:
- Anon key aman dipublikasikan, data tetap terkunci per akun oleh aturan di tabel.
- Proyek gratis Supabase di-pause jika 7 hari tidak dipakai. Data tidak hilang; tekan Restore di dashboard Supabase.
- Tetap simpan **Cadangan data** sesekali.
