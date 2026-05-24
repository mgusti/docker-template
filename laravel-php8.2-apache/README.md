# Docker template: Laravel + Apache + PHP 8.2 + MySQL

Ringkasan:
- Aplikasi tersedia di host port `8080` (map ke container port `80`).
- MySQL diekspos ke host pada port `3308` (map ke container port `3306`).

Quick start:

1. Salin file `.env.example` ke `.env` dan sesuaikan jika perlu.
2. Jalankan:

```powershell
docker compose up -d --build
```

3. Buka http://localhost:8080

MySQL (koneksi eksternal):
- Host: `127.0.0.1`
- Port: `3308`
- User: `laravel`
- Password: `laravelpass`
- Root password: `rootpassword`

Contoh koneksi dengan client MySQL:

```powershell
mysql -h 127.0.0.1 -P 3308 -u laravel -plaravelpass
```

Import SQL eksternal menggunakan Docker (host Linux/macOS atau WSL):

```bash
docker compose exec -T db mysql -u root -prootpassword -f < simgos.sql
```

Jika service database Anda bernama lain, ganti `db` dengan nama service yang sesuai.

Dokumentasi konfigurasi MySQL:
- Konfigurasi tambahan berada di folder `mysql/conf.d/my.cnf`.
- Pengaturan yang disertakan:
  - `character-set-server = utf8mb4` dan `collation-server = utf8mb4_unicode_ci` — untuk mendukung emoji dan Unicode penuh.
  - `innodb_file_per_table = 1` — menyimpan setiap tabel InnoDB dalam file terpisah.
  - `innodb_buffer_pool_size = 256M` — ukuran buffer InnoDB (ubah sesuai memori host).
  - `max_allowed_packet = 64M` — ukuran paket maksimal untuk transfer data besar.

Catatan tentang versi MySQL:
- Docker `image: mysql:8.0` digunakan karena tag MySQL resmi mengikuti 8.0.x; jika Anda butuh build atau tag lain, ubah pada `docker-compose.yml`.

Keamanan & kustomisasi:
- Jangan gunakan password default di produksi — gunakan secrets atau env file yang aman.
- Untuk mengubah port eksternal MySQL, edit `ports` pada service `db` di `docker-compose.yml`.
