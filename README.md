# RAG Parameter Exploration

## Informasi Eksperimen

- **Nama PDF:** `Minggu 8 - Containerization & Automation.pdf`
- **Jumlah halaman PDF:** 11 halaman
- **Isi / topik PDF secara singkat:** Materi kuliah pengantar Containerization & Automation yang membahas perbandingan Virtual Machine vs Docker, konsep dasar dan istilah penting Docker (Image, Container, Volume, Network), arsitektur Docker, fungsi Docker, serta kelebihan dan kekurangan Docker.

# Pertanyaan Pengujian

## Pertanyaan 1

Apa itu docker?

## Pertanyaan 2

Kenapa docker direkomendasikan?

# Baseline Configuration

```text
Temperature: 0.2
TOP_K: 4
Chunk Size: 100
Chunk Overlap: 20
Embedding Model: sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2
LLM Model: openai/gpt-oss-120b
```

# Experiment 1 - Temperature

Gunakan pertanyaan yang sama pada seluruh percobaan.

## Temperature = 0.0

### Actual Output

**Pertanyaan 1**

###### _Apa itu docker?_

Docker adalah platform containerization yang mengemas sebuah aplikasi beserta semua dependensinya ke dalam Docker container sehingga aplikasi dapat dijalankan secara konsisten di berbagai environment tanpa masalah kompatibilitas. (Sumber: Minggu 8 – Containerization & Automation.pdf, halaman 6)

**Pertanyaan 2**

###### _Kenapa docker direkomendasikan?_

Docker direkomendasikan karena:

- **Portabilitas** – Container Docker berisi semua dependensi aplikasi sehingga dapat dijalankan di perangkat apa pun tanpa perlu konfigurasi tambahan.
- **Automasi** – Dengan cron job dan container Docker, proses dapat diotomatisasi dengan mudah.
- **Menghindari masalah kompatibilitas** – Karena semua konfigurasi dan dependensi sudah terpaket dalam image, aplikasi tidak terpengaruh perbedaan sistem operasi.
- **Setup cepat** – Contohnya, menyiapkan server MySQL dapat dilakukan hanya dengan satu perintah CLI, menghemat waktu dibanding instalasi manual.

(Sumber: _Minggu 8 - Containerization & Automation.pdf_, halaman 10, 6, 9)

### Observation

Jawaban yang di hasilin rapi, to the point, konsisten. Bahkan saat di pertanyaan model langsung merangkum dengan membuat bullet list yang mudah dibaca.

## Temperature = 0.2

### Actual Output

**Pertanyaan 1**

###### _Apa itu docker?_

Docker adalah platform containerization yang mengemas sebuah aplikasi beserta semua dependensinya ke dalam Docker container—sebuah paket software yang berisi semua konfigurasi dan instruksi yang diperlukan untuk menjalankan, memulai, atau menghentikan aplikasi secara konsisten di berbagai sistem. (Sumber: Minggu 8 - Containerization & Automation.pdf, halaman 6)

**Pertanyaan 2**

###### _Kenapa docker direkomendasikan?_

Docker direkomendasikan karena memberikan portabilitas—container berisi semua dependensi sehingga aplikasi dapat dijalankan di perangkat apa pun tanpa konfigurasi tambahan—dan otomasi yang memudahkan penjadwalan serta eksekusi tugas melalui cron job. Selain itu, Docker menghilangkan masalah kompatibilitas antar sistem dan memungkinkan setup cepat (misalnya instalasi MySQL hanya dengan satu perintah CLI).
Source: “Kelebihan dan Kekurangan Docker”, Minggu 8 – Containerization & Automation.pdf, p. 10; “Konsep Dasar Docker”, p. 6.

### Observation

Isi responnya masih sama persis dengan pengetesan dengan temperatur **0.0** yang agak beda terletak pada penyajian kalimatnya yang berubah dari _bullet list_ menjadi paragraf yang lebih mengalir

## Temperature = 0.8

### Actual Output

**Pertanyaan 1**

###### _Apa itu docker?_

Docker adalah platform containerization yang mengemas sebuah aplikasi beserta semua dependensi, konfigurasi, dan instruksi yang diperlukan ke dalam **Docker container**. Dengan cara ini aplikasi dapat dijalankan secara konsisten di berbagai sistem tanpa masalah kompatibilitas, karena semua yang dibutuhkan sudah termasuk dalam container (dikelola melalui _image Docker_)【Minggu 8 - Containerization & Automation.pdf | Page 6】.

