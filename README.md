# EsemkaRecipes Compose UI

Projek latihan antarmuka aplikasi resep makanan EsemkaRecipes berbasis Kotlin dan Jetpack Compose.

## Fitur Utama
- **Antarmuka Resep Compose:** Layout modern EsemkaRecipes menggunakan komponen Jetpack Compose.
- **Interaksi Toast:** Umpan balik aksi pengguna secara langsung pada elemen UI.

## Tech Stack
- **Bahasa & Framework:** Kotlin, Jetpack Compose (Material 3)
- **Database / Backend:** Local UI State
- **Autentikasi & Tools:** AndroidX Activity Compose, Compose UI Theme

## Struktur Projek
```text
EsemkaRecipes/
├── app/src/main/java/com/example/esemkarecipes/
│   ├── MainActivity.kt
│   └── ui/theme/
└── build.gradle.kts
```

## Cara Menjalankan / Build
1. Buka folder projek menggunakan **Android Studio**.
2. Tunggu hingga proses **Gradle Sync** selesai mengunduh seluruh dependensi.
3. Pilih emulator Android atau perangkat fisik (USB Debugging aktif), lalu klik **Run (`Shift + F10`)** atau jalankan:
   ```bash
   ./gradlew assembleDebug
   ```
