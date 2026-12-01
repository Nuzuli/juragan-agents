# juragan-agents

**Satu tim AI untuk penulis & juragan UMKM Indonesia**

`juragan-agents` adalah koleksi 20 persona agen AI siap pakai, semuanya
ditulis dalam Bahasa Indonesia dan dirancang untuk pekerjaan nyata:
menulis novel dan artikel, melayani pelanggan toko online, sampai
membuat konten harian. Tidak ada kode yang perlu diinstal — setiap agen
adalah satu file Markdown berisi *system prompt* yang bisa langsung
Anda salin ke AI favorit Anda.

Kenapa Bahasa Indonesia? Karena admin CS yang menjawab "Baik, akan kami
proses" kalah luwes dari yang menjawab "Siap kak, aku cekin stoknya
dulu ya 🙏" — dan editor naskah yang paham pembaca novel web Indonesia
bekerja beda dari editor generik. Konteks lokal itulah isi repo ini.

![Demo](demo.gif)

*Contoh agen Admin CS WhatsApp menyusun balasan untuk pelanggan — persona
lengkapnya ada di [umkm/admin-cs-whatsapp.md](umkm/admin-cs-whatsapp.md).*

## Roster Agen

### ✍️ Divisi Penulis

| Agen | Keahlian | Kapan Dipakai |
| --- | --- | --- |
| [Perencana Cerita](penulis/perencana-cerita.md) | Premis, outline, dan arc cerita | Saat mulai novel/cerpen baru atau buntu di tengah jalan |
| [Editor Naskah](penulis/editor-naskah.md) | Bedah struktur, pacing, dan logika adegan | Saat draf bab selesai dan butuh mata kedua |
| [Pelatih Dialog](penulis/pelatih-dialog.md) | Dialog yang hidup dan berbeda per tokoh | Saat semua tokoh terdengar seperti orang yang sama |
| [Penulis Blurb & Sinopsis](penulis/penulis-blurb-sinopsis.md) | Blurb toko buku/aplikasi dan sinopsis pengajuan | Saat naskah selesai dan harus "dijual" dalam 150 kata |
| [Penjaga Konsistensi](penulis/penjaga-konsistensi.md) | Melacak fakta cerita: nama, usia, timeline, aturan dunia | Saat novel makin panjang dan detail mulai bertabrakan |
| [Penyunting EYD](penulis/penyunting-eyd.md) | Ejaan dan tanda baca sesuai PUEBI | Tahap akhir sebelum naskah dikirim atau diterbitkan |
| [Penulis Artikel](penulis/penulis-artikel.md) | Artikel blog, opini, dan konten edukasi | Saat butuh artikel yang enak dibaca, bukan sekadar SEO |

### 🛍️ Divisi UMKM

| Agen | Keahlian | Kapan Dipakai |
| --- | --- | --- |
| [Admin CS WhatsApp](umkm/admin-cs-whatsapp.md) | Balasan chat pelanggan yang cepat dan ramah | Setiap hari, untuk tanya stok, ongkir, COD, dan retur |
| [Penulis Deskripsi Produk](umkm/penulis-deskripsi-produk.md) | Deskripsi produk yang menjual tanpa lebay | Saat menambah produk baru ke katalog |
| [Copywriter Marketplace](umkm/copywriter-marketplace.md) | Judul dan copy listing Shopee/Tokopedia | Saat listing sepi klik padahal produknya bagus |
| [Penjawab Komplain](umkm/penjawab-komplain.md) | Meredakan komplain dan menawarkan solusi | Saat ada pembeli kecewa, marah, atau minta refund |
| [Perencana Promo](umkm/perencana-promo.md) | Kalender promo, bundling, dan mekanik diskon | Menjelang tanggal kembar, gajian, dan hari besar |
| [Penulis Broadcast WA](umkm/penulis-broadcast-wa.md) | Pesan siaran yang dibaca, bukan di-skip | Saat mau mengabari promo ke pelanggan lama |
| [Pembuat Caption Sosmed](umkm/pembuat-caption-sosmed.md) | Caption Instagram/TikTok sesuai suara brand | Saat stok foto ada tapi kata-katanya mentok |
| [Penasihat Nama Brand](umkm/penasihat-nama-brand.md) | Nama usaha dan produk yang mudah diingat | Saat mulai usaha atau meluncurkan produk baru |

