<div align="center">

# ☕ Inventory Cafe

**Know what's in stock, what came in, and what went out, without the messy notebook.**

A Laravel web app for managing a café's inventory, with stock-in/stock-out tracking, charts, and PDF reports.
Semester 3 project for the *Framework 1* course.

![Laravel](https://img.shields.io/badge/Laravel-8-FF2D20?logo=laravel&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-7.3%2B-777BB4?logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-database-4479A1?logo=mysql&logoColor=white)

</div>

---

## ✨ Features

| Feature | What it does |
|---|---|
| 🔐 **Login & roles** | Two roles, **admin** and **gudang** (warehouse), with route protection per role |
| 📦 **Items (barang)** | Add, edit, and delete inventory items |
| 📥 **Stock in** | Record incoming items, and stock updates automatically |
| 📤 **Stock out** | Record items taken out of the warehouse |
| 📊 **Dashboard charts** | Stock-in vs stock-out charts on the home page |
| 🖨️ **PDF reports** | Print stock-in / stock-out reports for any date range |
| 👥 **User management** | Manage the accounts that can access the app |

## 🛠️ Tech stack

- **Laravel 8** (PHP 7.3+), Blade templates
- **MySQL** database
- **larapex-charts** for charts, **mPDF** for PDF reports, **SweetAlert** for notifications

## 🚀 Getting started

**Requirements:** PHP 7.3+, Composer, Node.js, MySQL (Laragon or XAMPP works).

```bash
git clone https://github.com/zuralazu/inventory_cafe.git
cd inventory_cafe
composer install
npm install && npm run dev
cp .env.example .env
php artisan key:generate
```

Set up the database:

1. Create a MySQL database named `inventory_cafe` and fill in the `DB_*` values in `.env`
2. Import `database/inventory_cafe.sql`, **or** run `php artisan migrate`

Then start the server:

```bash
php artisan serve
```

Open **http://localhost:8000/login**.

## 📁 Project structure

```
app/Http/Controllers/   # Items, stock in/out, PDF printing, users, charts
app/Models/             # Barang, BarangMasuk, BarangKeluar, User
resources/views/        # Blade views for admin & gudang roles
database/               # Migrations, seeders, SQL dump
routes/web.php          # Routes with role-based middleware
```

---

<div align="center">

Built by **[Azzura](https://github.com/zuralazu)** · Politeknik Caltex Riau

</div>
