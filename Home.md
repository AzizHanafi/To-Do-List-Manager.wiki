# TaskFlow — Wiki

Selamat datang di wiki resmi project **TaskFlow**, aplikasi To-Do List Manager berbasis desktop yang dibangun dengan Java dan JavaFX sebagai tugas kelompok mata kuliah Pemrograman Berorientasi Objek.

<img width="1919" height="1079" alt="final-app" src="https://github.com/user-attachments/assets/7c19e547-6bc1-4757-bc3c-eb1d3b40e56b" />

---

## Tentang Project

TaskFlow adalah aplikasi manajemen tugas (to-do list) berbasis desktop yang memungkinkan pengguna untuk mencatat, mengkategorikan, dan memantau progres tugas sehari-hari. Aplikasi ini dibangun sepenuhnya menggunakan Java dengan tampilan grafis berbasis JavaFX.

Ide utamanya adalah membuat aplikasi yang **simpel tapi fungsional** — pengguna bisa langsung paham cara pakainya tanpa perlu tutorial, tapi fiturnya cukup lengkap untuk kebutuhan nyata seperti mencatat tugas kuliah, pekerjaan, maupun aktivitas personal.

---

## Fitur Utama

| Fitur | Keterangan |
|---|---|
| Tambah / Edit / Hapus task | Form dialog dengan validasi input |
| Kategori | Kuliah, Kerja, Personal, Lainnya |
| Prioritas | Tinggi, Sedang, Rendah |
| Deadline | DatePicker dengan indikator overdue |
| Filter | Berdasarkan kategori dan/atau prioritas |
| Pencarian | Real-time search judul & deskripsi |
| Progress | Persentase task selesai dengan progress bar |
| Penyimpanan | Otomatis tersimpan ke file JSON |

---

## Tech Stack

| Komponen | Teknologi | Versi |
|---|---|---|
| Bahasa Pemrograman | Java | 21 |
| UI Framework | JavaFX | 21.0.2 |
| Build Tool | Apache Maven | 3.x |
| Serialisasi Data | Gson (Google) | 2.10.1 |
| IDE | IntelliJ IDEA | — |

---

## Navigasi Wiki

Halaman-halaman berikut menjelaskan detail teknis project ini secara mendalam:

- **[Architecture](Architecture)** — Struktur project, pola arsitektur MVC, diagram paket, dan tanggung jawab setiap layer
- **[Components](Components)** — Penjelasan detail setiap class: model, service, controller, utility, dan UI
- **[Logic & Algorithm](Logic-and-Algorithm)** — Cara kerja fitur-fitur utama: filter, sort, search, animasi, dan persistence
- **[Data Flow](Data-Flow)** — Bagaimana data mengalir dari aksi pengguna di UI hingga tersimpan ke file JSON

---

## Struktur Folder

```
To-Do List/
├── src/
│   └── main/
│       ├── java/com/todolist/
│       │   ├── Main.java                  ← Entry point aplikasi
│       │   ├── controller/
│       │   │   ├── MainController.java    ← Logika UI utama
│       │   │   └── TaskFormController.java← Logika form dialog
│       │   ├── model/
│       │   │   ├── Task.java              ← Data model task
│       │   │   ├── Category.java          ← Enum kategori
│       │   │   └── Priority.java          ← Enum prioritas
│       │   ├── service/
│       │   │   └── TaskService.java       ← Business logic
│       │   └── util/
│       │       └── FileManager.java       ← Baca/tulis JSON
│       └── resources/com/todolist/
│           ├── fxml/
│           │   ├── main.fxml              ← Layout UI utama
│           │   └── task_form.fxml         ← Layout form dialog
│           └── css/
│               └── style.css             ← Gaya visual
├── data/
│   └── tasks.json                         ← File penyimpanan data
├── docs/
│   ├── CHANGELOG.md                       ← Riwayat perubahan
│   └── LOGBOOK.md                         ← Log pengerjaan
└── wiki/                                  ← Konten GitHub Wiki ini
```

---

## Cara Menjalankan

```bash
# Clone repository
git clone <url-repo>

# Jalankan dengan Maven
mvn javafx:run
```

> Pastikan sudah menginstall **JDK 21** atau lebih tinggi dan **Maven 3.x**.