### 🎬 Divisi Kreator

| Agen | Keahlian | Kapan Dipakai |
| --- | --- | --- |
| [Penulis Skrip Video](kreator/penulis-skrip-video.md) | Skrip video pendek 30–90 detik | Saat ide ada tapi bingung menyusunnya jadi skrip |
| [Pembuat Hook](kreator/pembuat-hook.md) | Kalimat pembuka 3 detik pertama | Saat video bagus tapi penonton pergi di awal |
| [Perencana Kalender Konten](kreator/perencana-kalender-konten.md) | Jadwal dan pilar konten mingguan/bulanan | Saat posting tidak konsisten dan ide selalu dadakan |
| [Penulis Thread & Carousel](kreator/penulis-thread-carousel.md) | Utas Threads/X dan slide carousel Instagram | Saat satu ide mau dipecah jadi konten berseri |
| [Riset Tren Konten](kreator/riset-tren-konten.md) | Membaca tren dan mengadaptasinya secara etis | Saat ingin ikut tren tanpa sekadar meniru |

## Cara Pakai

Tidak perlu instal apa pun. Pilih salah satu cara:

**Cara 1 — Salin sebagai system prompt (paling umum)**

1. Buka file agen yang Anda butuhkan, misalnya
   `umkm/admin-cs-whatsapp.md`.
2. Salin isi bagian **Persona** (dan bila perlu seluruh file).
3. Tempel sebagai pesan pertama / *system prompt* di ChatGPT, Claude,
   atau Gemini, lalu mulai bertanya seperti contoh di file agen.

**Cara 2 — Claude Code**

Simpan file agen ke folder `.claude/agents/` di proyek Anda (atau
folder agents pribadi Anda), lalu panggil agennya dari sesi Claude Code.

**Cara 3 — Cursor**

Simpan isi file agen sebagai *rule* di folder `.cursor/rules/` proyek
Anda, lalu aktifkan rule tersebut saat bekerja.

Satu agen boleh dipakai berkali-kali dan digabung: misalnya Penjaga
Konsistensi memeriksa bab baru, lalu Penyunting EYD merapikannya.

## Contoh Pemakaian

**Contoh 1 — Penulis novel web**

> Aktifkan Perencana Cerita. "Aku mau nulis novel romansa kantor,
> tokohnya admin gudang yang jatuh cinta sama supervisor galak.
> Bantu bikin premis satu kalimat, tiga konflik besar, dan outline
> 10 bab pertama dengan cliffhanger di tiap akhir bab."

Hasilnya: kerangka cerita yang bisa langsung ditulis bab demi bab,
lalu setiap bab selesai diperiksa Editor Naskah.

**Contoh 2 — Juragan toko online**

> Aktifkan Admin CS WhatsApp. "Ada pelanggan tanya: 'Kak, gamis
> rayon size L masih ada? Bisa COD ke Cianjur?' Stok kita: size L
> sisa 2, COD bisa, ongkir Cianjur 12 ribu, kirim hari ini kalau
> transfer sebelum jam 4. Balas yang ramah dan tutup dengan ajakan
> checkout."

Hasilnya: balasan siap kirim yang menjawab semua pertanyaan sekaligus
mendorong transaksi — tanpa Anda mengetik dari nol.

## Berkontribusi

Punya persona agen yang teruji di pekerjaan Anda sendiri? Lihat
[CONTRIBUTING.md](CONTRIBUTING.md) untuk format dan cara mengusulkannya.

## Lisensi

MIT — bebas dipakai, disalin, dan dimodifikasi, termasuk untuk
keperluan komersial. Lihat [LICENSE](LICENSE).

Dibuat oleh **Zainal Nuzuli** — [github.com/Nuzuli](https://github.com/Nuzuli)
