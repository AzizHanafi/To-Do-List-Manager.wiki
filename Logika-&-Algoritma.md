Penjelasan cara kerja fitur-fitur utama TaskFlow secara teknis: algoritma yang digunakan, alur logika, dan keputusan implementasi.

---

## 1. Algoritma Filter Task (Multi-Filter AND)

Filter adalah fitur inti aplikasi. Pengguna bisa memfilter task berdasarkan kategori, prioritas, dan/atau teks pencarian secara bersamaan.

### Cara Kerjanya

Sistem filter menggunakan **Stream chaining dengan logika AND** — artinya semua filter aktif harus terpenuhi sekaligus agar sebuah task lolos dan ditampilkan.

```
[Semua Task]
     │
     ▼ (jika filter kategori aktif)
[Filter kategori == currentCategory]
     │
     ▼ (jika filter prioritas aktif)
[Filter prioritas == currentPriority]
     │
     ▼ (jika ada teks pencarian)
[Filter title/desc mengandung searchQuery]
     │
     ▼
[Task yang lolos → ditampilkan]
```

**Implementasi di kode:**

```java
List<Task> tasks = taskService.getAllTasks();

// Step 1: filter kategori (hanya jika dipilih)
if (currentCategory != null)
    tasks = tasks.stream()
                 .filter(t -> t.getCategory() == currentCategory)
                 .collect(Collectors.toList());

// Step 2: filter prioritas (hanya jika dipilih)
if (currentPriority != null)
    tasks = tasks.stream()
                 .filter(t -> t.getPriority() == currentPriority)
                 .collect(Collectors.toList());

// Step 3: filter pencarian (hanya jika ada teks)
if (!searchQuery.isEmpty())
    tasks = tasks.stream()
                 .filter(t -> t.getTitle().toLowerCase().contains(searchQuery)
                           || (t.getDescription() != null
                               && t.getDescription().toLowerCase().contains(searchQuery)))
                 .collect(Collectors.toList());
```

**Contoh:**
- Filter aktif: Kategori = Kuliah, Prioritas = Tinggi
- Hasil: hanya task yang **kategorinya Kuliah DAN prioritasnya Tinggi**
- Jika tidak ada yang cocok → tampilkan empty state

### Toggle Filter (Klik Ulang = Deselect)

Satu filter bisa di-toggle off dengan mengklik item yang sama:

```java
private void toggleCategoryFilter(Category cat, VBox navItem) {
    if (currentCategory == cat) {
        // Klik kategori yang sudah aktif → deselect
        currentCategory = null;
        clearActiveNavCategory();
    } else {
        // Klik kategori baru → select
        currentCategory = cat;
        setActiveNavCategory(navItem);
    }
    updateNavAllHighlight(); // "Semua Task" aktif kalau kedua filter kosong
    syncFilterLabel();       // update label breadcrumb di top bar
    refreshTaskList();       // render ulang list task
}
```

---

## 2. Algoritma Sorting Task (Priority-Based)

Task yang belum selesai diurutkan berdasarkan prioritas — Tinggi muncul pertama, lalu Sedang, lalu Rendah.

### Mekanismenya

Java Enum memiliki **ordinal** (nilai integer mulai dari 0 secara berurutan). Enum `Priority` didefinisikan dalam urutan:

```java
public enum Priority {
    HIGH,    // ordinal = 0
    MEDIUM,  // ordinal = 1
    LOW      // ordinal = 2
}
```

Karena `HIGH` punya ordinal terkecil, pengurutan ascending otomatis menghasilkan urutan yang benar:

```java
incomplete.sort((a, b) -> a.getPriority().compareTo(b.getPriority()));
// compareTo pada enum membandingkan ordinal → 0 < 1 < 2
// Hasil: HIGH → MEDIUM → LOW
```

### Pemisahan Incomplete dan Completed

Sebelum sorting, task dipisah dulu menjadi dua grup:

```java
List<Task> incomplete = tasks.stream()
    .filter(t -> !t.isCompleted()).collect(Collectors.toList());

List<Task> completed = tasks.stream()
    .filter(Task::isCompleted).collect(Collectors.toList());
```

Kemudian ditampilkan dengan section header tersendiri:
- "BELUM SELESAI (n)" → berisi task incomplete, diurutkan by priority
- "SELESAI (n)" → berisi task completed, tidak diurutkan ulang

---

## 3. Logika Progress Calculation

Progress card menampilkan persentase task yang telah diselesaikan.

```java
public double getProgressPercentage() {
    if (tasks.isEmpty()) return 0;
    return (double) getCompletedCount() / getTotalCount() * 100.0;
}
```

**Contoh:**
- 3 task selesai dari 5 total → `3/5 * 100 = 60.0%`
- Progress bar JavaFX menerima nilai `0.0` hingga `1.0`, jadi dibagi 100:

```java
progressBar.setProgress(total == 0 ? 0 : pct / 100.0);
```

**Pesan motivasi dinamis** berubah berdasarkan persentase:

| Kondisi | Pesan |
|---|---|
| Total task = 0 | "Mulai dengan menambahkan task pertamamu!" |
| Progress = 100% | "🎉 Luar biasa! Semua task sudah selesai!" |
| Selain itu | "Semangat! Masih ada N task yang menunggu" |

---

## 4. Algoritma Overdue Detection

Sebuah task dianggap overdue (terlambat) jika:
1. Task **belum selesai** (`completed == false`)
2. Deadline-nya **sebelum hari ini**

```java
boolean overdue = !task.isCompleted() 
               && task.getDeadline().isBefore(LocalDate.now());
```

Jika overdue → label deadline mendapat style CSS `deadline-overdue` (teks merah, background merah muda). Jika tidak → mendapat style `deadline-label` (warna normal).

