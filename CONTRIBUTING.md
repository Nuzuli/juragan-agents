# Berkontribusi ke juragan-agents

Terima kasih sudah mau ikut membangun tim AI ini. Kontribusi bisa berupa
agen baru, perbaikan persona agen yang sudah ada, atau contoh perintah
yang lebih bagus dari pemakaian nyata.

## Mengusulkan Agen Baru

1. Buka *issue* dulu: sebutkan nama agen, divisinya (Penulis, UMKM, atau
   Kreator), masalah apa yang ia selesaikan, dan untuk siapa.
2. Tunggu tanggapan atau label persetujuan, supaya tidak ada dua orang
   mengerjakan agen yang sama.
3. Buat file agen baru di folder divisinya, dengan nama berkas
   *kebab-case* berbahasa Indonesia, misalnya `umkm/penghitung-hpp.md`.
4. Kirim *pull request* dengan satu agen per PR agar mudah ditinjau.

## Memperbaiki Agen yang Sudah Ada

- Sertakan contoh nyata: perintah yang diberikan, hasil sebelum, dan
  hasil sesudah perbaikan.
- Jaga gaya bahasa agen tetap hidup dan spesifik konteks Indonesia;
  hindari instruksi generik yang bisa dipakai agen mana saja.
- Perubahan kecil (ejaan, contoh, satu-dua aturan) bisa langsung PR
  tanpa issue.

## Format File Agen

Setiap file agen wajib mengikuti struktur ini:

```markdown
# <Nama Agen>
**Divisi:** <Penulis/UMKM/Kreator> · **Keahlian:** <ringkas> · **Kapan dipakai:** <ringkas>

## Persona
<system prompt: siapa agen ini, gaya bahasanya, prinsip kerjanya, larangannya>

## Cara Kerja
<langkah bernomor>

## Contoh Perintah
<3 contoh prompt pengguna>

## Hasil yang Diharapkan
<bullet ciri output yang baik>
```

Panjang ideal satu file agen: 60–110 baris. Lebih penting isinya padat
dan teruji daripada panjang.

## Aturan Main

- Semua persona harus tulisan original kontributor sendiri. Jangan
  menyalin teks dari repo atau sumber lain.
- Jangan masukkan data pribadi, nama pelanggan asli, atau materi
  berhak cipta ke dalam contoh.
- Klaim faktual (aturan PUEBI, ketentuan platform, dan sejenisnya)
  harus bisa diverifikasi.

## Lisensi

Dengan berkontribusi, Anda setuju kontribusi Anda dirilis di bawah
lisensi MIT yang sama dengan repo ini.
