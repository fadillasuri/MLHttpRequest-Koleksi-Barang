# Koleksi Barang — XMLHttpRequest (Modul 07 Interoperabilitas Sistem)

Implementasi pengambilan data secara asinkron menggunakan objek JavaScript `XMLHttpRequest` dari berkas teks eksternal (`xml/koleksi_barang.txt`) yang dijalankan di atas web server lokal Apache (XAMPP) pada mata kuliah **Interoperabilitas Sistem (TII1112)**, Fakultas Teknologi Informasi, Perbanas Institute.

**Repository:** [https://github.com/fadillasuri/MLHttpRequest-Koleksi-Barang](https://github.com/fadillasuri/MLHttpRequest-Koleksi-Barang)

## Struktur Direktori

```text
.
├── README.md
└── xml/
    ├── koleksi_barang.txt
    └── xmlhttprequest.html
```

## Isi Dataset (`xml/koleksi_barang.txt`)

Berkas `xml/koleksi_barang.txt` memuat **10 data koleksi barang** dengan field identitas (**NIM**, **Nama**, **Hobi**) serta atribut koleksi (**Barang**, **Kategori**):

| No | NIM | Nama | Hobi | Barang | Kategori |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | 21110001 | Andi Pratama | Fotografi | Kamera DSLR Canon EOS 200D | Elektronik |
| 2 | 21110002 | Budi Santoso | Membaca | Buku Seri Interoperabilitas Sistem | Buku |
| 3 | 21110003 | Citra Lestari | Menulis | Mechanical Keyboard Keychron K2 | Aksesori Komputer |
| 4 | 21110004 | Dedi Kurniawan | Bersepeda | Sepeda Lipat Pacific Noris | Olahraga |
| 5 | 21110005 | Eka Wijaya | Bermain Musik | Gitar Akustik Yamaha F310 | Alat Musik |
| 6 | 21110006 | Fajar Nugroho | Gaming | Headset Gaming Logitech G435 | Audio |
| 7 | 21110007 | Gita Maharani | Melukis | Set Cat Akrilik & Kanvas | Seni |
| 8 | 21110008 | Hendra Saputra | Travelling | Ransel Carrier 45L | Perlengkapan Perjalanan |
| 9 | 21110009 | Indah Permata | Menyeduh Kopi | V60 Dripper & Grinder Manual | Peralatan Kopi |
| 10 | 21110010 | Joko Susilo | Mengoleksi Jam | Jam Tangan Seiko 5 Sports | Fesyen |

## Cara Menjalankan Secara Lokal (XAMPP)

1. Aktifkan modul **Apache** pada **XAMPP Control Panel**.
2. Salin folder `xml/` (yang berisi `koleksi_barang.txt` dan `xmlhttprequest.html`) ke dalam direktori `C:\xampp\htdocs\` sehingga menjadi `C:\xampp\htdocs\xml\`.
3. Buka peramban dan akses URL berikut:
   ```text
   http://localhost/xml/xmlhttprequest.html
   ```
4. Klik tombol **Change Content** untuk memuat data dari `koleksi_barang.txt` ke elemen `#demo` secara asinkron tanpa me-reload seluruh halaman.

## Push ke GitHub

```bash
git init
git add .
git commit -m "Add XMLHttpRequest koleksi barang implementation and README"
git branch -M main
git remote add origin https://github.com/fadillasuri/MLHttpRequest-Koleksi-Barang.git
git push -u origin main
```
