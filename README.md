# NoteApp - Case Based Learning 2A

Aplikasi Notes sederhana menggunakan React Native (Expo) untuk praktikum Pemrograman Aplikasi Bergerak.

## Teknologi yang Digunakan

- **React Native** dengan **Expo**
- **React Navigation** untuk navigasi antar screen
- **Gluestack UI** sebagai UI Library
- **Context API** untuk state management
- **React Native SVG** untuk icon SVG

## Struktur Project

```
NoteApp/
├── src/
│   ├── assets/
│   │   ├── icons/        # Icon SVG untuk navigasi dan aksi
│   │   └── images/       # Avatar dan gambar lainnya
│   ├── components/
│   │   ├── besar/        # Komponen besar (BottomNavigator, ListNote, TabItem)
│   │   └── kecil/        # Komponen kecil (Button, Input, CategoryTab, dll)
│   ├── context/
│   │   └── NotesContext.js  # Context untuk manajemen state notes
│   ├── router/
│   │   └── index.js      # Konfigurasi navigasi
│   └── screens/
│       ├── Add/          # Screen tambah note
│       ├── EditNote/     # Screen edit note
│       ├── Home/         # Screen utama list notes
│       ├── Login/        # Screen login
│       ├── Profile/      # Screen profile
│       ├── Register/     # Screen register
│       └── Splash/       # Splash screen
├── App.js
├── app.json
└── metro.config.js

```

## Instalasi

1. Clone repository ini
2. Install dependencies:
   ```bash
   npm install
   ```

3. Download assets (icons dan images) dari link yang disediakan di modul praktikum
4. Letakkan file-file assets di folder yang sesuai:
   - Icon SVG di `src/assets/icons/`
   - Avatar image di `src/assets/images/`

## Menjalankan Aplikasi

```bash
npx expo start
```

Atau dengan tunnel:
```bash
npx expo start --tunnel
```

Kemudian scan QR code menggunakan aplikasi **Expo Go** di smartphone Anda.

## Fitur Aplikasi

1. **Splash Screen** - Tampilan awal aplikasi
2. **Login & Register** - Autentikasi user (UI only)
3. **Home** - Menampilkan daftar notes dengan filter kategori
4. **Add Note** - Menambah note baru dengan kategori
5. **Edit Note** - Mengedit note yang sudah ada
6. **Profile** - Menampilkan data profil user

## Dependencies

Lihat `package.json` untuk daftar lengkap dependencies yang digunakan.

## Catatan Penting

⚠️ **Assets Required**: Aplikasi membutuhkan file icon SVG dan avatar image yang harus didownload dari link di modul praktikum. Tanpa assets ini, beberapa komponen tidak akan tampil dengan benar.

## Autor

Praktikum Pemrograman Aplikasi Bergerak  
Telkom University Surabaya - 2024
