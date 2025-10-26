Tentu, berikut adalah dokumentasi ERD (Entity-Relationship Diagram) dari gambar Anda, diformat dalam Markdown.

Desain ini adalah desain yang sangat ternormalisasi (3NF - Third Normal Form) yang baik untuk sebuah platform, memisahkan data *fakta* (events) dari data *dimensi* (lookup/master).

---

## Dokumentasi ERD Sistem "Aegis"

### Tabel: `Entity Type ID`
Tabel *lookup* (dimensi) untuk mendefinisikan *jenis* entitas yang bisa dilacak.

| Nama Kolom | Tipe Data | Kunci/Constraint | Deskripsi |
| :--- | :--- | :--- | :--- |
| `id` | `uuid` | PK | ID unik untuk tipe entitas |
| `name` | `str` | | Nama tipe entitas (cth: 'CIFNO', 'ACCOUNT_NUMBER', 'DEVICE_ID') |

### Tabel: `Entity`
Tabel *master* (dimensi) untuk semua *nilai* entitas unik yang pernah tercatat.

| Nama Kolom | Tipe Data | Kunci/Constraint | Deskripsi |
| :--- | :--- | :--- | :--- |
| `id` | `uuid` | PK | ID unik untuk sebuah entitas spesifik |
| `name` | `str` | | Nama deskriptif entitas (cth: 'HP Samsung Budi', 'IP Publik Kantor') |
| `key` | `str` | | Nilai/kunci unik dari entitas (cth: 'ABC-123-DEVICE', '103.4.5.6') |
| `entity_type_id` | `uuid` | FK (-> `Entity Type ID.id`) | Menunjukkan jenis dari entitas ini (cth: 'DEVICE_ID') |

### Tabel: `Fraud Role`
Tabel *lookup* (dimensi) untuk mendefinisikan *peran* sebuah entitas dalam sebuah *event*.

| Nama Kolom | Tipe Data | Kunci/Constraint | Deskripsi |
| :--- | :--- | :--- | :--- |
| `id` | `uuid` | PK | ID unik untuk peran fraud |
| `name` | `str` | | Nama peran (cth: 'SENDER', 'RECEIVER', 'BENEFICIARY') |

### Tabel: `Entity Events`
Tabel *lookup* (dimensi) untuk mendefinisikan *tipe* dari *event* yang terjadi.

| Nama Kolom | Tipe Data | Kunci/Constraint | Deskripsi |
| :--- | :--- | :--- | :--- |
| `id` | `uuid` | PK | ID unik untuk tipe *event* |
| `name` | `str` | | Nama tipe *event* (cth: 'PREVENTION_BLOCK', 'DETECTION_ALERT') |

### Tabel: `Event Provider`
Tabel *lookup* (dimensi) untuk mendefinisikan *sumber* dari *event* (model mana yang melapor).

| Nama Kolom | Tipe Data | Kunci/Constraint | Deskripsi |
| :--- | :--- | :--- | :--- |
| `id` | `uuid` | PK | ID unik untuk penyedia *event* |
| `name` | `str` | | Nama model/sumber (cth: 'Model_Velocity_Transfer', 'Manual_Review') |

### Tabel: `Fraud Events`
Tabel **fakta** utama. Mencatat setiap *event* fraud (Prevention/Detection) yang terjadi.

| Nama Kolom | Tipe Data | Kunci/Constraint | Deskripsi |
| :--- | :--- | :--- | :--- |
| `id` | `uuid` | PK | ID unik untuk *event* yang terjadi |
| `fraud_event_id` | `uuid` | FK (-> `Entity Events.id`) | Menunjukkan *tipe* dari *event* ini (cth: 'PREVENTION_BLOCK') |
| `event_provider_id`| `uuid` | FK (-> `Event Provider.id`)| Menunjukkan *model/sumber* mana yang melaporkan *event* ini |
| `timestamp` | `uuid` | | *Catatan: Tipe data `uuid` (dari diagram). Biasanya ini `timestamp/datetime`.* |
| `fraud_score` | `int8` | | Skor risiko yang diberikan oleh model |

### Tabel: `Involved Entity`
Tabel **junction** (jembatan) yang menghubungkan antara `Fraud Events` dengan `Entity` yang terlibat.

| Nama Kolom | Tipe Data | Kunci/Constraint | Deskripsi |
| :--- | :--- | :--- | :--- |
| `id` | `uuid` | PK | ID unik untuk baris keterlibatan ini |
| `event_id` | `uuid` | FK (-> `Fraud Events.id`) | Menunjuk ke *event* yang terjadi |
| `entity_id` | `uuid` | FK (-> `Entity.id`) | Menunjuk ke *entitas* (nilai) yang terlibat |
| `fraud_role_id` | `uuid` | FK (-> `Fraud Role.id`) | Menjelaskan *peran* entitas ini dalam *event* tersebut |

---

## Ringkasan Relasi (Relationships)

* Satu `Fraud Event` dapat memiliki **banyak** `Involved Entity` (cth: 1 *event* melibatkan 1 `CIFNO` dan 1 `DEVICE_ID`).
* Satu `Entity` dapat terlibat dalam **banyak** `Involved Entity` (cth: 1 `DEVICE_ID` terlibat di 5 *event* fraud yang berbeda).
* Satu `Fraud Role` dapat digunakan oleh **banyak** `Involved Entity` (cth: peran 'SENDER' dipakai di ribuan *event*).
* Satu `Entity Type ID` dapat dimiliki oleh **banyak** `Entity` (cth: tipe 'DEVICE_ID' dimiliki oleh ribuan *device* di tabel `Entity`).
* Satu `Entity Event` (tipe) dapat terjadi di **banyak** `Fraud Events` (cth: tipe 'DETECTION_ALERT' terjadi ribuan kali).
* Satu `Event Provider` (model) dapat menghasilkan **banyak** `Fraud Events`.