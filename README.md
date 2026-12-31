# EzQmind Cyber Security

Config pertahanan website berbasis Cloudflare, dikembangkan dan dipakai langsung oleh EzQmind di https://ezqmind.com/.

Paket ini menggabungkan WAF, gerbang worker, decoy honeypot, database bot plagiat yang diperbarui berkala dari OSINT, dan header keamanan. Hasilnya terukur: Mozilla Observatory A+ 160, ImmuniWeb A+, SSL Labs A+, dengan website tetap berjalan normal.

Bot AI resmi diizinkan membaca halaman publik agar website tetap muncul di hasil pencarian AI. Aset CSS/JS, file secret, dan API privat tetap ditolak 403. Bot plagiat, penyamar crawler, dan percobaan mengakses .env atau .git diblokir. Pengunjung asli serta crawler Google dan Bing tidak terdampak.

Bukti pengujian langsung ke ezqmind.com:

- Pengunjung membuka homepage: 200
- GPTBot membuka homepage: 200
- CCBot membuka homepage: 403
- GPTBot mengambil app.js: 403
- Percobaan mengakses .env: 403

Dapat dipasang pada website WordPress, Laravel, dan website custom di belakang Cloudflare. Domain dan CSP disesuaikan dengan website pembeli. Env menggunakan akun pembeli; tidak ada secret penjual yang disertakan.

Harga mulai Rp1.000.000. Akses repo config privat diberikan ke username GitHub pembeli setelah pembayaran, untuk satu bisnis dan tidak untuk dijual ulang. Tersedia jasa pemasangan dan penyesuaian hingga skor keamanan tercapai di domain pembeli.

Pemesanan: https://ezqmind.com/
Pendiri: Marfiel Handito
