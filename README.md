# Audio & Video Steganography

Aplikasi desktop Python untuk menyisipkan dan mengambil pesan dari metadata file MP3 dan MP4. Antarmuka menyediakan alur encode dan decode untuk kedua format.

## Fitur

- Menyimpan pesan di metadata ID3 khusus pada MP3 atau freeform atom pada MP4.
- Mendukung pesan teks UTF-8.
- Enkripsi Fernet dengan kunci yang diturunkan dari kata sandi menggunakan PBKDF2-HMAC-SHA256 jika kata sandi diberikan.
- Menyimpan hasil sebagai file baru sehingga file sumber tidak diubah.

## Persyaratan

- Python 3.10 atau lebih baru
- Paket Python di `requirements.txt`

## Instalasi dan menjalankan

```bash
git clone https://github.com/gleey/audio-video-steganography.git
cd audio-video-steganography
python -m venv .venv
```

Aktifkan virtual environment:

```bash
# Linux/macOS
source .venv/bin/activate

# Windows PowerShell
.venv\Scripts\Activate.ps1
```

Pasang dependensi dan jalankan aplikasi:

```bash
python -m pip install -r requirements.txt
python main.py
```

## Penggunaan

1. Pilih tab **MP3 Steganography** atau **MP4 Steganography**.
2. Pada bagian encode, pilih file, masukkan pesan, dan secara opsional isi kata sandi.
3. Pilih lokasi untuk menyimpan file hasil.
4. Untuk mengambil pesan, pilih file hasil pada bagian decode. Gunakan kata sandi yang sama jika pesan dienkripsi, lalu klik **Extract Message**.

## Catatan keamanan dan kompatibilitas

- Kata sandi bersifat opsional. Jika dikosongkan, pesan hanya di-encode dengan Base64 dan **tidak dienkripsi**.
- Pesan disimpan dalam metadata, bukan disembunyikan di dalam sampel audio atau video. Metadata tersebut dapat ditemukan atau dihapus oleh aplikasi lain.
- Mengubah format atau melakukan transcoding dapat menghapus metadata dan pesan.
- Simpan kata sandi dengan aman; pesan terenkripsi memerlukan kata sandi yang sama untuk dibuka.
