# QuestFirebase — Aplikasi Data Siswa (Firebase Firestore + Jetpack Compose)

Aplikasi Android CRUD Data Siswa menggunakan **Kotlin**, **Jetpack Compose**, **Navigation Compose**, **ViewModel (MVVM)**, dan **Firebase Cloud Firestore**.

## Fitur Utama (CRUD)
- **Read (Home):** Menampilkan daftar data siswa dari Cloud Firestore dengan state `Loading`, `Success`, dan `Error` (beserta tombol *Coba Lagi*).
- **Create (Tambah Siswa):** Menambahkan data siswa baru (`nama`, `alamat`, `telpon`) ke collection `siswa` di Cloud Firestore dengan validasi input.
- **Read Detail (Detail Siswa):** Menampilkan detail lengkap satu siswa berdasarkan `idSiswa`.
- **Update (Edit Siswa):** Mengubah data siswa yang sudah tersimpan di Cloud Firestore.
- **Delete (Hapus Siswa):** Menghapus data siswa dengan dialog konfirmasi (`AlertDialog`).

## Struktur Project
```text
app/src/main/java/com/argy/pertemuan14/
├── modeldata/
│   └── Siswa.kt
├── repositori/
│   ├── ContainerApp.kt
│   └── RepositorySiswa.kt
├── ui/theme/
│   ├── Color.kt
│   ├── Theme.kt
│   └── Type.kt
├── view/
│   ├── controllNavigasi/
│   │   └── PetaNavigasi.kt
│   ├── route/
│   │   ├── DestinasiDetail.kt
│   │   ├── DestinasiEdit.kt
│   │   ├── DestinasiEntry.kt
│   │   ├── DestinasiHome.kt
│   │   └── DestinasiNavigasi.kt
│   ├── HalamanDetail.kt
│   ├── HalamanEdit.kt
│   ├── HalamanEntry.kt
│   ├── HalamanHome.kt
│   └── SiswaTopAppBar.kt
├── viewmodel/
│   ├── DetailViewModel.kt
│   ├── EditViewModel.kt
│   ├── EntryViewModel.kt
│   ├── HomeViewModel.kt
│   └── PenyediaViewModel.kt
└── MainActivity.kt
```

## Screenshot Hasil Running & Operasi CRUD

> Simpan file screenshot hasil running ke dalam folder `screenshots/` sesuai nama file di bawah ini, lalu commit & push.

### 1. Halaman Home (Daftar Siswa)
![Halaman Home](screenshots/home.png)

### 2. Operasi Create (Tambah Data Siswa)
![Tambah Siswa](screenshots/entry.png)

### 3. Halaman Detail Siswa
![Detail Siswa](screenshots/detail.png)

### 4. Operasi Update (Edit Data Siswa)
![Edit Siswa](screenshots/edit.png)

### 5. Operasi Delete (Konfirmasi & Hapus Data Siswa)
![Hapus Siswa](screenshots/delete.png)

### 6. Data di Firebase Cloud Firestore Console
![Firestore Console](screenshots/firestore.png)
