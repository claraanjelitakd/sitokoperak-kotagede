<div align="center">

# SiTokoPerak Kotagede

### Marketplace and sales reporting system for the Kotagede silver craft centre

A Laravel web application that brings the artisans (*pengerajin*) of Kotagede, Yogyakarta, into one online storefront,
and gives both the centre's administrators and every artisan a sales dashboard with filterable reports and Excel export.
Built as a collaboration between **Universitas Kristen Duta Wacana (UKDW)** and the **Kotagede silver craft centre**.

[![Laravel](https://img.shields.io/badge/Laravel-12-B4235C?style=for-the-badge&logo=laravel&logoColor=white)](#tech-stack)
[![PHP](https://img.shields.io/badge/PHP-8.2+-C2457E?style=for-the-badge&logo=php&logoColor=white)](#tech-stack)
[![MySQL](https://img.shields.io/badge/MySQL-MariaDB-A0407E?style=for-the-badge&logo=mariadb&logoColor=white)](#tech-stack)
[![Chart.js](https://img.shields.io/badge/Chart.js-Reports-8E4FB8?style=for-the-badge&logo=chartdotjs&logoColor=white)](#reports-and-dashboards)
[![AdminLTE](https://img.shields.io/badge/AdminLTE-3-7A4AA8?style=for-the-badge)](#tech-stack)

<img src="docs/screenshots/03-pengerajin-dashboard-laporan.png" alt="Artisan sales dashboard: summary cards, sales performance line chart, revenue per business, top categories, best sellers, most liked and most viewed products." width="100%">

</div>

## Contents

1. [The problem](#the-problem)
2. [What the system does](#what-the-system-does)
3. [Roles](#roles)
4. [Reports and dashboards](#reports-and-dashboards)
5. [Screenshots](#screenshots)
6. [Tech stack](#tech-stack)
7. [Architecture](#architecture)
8. [Database design (ERD)](#database-design-erd)
9. [Getting started](#getting-started)
10. [Demo accounts](#demo-accounts)
11. [Testing and verification](#testing-and-verification)
12. [Known issues](#known-issues)
13. [Project structure](#project-structure)
14. [Team and my role](#team-and-my-role)

## The problem

Kotagede is one of the oldest silver craft districts in Yogyakarta, made up of many small family workshops.
Most of them sell to walk-in visitors and through personal chat, so the centre has:

- no single place where buyers can browse products from every workshop,
- no shared record of orders, so nobody can answer simple questions such as *which products sell best this month* or *which workshop earned the most*,
- no way for an individual artisan to see their own sales without asking the centre.

SiTokoPerak answers this with one storefront for buyers, a back office for the centre, and a self-service dashboard for each artisan,
all reading from the same order data.

## What the system does

**Storefront (buyers)**

- Landing page, product catalogue with category, price and sort filters, category pages and product detail pages
- Profile page for each business (*usaha*), with contact details and a Google Maps link
- Cart for guests (session) and logged-in customers, then checkout into an order with a unique order number
- Order history with status tracking: `baru → dibayar → diproses → dikirim → selesai`, or `dibatalkan`
- Star-rating reviews with optional photo or video once an order is completed; rating summary and rating filter on the product page
- Like button and view counter on every product, which feed the *favourite* and *most viewed* reports
- Customer profile with profile picture upload

**Back office (centre administrator)**

- Master data CRUD: artisans, businesses, business types, product categories, products, product photos
- Relationship mapping: artisan ↔ business, business ↔ business type, business ↔ product
- Product approval queue: products submitted by artisans stay `pending` until the admin approves or rejects them
- Sales reports across every business, with Excel export ([details below](#reports-and-dashboards))

**Artisan portal (pengerajin)**

- Own dashboard and profile
- Add, edit and delete own products (new products go to the approval queue)
- The same set of reports as the admin, automatically limited to the artisan's own businesses

## Roles

Access control is a small `RoleCheck` middleware on the `role` column of `users`.

| Role | Stored as | Area | Can do |
|---|---|---|---|
| Administrator | `admin` | `/admin/*` (AdminLTE) | Manage all master data, approve products, see reports for every business, export |
| Artisan | `pengerajin` | `/pengerajin/*` | Manage own products, see reports for own businesses, export |
| Customer | `guest` | storefront, `/customer/*`, `/checkout` | Browse, cart, checkout, track orders, review, like |

Visitors who are not logged in can browse and fill a cart; checkout requires an account.

## Reports and dashboards

The reporting module is shared by the admin and artisan areas. The admin version sees every business;
the artisan version runs the same reports limited to the artisan's own businesses.

| Report | What it answers | View | Excel |
|---|---|---|---|
| Dashboard laporan | Total transactions, total revenue, best-selling product, most active buyer, plus the charts below on one page | Line, bar, doughnut | |
| Semua transaksi | Every order, with buyer, total, date and status | Table | Yes |
| Transaksi per user | Which buyers order most often and spend the most | Bar | Yes |
| Pendapatan per usaha | Revenue, order count, average order value and last order per business | Table / chart toggle | Yes |
| Produk terlaris | Best sellers by quantity sold | Table / chart toggle | Yes |
| Produk slow moving | Products that sold below a threshold in the period | Table | Yes |
| Kategori produk | Quantity sold per product category | Doughnut | Yes |
| Produk favorite | Products with the most likes | Bar | Yes |
| Produk dilihat | Products with the most views | Bar | Yes |

**Filters on every report**

- Business (*usaha*), product category, artisan, and order status where it applies
- Period: a custom date range, or a single **day**, ISO **week**, **month** or **year**; the start and end dates are worked out on the server

The dashboard also shows a **sales performance line chart** for the top five businesses over time,
and top-3 rankings for revenue per business, revenue per artisan, categories, best sellers, likes, views and active buyers.

## Screenshots

Taken from a local run with the demo seeders. Dates in the demo data are generated relative to the day you seed,
demo products use generic craft names, and product photos are not part of the seed.

| | |
|---|---|
| <img src="docs/screenshots/01-landing.jpg" alt="Storefront landing page with a street photo of Kotagede"> | <img src="docs/screenshots/02-login.jpg" alt="Login page"> |
| **Storefront landing page** | **Login, shared by all roles** |
| <img src="docs/screenshots/05-admin-pendapatan-usaha.png" alt="Admin revenue per business report with filters, summary cards and table"> | <img src="docs/screenshots/06-admin-semua-transaksi.png" alt="Admin list of all transactions with status"> |
| **Admin: revenue per business** | **Admin: all transactions** |

<details>
<summary><b>Artisan: best-selling products report</b></summary>
<br>
<img src="docs/screenshots/04-pengerajin-produk-terlaris.png" alt="Artisan best-selling products report with period filter, summary cards and ranked table" width="100%">
</details>

## Tech stack

| Layer | Technology |
|---|---|
| Framework | Laravel 12 (PHP 8.2+), Blade templates, Eloquent and Query Builder |
| Database | MySQL / MariaDB (developed on XAMPP), migrations and seeders |
| Admin UI | AdminLTE 3 via `jeroennoten/laravel-adminlte`, Bootstrap, Font Awesome |
| Storefront and artisan UI | Bootstrap 5 and custom CSS (dark theme for the artisan portal) |
| Charts and tables | Chart.js, DataTables |
| Export | `maatwebsite/excel` (xlsx), `barryvdh/laravel-dompdf` (PDF) |
| Auth | Laravel session auth with a role column and a custom `RoleCheck` middleware |
| Tooling | Composer, Vite, Laravel Pint, PHPUnit |

Chart.js, DataTables, jQuery and Font Awesome are loaded from public CDNs, so the browser needs internet access for the charts to appear.

## Architecture

```mermaid
flowchart LR
    subgraph Browser
        B[Buyer]:::user
        P[Artisan]:::user
        A[Admin]:::user
    end

    subgraph Laravel["Laravel 12 app"]
        R[routes/web.php]
        MW[auth + RoleCheck]
        G[Guest controllers<br>Page, Cart, Checkout, Review]
        AD[Admin controllers<br>master data, approval]
        PG[Pengerajin controllers<br>products, dashboard]
        L[Report controllers<br>Export/LaporanController<br>Export/PengerajinLaporanController]
        X[Excel exports]
        V[Blade views<br>AdminLTE, Bootstrap, Chart.js]
    end

    DB[(MySQL / MariaDB)]

    B --> R
    P --> R
    A --> R
    R --> MW
    MW --> G & AD & PG & L
    L --> X
    G & AD & PG & L --> DB
    G & AD & PG & L --> V

    classDef user fill:#f6e3ec,stroke:#b4235c,color:#5a1030
```

Report pages are rendered on the server. Each report builds one base query from the active filters,
then reuses it for the summary cards, the table, the chart data and the Excel export, so all four always agree.

## Database design (ERD)

Main tables only; framework tables such as `sessions`, `cache` and `migrations` are left out.

```mermaid
erDiagram
    users ||--o| pengerajin : "has artisan profile"
    users ||--o{ orders : places
    users ||--o| carts : owns
    users ||--o{ reviews : writes

    pengerajin }o--o{ usaha : "usaha_pengerajin"
    usaha }o--o{ jenis_usaha : "usaha_jenis"
    usaha }o--o{ produk : "usaha_produk"

    kategori_produk ||--o{ produk : groups
    pengerajin ||--o{ produk : submits
    produk ||--o{ foto_produk : has
    produk ||--o{ produk_likes : receives
    produk ||--o{ produk_views : receives
    produk ||--o{ reviews : receives
    reviews ||--o{ review_media : has

    carts ||--o{ cart_items : contains
    cart_items }o--|| produk : refers
    orders ||--o{ order_items : contains
    order_items }o--|| produk : refers

    users {
        bigint id PK
        string username UK
        string name
        string email UK
        string role "admin, pengerajin, guest"
        string profile_picture_path
    }
    pengerajin {
        bigint id PK
        bigint user_id FK
        string kode_pengerajin UK
        string nama_pengerajin
    }
    usaha {
        bigint id PK
        string kode_usaha UK
        string nama_usaha
        string link_gmap_usaha
        string status_usaha
    }
    produk {
        bigint id PK
        bigint kategori_produk_id FK
        bigint pengerajin_id FK
        string nama_produk
        int harga
        int stok
        string slug UK
        string status "pending, approved, rejected"
    }
    orders {
        bigint id PK
        bigint user_id FK
        string order_number UK
        bigint total_amount
        string status "baru to selesai, or dibatalkan"
    }
    order_items {
        bigint id PK
        bigint order_id FK
        bigint produk_id FK
        int quantity
        bigint price_at_purchase
    }
    reviews {
        bigint id PK
        bigint user_id FK
        bigint produk_id FK
        tinyint rating
        text komentar
    }
```

Order items store `price_at_purchase`, so reports keep the price the buyer actually paid even if the product price changes later.
Sales are attributed to a business through the product's artisan and the `usaha_pengerajin` mapping.

## Getting started

### Requirements

- PHP 8.2 or newer with `pdo_mysql`, `mbstring`, `gd`, `zip` and `intl`
- Composer 2
- MySQL 8 or MariaDB 10.4+ (XAMPP is fine)
- Node.js 20+ only if you want to run Vite

### Setup

```bash
git clone https://github.com/claraanjelitakd/sitokoperak-kotagede.git
cd sitokoperak-kotagede

composer install
cp .env.example .env          # Windows: copy .env.example .env
php artisan key:generate
```

Create an empty database named `sitokoperak`, then set `DB_USERNAME` and `DB_PASSWORD` in `.env`
(the XAMPP default is `root` with an empty password).

```bash
php artisan migrate
php artisan db:seed --class=UserSeeder
php artisan db:seed --class=DemoSitokoperakSeeder
php artisan db:seed --class=ReviewSeeder
php artisan db:seed --class=OrderSeeder
php artisan storage:link

php artisan serve
```

Open http://127.0.0.1:8000.

> Run the four seeders one by one as shown. A plain `php artisan db:seed` stops at `ProdukSeeder`, an older seeder that does not fill the required `kode_produk` column (see [Known issues](#known-issues)).

`database/sitokoperak_fix_bgt.sql` is an older phpMyAdmin dump from November 2025. It predates several migrations,
so use the migrations and seeders above for a working copy.

## Demo accounts

Created by `UserSeeder` and `DemoSitokoperakSeeder`. Every password is `12345`. Log in with the **username**.

| Role | Username | Notes |
|---|---|---|
| Admin | `admin` | Full back office and all reports |
| Artisan | `pengerajin_andi` | Also `pengerajin_siti`, `pengerajin_budi`, `pengerajin_rina`, `pengerajin_dedi` |
| Customer | `customer_1` | Up to `customer_12` |

The demo data has 5 businesses, 50 products, 45 orders spread over the last two months, about 500 product views and 15 reviews.

## Testing and verification

**Automated tests.** The repository only contains Laravel's default example tests (`php artisan test`).
The feature test requests `/` against an in-memory SQLite database that is never migrated, so it fails until
it is given `RefreshDatabase` or a migrated database. Real feature tests for the reports are future work.

**Manual check (December 2026)**, on a clean MariaDB 10.11 database:

- all 24 migrations ran without errors, and the four seeders above loaded the demo data;
- every `GET` page without a route parameter was requested while logged in with the matching role: **69 of 73 returned 200**, `/checkout` redirected as expected because the cart was empty, and three failed (listed below);
- product detail pages, category pages, the artisan dashboard and the admin and artisan reports were opened in a browser.

## Known issues

Recorded as found. The code in this repository is the final submitted version and has not been changed.

| Where | What happens |
|---|---|
| `/products`, `/single-product` | Error 500: the routes point to controller methods that no longer exist. The catalogue at `/katalog` and product pages at `/produk/{slug}` work. |
| `/customer/dashboard` | Error 500: Blade error *Cannot end a section without first starting one* in `guest/pages/dashboard.blade.php` |
| `/admin/laporan-usaha` | Loads and draws the charts, but the dashboard grid styles are missing, so the layout is unstyled. The artisan version is styled. |
| `php artisan db:seed` | Stops at `ProdukSeeder` (missing `kode_produk`); run the seeders one by one |
| `routes/web.php` | The checkout and customer dashboard route groups are declared twice; the later declaration wins |

## Project structure

```text
app/
├── Exports/                     Excel export classes
├── Helpers/CartHelper.php       cart count for the navbar
├── Http/
│   ├── Controllers/
│   │   ├── Admin/               master data, product approval, admin report dashboard
│   │   ├── Auth/                login, register, password
│   │   ├── Export/              LaporanController (admin) and PengerajinLaporanController (artisan)
│   │   ├── Guest/               storefront, cart, checkout, reviews, customer dashboard
│   │   └── Pengerajin/          artisan dashboard, profile, products, reports
│   └── Middleware/RoleCheck.php
└── Models/                      Produk, Usaha, Pengerajin, Order, Review, ...
database/
├── migrations/                  24 migrations
└── seeders/                     UserSeeder, DemoSitokoperakSeeder, ReviewSeeder, OrderSeeder
resources/views/
├── admin/                       AdminLTE pages, admin/laporan_usaha/*
├── pengerajin/                  artisan portal, pengerajin/laporan_usaha/*
└── guest/                       storefront pages
routes/web.php                   all web routes (137 in total)
docs/screenshots/                images used in this README
```

## Team and my role

Group project at UKDW in collaboration with the Kotagede silver craft centre.
The team's final version lives in [JooshuaAnd/Project_SiTokoPerak](https://github.com/JooshuaAnd/Project_SiTokoPerak);
this repository is my copy of that final version.

**Clara Angelita Karunia Dewi** ([@claraanjelitakd](https://github.com/claraanjelitakd)): reporting module and integration

- Built the **sales reporting module** for admin and artisan: the report dashboard, the eight report pages, the shared filters, and the period filter (custom range, day, ISO week, month, year)
- Separated report logic from export logic into `Export/LaporanController` and `Export/PengerajinLaporanController`, and wired the Excel export for every report
- Added the **artisan role** (`pengerajin`) and the mapping from user to artisan to business to product, so each artisan only sees their own data
- Reworked how sales are attributed: order items are mapped to products through the artisan instead of `usaha_produk`, with a migration that drops the old column
- Built the artisan dashboard layout and the sales performance chart per business, and made the charts responsive
- Added the like button on products, which feeds the *favourite products* report
- Merged the team members' parts into one working codebase

Team members and their parts are recorded in the commit history of the team repository.
