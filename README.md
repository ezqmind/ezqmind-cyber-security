# EzQmind Cyber Security

Config pertahanan website berbasis Cloudflare, dikembangkan dan dipakai langsung oleh EzQmind di https://ezqmind.com/.

Hasilnya terukur: Mozilla Observatory A+ 160, ImmuniWeb A+, SSL Labs A+, dengan website tetap berjalan normal dan tetap muncul di hasil pencarian Google serta AI.

Config ini teruji serangan nyata setiap hari di ezqmind.com, dengan 41.782 request serangan gabungan (serangan langsung + plagiat pola) tercatat dari 9.686 IP penyerang, termasuk 22.727 serangan prioritas tinggi dan 19.055 serangan prioritas menengah (termasuk plagiat pola), dari total 818.796 request pada 25-31 Des 2026 s/d 15.28 WIB, dengan serangan yang tembus membawa hasil 0.

Dapat dipasang pada website WordPress, Laravel, dan website custom di belakang Cloudflare. Penyesuaian dilakukan mengikuti website pembeli.

Harga repo Rp15.000.000, di luar jasa instalasi. Akses repo config privat diberikan ke username GitHub pembeli setelah pembayaran, untuk satu bisnis dan tidak untuk dijual ulang. Tersedia jasa pemasangan hingga skor keamanan tercapai di domain pembeli.

Pemesanan: https://ezqmind.com/
Pendiri: Marfiel Handito

## Laporan log serangan

Berdasarkan log traffic yang tercatat di zone EzQmind:

- Total request tercatat (25-31 Des 2026 s/d 15.28 WIB): 818.796
- Request serangan gabungan (serangan langsung + plagiat pola): 41.782
- IP penyerang: 9.686
- Serangan kritikal yang tembus membawa hasil: 0
- Serangan prioritas tinggi: 22.727
- Serangan prioritas menengah (termasuk plagiat pola): 19.055
- Hasil yang berhasil dibawa penyerang berupa secret/data: 0
- Celah kritikal: 0