**Pertanyaan 2**

###### _Kenapa docker direkomendasikan?_

Docker direkomendasikan karena memberikan **portabilitas**—container berisi semua dependensi sehingga aplikasi dapat dijalankan di perangkat apa pun tanpa konfigurasi tambahan—dan **automasi** yang memudahkan penjadwalan tugas via cron atau CLI. Selain itu, Docker menghilangkan masalah kompatibilitas antar sistem dan memungkinkan **setup cepat** (misalnya instalasi MySQL hanya dengan satu perintah)【Source: Minggu 8 - Containerization & Automation.pdf | Page: 10】【Source: Minggu 8 - Containerization & Automation.pdf | Page: 6】.

### Observation

format respon menjadi lebih ekspresif atau bervariasi. terlihat pada teks yang di hasilkan ada banyak penekanan _bold_, _italic_, serta gaya penulisan sitasi yang berbeda. Informasi faktualnya tetap benar karena tetap dibatasi oleh system prompt RAG.

## Kesimpulan Experiment Temperature

- **Apa perubahan yang paling terlihat?**
  Perubahan paling terasa ada pada gaya penulisan, struktur kalimat, dan cara penulisan sitasi, sedangkan fakta intinya tetap sama.
- **Menurut kalian nilai mana yang paling cocok untuk aplikasi RAG ini?**
  Menurut saya pribadi, menggunakan Temperature di **0.2** atau **0.0** sudah cocok
- **Kenapa?**
  Karena aplikasi RAG untuk materi kuliah membutuhkan jawaban yang konsisten, faktual, dan tidak berubah-ubah terlalu jauh setiap kali ditanya, namun 0.2 tetap terasa natural dibaca.

# Experiment 2 - TOP_K

## TOP_K = 1

### Actual Output

**Pertanyaan 1**

###### _Apa itu docker?_

Docker adalah platform containerization yang mengemas sebuah aplikasi beserta semua dependensinya ke dalam **Docker container**. Setiap container berisi konfigurasi dan instruksi yang dijalankan melalui sebuah **image Docker**, sehingga pengguna tidak lagi menghadapi masalah kompatibilitas saat menjalankan aplikasi di berbagai sistem [Source: Minggu 8 - Containerization & Automation.pdf, hal 6].

**Pertanyaan 2**

###### _Kenapa docker direkomendasikan?_

Docker direkomendasikan karena memberikan **portabilitas**—container berisi semua yang dibutuhkan aplikasi sehingga dapat dijalankan di perangkat mana pun tanpa konfigurasi tambahan—dan **otomasi**—dengan cron job dan container Docker, pekerjaan dapat diotomatisasi dengan mudah【Minggu 8 - Containerization & Automation.pdf, hal 10】.

### Sources / Similarity Score

- **Pertanyaan 1:**
  - `Minggu 8 - Containerization & Automation.pdf` (Page 6) — `0.6457`
- **Pertanyaan 2:**
  - `Minggu 8 - Containerization & Automation.pdf` (Page 10) — `0.5910`

### Observation

Untuk Pertanyaan 1, jawabannya terpusat di 1 bagian Halaman 6, `TOP_K = 1` sudah cukup menjawab.

Namun untuk Pertanyaan 2, jawabannya jadi kurang lengkap. Di jawaban hanya menyebut _portabilitas_ dan _otomasi_ dari Halaman 10, sedangkan alasan _setup cepat_ di Halaman 9 dan _kompatibilitas_ di Halaman 6 terlewat.

## TOP_K = 4

### Actual Output

**Pertanyaan 1**

###### _Apa itu docker?_

Docker adalah sebuah paket software yang berisi semua dependensi, konfigurasi, dan instruksi yang diperlukan untuk menjalankan suatu aplikasi dalam sebuah container. Dengan Docker, aplikasi dapat dijalankan secara konsisten di berbagai environment tanpa masalah kompatibilitas【Minggu 8 - Containerization & Automation.pdf | Page 6】.

**Pertanyaan 2**

###### _Kenapa docker direkomendasikan?_

Docker direkomendasikan karena:

