# Fitur Campaign Planner - Hibiki Point

## Fitur 1: Login & Signup

- Autentikasi menggunakan email dan password
- Validasi akun user melalui `Auth` model
- Lupa password (reset dengan email)
- Middleware proteksi akses

## Fitur 2: Dashboard

- Overview Campaign (projek) terbaru yang diikuti user
- Statistik singkat per campaign:
  - Total Task & Report
  - Total Attachment
  - Jumlah user yang bergabung
- Notifikasi terbaru

## Fitur 3: User Profile

- Informasi pengguna: nama, email, role, tanggal gabung (`User`)
- Riwayat campaign yang diikuti (`UserCampaign`)
- Riwayat tugas yang dikerjakan (`UserTask`)
- Edit profil
- Upload avatar/profile image (dapat menggunakan `Attachment`)

## Fitur 4: Campaign Management

- Daftar semua campaign (`Campaign`) yang dibuat atau diikuti
- Membuat campaign baru
- Mengatur user dalam campaign (invite/remove user)
- Melihat semua task, report, dan attachment dalam campaign
- Filter berdasarkan tanggal/durasi/creator

## Fitur 5: Task Management

- Daftar task dalam setiap campaign (`Task`)
- Assign user ke task (`UserTask`)
- Status progress task
- Deadline & deskripsi
- Upload hasil kerja (dengan `Attachment`)
- Melihat siapa saja yang ditugaskan ke setiap task

## Fitur 6: Report (Laporan Progress)

- Buat laporan pekerjaan (`Report`) terkait campaign
- Melihat riwayat laporan dari semua user
- Export laporan ke PDF (opsional fitur)
- Filter laporan berdasarkan campaign & tanggal

## Fitur 7: Attachment Center

- Upload berbagai file ke Campaign, Task, atau sebagai hasil kerja (`Attachment`)
- Daftar semua file yang pernah diunggah user
- Akses file sesuai campaign & task terkait
- Preview file, download, dan hapus

## Fitur 8: Notification System

- Notifikasi real-time jika ada:
  - Task baru
  - Campaign baru
  - Attachment atau Report yang diunggah
- Terhubung dengan model `Notification`
- Dapat dibaca atau dihapus
