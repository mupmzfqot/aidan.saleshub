# AidanTech BD — Data Models & Migrations

## 1. Users

```php
Schema::create('users', function (Blueprint $table) {
    $table->id();
    $table->string('name');
    $table->string('email')->unique();
    $table->string('password');
    $table->string('role')->default('Business Development');
    // contoh role: 'Head of Bizdev', 'Business Development'
    $table->timestamps();
});
```

---

## 2. Projek (Senarai Projek)

```php
Schema::create('projeks', function (Blueprint $table) {
    $table->id();
    $table->string('nama_projek');
    $table->string('organisasi');           // auto uppercase
    $table->date('tarikh_mula')->nullable();
    $table->date('tarikh_tamat')->nullable();
    $table->decimal('nilai_projek', 15, 2)->nullable();
    $table->text('catatan')->nullable();
    // 'status' tidak disimpan — dikira automatik dari tarikh_tamat
    $table->timestamps();
});
```

**Model: `app/Models/Projek.php`**
```php
protected $casts = [
    'tarikh_mula'  => 'date',
    'tarikh_tamat' => 'date',
];

protected $appends = ['status'];

public function getStatusAttribute(): string
{
    if (!$this->tarikh_tamat) return 'Aktif';
    $diff = now()->startOfDay()->diffInDays(
        $this->tarikh_tamat->startOfDay(), false
    );
    if ($diff < 0) return 'Tamat';
    if ($diff <= 90) return 'Follow Up';
    return 'Aktif';
}
```

---

## 3. Sebut Harga

```php
Schema::create('sebut_hargas', function (Blueprint $table) {
    $table->id();
    $table->string('no_rujukan')->unique();  // contoh: SH-2026-001
    $table->string('nama_syarikat');
    $table->string('nama_projek');
    $table->date('tarikh')->nullable();
    $table->date('tarikh_luput')->nullable();
    $table->decimal('jumlah', 15, 2)->default(0);
    $table->enum('status', ['Draf', 'Dihantar', 'Diterima', 'Ditolak'])->default('Draf');
    $table->text('catatan')->nullable();
    $table->timestamps();
});
```

---

## 4. Integrasi Settings

Simpan semua config integrasi dalam satu table:

```php
Schema::create('integrasi_settings', function (Blueprint $table) {
    $table->id();
    $table->string('platform');   // smtp, google, whatsapp, slack, webhook, telegram
    $table->string('key');
    $table->text('value')->nullable();
    $table->timestamps();
});
```

**Atau gunakan package: `spatie/laravel-settings`**

### Fields Setiap Platform

#### SMTP
| Key | Contoh Value |
|---|---|
| smtp_host | smtp.gmail.com |
| smtp_port | 587 |
| smtp_username | hello@aidan.my |
| smtp_password | ******* |
| smtp_encryption | tls |
| smtp_from_name | AidanTech BD |
| smtp_from_email | hello@aidan.my |

#### Google OAuth
| Key | Contoh Value |
|---|---|
| google_client_id | xxxxx.apps.googleusercontent.com |
| google_client_secret | ******* |
| google_redirect_uri | https://domain.com/auth/google/callback |

#### WhatsApp Business
| Key | Contoh Value |
|---|---|
| wa_api_url | https://graph.facebook.com/v18.0 |
| wa_token | ******* |
| wa_phone_number_id | 1234567890 |

#### Slack
| Key | Contoh Value |
|---|---|
| slack_webhook_url | https://hooks.slack.com/services/xxx |
| slack_channel | #bizdev |
| slack_username | AidanTech Bot |
| slack_icon_emoji | :rocket: |

#### Webhook
| Key | Contoh Value |
|---|---|
| webhook_url | https://example.com/webhook |
| webhook_secret | ******* |
| webhook_method | POST |
| webhook_content_type | application/json |

#### Telegram
| Key | Contoh Value |
|---|---|
| telegram_token | 123456:ABCdef... |
| telegram_chat_id | -100123456789 |
| telegram_bot_name | AidanTechBot |
| telegram_parse_mode | HTML |
| telegram_ev_sebutharga | true/false |
| telegram_ev_projek | true/false |
| telegram_ev_status | true/false |

---

## Filament Resources Yang Perlu Dibuat

```bash
php artisan make:filament-resource Projek --generate
php artisan make:filament-resource SebutHarga --generate
php artisan make:filament-resource User --generate
```

---

## Warna Status (Untuk Filament Badge)

```php
// Dalam ProjekResource
TextColumn::make('status')
    ->badge()
    ->color(fn (string $state): string => match ($state) {
        'Aktif'     => 'success',
        'Follow Up' => 'warning',
        'Tamat'     => 'danger',
    });
```

---

## CSS Variables Warna Asal (Dari HTML Lama)

```
--c1: #ff6eb4  (pink)
--c2: #bf7fff  (purple)
--c3: #7edcff  (cyan)
--c4: #ffdc6e  (yellow)
--c5: #7affc4  (green)
--dark: #1a0a2e
```

Boleh guna warna ini untuk customize Filament theme kalau nak kekalkan brand.
