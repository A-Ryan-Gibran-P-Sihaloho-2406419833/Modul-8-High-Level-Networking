# Reflection

**1. What are the key differences between unary, server streaming, and bi-directional streaming RPC methods, and in what scenarios would each be most suitable?**
* **Unary:** Klien mengirim satu *request* dan server membalas dengan satu *response*. Paling cocok untuk operasi standar dan sederhana seperti *submit* form pembayaran, *login*, atau mengambil satu detail pengguna.
* **Server Streaming:** Klien mengirim satu *request*, lalu server merespons dengan aliran data (banyak pesan) secara bertahap. Sangat cocok untuk memuat daftar data yang panjang (seperti riwayat transaksi) atau mengunduh file besar, sehingga klien bisa mulai memproses data tanpa harus menunggu seluruh data siap.
* **Bi-directional Streaming:** Klien dan server saling mengirim pesan secara bersamaan dan terus-menerus tanpa harus menunggu satu sama lain. Paling cocok untuk aplikasi interaktif *real-time*, seperti fitur chat* otomatis atau *game multiplayer*.

**2. What are the potential security considerations involved in implementing a gRPC servicse in Rust, particularly regarding authentication, authorization, and data encryption?**
* **Enkripsi Data:** Karena gRPC menggunakan HTTP/2, penting untuk mengaktifkan TLS (Transport Layer Security) agar data yang dikirim antara klien dan server dienkripsi dan tidak bisa disadap.
* **Autentikasi:** Kita perlu memastikan identitas pemanggil layanan, biasanya dengan menyisipkan *token* (seperti JWT) ke dalam *metadata* gRPC setiap kali klien mengirim *request*.
* **Otorisasi:** Setelah tahu sipa penggunanya, serverharus mengecek apakah pengguna tersebut berhak melakukan aksi tersebut (misalnya, memastikan pengguna hanya bisa melihat data transaksinya senddiri, bukan milik orang lain).

**3. What are the potential challenges or issues that may arise when handling bidirectional streaming in Rust gRPC, especially in scenarios like chat applications?**
* **Koneksi Terputus:** Menangani klien yang tiba-tiba *disconnect* karena sinyal buruk. Server harrus bisa mendeteksi ini dan menutup *stream* agar tidak meninggalkan koneksi "hantu" yang memakan memori.
* **Concurrency & Sinkronisasi:** Karena data masuk dan keluar diproses secara bersamaan (asinkron), penulisan kodenya lebih rumit. Kita harus mengelola *channel* komunikasi (seperti `mpsc` di Tokio) dengan hati-hati agar tidak terjadi tabrakan memori (race conndition).

**4. What are the advantages and disadvantages of using tokio_stream::wrappers::ReceiverStream for streaming responses in Rust gRPC services?**
* **Kelebihan:** Sangat praktis. Fitur ini bertindak sebagai jembatan yang dengan mudah mengubah *channel* penerima pesan dari Tokio (`mpsc::Receiver`) menjadi bentuk aliran data (*stream*) yang dikenali dan dibutuhkan oleh *framework* Tonic.
* **Kekurangan:** Jika sisi server menghasilkan data terlalu cept sementara klien lambat menerimanya, antrean pesan di *channel bisa menumpuk. Jika batas antrean (buffer*) tidak diatur dengan baik, memori server bisa penuh (*backpressure issue*).

**5. In what ways could the Rust gRPC code be structured to facilitate code reuse and modularity, promoting maintainability and extensibility over time?**
* **Pisahkan File `.proto`:** Kelompokkan definisi layanan gRPC ke dalam file `.proto` yang terpisah berdasarkan fungsinya (misal: satu file khusus untuk `payment`, satu untuk `chat`), bukan digabung semuanya di `services.proto`.
* **Pemisahan Modul di Rust:** Jangan menaruh seluruh implementasi fungsi di dalam `grpc_server.rs`. Buat struktur direktori *module* (seperti folder `payment`, `transaction`, `chat`) agar logika masing-masing layanan terisolasi, rapi, dan mudah di-*testing* secara mandiri.

