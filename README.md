# Literise — Game Literasi & Anti-Hoaks

Aplikasi web Laravel gamifikasi literasi: pengguna bermain misi kuis yang digenerate AI, mengumpulkan skor dan badge, dan naik peringkat di leaderboard. Live di https://literise.vercel.app.

## Fitur

- Registrasi, login, profil pengguna
- Mode permainan: misi literasi, Library, Grammar Zone, dan kuis anti-hoaks (cek berita hoaks)
- Soal digenerate layanan AI Python (FastAPI) di `python_ai_service/`
- Skor, badge pencapaian, sesi permainan, leaderboard

## Teknologi

- Laravel (Blade), MySQL/MariaDB, Vite + Tailwind CSS
- Layanan AI: Python FastAPI (`python_ai_service/`), dipanggil lewat `FastApiService`

## Menjalankan lokal

```bash
composer install
cp .env.example .env
php artisan key:generate
# sesuaikan DB_* di .env, lalu:
php artisan migrate --seed
npm install && npm run build
php artisan serve
```

Buka `http://127.0.0.1:8000`.

> Jangan commit file `.env` atau salinannya (`.env copy`, `.env.development.local`) — isinya kredensial. Gunakan `.env.example` sebagai templat.
