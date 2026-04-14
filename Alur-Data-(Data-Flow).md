Halaman ini menjelaskan bagaimana data bergerak di dalam aplikasi — mulai dari aksi pengguna di UI, diproses oleh controller dan service, hingga tersimpan ke file JSON, dan sebaliknya saat aplikasi pertama dibuka.

---

## Gambaran Umum Alur Data

```
┌──────────┐    event     ┌────────────────┐    method call   ┌─────────────┐
│          │ ──────────► │                │ ───────────────► │             │
│   USER   │             │   CONTROLLER   │                  │   SERVICE   │
│   (UI)   │ ◄────────── │                │ ◄─────────────── │             │
│          │  UI refresh  └────────────────┘   return data   └──────┬──────┘
└──────────┘                                                         │
                                                              read/write
                                                                     │
                                                               ┌─────▼──────┐
                                                               │    FILE    │
                                                               │  MANAGER   │
                                                               └─────┬──────┘
                                                                     │
                                                               ┌─────▼──────┐
                                                               │   JSON     │
                                                               │   FILE     │
                                                               │tasks.json  │
                                                               └────────────┘
```

---

## Alur Saat Aplikasi Pertama Dibuka

```
1. Main.java
   └── Buat JavaFX Stage
       └── Load main.fxml
           └── FXMLLoader memanggil MainController.initialize()
               └── TaskService.getInstance()
                   └── [pertama kali] new TaskService()
                       └── FileManager.loadTasks()
                           └── Baca data/tasks.json
                               ├── Jika file ada → Gson deserialize → List<Task>
                               └── Jika file tidak ada → return empty list
               └── refreshTaskList()   → tampilkan task dari list
               └── updateProgress()    → hitung dan tampilkan progress
               └── updateNavCounts()   → hitung dan tampilkan badge count
```

**Poin penting:** `TaskService` hanya membaca file **sekali** saat pertama diinstansiasi. Setelah itu, semua operasi bekerja pada in-memory list (`List<Task> tasks`). File ditulis ulang setiap kali ada perubahan.

---

## Alur Tambah Task Baru

```
User klik "+ Tambah Task"
    └── MainController.openAddDialog()
        └── FXMLLoader load task_form.fxml
            └── TaskFormController.initialize()
                └── Set default: Category=LAINNYA, Priority=MEDIUM
                └── Configure DatePicker (disable past dates)
            └── Stage dialog ditampilkan (showAndWait → modal)

User isi form dan klik "Simpan"
    └── TaskFormController.onSave()
        └── Validasi: title tidak kosong?
            ├── GAGAL → tampilkan error label, stop
            └── BERHASIL:
                └── Buat object Task baru (UUID auto-generated, createdAt = now)
                └── taskService.addTask(newTask)
                    └── tasks.add(task)           ← tambah ke in-memory list
                    └── FileManager.saveTasks()   ← tulis ulang ke JSON
                └── stage.close()

Dialog tertutup → kembali ke MainController.openTaskDialog()
    └── refreshTaskList()   → render ulang list (task baru muncul)
    └── updateProgress()    → update persentase
    └── updateNavCounts()   → update badge count
```

---

## Alur Edit Task

```
User klik tombol ✏ pada task card
    └── MainController.openTaskDialog(task)
        └── FXMLLoader load task_form.fxml
            └── ctrl.setTask(taskToEdit)
                └── Pre-fill semua field dengan data task yang ada
                └── Simpan referensi task yang sedang diedit

User ubah data dan klik "Simpan"
    └── TaskFormController.onSave()
        └── Validasi input
        └── Update field pada object task yang sama (bukan buat baru)
        └── taskService.updateTask(editedTask)
            └── Cari task di list berdasarkan ID
            └── Ganti dengan versi yang sudah diupdate
            └── FileManager.saveTasks()   ← tulis ulang ke JSON
        └── stage.close()

Dialog tertutup → refresh UI
```

**Mengapa update berdasarkan ID, bukan index?**
Karena antara saat user membuka dialog dan menekan simpan, list mungkin berubah (misalnya ada operasi lain). ID unik menjamin kita selalu mengupdate task yang benar meski posisinya bergeser.

---

## Alur Hapus Task

