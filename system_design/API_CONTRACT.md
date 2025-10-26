Tentu. Berdasarkan ERD yang *highly-normalized* tersebut, kuncinya adalah membuat **API Contract yang *denormalized***.

Klien (seperti *channel* atau *model detector*) tidak boleh tahu tentang kompleksitas `uuid` dan `FK` (Foreign Key) di *database* Anda. Tugas API adalah **menyembunyikan kompleksitas** itu dan menyediakan *interface* (antarmuka) JSON yang bersih.

Aegis akan memiliki 3 "wajah" API utama:

1.  **Prevention API (Sinkronis):** Untuk *Channel* (BRImo, dll) meminta keputusan `ALLOW`/`BLOCK`.
2.  **Ingestion API (Asinkronis):** Untuk *Model Detection Worker* melaporkan temuan *fraud* (seperti yang Anda usulkan via Kafka, atau bisa juga via HTTP).
3.  **Dashboard API (Internal):** Untuk `Aegis Web App` membaca data yang sudah rapi untuk ditampilkan ke Divisi Risiko.

Berikut adalah draf kontrak API-nya dalam format Markdown.

-----

# Kontrak API "Aegis" v1.0

## 1\. Prevention API (Synchronous)

Wajah API yang digunakan oleh *Application Channel* (BRImo, Web, EDC) untuk mendapatkan keputusan *real-time*.

### `POST /v1/decision/validate`

Memvalidasi sebuah tindakan/transaksi dan mengembalikan keputusan `ALLOW` / `BLOCK` / `REVIEW`.

**Request Body:**
Klien mengirimkan semua entitas yang relevan dalam format yang mudah dibaca. Aegis akan bertanggung jawab untuk mencari/membuat `uuid` di *database*.

```json
{
  "request_id": "CHAN-BRImo-123456789",
  "channel_name": "BRImo",
  "event_type_name": "FUND_TRANSFER_INTERBANK",
  "timestamp": "2025-10-29T10:00:00Z",
  "transaction_details": {
    "amount": 5000000,
    "currency": "IDR"1
  },
  "entities": [
    {
      "type_name": "CIFNO",
      "value": "123456789",
      "role_name": "SENDER"
    },
    {
      "type_name": "ACCOUNT_NUMBER",
      "value": "0011223344",
      "role_name": "SENDER_ACCOUNT"
    },
    {
      "type_name": "ACCOUNT_NUMBER",
      "value": "9988776655",
      "role_name": "BENEFICIARY_ACCOUNT"
    },
    {
      "type_name": "DEVICE_ID",
      "value": "ABC-DEF-123-XYZ",
      "role_name": "SENDER_DEVICE"
    },
    {
      "type_name": "IP_ADDRESS",
      "value": "103.45.1.12",
      "role_name": "SENDER_IP"
    }
  ]
}
```

**Success Response (200 OK):**
Aegis mengembalikan keputusan final setelah memanggil model *prevention* yang relevan.

```json
{
  "aegis_event_id": "uuid-atas-fraud-event-yang-baru-dibuat",
  "decision": "BLOCK",
  "reason": "High risk score from model 'Model_Prevention_Transfer_v1'",
  "fraud_score": 9.8,
  "event_provider_name": "Model_Prevention_Transfer_v1",
  "timestamp": "2025-10-29T10:00:01Z"
}
```

-----

## 2\. Ingestion API (Asynchronous)

Wajah API yang digunakan oleh *Model Detection Worker* untuk melaporkan temuan *fraud*. Ini bisa menjadi *endpoint* HTTP yang menerima pesan (sebagai alternatif dari *consumer* Kafka).

### `POST /v1/ingestion/report`

Menerima laporan *fraud* (temuan) dari *model detection*.

**Request Body:**
Mirip dengan Prevention, model mengirimkan laporan lengkap tentang *apa* yang ditemukannya dan *siapa* yang terlibat.