- **Portabilitas** – Container Docker membawa semua dependensi aplikasi, sehingga aplikasi dapat dijalankan di perangkat mana pun tanpa perlu konfigurasi tambahan【Minggu 8 - Containerization & Automation.pdf | Page: 10】.
- **Automasi** – Dengan cron job dan container Docker, proses dapat diotomatisasi dengan mudah【Minggu 8 - Containerization & Automation.pdf | Page: 10】.
- **Menghindari masalah kompatibilitas** – Karena semua konfigurasi dan dependensi sudah terbungkus dalam image, pengguna tidak lagi menghadapi isu kompatibilitas antar sistem【Minggu 8 - Containerization & Automation.pdf | Page: 6】.
- **Setup cepat** – Contohnya, penyetelan server MySQL dapat dilakukan hanya dengan satu perintah CLI, menghemat waktu dibandingkan instalasi manual【Minggu 8 - Containerization & Automation.pdf | Page: 9】.

### Sources / Similarity Score

- **Pertanyaan 1:**
  - Page 6 — `0.6457` _(2 chunk dari hal. 6: `0.6457` dan `0.4865`)_
  - Page 8 — `0.6192`
  - Page 10 — `0.5758`
- **Pertanyaan 2:**
  - Page 10 — `0.5910`
  - Page 6 — `0.5329`
  - Page 9 — `0.5148`
  - Page 8 — `0.5014`

### Observation

Yang paling terlihat di sini ada di jawaban Pertanyaan 2 yang jauh lebih lengkap dibanding `TOP_K = 1`. Terlihat kalau LLM mendapat gabungan konteks dari Halaman 10, 6, dan 9 sekaligus, sehingga keempat alasan utama Docker terangkum utuh.

## TOP_K = 8

### Actual Output

**Pertanyaan 1**

###### _Apa itu docker?_

Docker adalah platform yang menyediakan **container**—paket perangkat lunak yang berisi semua dependensi, konfigurasi, dan instruksi (melalui _image Docker_) yang diperlukan untuk menjalankan suatu aplikasi secara terisolasi. Dengan container ini, aplikasi dapat dijalankan dengan cara yang sama di berbagai lingkungan tanpa masalah kompatibilitas【Source: Minggu 8 - Containerization & Automation.pdf | Page: 6】.

**Pertanyaan 2**

###### _Kenapa docker direkomendasikan?_

Docker direkomendasikan karena memberikan **portabilitas**—container berisi semua dependensi sehingga aplikasi dapat dijalankan di perangkat apa pun tanpa masalah kompatibilitas ([Minggu 8, p. 6‑10]). Selain itu Docker memudahkan **otomasi** (misalnya lewat cron job) dan memungkinkan **setup cepat** seperti instalasi MySQL hanya dengan satu perintah CLI ([Minggu 8, p. 9]). Keuntungan‑keuntungan ini menjadikannya pilihan yang praktis untuk pengembangan dan deployment aplikasi.

### Sources / Similarity Score

- **Pertanyaan 1:**
  - Page 6 — `0.6457`
  - Page 8 — `0.6192`
  - Page 10 — `0.5758`
  - Page 7 — `0.4559`
- **Pertanyaan 2:**
  - Page 10 — `0.5910`
  - Page 6 — `0.5329`
  - Page 9 — `0.5148`
  - Page 8 — `0.5014`
  - Page 3 — `0.3964`

### Observation

Menambah `TOP_K = 8` tidak menambah informasi baru, malah ikut menarik halaman yang kurang relevan seperti Halaman 3 dan terlihat kalau skor nya rendah di `0.3964`. Konteks prompt jadi lebih panjang tapi kualitas jawaban ga lebih baik dari `TOP_K = 4`.

## Kesimpulan Experiment TOP_K

- **Apakah TOP_K yang lebih besar selalu menghasilkan jawaban yang lebih baik?**
  Setelah dites ternyata **Tidak**. Saat `TOP_K` terlalu besar seperti contohnya tadi di `8`, chunk dengan skor kemiripan rendah ikut masuk ke prompt tanpa menambah informasi penting dan malah memboroskan token.
- **Menurut kalian TOP_K mana yang paling cocok untuk PDF yang digunakan?**
  Menurut saya berdasarkan pengetesan, `TOP_K = 4` sudah cukup.
