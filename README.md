# Alat Desain Gratis buat Website

Catatan hasil uji nyata 12 Desember 2026. Empat alat gratis yang terbukti berguna biar website buatan AI tidak kelihatan biasa saja, plus peringatan yang berbayar dan perbandingan hosting gratis.

## Empat alat gratis

### 1. Fontshare, fontshare.com
100 keluarga font profesional, gratis termasuk komersial, tanpa batas tayang, tanpa wajib kredit.
Pakai buat tipografi: pasangan judul dan isi yang berkarakter, misalnya Clash Display buat judul berani dan Satoshi buat isi.
Muat lewat CSS API api.fontshare.com.

Pelajaran teruji: satu link gabungan dua keluarga bisa menghilangkan satu keluarga diam-diam. Contoh nyata, link clash-display plus satoshi dalam satu URL mengembalikan Clash Display dan General Sans, Satoshi hilang, font isi jatuh ke cadangan tanpa ketahuan dari screenshot.
Aturan: satu link stylesheet per keluarga, lalu baca isi CSS yang kembali dan pastikan nama keluarga yang diminta benar-benar ada sebelum bilang font termuat. HTTP 200 saja bukan bukti.
Lisensi ITF Free Font License dan SIL OFL: jangan ubah, konversi, subset, atau serahkan berkas font ke pihak lain. Tiap pihak unduh sendiri, atau muat dari API.

### 2. CTA Gallery, cta.gallery
Galeri pola tombol, tabel harga, dan bagian ajakan order dari website nyata.
Ambil polanya, bukan salin desainnya. Pola yang terbukti enak: satu pernyataan besar, satu tombol utama, kalimat penenang kecil di bawah tombol.

### 3. Footer Design, footer.design
Galeri pola footer. Footer adalah detail yang membedakan website studio dan website asal jadi.
Pola yang terbukti naik kelas: kolom tautan rapi di atas, lalu nama brand raksasa selebar halaman di dasar.

### 4. 60fps, 60fps.design
Contoh mikro-animasi dari aplikasi terbaik: rasa tekan tombol, kartu muncul, transisi.
Gratis dijelajahi, ada paket Pro. Yang ditiru polanya: tombol memegas saat ditekan, sapuan cahaya, kartu terangkat halus.

## Yang berbayar, hati-hati

- MotionSites, motionsites.ai: cuma 3 prompt gratis. Sisanya mulai 129 dolar per 3 bulan. Tutorial Academy-nya gratis.
- MotionSites Studio: berbayar mulai 25 dolar per bulan.

## Hosting gratis, perbandingan jujur

- Netlify Free: 300 kredit per bulan. Sekali deploy 15 kredit, bandwidth 20 kredit per GB. Kredit habis tidak ditagih, website dijeda sampai siklus berikutnya. Boleh buat jualan. Kumpulkan perubahan, deploy sekali saja.
- Vercel Hobby: bandwidth 100 GB per bulan, deploy 100 kali per hari, tidak ditagih. Tapi tertulis khusus non-komersial, website jualan melanggar ketentuan dan bisa dijeda.
- Cloudflare Pages: bandwidth tanpa batas, deploy 500 kali per bulan, boleh buat jualan, alamat nama-proyek.pages.dev. Pilihan paling lega buat katalog usaha.
- GitHub Pages: gratis, alamat nama.github.io/nama-proyek, cocok buat cadangan.

## Cara pakai sebelum bangun website

1. Sapu referensi dulu per bagian: font dari Fontshare, tombol dari CTA Gallery, footer dari Footer Design, gerak dari 60fps.
2. Kunci gaya, warna, dan font sebelum menulis kode.
3. Bangun, lalu nilai hasil dengan mata berdampingan referensinya. Tes otomatis bukan penerimaan visual.
4. Variasikan layout ke bawah biar tidak terasa template AI: kata raksasa, stiker miring, kartu beda ukuran, ritme spasi beda.
5. Parallax yang bagus: lapisan beda kecepatan sesuai kedalaman, satu loop animasi, transform saja, berhenti saat diam, hormati prefers-reduced-motion, ringan di HP.
