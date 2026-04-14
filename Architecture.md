# Arsitektur Aplikasi

Halaman ini menjelaskan pola arsitektur yang digunakan, struktur package, dan hubungan antar layer dalam aplikasi TaskFlow.

---

## Pola Arsitektur: MVC (Model-View-Controller)

TaskFlow menggunakan pola arsitektur **MVC (Model-View-Controller)**, yaitu pemisahan kode berdasarkan perannya menjadi tiga bagian utama.

```
┌─────────────────────────────────────────────────────────┐
│                        USER                             │
│              (klik, input teks, pilih filter)           │
└────────────────────────┬────────────────────────────────┘
                         │ interaksi
                         ▼
┌─────────────────────────────────────────────────────────┐
│                      VIEW                               │
│        main.fxml  /  task_form.fxml  /  style.css       │
│     (tampilan yang dilihat dan digunakan pengguna)       │
└────────────────────────┬────────────────────────────────┘
                         │ event handler
                         ▼
┌─────────────────────────────────────────────────────────┐
│                   CONTROLLER                            │
│    MainController.java / TaskFormController.java        │
│  (menerima event, memanggil service, memperbarui view)  │
└────────────────────────┬────────────────────────────────┘
                         │ memanggil
                         ▼
┌─────────────────────────────────────────────────────────┐
│                    SERVICE                              │
│                  TaskService.java                       │
│        (business logic: CRUD, filter, kalkulasi)        │
└────────────────────────┬────────────────────────────────┘
                         │ baca/tulis
                         ▼
┌─────────────────────────────────────────────────────────┐
│                 MODEL + PERSISTENCE                     │
│      Task.java / Category.java / Priority.java          │
│                 FileManager.java                        │
│        (representasi data + baca/tulis JSON)            │
└─────────────────────────────────────────────────────────┘
```

### Mengapa MVC?

- **Pemisahan tanggung jawab** — perubahan tampilan tidak mempengaruhi logika bisnis, dan sebaliknya
- **Mudah dikembangkan** — bisa menambah fitur baru di satu layer tanpa menyentuh layer lain
- **Sesuai dengan JavaFX** — JavaFX sudah didesain untuk bekerja dengan pola ini: FXML = View, Controller = Controller

---

## Diagram Package

```
com.todolist
│
├── Main.java                     ← Entry point, menginisialisasi stage JavaFX
│
├── controller/
│   ├── MainController.java       ← Controller untuk window utama
│   └── TaskFormController.java   ← Controller untuk dialog tambah/edit task
│
├── model/
│   ├── Task.java                 ← Data class untuk sebuah task
│   ├── Category.java             ← Enum: KULIAH, KERJA, PERSONAL, LAINNYA
│   └── Priority.java             ← Enum: HIGH, MEDIUM, LOW
│
├── service/
│   └── TaskService.java          ← Singleton: semua operasi data task
│
└── util/
    └── FileManager.java          ← Utilitas baca/tulis file JSON
```

---

## Hubungan Antar Class

```
Main
  └── loads ──► MainController (via main.fxml)
                    │
                    ├── uses ──► TaskService (Singleton)
                    │               │
                    │               ├── manages ──► List<Task>
                    │               │                   └── Task (model)
                    │               │                         ├── Category (enum)
                    │               │                         └── Priority (enum)
                    │               │
                    │               └── uses ──► FileManager
                    │                               └── Gson (library)
                    │
                    └── opens ──► TaskFormController (via task_form.fxml)
                                      └── uses ──► TaskService (Singleton)
```

---

## Penjelasan Setiap Layer

### Layer 1 — Model

Berisi representasi data murni. Tidak ada logika bisnis di sini, hanya struktur data.

- `Task.java` → satu object task dengan semua atributnya
- `Category.java` → enum yang mendefinisikan 4 kategori yang tersedia
- `Priority.java` → enum yang mendefinisikan 3 level prioritas

### Layer 2 — Service

`TaskService.java` adalah satu-satunya kelas yang boleh memanipulasi data task. Controller tidak boleh langsung menyentuh list task — semua operasi harus melalui service ini.

Service menggunakan **Singleton Pattern**, artinya hanya ada satu instance `TaskService` yang digunakan oleh seluruh aplikasi.

### Layer 3 — Controller

Controller menghubungkan View (FXML) dengan Service. Controller:
- Menerima event dari pengguna (klik, input, dll.)
- Memanggil method yang sesuai di `TaskService`
- Memperbarui tampilan UI berdasarkan data terbaru

### Layer 4 — View

View terdiri dari file FXML (struktur layout) dan CSS (gaya visual). View **tidak mengandung logika** — hanya mendefinisikan apa yang tampil dan menghubungkan elemen ke method di Controller melalui atribut `onAction` / `onMouseClicked`.

### Layer 5 — Utility

`FileManager.java` adalah kelas utilitas yang bertugas khusus untuk baca dan tulis file JSON. Diakses oleh `TaskService` setiap kali ada perubahan data.

---

## Singleton Pattern pada TaskService

`TaskService` diimplementasikan sebagai Singleton karena:
1. Seluruh aplikasi hanya butuh **satu daftar task**
2. Baik `MainController` maupun `TaskFormController` perlu mengakses data yang sama
3. Mencegah inkonsistensi data jika ada dua instance service yang berbeda

```java
// Implementasi Singleton di TaskService
private static TaskService instance;

public static TaskService getInstance() {
    if (instance == null) {
        instance = new TaskService();
    }
    return instance;
}

private TaskService() {
    tasks = FileManager.loadTasks(); // load data dari file saat pertama dibuat
}
```

Cara penggunaannya di controller:

```java
// Di MainController dan TaskFormController — sama-sama dapat instance yang sama
taskService = TaskService.getInstance();
```
