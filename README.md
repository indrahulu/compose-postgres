# PostgreSQL Docker

Docker Compose setup untuk menjalankan PostgreSQL 10.

## Persyaratan

- Docker
- Docker Compose

## Cara Menggunakan

1. Clone atau download repository ini
2. Buat file `.env` (opsional) untuk konfigurasi:
   ```
   POSTGRES_VERSION=latest
   PUBLISHED_PORT=5432
   POSTGRES_USER=postgres
   POSTGRES_PASSWORD=yourpassword
   ```
3. Jalankan perintah:
   ```bash
   docker-compose up -d
   ```

## Konfigurasi Default

- **Username**: postgres
- **Password**: postgres
- **Port**: 5432
- **Database Volume**: db

## Perintah Umum

### Menjalankan container
```bash
docker-compose up -d
```

### Menghentikan container
```bash
docker-compose down
```

### Melihat logs
```bash
docker-compose logs -f db
```

### Masuk ke PostgreSQL shell
```bash
docker-compose exec db psql -U postgres
```

## Catatan

- Data akan disimpan dalam volume `db` sehingga persisten ketika container dihentikan
- Gunakan file `.env` untuk mengubah konfigurasi tanpa memodifikasi `docker-compose.yml`
