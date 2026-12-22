<div align="right">

[English](README.md) · **Bahasa Indonesia**

</div>

# Layarbuka: layar pembuka beranimasi

[![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)](#tech-stack)
[![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)](#tech-stack)

Layarbuka adalah eksperimen layar pembuka. GIF animasi dan teks bergaya mesin ketik diputar saat aplikasi dimulai, lalu pengguna masuk ke halaman daftar.

**Bentuk produk:** aplikasi Flutter kecil yang memperlihatkan satu teknik. Bukan produk lengkap.

## Daftar isi

- [Latar belakang](#latar-belakang)
- [Fitur](#fitur)
- [Arsitektur](#arsitektur)
- [Tech stack](#tech-stack)
- [Pengujian](#pengujian)
- [Status](#status)
- [Memulai](#memulai)
- [Penulis](#penulis)

## Latar belakang

Detik pertama aplikasi menentukan kesannya. Proyek ini mencoba layar pembuka yang dibuat di dalam Flutter, bukan gambar native statis, agar teks dan gerak mengikuti merek.

## Fitur

**Layar pembuka**
- GIF animasi dengan teks mesin ketik dari animated_text_kit.
- Perpindahan berwaktu ke halaman daftar.
- Ukuran responsif dengan responsive_sizer.

## Arsitektur

```mermaid
flowchart LR
    U["Pengguna"] --> S["Layar Flutter"]
    S --> W["Widget dan tema bersama"]
    S --> D["Data contoh di Dart<br/>tanpa back end"]
```

## Tech stack

| Lapisan | Teknologi |
| --- | --- |
| Bahasa dan framework | Flutter, Dart (SDK `>=3.1.3 <4.0.0`) |
| Antarmuka | responsive_sizer, Google Fonts |
| Animasi | animated_text_kit |

## Pengujian

Belum ada tes proyek. Satu-satunya tes adalah tes counter bawaan `flutter create`, dan tidak sesuai dengan aplikasi ini.

## Status

Proyek slicing UI untuk latihan dan portofolio. Layar memakai data contoh statis: tidak ada back end, login sungguhan, atau pembayaran, dan kodenya belum siap produksi.

## Memulai

### Prasyarat

- Flutter 3.13 atau rilis 3.x yang lebih baru (Dart SDK `>=3.1.3 <4.0.0`)

### Menjalankan

```bash
git clone https://github.com/Rizky28eka/layarbuka.git
cd layarbuka
flutter pub get
flutter run
```

## Penulis

**Rizky Eka Haryadi**  
[GitHub](https://github.com/Rizky28eka) · [LinkedIn](https://www.linkedin.com/in/rizky28eka/) · [Portfolio](https://heyeka.io)
