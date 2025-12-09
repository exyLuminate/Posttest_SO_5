==================================================
STUDI KASUS: ENCRYPTED BACKUP
==================================================
Kami kehilangan file backup penting bernama:
   backup_data

Namun, malware mengubah nama filenya menjadi acak
menggunakan CAESAR CIPHER (Shift N=7).

Total ada 9 file di folder ini dengan nama yang mirip-mirip.

ALUR PENYELESAIAN:
1. FILTER NAMA: Dekripsi 'backup_data'. Abaikan file yang 
   namanya tidak sesuai.
2. FILTER TIPE: Dari file yang namanya benar, cari yang formatnya
   ARSIP LINUX.
3. FILTER UKURAN: File asli berukuran KECIL (<100KB).

MISI:
1. Temukan 1 file yang lolos 3 filter di atas.
2. Ekstrak file tersebut.
3. Gunakan perintah GREP pada hasil ekstrak untuk mencari "KODE".
4. Decode passwordnya (ROT13) dan kumpulkan ke Asisten.

Format Jawaban Akhir: Password (Plaintext)
==================================================