```
User klik tombol 🗑 pada task card
    └── MainController.confirmDelete(task)
        └── Tampilkan Alert konfirmasi
            ├── User klik "Cancel" → tidak ada yang terjadi
            └── User klik "OK":
                └── taskService.deleteTask(task.getId())
                    └── Cari dan hapus task dari list berdasarkan ID
                    └── FileManager.saveTasks()
                └── refreshTaskList()
                └── updateProgress()
                └── updateNavCounts()
```

---

## Alur Toggle Selesai/Belum Selesai

```
User klik checkbox pada task card
    └── CheckBox onAction event
        └── taskService.toggleComplete(task.getId())
            └── Cari task berdasarkan ID
            └── task.setCompleted(!task.isCompleted())   ← flip boolean
            └── FileManager.saveTasks()
        └── refreshTaskList()   → task berpindah grup (Belum Selesai ↔ Selesai)
        └── updateProgress()    → persentase berubah
        └── updateNavCounts()   → badge count tidak berubah (count dihitung per kategori/prioritas, bukan status)
```

---

## Alur Persistence: Java Object → JSON → Java Object

### Menyimpan (Serialisasi)

```
List<Task>
    └── Gson.toJson(tasks)
        ├── Task.id         → "dc36e865-639d-4999..."
        ├── Task.title      → "Belajar Pemrograman"
        ├── Task.category   → "KULIAH"     (nama enum)
        ├── Task.priority   → "HIGH"       (nama enum)
        ├── Task.deadline   → "2026-04-19" (custom serializer LocalDate)
        ├── Task.createdAt  → "2026-04-14T13:41:58" (custom serializer LocalDateTime)
        └── Task.completed  → false
    └── Tulis ke data/tasks.json (pretty print, mudah dibaca)
```

**Contoh output JSON:**
```json
[
  {
    "id": "dc36e865-639d-4999-9016-b89d3b74ad54",
    "title": "Belajar Pemrograman",
    "description": "Review materi Chapter 5",
    "category": "KULIAH",
    "priority": "HIGH",
    "deadline": "2026-04-19",
    "completed": false,
    "createdAt": "2026-04-14T13:41:58.319"
  }
]
```

### Membaca (Deserialisasi)

```
Baca data/tasks.json sebagai String
    └── Gson.fromJson(json, List<Task>.class)
        ├── "KULIAH"          → Category.KULIAH (Gson otomatis map enum by name)
        ├── "HIGH"            → Priority.HIGH
        ├── "2026-04-19"      → LocalDate.parse() (custom deserializer)
        ├── "2026-04-14T..."  → LocalDateTime.parse() (custom deserializer)
        └── false             → boolean false
    └── Kembalikan List<Task> yang siap digunakan
```

---

## Alur Filter & Search

```
User klik card "Kuliah" di sidebar
    └── MainController.onNavKuliah()
        └── toggleCategoryFilter(Category.KULIAH, cardKuliah)
            └── currentCategory = KULIAH (atau null jika sudah aktif → toggle off)
            └── Update visual active state (tambah/hapus "cat-card-active" CSS class)
            └── syncFilterLabel() → tampilkan "Kuliah" di breadcrumb top bar
            └── refreshTaskList()
                └── getAllTasks() → ambil semua task dari memory
                └── filter: category == KULIAH
                └── filter: (priority == currentPriority jika ada)
                └── filter: (contains searchQuery jika ada)
                └── Pisah incomplete & completed
                └── Sort incomplete by priority
                └── Render kartu-kartu task ke taskListContainer
```

**Catatan:** Filter tidak mengubah data sama sekali — data asli di `TaskService` tidak berubah. Filter hanya mempengaruhi task mana yang ditampilkan di UI pada saat itu.

---

## Diagram State Filter

```
[State Awal]
currentCategory = null
currentPriority = null
→ Tampil: semua task

[Klik "Kuliah"]
currentCategory = KULIAH
currentPriority = null
→ Tampil: task kategori Kuliah saja

[Klik "Tinggi"]
currentCategory = KULIAH
currentPriority = HIGH
→ Tampil: task kategori Kuliah DAN prioritas Tinggi

[Klik "Kuliah" lagi]
currentCategory = null    (toggle off)
currentPriority = HIGH
→ Tampil: task prioritas Tinggi (semua kategori)

[Klik "Semua Task"]
currentCategory = null
currentPriority = null
→ Tampil: semua task, kedua filter di-reset
```