```json
{
  "event_provider_name": "Model_Detection_Velocity_v2",
  "event_type_name": "DETECTION_ALERT",
  "event_timestamp": "2025-10-29T09:55:00Z",
  "fraud_score": 8.2,
  "reason_message": "Suspicious transfer velocity detected (3x in 5 mins)",
  "involved_entities": [
    {
      "type_name": "CIFNO",
      "value": "987654321",
      "role_name": "SUSPECT"
    },
    {
      "type_name": "DEVICE_ID",
      "value": "XYZ-777-888-999",
      "role_name": "SUSPECT_DEVICE"
    }
  ],
  "raw_payload": {
    "original_log_data": "..."
  }
}
```

**Success Response (202 Accepted):**
Aegis mengonfirmasi bahwa laporan telah diterima dan dimasukkan ke dalam antrian (queue) untuk diproses (disimpan ke DB).

```json
{
  "ingestion_id": "uuid-tracker-penerimaan-laporan",
  "status": "QUEUED_FOR_PROCESSING"
}
```

-----

## 3\. Dashboard API (Internal)

Wajah API yang digunakan oleh `Aegis Web App` (Frontend) untuk mengambil data dan menampilkannya kepada Divisi Risiko. API ini **wajib** melakukan `JOIN` dan mengembalikan data yang sudah *denormalized*.

### `GET /v1/internal/events`

Mengambil daftar *event* fraud terbaru untuk ditampilkan di *feed* dashboard.

**Query Parameters:**

  * `?status=NEW`
  * `?provider_id=uuid-provider`
  * `?page=1&limit=20`
  * `?sort_by=timestamp&order=desc`

**Success Response (200 OK):**
Mengembalikan daftar *event* yang sudah *denormalized* sebagian (agregat) untuk tampilan tabel.

```json
{
  "pagination": {
    "total_items": 150,
    "total_pages": 8,
    "current_page": 1,
    "limit": 20
  },
  "events": [
    {
      "event_id": "uuid-event-1",
      "timestamp": "2025-10-29T09:55:00Z",
      "status": "NEW",
      "event_type": "DETECTION_ALERT",
      "provider_name": "Model_Detection_Velocity_v2",
      "fraud_score": 8.2,
      "key_entity": {
        "type": "CIFNO",
        "value": "987654321"
      }
    },
    {
      "event_id": "uuid-event-2",
      "timestamp": "2025-10-29T09:50:00Z",
      "status": "CLOSED",
      "event_type": "PREVENTION_BLOCK",
      "provider_name": "Model_Prevention_Transfer_v1",
      "fraud_score": 9.8,
      "key_entity": {
        "type": "CIFNO",
        "value": "123456789"
      }
    }
  ]
}
```

### `GET /v1/internal/events/{eventId}`

Mengambil detail lengkap dari satu *event fraud* untuk ditampilkan di halaman detail.

**Success Response (200 OK):**
Mengembalikan data yang sudah *fully denormalized* (lengkap) hasil `JOIN` dari semua tabel.

```json
{
  "event_id": "uuid-event-1",
  "timestamp": "2025-10-29T09:55:00Z",
  "status": "NEW",
  "event_details": {
    "type_name": "DETECTION_ALERT",
    "provider_name": "Model_Detection_Velocity_v2",
    "fraud_score": 8.2,
    "reason_message": "Suspicious transfer velocity detected (3x in 5 mins)"
  },
  "involved_entities": [
    {
      "entity_id": "uuid-entity-cif-987",
      "type_name": "CIFNO",
      "key": "987654321",
      "name": "Nasabah Terduga",
      "role_name": "SUSPECT"
    },
    {
      "entity_id": "uuid-entity-device-xyz",
      "type_name": "DEVICE_ID",
      "key": "XYZ-777-888-999",
      "name": "Device Samsung A50",
      "role_name": "SUSPECT_DEVICE"
    }
  ],
  "raw_payload": {
    "original_log_data": "..."
  }
}
```