- **Kenapa?**
  Karena pada PDF slide 11 halaman ini, informasi satu topik tersebar di 2–3 halaman terkait, yaitu di halaman 6, 9, dan 10. `TOP_K = 4` mampu menangkap seluruh halaman relevan tersebut tanpa menarik slide yang tidak perlu.

# Experiment 3 - Chunk Size

Gunakan `CHUNK_OVERLAP = 20` untuk seluruh percobaan.

## Chunk Size = 50

### Chunks Stored

`47`

### Actual Output

**Pertanyaan 1**

###### _Apa itu docker?_

Docker adalah platform containerization yang memungkinkan aplikasi dan semua dependensinya dibungkus dalam satu paket — Docker container. Container tersebut berisi semua yang diperlukan agar aplikasi dapat dijalankan di mana saja. Docker terdiri atas dua komponen utama: **Client Docker** (yang digunakan lewat CLI untuk membuat, mengelola, dan menjalankan container) dan **Server Docker** atau daemon Docker yang mengeksekusi perintah tersebut【Source: Minggu 8 - Containerization & Automation.pdf | Page: 6】.

**Pertanyaan 2**

###### _Kenapa docker direkomendasikan?_

Docker direkomendasikan karena memberikan **portabilitas**—aplikasi yang dibangun atau di‑install dalam container dijamin dapat berjalan di perangkat mana pun [Source: Minggu 8 - Containerization & Automation.pdf | Page 10]. Selain itu, Docker memudahkan **mencoba software baru** tanpa harus melakukan instalasi manual, sehingga proses pengujian menjadi cepat dan aman [Source: Minggu 8 - Containerization & Automation.pdf | Page 9]. Dengan mengemas semua dependensi dalam satu paket container, Docker memastikan konsistensi lingkungan kerja di berbagai sistem.

### Sources / Similarity Score

- **Pertanyaan 1:**
  - Page 8 — `0.6151`
  - Page 6 — `0.5825`
  - Page 10 — `0.5564`
- **Pertanyaan 2:**
  - Page 10 — `0.5984`
  - Page 9 — `0.5210`
  - Page 6 — `0.5164`
  - Page 8 — `0.5106`

### Observation

Jumlah chunk melonjak hampir dua kali lipat di `47` chunk. Karena potongan teks terlalu pendek, konteks tiap halaman jadi kepecah.

Pada Pertanyaan 1, skor Halaman 8 `0.6151` malah mengalahkan Halaman 6 `0.5825` sehingga definisi Docker bercampur dengan penjelasan Client-Server yang seharusnya tidak perlu di jelaskan, dan pada Pertanyaan 2 poin _Automasi (cron job)_ di Halaman 10 terpotong ke chunk lain sehingga hilang dari jawaban.

## Chunk Size = 100

### Chunks Stored

`26`

### Actual Output

**Pertanyaan 1**

###### _Apa itu docker?_

Docker adalah sebuah paket software yang berisi semua dependensi, konfigurasi, dan instruksi yang diperlukan untuk menjalankan suatu aplikasi dalam sebuah container. Dengan Docker, aplikasi dapat dijalankan secara konsisten di berbagai lingkungan tanpa masalah kompatibilitas [Source: Minggu 8 - Containerization & Automation.pdf | Page: 6].

**Pertanyaan 2**

###### _Kenapa docker direkomendasikan?_

Docker direkomendasikan karena:

- **Portabilitas** – Container Docker berisi semua dependensi aplikasi sehingga dapat dijalankan di perangkat apa pun tanpa konfigurasi tambahan.
- **Automasi** – Dengan cron job dan Docker, proses dapat diotomatisasi dengan mudah.
- **Menghindari masalah kompatibilitas** – Karena semua konfigurasi dan dependensi sudah dibungkus dalam image, aplikasi tidak terpengaruh perbedaan sistem operasi.
- **Setup cepat** – Contohnya, server MySQL dapat dipasang hanya dengan satu perintah CLI, menghemat waktu persiapan.

(Sumber: _Minggu 8 - Containerization & Automation.pdf_, halaman 10, 6, 9)

### Sources / Similarity Score

- **Pertanyaan 1:**
  - Page 6 — `0.6457`
  - Page 8 — `0.6192`
  - Page 10 — `0.5758`
- **Pertanyaan 2:**
  - Page 10 — `0.5910`
  - Page 6 — `0.5329`
  - Page 9 — `0.5148`
  - Page 8 — `0.5014`

