# Kalkulator Python Kolaborasi

Program kalkulator berbasis terminal (CLI) yang dikembangkan secara kolaboratif
menggunakan Git dan GitHub untuk tugas mata kuliah.

## Fitur
- Operasi dasar: tambah, kurang, kali, bagi
- Operasi lanjutan: pangkat, akar kuadrat, modulus, persentase
- Konversi suhu (Celsius, Fahrenheit, Kelvin)
- Riwayat perhitungan (dapat disimpan ke file teks)
- Validasi input dan penanganan error (mis. bagi nol)

## Cara Menjalankan
Prasyarat: Python 3.8 atau lebih baru.

```bash
git clone <URL-repository-ini>
cd kalkulator-kolaborasi
python main.py
```

Menjalankan unit test:

```bash
python -m unittest -v
```

## Struktur Proyek

| File | Fungsi | Pengerjaan |
|------|--------|-----------|
| `main.py` | Program utama & menu | Indriani Datu Mangin (Maintainer) |
| `operasi_dasar.py` | + - * / | Nathalia Caroline Lowongan |
| `operasi_lanjutan.py` | pangkat, akar, modulus, persen | Prince Rafael Pilander |
| `riwayat.py` | riwayat perhitungan | Quentin Evander Londah |
| `validasi.py` | validasi input | David Rafael Wantania |
| `konverter_suhu.py` | konversi suhu | Adila Mishafarrin |
| `tampilan.py`, `test_kalkulator.py` | tampilan menu & unit test | Joenatan Josep Sarongsong |

## Anggota Kelompok

| Nama | NIM | Peran |
|------|-----|-------|
| Indriani Datu Mangin | 260211060061 | Project Maintainer |
| Nathalia Caroline Lowongan | 260211060078 | Contributor |
| Prince Rafael Pilander | 260211060080 | Contributor |
| Quentin Evander Londah | 260211060081 | Contributor |
| David Rafael Wantania | 260211060082 | Contributor |
| Adila Mishafarrin | 260211060084 | Contributor |
| Joenatan Josep Sarongsong | 260211060089 | Contributor |

## Alur Kolaborasi
Setiap fitur dikerjakan di branch terpisah (`fitur/...`), lalu digabungkan ke
branch `main` melalui Pull Request yang ditinjau oleh Project Maintainer.
