# TANICO — Project Documentation

TANICO adalah aplikasi Android marketplace yang menghubungkan petani/penjual limbah hasil panen dengan pembeli atau pelaku usaha yang memanfaatkan limbah organik. Aplikasi juga menyediakan materi edukasi dan kalkulator estimasi nilai ekonomi limbah.

## Technology baseline

- Android: Kotlin
- UI: Jetpack Compose + Material Design 3
- Backend: Supabase
- Database: Supabase PostgreSQL
- Authentication: Supabase Auth
- File storage: Supabase Storage
- Database access control: PostgreSQL Row Level Security (RLS)

## User roles

- `buyer`: mencari dan membeli produk limbah pertanian.
- `seller`: mengelola toko, produk, stok, dan pesanan masuk.

## Repository structure

```text
.
├── AGENTS.md
├── README.md
├── docs/
│   ├── architecture/
│   ├── database/
│   ├── design/
│   ├── development/
│   └── features/
├── app/                       # Dibuat oleh Android Studio
└── supabase/
    └── migrations/
```