### Observation

Jumlah chunk lebih pas di `26` chunk. Satu paragraf di slide tidak terpotong terlalu pendek, skor kemiripan Halaman 6 pada Pertanyaan 1 paling tinggi di `0.6457`, dan keempat poin rekomendasi pada Pertanyaan 2 terjawab jelas.

## Chunk Size = 120

### Chunks Stored

`22`

### Actual Output

**Pertanyaan 1**

###### _Apa itu docker?_

Docker adalah sebuah platform yang menyediakan **container**—paket software yang berisi semua dependensi, konfigurasi, dan instruksi yang diperlukan untuk menjalankan suatu aplikasi secara konsisten di berbagai lingkungan. Dengan Docker, aplikasi dapat dijalankan dengan cara yang sama di sistem mana pun, menghindari masalah kompatibilitas. _(Sumber: Minggu 8 - Containerization & Automation.pdf, hal 6)_

**Pertanyaan 2**

###### _Kenapa docker direkomendasikan?_

Docker direkomendasikan karena memberikan **portabilitas**—container berisi semua dependensi sehingga aplikasi dapat dijalankan di perangkat apa pun tanpa konfigurasi tambahan, serta **otomasi**—dengan cron job dan perintah CLI satu baris, proses seperti setup server (misalnya MySQL) dapat dilakukan dengan cepat. Selain itu, Docker menghilangkan masalah kompatibilitas antar lingkungan karena aplikasi berjalan dengan cara yang sama di semua sistem.
**Sumber:** Minggu 8 – Containerization & Automation.pdf, halaman 10 (kelebihan Docker) dan halaman 6 (konsep dasar Docker).

### Sources / Similarity Score

- **Pertanyaan 1:**
  - Page 6 — `0.6144`
  - Page 8 — `0.5929`
  - Page 10 — `0.5758`
- **Pertanyaan 2:**
  - Page 10 — `0.5910`
  - Page 6 — `0.5168`
  - Page 9 — `0.5148`

### Observation

Jumlah chunk turun lagi jadi `22` chunk. Kualitas jawabannya masih bagus dan lengkap, tapi skor kemiripan tertingginya sedikit turun ke `0.6144` dibanding ukuran 100 tadi yang dapat `0.6457`. Ini karena satu chunk mulai ikut menggabungkan kalimat sejarah Docker yang kurang nyambung sama definisinya.

## Kesimpulan Experiment Chunk Size

- **Apa hubungan Chunk Size dengan jumlah chunk yang tersimpan?**
  Berbanding terbalik. Makin kecil `Chunk Size`, makin banyak jumlah `chunks_stored` yang tersimpan di Qdrant. Dari tes tadi kelihatan jelas: ukuran `50` menghasilkan `47` chunk, ukuran `100` menghasilkan `26` chunk, dan ukuran `120` turun jadi `22` chunk.
- **Apakah chunk yang lebih kecil selalu menghasilkan retrieval yang lebih baik?**
  Ternyata **Tidak**. Pas dicoba di `Chunk Size = 50`, teks penjelasan di satu slide kepotong terlalu pendek sampai urutan skor halamannya geser dan ada poin jawaban yang hilang.
- **Menurut kalian Chunk Size mana yang paling cocok?**
  Menurut saya `Chunk Size = 100` paling pas.
- **Kenapa?**
  Karena skor kemiripannya paling tinggi di `0.6457`, isi penjelasan per slide tetap utuh, dan ukurannya masih aman di bawah batas maksimal `128` token dari model embedding yang dipakai.

# Experiment 4 - Chunk Overlap

Gunakan `CHUNK_SIZE = 100` untuk seluruh percobaan.

## Chunk Overlap = 0

### Chunks Stored

`25`

### Actual Output

**Pertanyaan 1**

###### _Apa itu docker?_

Docker adalah platform containerization yang mengemas sebuah aplikasi beserta semua dependensinya ke dalam **Docker container**. Container ini berisi semua konfigurasi dan instruksi yang diperlukan untuk menjalankan (atau menghentikan) aplikasi, sehingga aplikasi dapat berjalan secara konsisten di berbagai sistem tanpa masalah kompatibilitas【Minggu 8 - Containerization & Automation.pdf | Page 6】.

**Pertanyaan 2**