**6. In the MyPaymentService implementation, what additional steps might be necessary to handle more complex payment processing logic?**
Dalam contoh tutorial, layanan pembayaran langsung mengembalikan status sukses secara instan. Untuk logika yang lebih kompleks dan nyata, kita perlu menambahkan:
* **Integrasi Database:** Menyimpan riwayat transaksi ke dalam database untuk mencegah kehilangan data jika server mati.
* **Integrasi Payment Gateway:** Menghubungkan kode dengan layanan pihak ketiga (seperti Stripe atau Midtrans) untuk memproses uang sungguhan.
* **Validasi dan Error hHandling:** Memeriksa ketersediaan dana pengguna dan membuat skenario penanganan *error* jika transaksi gagal, ditolak, atau *timeout*.

**7. What impact does the adoption of gRPC as a communication protocol have on the overall architecture and design of distributed systems, particularly in terms of interoperability with other technologies and platforms?**
Adopsi gRPC sangat mendukung arsitektur *microservices*. Karena menggunakan Protocol Buffers (Protobuf) sebagai kontrak yang disepakati, gRPC memungkinkan berbagai bahasa pemrograman untuk saling berkomunikasi dengan sangat mulus (interoperabilitas tinggi). Misalnya, sebuah *client* yang ditulis dalam Flutter/Dart bisa dengan mudah meminta data ke *server* yang ditulis menggunakan Rust atau Java (Spring Boot) tanpa memusingkan format parsing karena semuanya sudah diurus oleh *code generator* gRPC.

**8. What are the advantages and disadvantages of using HTTP/2, the underlying protocol for gRPC, compared to HTTP/1.1 or HTTP/1.1 with WebSocket for REST APIs?**
* **Kelebihan:** HTTP/2 mendukung *mufltiplexing*, yang artinya bisa mengirim banyak *request* dan *response* secara bersamaan melalui satu koneksi tanpa perlu mengantre. HTTP/2 juga mengompresi *header* dan menggunakan format biner, sehingga ukurannya lebih ringan dan pengirimannya lebih cepat dibanding teks biasa di HTTP/1.1.
* **Kekurangan:** Jauh lebih sulit untuk di-*debug* secara manual oleh *developer* karena formatnya biner (tidak bisa langsung dibaca mata seperti format JSON pada HTTP/1.1). Selain itu, tidak semua *web browser* atau infrastruktur versi lama mendukung HTTP/2 secara penuh.

**9. How does the request-response model of REST APIs contrast with the bidirectional streaming capabilities of gRPC in terms of real-time communication and responsiveness?**
Pada REST API biasa, klien harus terus-menerus melakukan *request* atau bertanya kepada server ("Apakah ada data baru?") untuk mendapatkan pembaruan, yang mana ini memakan banyak waktu dan membebani jaringan. Sebaliknya, *bidirectional streaming* pada gRPC membuat saluran komunikasi antara klien dan server tetap terbuka. Jika ada data baru, server bisa langsung "mendorong" (push) data tersebut ke klien detik itu juga tanpa perlu ditanya, sehingga aplikasi menjadi jauh lebih responsif dan *real-time*.

**10. What are the implications of the schema-based approach of gRPC, using Protocol Buffers, compared to the more flexible, schema-less nature of JSON in REST API payloads?**
* **Protobuf (Schema-based):** Karena memiliki skema (`.proto`) yang ketat, data yang dikirim jauh lebih kecil dan *parsing*-nya lebih cepat. Ini juga memberikan keamanan tipe data (*type safety*), sehingga mengurangi *bug*. Namun kekurangannya, ini kurang fleksibel; setiap kali ada perubahan struktur data, file skema harus di-update dan di-kompilasi ulang.
* **JSON (Schema-less):** Sangat fleksibael dan mudah diubah kapan saja, serta mudah dibaca langsung oleh manusia. Kekurangannya adalah ukuran datanya lebih bengkak (boros *bandwidth*) dan lebih lambat diproses oleh sistem komputer.