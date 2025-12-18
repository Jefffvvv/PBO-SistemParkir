# PBO-SistemParkir (UAP PBO)

## Deskripsi Proyek
Advanced Parking Management System adalah aplikasi berbasis C++ yang mensimulasikan
sistem manajemen parkir pada gedung bertingkat dengan beberapa zona parkir, yaitu
Regular, EV, dan VIP. Program ini dibuat untuk memenuhi tugas Ujian Akhir Praktikum
(UAP) mata kuliah Pemrograman Berorientasi Objek (PBO).

Program menerapkan konsep OOP secara menyeluruh, termasuk inheritance, polymorphism,
encapsulation, dan exception handling.

---

## Fitur Utama
- Parkir kendaraan Motor, Mobil, dan EV
- Alokasi slot otomatis (Regular, EV, VIP)
- Reservasi slot VIP
- Perhitungan biaya parkir berdasarkan tipe kendaraan
- Charging fee untuk EV
- Surcharge untuk kendaraan VIP
- Diskon 10% untuk parkir lebih dari 24 jam
- Penanganan error menggunakan custom exception
- Menu input–output interaktif di terminal

---

## Konsep OOP yang Digunakan
- Encapsulation
- Inheritance
- Polymorphism
- Method Overriding
- Exception Handling
- Smart Pointer (`unique_ptr`)

---

## Struktur File
```text
.
├── main.cpp
├── Vehicle.h
├── ParkingSlot.h
├── ParkingFloor.h
├── ParkingGarage.h
├── ParkingException.h
└── README.md