###### _Kenapa docker direkomendasikan?_

Docker direkomendasikan karena:

- **Portabilitas** – Container Docker berisi semua dependensi aplikasi, sehingga aplikasi dapat dijalankan di perangkat apa pun tanpa perlu konfigurasi tambahan. [Source: Minggu 8 - Containerization & Automation.pdf, hal 10]
- **Automasi** – Dengan cron job dan container Docker, proses dapat diotomatisasi dengan mudah. [Source: Minggu 8 - Containerization & Automation.pdf, hal 10]
- **Menghindari masalah kompatibilitas** – Karena semua konfigurasi dan dependensi sudah terpaket dalam image, pengguna tidak lagi menghadapi isu kompatibilitas antar sistem. [Source: Minggu 8 - Containerization & Automation.pdf, hal 6]
- **Setup cepat** – Contohnya, penyetelan server MySQL dapat dilakukan hanya dengan satu perintah CLI, menghemat waktu dibanding instalasi manual. [Source: Minggu 8 - Containerization & Automation.pdf, hal 9]

Dengan kelebihan‑kelebihan tersebut, Docker menjadi pilihan yang efisien untuk mengembangkan, mendistribusikan, dan menjalankan aplikasi.

### Sources / Similarity Score

- **Pertanyaan 1:**
  - Page 6 — `0.6457`
  - Page 8 — `0.6192`
  - Page 10 — `0.5758`
- **Pertanyaan 2:**
  - Page 10 — `0.5910`
  - Page 6 — `0.5329`
  - Page 9 — `0.5148`
  - Page 8 — `0.5014`

### Observation

Tanpa overlap sama sekali di `0`, jumlah chunk yang tersimpan paling sedikit yaitu `25` chunk. Kebetulan karena isi PDF ini bentuknya slide singkat per halaman, bagian intinya masih aman di awal halaman jadi jawabannya tetap bener, tapi tetap rawan memutus kalimat kalau ketemu halaman yang teksnya panjang.

## Chunk Overlap = 20

### Chunks Stored

`26`

### Actual Output

**Pertanyaan 1**

###### _Apa itu docker?_

Docker adalah sebuah platform yang mengemas aplikasi beserta semua dependensinya ke dalam **container**. Setiap Docker container berisi semua konfigurasi, pustaka, dan instruksi (melalui _image Docker_) yang diperlukan agar aplikasi dapat dijalankan secara konsisten di berbagai sistem tanpa masalah kompatibilitas【Minggu 8 - Containerization & Automation.pdf | Page 6】.

**Pertanyaan 2**

###### _Kenapa docker direkomendasikan?_

Docker direkomendasikan karena:

- **Portabilitas** – Container Docker membawa semua dependensi aplikasi, sehingga aplikasi dapat dijalankan di perangkat apa pun tanpa perlu konfigurasi tambahan. [Source: Minggu 8 – Containerization & Automation.pdf, hal 10]
- **Automasi** – Dengan Docker (dipadukan dengan cron job) proses otomatisasi menjadi mudah. [Source: Minggu 8 – Containerization & Automation.pdf, hal 10]
- **Menghindari masalah kompatibilitas** – Karena semua konfigurasi dan dependensi sudah dibundel dalam image, pengguna tidak lagi menghadapi konflik versi atau perbedaan sistem operasi. [Source: Minggu 8 – Containerization & Automation.pdf, hal 6]
- **Setup cepat** – Contohnya, menyiapkan server MySQL dapat dilakukan hanya dengan satu perintah CLI, menghemat waktu dibanding instalasi manual. [Source: Minggu 8 – Containerization & Automation.pdf, hal 9]

Dengan kelebihan‑kelebihan tersebut, Docker menjadi pilihan yang efisien untuk pengembangan, deployment, dan pengelolaan aplikasi.

### Sources / Similarity Score

- **Pertanyaan 1:**
  - Page 6 — `0.6457`
  - Page 8 — `0.6192`
  - Page 10 — `0.5758`
- **Pertanyaan 2:**
  - Page 10 — `0.5910`
  - Page 6 — `0.5329`
  - Page 9 — `0.5148`
  - Page 8 — `0.5014`

### Observation

Jumlah chunk naik sedikit jadi `26` chunk. Sambungan kalimat antar potongan teks di halaman yang agak panjang jadi lebih aman tanpa bikin banyak teks berulang.

