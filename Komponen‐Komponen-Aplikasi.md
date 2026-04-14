Penjelasan detail setiap class, enum, file FXML, dan CSS yang menyusun aplikasi TaskFlow.

---

## Model Layer

### `Task.java`

Representasi data dari satu buah task. Merupakan **data class** murni — hanya menyimpan data, tidak ada logika bisnis.

| Field | Tipe | Keterangan |
|---|---|---|
| `id` | `String` (UUID) | ID unik, di-generate otomatis saat task dibuat |
| `title` | `String` | Judul task (wajib diisi) |
| `description` | `String` | Deskripsi tambahan (opsional, boleh null) |
| `category` | `Category` | Kategori task (enum) |
| `priority` | `Priority` | Level prioritas (enum) |
| `deadline` | `LocalDate` | Tanggal deadline (opsional, boleh null) |
| `completed` | `boolean` | Status selesai/belum |
| `createdAt` | `LocalDateTime` | Waktu task dibuat, di-set otomatis |

**Catatan penting:** Field `id` menggunakan `UUID.randomUUID().toString()` agar setiap task punya identifier yang unik secara global, tidak bergantung pada urutan/index list.

---

### `Category.java`

Enum yang mendefinisikan pilihan kategori yang tersedia dalam aplikasi.

```
KULIAH   → "Kuliah"    (warna biru)
KERJA    → "Kerja"     (warna ungu)
PERSONAL → "Personal"  (warna amber/kuning)
LAINNYA  → "Lainnya"   (warna abu-abu)
```

Setiap nilai enum menyimpan `displayName` (nama yang ditampilkan di UI dalam Bahasa Indonesia) melalui constructor enum:

```java
KULIAH("Kuliah")
// displayName = "Kuliah"
```

---

### `Priority.java`

Enum yang mendefinisikan tiga level prioritas task.

```
HIGH   (ordinal 0) → "Tinggi"  (warna merah)
MEDIUM (ordinal 1) → "Sedang"  (warna kuning)
LOW    (ordinal 2) → "Rendah"  (warna hijau)
```

**Ordinal enum dimanfaatkan untuk sorting** — task dengan prioritas lebih tinggi memiliki ordinal lebih kecil, sehingga saat di-sort secara ascending, task HIGH akan muncul paling atas.

---

## Service Layer

### `TaskService.java`

Satu-satunya kelas yang mengelola operasi data task. Diimplementasikan sebagai **Singleton**.

**Method-method yang tersedia:**

| Method | Parameter | Return | Fungsi |
|---|---|---|---|
| `getInstance()` | — | `TaskService` | Mendapatkan instance tunggal |
| `addTask(task)` | `Task` | `void` | Tambah task baru ke list + simpan ke file |
| `updateTask(task)` | `Task` | `void` | Update task berdasarkan ID + simpan |
| `deleteTask(id)` | `String` | `void` | Hapus task berdasarkan ID + simpan |
| `toggleComplete(id)` | `String` | `void` | Toggle status selesai task + simpan |
| `getAllTasks()` | — | `List<Task>` | Ambil semua task |
| `getTasksByCategory(cat)` | `Category` | `List<Task>` | Filter task per kategori |
| `getTotalCount()` | — | `int` | Total jumlah task |
| `getCompletedCount()` | — | `int` | Jumlah task yang selesai |
| `getProgressPercentage()` | — | `double` | Persentase task selesai (0-100) |

Setiap operasi yang mengubah data (add, update, delete, toggle) secara otomatis memanggil `FileManager.saveTasks()` di akhir eksekusinya — sehingga data selalu tersimpan tanpa perlu tombol "Save" manual.

---

## Utility Layer

### `FileManager.java`

Kelas utilitas yang menangani serialisasi dan deserialisasi data task ke/dari file JSON.

**Custom Serializer untuk Tipe Java 8 Date/Time:**

Gson secara default tidak bisa menangani `LocalDate` dan `LocalDateTime` dari Java 8+. Oleh karena itu, `FileManager` mendaftarkan custom serializer dan deserializer:

- `LocalDate` → disimpan sebagai string `"yyyy-MM-dd"` (contoh: `"2026-04-19"`)
- `LocalDateTime` → disimpan sebagai string ISO 8601 (contoh: `"2026-04-14T13:41:58.319"`)