**Mengapa task yang sudah selesai tidak bisa overdue?** Karena task yang selesai tidak perlu lagi dikerjakan — tidak relevan untuk memberikan peringatan merah padanya.

---

## 5. Animasi Sidebar (Timeline Animation)

Sidebar bisa dibuka/tutup dengan tombol hamburger di top bar. Animasinya menggunakan **JavaFX Timeline** — sebuah mekanisme animasi berbasis keyframe.

### Cara Kerjanya

```java
private void toggleSidebar() {
    // target = 0 jika sidebar terbuka (akan ditutup), 250 jika tertutup (akan dibuka)
    double target = sidebarOpen ? 0 : SIDEBAR_WIDTH;

    Timeline timeline = new Timeline(
        new KeyFrame(
            Duration.millis(270),         // durasi animasi: 270ms
            new KeyValue(
                sidebar.prefWidthProperty(), // properti yang dianimasi
                target,                      // nilai akhir
                Interpolator.EASE_BOTH      // kurva akselerasi
            ),
            new KeyValue(
                sidebar.minWidthProperty(),  // juga animasi minWidth
                target,
                Interpolator.EASE_BOTH
            )
        )
    );
    timeline.play();
    sidebarOpen = !sidebarOpen; // toggle state
}
```

**Mengapa animasi `minWidth` juga?**  
Karena jika hanya `prefWidth` yang dianimasikan tapi `minWidth` tetap di `234`, sidebar tidak bisa menciut ke 0 — JavaFX akan mempertahankan minimum width. Dengan menganimasikan keduanya ke `0`, sidebar bisa benar-benar hilang.

**`Interpolator.EASE_BOTH`**  
Membuat animasi mulai pelan, lalu cepat di tengah, lalu pelan lagi di akhir — terasa lebih alami dibanding linear.

**Rect Clip untuk mencegah content overflow:**  
Konten sidebar (teks, icon) perlu di-clip agar tidak "meluber" keluar saat sidebar menyempit:

```java
Rectangle clip = new Rectangle();
clip.widthProperty().bind(sidebar.widthProperty());
clip.heightProperty().bind(sidebar.heightProperty());
sidebar.setClip(clip);
```

---

## 6. Logika Validasi Form

`TaskFormController` memvalidasi input sebelum menyimpan task.

**Validasi yang ada:**

```java
// Cek judul tidak kosong
if (titleField.getText().isBlank()) {
    errorLabel.setVisible(true);   // tampilkan pesan error
    titleField.getStyleClass().add("input-error"); // border merah
    return; // hentikan proses save
}
```

**Validasi tanggal (DatePicker)**  
DatePicker dikonfigurasi agar cell tanggal lampau non-interaktif:

```java
deadlinePicker.setDayCellFactory(picker -> new DateCell() {
    @Override
    public void updateItem(LocalDate date, boolean empty) {
        super.updateItem(date, empty);
        setDisable(empty || date.isBefore(LocalDate.now()));
    }
});
```

Pengguna secara fisik tidak bisa memilih tanggal yang sudah lewat dari kalender — sel-selnya di-disable.

---

## 7. Real-time Search

Pencarian berjalan setiap kali pengguna mengetik (event `onKeyReleased`) — bukan hanya saat menekan Enter.

```java
@FXML private void onSearch() {
    searchQuery = searchField.getText().trim().toLowerCase();
    refreshTaskList(); // render ulang langsung
}
```

Pencarian bersifat **case-insensitive** (`.toLowerCase()`) dan mencakup **judul dan deskripsi** secara bersamaan:

```java
t.getTitle().toLowerCase().contains(searchQuery)
|| (t.getDescription() != null && t.getDescription().toLowerCase().contains(searchQuery))
```

Logika null-check pada `description` diperlukan karena deskripsi bersifat opsional — jika null dan langsung dipanggil `.contains()` akan throw `NullPointerException`.

---

## 8. Lazy Update Strategy

Setiap kali ada perubahan data (tambah, edit, hapus, toggle selesai), controller memanggil tiga method sekaligus:

```java
refreshTaskList();   // render ulang seluruh list task
updateProgress();    // hitung ulang progress bar dan label
updateNavCounts();   // hitung ulang badge count di sidebar
```

Strategi ini memilih kesederhanaan di atas optimasi — daripada melacak perubahan spesifik, seluruh UI di-refresh. Untuk skala aplikasi ini (ratusan task), perbedaan performa tidak terasa oleh pengguna.

---

## 9. Active State Management (Filter Highlighting)

Sistem untuk menandai card/chip filter mana yang sedang aktif.

**State yang disimpan:**

```java
private Category currentCategory = null;   // null = tidak ada filter kategori
private Priority currentPriority = null;   // null = tidak ada filter prioritas
private VBox activeNavCategoryItem = null; // referensi node yang aktif
private VBox activeNavPriorityItem = null; // referensi node yang aktif
```

**Saat filter diaktifkan:**

```java
private void setActiveNavCategory(VBox item) {
    clearActiveNavCategory();                // hapus active dari yang sebelumnya
    activeNavCategoryItem = item;
    item.getStyleClass().add("cat-card-active"); // tambah style class → CSS mengubah tampilan
}
```

**Saat filter dinonaktifkan:**

```java
private void clearActiveNavCategory() {
    if (activeNavCategoryItem != null) {
        activeNavCategoryItem.getStyleClass().remove("cat-card-active");
        activeNavCategoryItem = null;
    }
}
```

Ini adalah implementasi **stateful UI** — controller menyimpan referensi ke node yang aktif agar bisa melepas style dari node tersebut saat filter berganti atau dinonaktifkan, tanpa harus mencari ulang semua node di scene graph.