## Chunk Overlap = 40

### Chunks Stored

`26`

### Actual Output

**Pertanyaan 1**

###### _Apa itu docker?_

Docker adalah sebuah platform yang mengemas aplikasi beserta semua dependensinya ke dalam **container**. Setiap Docker container berisi semua konfigurasi, pustaka, dan instruksi (melalui _image Docker_) yang diperlukan agar aplikasi dapat dijalankan secara konsisten di berbagai sistem tanpa masalah kompatibilitas【Minggu 8 - Containerization & Automation.pdf | Page 6】.

**Pertanyaan 2**

###### _Kenapa docker direkomendasikan?_

Docker direkomendasikan karena memberikan **portabilitas**—container berisi semua dependensi sehingga aplikasi dapat dijalankan di perangkat apa pun tanpa konfigurasi tambahan—dan **otomasi** yang memudahkan penjadwalan serta pengelolaan tugas melalui cron job atau CLI. Selain itu, Docker menghilangkan masalah kompatibilitas antar sistem dan memungkinkan **setup cepat** (misalnya instalasi MySQL hanya dengan satu perintah)【Source: Minggu 8 - Containerization & Automation.pdf | Page: 10】.

### Sources / Similarity Score

- **Pertanyaan 1:**
  - Page 6 — `0.6457`
  - Page 8 — `0.6192`
  - Page 10 — `0.5758`
- **Pertanyaan 2:**
  - Page 10 — `0.5910`
  - Page 6 — `0.5329`
  - Page 9 — `0.5148`
  - Page 8 — `0.5014`

### Observation

Waktu overlap dinaikkan dari `20` ke `40`, ternyata jumlah chunk tetap sama di `26` dan skor kemiripannya juga tidak berubah. Soalnya teks PDF ini sudah dipisah per halaman slide yang pendek-pendek, jadi overlap besar cuma bikin teks yang diulang antar chunk makin banyak aja.

## Kesimpulan Experiment Chunk Overlap

- **Apa pengaruh Chunk Overlap yang kalian lihat?**
  Pas overlap dinaikkan dari `0` ke `20`, jumlah chunk nambah sedikit dari `25` ke `26` karena ujung kalimat di chunk sebelumnya dibawa lagi ke chunk berikutnya. Tapi untuk PDF model slide singkat seperti ini, efeknya memang tidak sebesar `Chunk Size` atau `TOP_K`.
- **Apakah overlap yang lebih besar selalu menghasilkan jawaban yang lebih baik?**
  **Tidak selalu**. Di angka `40`, hasil jawaban dan skornya sama saja dengan `20`, malah cuma nambah teks yang diulang-ulang antar chunk.
- **Menurut kalian nilai mana yang paling cocok?**
  Menurut saya `Chunk Overlap = 20` sudah paling pas buat jaga sambungan kalimat tanpa bikin banyak duplikasi teks.

# Final Configuration

```text
Temperature: 0.2
TOP_K: 4
Chunk Size: 100
Chunk Overlap: 20
```

# Final Questions

### 1. Parameter mana yang paling terasa memengaruhi hasil aplikasi kalian?

Yang paling kerasa itu `TOP_K` dan `Chunk Size`. Waktu `TOP_K` diset ke `1` atau `Chunk Size` dikecilkan ke `50`, beberapa poin jawaban tentang alasan memilih Docker langsung hilang karena potongannya kependekan atau halaman lainnya tidak ikut keambil.

### 2. Apakah Temperature memengaruhi Retrieval atau Generation? Jelaskan

Hanya memengaruhi **Generation**. `Temperature` cuma mengatur gaya bahasa LLM waktu merangkai jawaban, sedangkan hasil pencarian chunk dan skor di Qdrant tidak berubah sama sekali.

### 3. Apakah TOP_K yang lebih besar selalu menghasilkan jawaban yang lebih baik?

Tidak. Contohnya pas dites di `TOP_K = 8`, halaman yang kurang nyambung seperti Halaman 3 dengan skor rendah `0.3964` malah ikut ketarik masuk ke prompt. Jadinya cuma bikin boros token tanpa bikin jawabannya lebih bagus.

### 4. Apa yang terjadi ketika Chunk Size dibuat lebih kecil?

