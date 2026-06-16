# AidanTech Business Development — Project Handoff

## Konteks Projek

Platform pengurusan dalaman untuk team Business Development AidanTech. Dibangunkan semula dari sistem HTML/CSS/JS (localStorage) kepada Laravel + Filament + MariaDB.

- **Pengguna**: ≤20 orang staff dalaman
- **Tujuan**: Urus projek, sebut harga, dan integrasi pihak ketiga
- **Bahasa UI**: Bahasa Melayu

---

## Stack Teknologi

| Komponen | Teknologi |
|---|---|
| Local Dev Environment | Laravel Herd (free) — sudah install |
| Backend Framework | Laravel (latest) |
| Admin Panel | Filament v3 |
| Database | MariaDB |
| Frontend Landing Page | HTML/CSS/JS sedia ada (index.html) |

---

## Status Setup Semasa

- [x] Laravel Herd installed — NGINX + PHP 8.4 running
- [ ] MariaDB install (sedang dalam proses)
- [ ] Buat database `aidantech_bd`
- [ ] `laravel new aidantech-bd` dalam folder Herd
- [ ] Install Filament
- [ ] Buat migrations
- [ ] Buat Filament Resources
- [ ] Migrate data dari localStorage

---

## Modul Yang Perlu Dibina

### 1. Papan Pemuka (Dashboard)
- Overview stats: jumlah projek, sebut harga, status ringkasan
- Widgets Filament (StatsOverview)

### 2. Senarai Projek
- CRUD penuh
- Status **auto-dikira** berdasarkan Tarikh Tamat:
  - `Aktif` — lebih 90 hari sebelum tarikh tamat
  - `Follow Up` — 90 hari atau kurang sebelum tarikh tamat
  - `Tamat` — tarikh tamat sudah lepas
- Filter status: checkbox pill (Aktif / Follow Up / Tamat)
- Modal view untuk lihat detail projek

### 3. Sebut Harga
- CRUD penuh
- Export PDF
- Laporan Sebut Harga

### 4. Tetapan → Integrasi
- Simpan config untuk 6 platform (lihat DATA_MODELS.md)
- Test connection per platform

---

## Akaun Seed (Default)

```
Nama     : Kasman
Email    : kasman@aidan.my
Password : password
Role     : Head of Bizdev
```

---

## Fail Sedia Ada

| Fail | Keterangan |
|---|---|
| `index.html` | Landing page — kekal sebagai static atau tukar ke Blade |
| `dashboard.html` | Sistem lama — rujukan untuk field & logic je, akan diganti Filament |
| `manifest.json` | PWA manifest |
| `sw.js` | Service worker |
| `logo.png` / `logo-white.png` | Aset logo |

---

## Logik Bisnes Penting

### Auto Status Projek
```
Hari ini vs Tarikh Tamat:
- diff < 0 hari    → TAMAT
- diff ≤ 90 hari   → FOLLOW UP
- diff > 90 hari   → AKTIF
```

Dalam Laravel, boleh buat ini sebagai **computed attribute** dalam Model:
```php
public function getStatusAttribute(): string
{
    if (!$this->tarikh_tamat) return 'Aktif';
    $diff = now()->startOfDay()->diffInDays($this->tarikh_tamat->startOfDay(), false);
    if ($diff < 0) return 'Tamat';
    if ($diff <= 90) return 'Follow Up';
    return 'Aktif';
}
```

### Field Organisasi
- Auto uppercase semasa input

---

## Langkah Seterusnya (Ikut Turutan)

1. Install MariaDB → mariadb.org/download (Windows MSI)
2. Buat database `aidantech_bd` dalam HeidiSQL
3. Jalankan `laravel new aidantech-bd` dalam `C:\Users\User\Herd`
4. Set `.env` untuk MariaDB
5. `composer require filament/filament:"^3.3" -W`
6. `php artisan filament:install --panels`
7. `php artisan migrate`
8. `php artisan make:filament-user` → gunakan akaun seed di atas
9. Buat migrations (lihat DATA_MODELS.md)
10. Buat Filament Resources satu per satu
