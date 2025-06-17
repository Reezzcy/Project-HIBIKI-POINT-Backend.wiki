1. Gambaran Umum Arsitektur                                                                                                            
Sistem HIBIKI POINT dirancang dengan pendekatan Service Oriented Architecture (SOA) yang diimplementasikan dalam bentuk arsitektur microservices. Tujuan dari pendekatan ini adalah untuk menghasilkan sistem yang modular, dapat diskalakan, dan mudah dikembangkan secara terpisah berdasarkan fungsinya.
Setiap komponen layanan dijalankan secara terisolasi menggunakan Docker container, dikoordinasikan melalui API Gateway, dan dikomunikasikan secara asinkron menggunakan message broker RabbitMQ. Pengguna berinteraksi melalui antarmuka web yang terhubung dengan NGINX reverse proxy, yang juga berfungsi sebagai pintu masuk trafik eksternal yang diamankan oleh SSL/TLS.

2. Topologi Sistem
![Topologi](https://github.com/user-attachments/assets/3269a937-85f8-455a-80b7-15de4c24a36b)
Komponen Utama:
Pengguna (Client/Browser)
 Akses antarmuka aplikasi melalui internet dengan protokol HTTPS.
NGINX Reverse Proxy
 Menerima permintaan dari pengguna dan meneruskannya ke API Gateway. Konfigurasi SSL menjamin komunikasi terenkripsi.
API Gateway (Express + JWT + OAuth)
Mengelola autentikasi (JWT dan OAuth Google) dan meneruskan permintaan ke layanan yang sesuai. Juga bertugas sebagai titik koordinasi untuk seluruh API endpoint.
Microservices:
User Service – mengelola data pengguna dan login Google.
Task Service – membuat dan mengelola data tugas.
Notification Service – mengirim notifikasi berdasarkan event yang diterima dari RabbitMQ.
Logging Service – mencatat setiap aktivitas sistem berdasarkan event.
RabbitMQ Broker
 Menjadi penghubung komunikasi asinkron. Event seperti login dan task_created dikirim oleh layanan tertentu dan dikonsumsi oleh layanan lain.
Database (MySQL)
 Setiap service memiliki database tersendiri:
User Service → MySQL User DB
Task Service → MySQL Task DB
Notification Service → MySQL Notif DB
Logging Service → MySQL Log DB
Jalur Komunikasi:
Permintaan dari browser dikirim ke NGINX.
Diteruskan ke API Gateway dan divalidasi menggunakan JWT/OAuth.
API Gateway meneruskan ke service target.
Event dikirim ke RabbitMQ.
Event diproses oleh Notification dan Logging Service.

3. Diagram Urutan (Sequence Diagram)
![Sequence](https://github.com/user-attachments/assets/2778d1ea-729b-4d91-b4d2-2c7f77687f64)
Alur Proses:
Pengguna mengklik tombol “Login with Google”.
Frontend mengarahkan ke server OAuth Google, dan setelah autentikasi berhasil, menerima token Google.
Token dikirim ke endpoint /auth/google di API Gateway.
Token divalidasi oleh OAuth Handler, kemudian data pengguna disimpan melalui User Service.
Setelah valid, API Gateway mengembalikan JWT ke frontend.
Saat membuat task, frontend mengirim permintaan ke endpoint /task dengan menyertakan JWT.
JWT Middleware memverifikasi token dan meneruskan ke Task Service.
Setelah task berhasil dibuat, service tersebut mem-publish event task_created ke RabbitMQ.
Notification Service menerima event dan mengirim notifikasi.
Logging Service mencatat aktivitas ke database log.
2.4 Kelebihan Arsitektur
Beberapa keunggulan dari pendekatan arsitektur yang digunakan adalah:
Modular dan Maintainable
 Setiap layanan dikembangkan dan dijalankan secara independen, memudahkan debugging, pengujian, dan pemeliharaan.
Keamanan Tinggi
 Dengan integrasi OAuth 2.0 dan JWT, sistem menjamin autentikasi yang aman dan terstandarisasi.
Dukungan Skalabilitas
 Seluruh layanan dikemas menggunakan Docker, dan dirancang agar mudah dideploy menggunakan Kubernetes untuk kebutuhan penskalaan horizontal.
Integrasi Asinkron
 Penggunaan RabbitMQ memungkinkan komunikasi antar-layanan secara efisien tanpa saling menunggu.
Kompatibel dengan IoT
 RabbitMQ mendukung pola publish-subscribe yang siap digunakan untuk integrasi perangkat eksternal seperti sensor suhu atau lokasi.