Jumlah chunk langsung naik banyak sampai `47` chunk di ukuran `50`. Penjelasan di satu slide jadi kepecah kecil-kecil, akibatnya urutan skor halaman bisa meleset dan informasi yang didapat LLM jadi sepotong-sepotong.

### 5. Setelah melakukan eksperimen, apa fungsi Chunk Overlap menurut pemahaman kalian?

Fungsinya buat jaga sambungan kalimat di batas potongan chunk, supaya kalau ada kalimat penting yang pas kepotong di akhir chunk pertama, konteksnya tetap kebawa di awal chunk berikutnya.

### 6. Kenapa perubahan Chunk Size dan Chunk Overlap membutuhkan ingestion ulang?

Karena dua parameter ini dipakai waktu proses awal memotong teks PDF dan menyimpannya jadi vektor ke Qdrant. Kalau folder `qdrant_data/` tidak dihapus dan tidak di-ingest ulang, aplikasi bakal tetap membaca potongan chunk lama.

### 7. Kenapa perubahan Temperature tidak membutuhkan ingestion ulang?

Karena `Temperature` baru kepakai belakangan waktu kirim prompt ke LLM setelah pencarian di Qdrant beres. Jadi isi data vektor di Qdrant tidak ada yang berubah.

### 8. Menurut kalian, apakah ada satu konfigurasi RAG yang akan selalu paling bagus untuk semua jenis dokumen?

Menurut saya tidak ada. PDF materi slide pendek seperti yang saya pakai cocok di `Chunk Size = 100` dan `TOP_K = 4`, tapi kalau dokumennya berupa buku tebal, artikel panjang, atau tanya-jawab singkat pasti butuh settingan yang beda lagi.

# Personal Reflection

### Bagian eksperimen mana yang hasilnya paling berbeda dari dugaan kalian?

Di bagian **`TOP_K = 8`** dan **`Chunk Overlap = 40`**. Awalnya saya kira makin besar angkanya bakal makin lengkap dan bagus hasilnya, ternyata `TOP_K = 8` malah narik halaman awal slide yang ga relevan, terus overlap `40` juga tidak bikin skor pencariannya naik sama sekali.

### Parameter mana yang awalnya kalian anggap tidak terlalu penting tetapi ternyata berpengaruh?

`Chunk Size`. Awalnya kelihatan cuma kayak batas panjang teks biasa, tapi pas dikecilkan ke `50` ternyata jumlah chunk naik hampir dua kali lipat jadi `47` dan bikin poin _Automasi_ di Pertanyaan 2 hilang dari jawaban.

### Setelah mengerjakan tugas ini, bagaimana kalian menjelaskan hubungan antara Retrieval dan Generation pada RAG?

Simpelnya, **Retrieval** itu bagian yang nyari bahan bacaan yang tepat dari PDF lewat `Chunk Size`, `Chunk Overlap`, dan `TOP_K`, sedangkan **Generation** itu bagian LLM yang merangkum bahan tadi jadi jawaban lewat `Temperature`. Sebagus apa pun model LLM-nya, kalau tahap Retrieval salah ambil potongan halaman, jawabannya tetap bakal kurang pas.

### Jika aplikasi ini dikembangkan lebih lanjut, parameter atau bagian apa lagi yang ingin kalian coba?

Saya ingin coba nambahin batas skor minimal atau `score_threshold` di Qdrant supaya halaman yang skornya kerendahan seperti di bawah `0.45` otomatis dibuang dan tidak ikut dikirim ke LLM. Selain itu menarik juga coba model embedding yang batas tokennya lebih besar dari 128 token.

# AI Usage

### AI tools yang digunakan

Antigravity AI Assistant.

### AI digunakan untuk membantu bagian apa?

Membantu menjelaskan alur tugas RAG, menyiapkan kerangka template laporan di `README.md`, membantu menjalankan pengujian parameter lanjutan beserta reset database Qdrant, serta merapikan format penulisan di `README.md`.

### Bagian eksperimen mana yang kalian lakukan dan evaluasi sendiri?

Memilih file PDF materi kuliah `Minggu 8 - Containerization & Automation.pdf`, menentukan dua pertanyaan pengujian, mencoba langsung perubahan parameter `Temperature` lewat tampilan web aplikasi, serta mengecek dan menulis ulang observasi maupun kesimpulan sesuai pemahaman sendiri.
