# EzQmind Cyber Security

Saya Marfiel Handito, founder EzQmind. Web saya https://ezqmind.com/ kena scan dan percobaan nyolong aset tiap hari, jadi saya bangun config pertahanannya sendiri di Cloudflare. Config itu yang saya jual di sini.

Isinya gabungan WAF, gerbang worker, decoy honeypot, daftar bot plagiat yang saya update dari OSINT, dan header keamanan. Sudah jalan live di web saya, bukan contoh dari tutorial.

Skor web saya sekarang:

- Mozilla Observatory A+ 160
- ImmuniWeb A+
- SSL Labs A+

Cara kerjanya sederhana. Bot AI resmi boleh baca halaman publik, jadi web tetap muncul di jawaban AI. Tapi aset CSS/JS, file secret, dan API privat tetap 403. Bot plagiat dan yang nyamar jadi crawler saya blokir. Yang buru .env dan .git juga 403. Tamu asli dan Google/Bing asli tidak kena blokir.

Bukti uji langsung ke ezqmind.com:

- Tamu buka homepage: 200
- GPTBot buka homepage: 200
- CCBot buka homepage: 403
- GPTBot ambil app.js: 403
- Buru .env: 403

Config ini bisa dipasang di web WordPress, Laravel, atau web custom, asal di belakang Cloudflare. Domain dan CSP saya sesuaikan sama web pembeli. Env isi sendiri pakai akun pembeli, secret saya tidak ikut.

Harga mulai Rp1.000.000. Repo config-nya privat, akses saya kasih ke username GitHub pembeli setelah bayar. Satu pembeli buat satu bisnis, tidak boleh dijual ulang. Kalau mau sekalian saya pasangin sampai skornya keluar di domain pembeli, bisa.

Order lewat https://ezqmind.com/
