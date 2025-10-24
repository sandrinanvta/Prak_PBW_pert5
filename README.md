# 🏫 SMP Mentari Ceria - Website Sekolah

Sandrina Novita Sari - 4523210101
Platform website informasi sekolah yang modern dan interaktif, dibangun menggunakan Laravel 12. Aplikasi ini menyediakan showcase kegiatan sekolah serta sistem buku tamu digital yang user-friendly.

---

## 📑 Daftar Isi

- [Overview](#-overview)
- [Fitur](#-fitur)
- [Teknologi](#-teknologi)
- [Requirement](#-requirement)
- [Instalasi & Setup](#-instalasi--setup)
- [Menjalankan Aplikasi](#-menjalankan-aplikasi)
- [Panduan Pengguna](#-panduan-pengguna)
- [Database Schema](#-database-schema)
- [Arsitektur Project](#-arsitektur-project)
- [Testing Guide](#-testing-guide)
- [Tips Development](#-tips-development)
- [Security](#-security)
- [License](#-license)

---

## 🎯 Overview

Website SMP Mentari Ceria adalah solusi digital untuk menampilkan aktivitas dan kegiatan sekolah kepada publik. Dengan fitur buku tamu digital, pengunjung dapat memberikan feedback dan kesan mereka secara langsung melalui platform ini.

### Highlights

- 🚀 **Modern Stack**: Dibangun dengan Laravel 12 & Tailwind CSS 4.0
- 📱 **Responsive**: Tampil sempurna di desktop, tablet, dan mobile
- ⚡ **Fast**: Hot Module Replacement dengan Vite 7.0
- ✨ **Interactive**: Real-time feedback untuk setiap aksi user
- 🧪 **Well-tested**: 35+ test cases dengan Pest PHP

---

## ✨ Fitur
![WhatsApp Image 2025-10-24 at 18 56 56_5f3a13c1](https://github.com/user-attachments/assets/d68530ad-bbd7-4a72-87e3-168f03192e6e)
![WhatsApp Image 2025-10-24 at 18 58 21_3f33b191](https://github.com/user-attachments/assets/cf98b8d4-19d8-40b3-be84-fc190d2011b7)
![WhatsApp Image 2025-10-24 at 18 57 11_324c32ba](https://github.com/user-attachments/assets/1364890f-d6de-4301-99fd-ccd81aab77ba)

### 1. Landing Page
Menampilkan informasi dan kegiatan-kegiatan terbaru sekolah dalam bentuk card design yang menarik dan mudah dipahami.

### 2. Buku Tamu Digital
- Form pengisian pesan untuk pengunjung
- Validasi input secara real-time
- Tampilan pesan dengan timestamp relatif
- Notifikasi success/error yang informatif
- Auto-refresh daftar pesan

### 3. Modern UI/UX
- Clean design dengan Tailwind CSS
- Smooth animations dan transitions
- Intuitive navigation
- Consistent component styling

---

## 🛠 Teknologi

### Backend
| Teknologi | Versi | Fungsi |
|-----------|-------|--------|
| Laravel | 12.x | Core Framework |
| PHP | 8.2+ | Programming Language |
| SQLite | - | Database Engine |
| Eloquent ORM | - | Database Abstraction |

### Frontend
| Teknologi | Versi | Fungsi |
|-----------|-------|--------|
| Blade | - | Template Engine |
| Tailwind CSS | 4.0 | Styling Framework |
| Vite | 7.0 | Build Tool & HMR |
| Axios | - | HTTP Requests |

### Development Tools
| Tool | Fungsi |
|------|--------|
| Laravel Sail | Docker Environment |
| Pest PHP | Testing Framework |
| Laravel Pint | Code Formatter |
| Concurrently | Process Manager |

---

## 📋 Requirement

Pastikan development environment Anda memenuhi spesifikasi berikut:
```
✓ PHP 8.2 atau lebih tinggi
✓ Composer 2.x
✓ Node.js 18.x atau lebih tinggi
✓ NPM/Yarn package manager
✓ SQLite extension (umumnya sudah included di PHP)
```

---

## 🚀 Instalasi & Setup

### Step 1: Clone Repository
```bash
git clone https://github.com/adiwp/pbw.git
cd pbw/2025/smpmentari
```

### Step 2: Install Dependencies
```bash
# Install package PHP melalui Composer
composer install

# Install package Node.js
npm install
```

### Step 3: Environment Configuration
```bash
# Copy environment file
cp .env.example .env

# Generate application key
php artisan key:generate
```

### Step 4: Setup Database
```bash
# Buat file database SQLite
touch database/database.sqlite

# Jalankan migrations
php artisan migrate
```

### Step 5: Build Assets
```bash
# Development mode (dengan HMR)
npm run dev

# Production build
npm run build
```

---

## ▶️ Menjalankan Aplikasi

### Opsi 1: Laravel Built-in Server
```bash
# Start server di port 8000
php artisan serve
```

Akses aplikasi di: `http://localhost:8000`

### Opsi 2: Composer Script (Recommended)
```bash
# Jalankan semua services sekaligus
composer dev
```

Script ini akan menjalankan:
- ✅ Laravel development server
- ✅ Queue worker untuk background jobs
- ✅ Log viewer (Pail) untuk monitoring
- ✅ Vite dev server dengan HMR

### Available Routes

| URL | Fungsi |
|-----|--------|
| `http://localhost:8000` | Homepage |
| `http://localhost:8000/bukutamu` | Buku Tamu |

---

## 📖 Panduan Pengguna

### Mengisi Buku Tamu

1. **Akses Halaman Buku Tamu**
   - Navigasi ke `/bukutamu` atau klik menu Buku Tamu

2. **Lengkapi Form**
   - **Nama**: Masukkan nama lengkap (wajib diisi, max 255 karakter)
   - **Email**: Masukkan email valid (wajib diisi, max 255 karakter)
   - **Pesan**: Tuliskan pesan/kesan Anda (wajib diisi)

3. **Submit**
   - Klik tombol "Kirim Pesan"
   - Sistem akan validasi input Anda
   - Jika berhasil, pesan akan langsung muncul di daftar

4. **Lihat Pesan**
   - Pesan terbaru ditampilkan paling atas
   - Timestamp relatif (contoh: "2 jam yang lalu")
   - Semua pesan dapat dilihat oleh pengunjung lain

---

## 🗄 Database Schema

### Table: `pesan_tamus`

| Column | Type | Constraints | Deskripsi |
|--------|------|-------------|-----------|
| `id` | BIGINT | PRIMARY KEY, AUTO_INCREMENT | ID unik pesan |
| `nama` | VARCHAR(255) | NOT NULL | Nama pengirim |
| `email` | VARCHAR(255) | NOT NULL | Email pengirim |
| `pesan` | TEXT | NOT NULL | Isi pesan |
| `created_at` | TIMESTAMP | NULLABLE | Waktu pembuatan |
| `updated_at` | TIMESTAMP | NULLABLE | Waktu update |

### Model: PesanTamu
```php
namespace App\Models;

use Illuminate\Database\Eloquent\Model;

class PesanTamu extends Model
{
    protected $fillable = [
        'nama',
        'email',
        'pesan'
    ];
}
```

---

## 🏗 Arsitektur Project
```
smpmentari/
│
├── 📂 app/
│   ├── Http/Controllers/
│   │   ├── PageController.php          # Controller untuk halaman statis
│   │   └── PesanTamuController.php     # Controller untuk buku tamu (CRUD)
│   └── Models/
│       └── PesanTamu.php               # Model untuk data pesan tamu
│
├── 📂 database/
│   ├── migrations/
│   │   └── 2025_10_08_create_pesan_tamus_table.php
│   └── database.sqlite                 # SQLite database file
│
├── 📂 resources/
│   ├── views/
│   │   ├── layouts/
│   │   │   ├── app.blade.php          # Main layout template
│   │   │   └── partials/
│   │   │       ├── header.blade.php   # Header component
│   │   │       └── footer.blade.php   # Footer component
│   │   ├── home.blade.php             # Halaman utama
│   │   └── bukutamu/
│   │       └── index.blade.php        # Halaman buku tamu
│   ├── css/
│   │   └── app.css                    # Tailwind CSS styles
│   └── js/
│       └── app.js                     # JavaScript entry point
│
├── 📂 routes/
│   └── web.php                        # Web routes definition
│
├── 📂 tests/
│   ├── Feature/                       # Feature tests (14 tests)
│   └── Unit/                          # Unit tests (19 tests)
│
├── 📄 composer.json                   # PHP dependencies
├── 📄 package.json                    # Node.js dependencies
├── 📄 vite.config.js                  # Vite configuration
└── 📄 README.md
```

### Routing Architecture

**File**: `routes/web.php`
```php
use App\Http\Controllers\PageController;
use App\Http\Controllers\PesanTamuController;

// Halaman statis
Route::get('/', [PageController::class, 'home'])
    ->name('home');

// Buku tamu routes
Route::get('/bukutamu', [PesanTamuController::class, 'index'])
    ->name('bukutamu.index');

Route::post('/bukutamu', [PesanTamuController::class, 'store'])
    ->name('bukutamu.store');
```

### Controller Logic

**PageController**: Menangani halaman informasi
```php
public function home()
{
    return view('home');
}
```

**PesanTamuController**: Menangani logic buku tamu
```php
// Menampilkan halaman buku tamu
public function index()
{
    $daftar_pesan = PesanTamu::latest()->get();
    
    return view('bukutamu.index', [
        'daftar_pesan' => $daftar_pesan
    ]);
}

// Menyimpan pesan baru
public function store(Request $request)
{
    $validated = $request->validate([
        'nama' => 'required|string|max:255',
        'email' => 'required|email|max:255',
        'pesan' => 'required|string',
    ]);

    PesanTamu::create($validated);

    return redirect('/bukutamu')
        ->with('success', 'Pesan Anda telah terkirim!');
}
```

---

## 🧪 Testing Guide

Aplikasi ini dilengkapi dengan comprehensive test suite menggunakan **Pest PHP**.

### Test Coverage
```
✅ Feature Tests: 14 passed
✅ Unit Tests: 19 passed
✅ Total Assertions: 84
✅ Execution Time: ~1.3s
```

### Menjalankan Tests
```bash
# Run semua tests
php artisan test

# Atau via Composer
composer test

# Menggunakan Pest CLI
./vendor/bin/pest

# Run test spesifik
php artisan test --filter=PesanTamuTest

# Run berdasarkan tipe
php artisan test tests/Feature      # Feature tests only
php artisan test tests/Unit         # Unit tests only
```

### Feature Tests (14 Tests)

#### ✅ Page Access Tests
- Buku tamu page dapat diakses
- View terdisplay dengan benar
- Data di-passing ke view dengan benar

#### ✅ CRUD Tests
- Menyimpan pesan dengan data valid
- Menampilkan list semua pesan
- Pesan ter-sort dari yang terbaru

#### ✅ Form Validation Tests
- Nama wajib diisi
- Email wajib diisi
- Email harus format valid
- Pesan wajib diisi
- Nama maksimal 255 karakter
- Email maksimal 255 karakter

#### ✅ Edge Case Tests
- Old input persist setelah validasi error
- Handle empty message list
- Support special characters dalam nama
- Support long text dalam pesan

### Unit Tests (19 Tests)

#### ✅ Model Properties
- Instance dari Eloquent Model
- Fillable attributes defined correctly
- Table name sesuai
- Primary key configured

#### ✅ Mass Assignment
- Attribute `nama` fillable
- Attribute `email` fillable
- Attribute `pesan` fillable
- Support `fill()` method
- Constructor dengan array

#### ✅ Attribute Management
- Set individual attributes
- Get attributes dengan `getAttribute()`
- Set attributes dengan `setAttribute()`

#### ✅ Data Types & Length
- Support nama 255 characters
- Support email format panjang
- Support pesan sangat panjang
- Support karakter khusus
- Support unicode characters

#### ✅ Serialization
- Convert to array
- Convert to JSON

### Contoh Test Code

**Feature Test**:
```php
test('dapat menyimpan pesan tamu dengan data yang valid', function () {
    $data = [
        'nama' => 'John Doe',
        'email' => 'john@example.com',
        'pesan' => 'Terima kasih atas pelayanannya!',
    ];

    $response = $this->post('/bukutamu', $data);

    $response->assertRedirect('/bukutamu');
    $response->assertSessionHas('success');
    $this->assertDatabaseHas('pesan_tamus', $data);
});
```

**Unit Test**:
```php
test('fillable attributes terdefinisi dengan benar', function () {
    $model = new PesanTamu();
    $fillable = $model->getFillable();

    expect($fillable)->toContain('nama');
    expect($fillable)->toContain('email');
    expect($fillable)->toContain('pesan');
});
```

### Membuat Test Baru
```bash
# Feature test
php artisan make:test NamaTestBaru

# Unit test
php artisan make:test NamaTestBaru --unit

# Pest test
php artisan make:test NamaTestBaru --pest
```

---

## 💡 Tips Development

### Composer Scripts
```bash
composer setup    # Setup awal aplikasi (install + migrate)
composer dev      # Jalankan development environment
composer test     # Run test suite
```

### Artisan Commands
```bash
# Server & Development
php artisan serve                    # Start dev server
php artisan route:list               # List semua routes
php artisan config:cache             # Cache configuration
php artisan config:clear             # Clear config cache

# Database
php artisan migrate                  # Run migrations
php artisan migrate:fresh            # Reset database
php artisan migrate:rollback         # Rollback migration
php artisan db:seed                  # Run seeders

# Code Generation
php artisan make:controller NamaController
php artisan make:model NamaModel
php artisan make:migration create_nama_table
php artisan make:seeder NamaSeeder
```

### NPM Scripts
```bash
npm run dev       # Start Vite dev server (HMR enabled)
npm run build     # Build untuk production
npm run preview   # Preview production build
```

### Kustomisasi Styling

Edit `resources/css/app.css`:
```css
@theme {
    /* Custom color palette */
    --color-primary: #3b82f6;
    --color-secondary: #10b981;
    
    /* Custom spacing */
    --spacing-custom: 3.5rem;
}
```

### Mengubah Branding

Edit `resources/views/layouts/partials/header.blade.php`:
```php
<a href="{{ url('/') }}" class="text-2xl font-bold">
    Nama Sekolah Anda
</a>
```

### Menambah Kegiatan Baru

Edit `resources/views/home.blade.php`:
```html
<div class="bg-white rounded-lg shadow-lg p-6 hover:shadow-xl transition">
    <h3 class="text-xl font-semibold mb-2 text-gray-800">
        Judul Kegiatan Baru
    </h3>
    <p class="text-gray-600">
        Deskripsi singkat tentang kegiatan...
    </p>
</div>
```

---

## 🔒 Security

Aplikasi ini menerapkan best practices security:

- ✅ **CSRF Protection**: Token CSRF pada semua form submissions
- ✅ **Input Validation**: Validasi ketat pada semua user input
- ✅ **SQL Injection Prevention**: Menggunakan Eloquent ORM & prepared statements
- ✅ **XSS Protection**: Blade templating auto-escape output
- ✅ **Mass Assignment Protection**: Fillable attributes terdefinisi
- ✅ **Environment Variables**: Credentials disimpan di `.env` (not tracked)

---

## 🐛 Troubleshooting

### Database Permission Error
```bash
chmod -R 775 storage bootstrap/cache
```

### SQLite File Not Found
```bash
touch database/database.sqlite
php artisan migrate
```

### NPM Dependencies Error
```bash
rm -rf node_modules package-lock.json
npm install
npm run dev
```

### Vite Server Not Running

Pastikan port 5173 tidak digunakan atau edit `vite.config.js`:
```js
export default defineConfig({
    server: {
        port: 3000  // Ganti port
    }
});
```

---

## 👨‍💻 Developer

**Adi Wahyu**  
GitHub: [@adiwp](https://github.com/adiwp)

---

## 📄 License

Aplikasi ini menggunakan framework Laravel yang berlisensi [MIT License](https://opensource.org/licenses/MIT).

Anda bebas untuk:
- ✅ Menggunakan secara komersial
- ✅ Memodifikasi source code
- ✅ Mendistribusikan
- ✅ Menggunakan secara private

---

<div align="center">

**Made with ❤️ for SMP Mentari Ceria**

⭐ Star repo ini jika Anda merasa terbantu!

</div>