```java
// Contoh custom serializer LocalDate
new JsonSerializer<LocalDate>() {
    @Override
    public JsonElement serialize(LocalDate src, ...) {
        return new JsonPrimitive(src.toString()); // "2026-04-19"
    }
}
```

**Lokasi file:** `data/tasks.json` relatif terhadap direktori kerja aplikasi. Jika file belum ada, `loadTasks()` mengembalikan list kosong (tidak throw error).

---

## Controller Layer

### `MainController.java`

Controller terbesar yang mengelola seluruh window utama aplikasi. Memiliki sekitar 450 baris kode.

**Tanggung jawab utama:**

**1. Inisialisasi (`initialize()`)**
- Dipanggil otomatis oleh JavaFX FXMLLoader setelah FXML selesai di-load
- Menginisialisasi `TaskService`
- Memasang Rectangle clip pada sidebar untuk animasi yang rapi
- Memanggil `refreshTaskList()`, `updateProgress()`, `updateNavCounts()`

**2. Sidebar Toggle (`toggleSidebar()`)**
- Menganimasikan lebar sidebar antara `0` dan `250px`
- Menggunakan `Timeline` + `KeyValue` + `Interpolator.EASE_BOTH`

**3. Filter Management**
- Menyimpan state filter aktif: `currentCategory` dan `currentPriority`
- Mendukung toggle (klik filter yang sama = deselect)
- Kedua filter bisa aktif bersamaan (logika AND)

**4. Task List Builder (`buildTaskCard()`)**
- Membangun setiap kartu task secara programatik (pure Java, bukan FXML)
- Menambahkan badge kategori, badge prioritas, label deadline
- Mendeteksi apakah deadline sudah lewat untuk styling overdue

**5. Progress & Count Updater**
- `updateProgress()` → hitung ulang persentase dan perbarui progress bar + label
- `updateNavCounts()` → hitung ulang jumlah task per kategori dan per prioritas menggunakan stream

---

### `TaskFormController.java`

Controller untuk dialog modal tambah/edit task.

**Dua mode operasi:**
- **Mode Tambah** → semua field kosong, judul dialog "Tambah Task Baru"
- **Mode Edit** → field di-pre-fill dengan data task yang ada, dipanggil via `setTask(task)`

**Validasi input:**
- Judul tidak boleh kosong (tampilkan error label berwarna merah jika kosong)
- DatePicker di-configure agar tidak bisa memilih tanggal yang sudah lewat (`dayCellFactory`)

**Alur save:**
1. Validasi input
2. Jika mode edit → `taskService.updateTask(editedTask)`
3. Jika mode tambah → `taskService.addTask(newTask)`
4. Tutup dialog (`stage.close()`)
5. `MainController` mendeteksi dialog tertutup → refresh tampilan otomatis

---

## View Layer

### `main.fxml`

File XML yang mendefinisikan struktur layout window utama. Terdiri dari dua bagian besar:

**Sidebar (kiri):**
- Header brand "TaskFlow"
- Navigasi "Semua Task"
- Grid 2×2 untuk card kategori (`GridPane`)
- Row horizontal untuk chip prioritas (`HBox` berisi 3 `VBox`)

**Main Content (kanan):**
- Top bar: hamburger button, filter label, search field, tombol tambah
- Progress card: heading, count, progress bar, persentase, pesan motivasi
- Scrollable task list area

### `task_form.fxml`

Dialog modal 500px lebar. Terdiri dari:
- Header dengan judul dan tombol close
- Body dengan form fields (TextField, TextArea, ComboBox × 2, DatePicker)
- Footer dengan tombol Cancel dan Save

### `style.css`

File CSS ~700 baris yang mendefinisikan seluruh tampilan visual. Menggunakan **Material Design 3** color palette dengan nuansa **Notion**:

| Warna | Hex | Digunakan untuk |
|---|---|---|
| Primary Blue | `#2563EB` | CTA button, active nav, accent |
| Purple | `#7C3AED` | Checkbox selected, task card hover |
| Background | `#F5F5F4` | Root background |
| Surface | `#FFFFFF` | Card, dialog, topbar |
| Text Primary | `#1C1917` | Judul, label utama |
| Text Muted | `#78716C` | Deskripsi, label sekunder |
| Border | `#E7E5E4` | Garis pembatas, border card |
