# 🚀 Multi-Tenant SaaS Landing Page Builder — Build Guide

> **Stack:** Laravel 11 · Blade · AlpineJS · TailwindCSS · MySQL · No Livewire · No Redis
> **Goal:** Build a SaaS where merchants sign up, create their own product landing pages (like Shefa Natural Food), receive orders, and manage everything from a tenant admin panel.

---

## 📑 Table of Contents

1. [Project Overview & 4 Apps](#1-project-overview)
2. [Tech Stack & Why](#2-tech-stack)
3. [Architecture & Multi-Tenancy Strategy](#3-architecture)
4. [Folder Structure](#4-folder-structure)
5. [Database Schema](#5-database-schema)
6. [Phase 1 — Project Setup](#phase-1)
7. [Phase 2 — Auth & Multi-Tenancy](#phase-2)
8. [Phase 3 — Landlord Frontend (Marketing Site)](#phase-3)
9. [Phase 4 — Landlord Admin Panel](#phase-4)
10. [Phase 5 — Tenant Admin Panel](#phase-5)
11. [Phase 6 — Tenant Landing Page (Dynamic)](#phase-6)
12. [Phase 7 — Order Management System](#phase-7)
13. [Phase 8 — App Settings & Customization](#phase-8)
14. [Phase 9 — Plans & Billing (SSLCommerz)](#phase-9)
15. [Phase 10 — Deployment](#phase-10)
16. [Bangladesh-Specific Integrations](#bd-integrations)

---

## 1. Project Overview

You are building **4 separate UI areas** in ONE Laravel codebase:

| # | Area | URL Example | Who Uses It |
|---|------|-------------|-------------|
| **A** | Landlord Frontend | `yoursaas.com` | Public visitors / potential merchants — marketing site to sell the SaaS |
| **B** | Landlord Admin Panel | `yoursaas.com/landlord` | YOU (super admin) — manage tenants, plans, payments, platform settings |
| **C** | Tenant Admin Panel | `shefa.yoursaas.com/admin` | Merchant — manages products, orders, page content, settings |
| **D** | Tenant Landing Page | `shefa.yoursaas.com` | End customers — sees product, orders via COD |

---

## 2. Tech Stack

| Layer | Choice | Reason |
|-------|--------|--------|
| Framework | Laravel 11 | Mature, BD developers know it |
| View | Blade only | No Livewire — keeps it simple |
| JS | AlpineJS + vanilla JS | For dropdowns, modals, drag-drop |
| CSS | TailwindCSS | Fast styling |
| Build | Vite | Default in Laravel |
| Database | MySQL 8 | Single DB for all tenants |
| Cache | File driver | No Redis needed |
| Queue | Database driver | No Redis needed |
| Sessions | Database driver | No Redis needed |
| Storage | Local + S3-compatible (DO Spaces) | Cheap & reliable |
| Auth | Laravel Breeze (Blade) | Simple starter |

---

## 3. Architecture

### Multi-Tenancy Strategy: **Single Database + `tenant_id` Column**

- ONE database, ONE codebase
- Every tenant-owned table has a `tenant_id` foreign key
- Tenant identified by **subdomain** (`shefa.yoursaas.com`)
- A global Eloquent scope auto-filters every query by current tenant

**Why this approach:**
- ✅ Easy backups, migrations, analytics
- ✅ Cheap hosting (one VPS handles thousands of tenants)
- ✅ No per-tenant database overhead
- ❌ Slightly more careful coding required (must always scope queries)

---

## 4. Folder Structure

```
saas-landing/
├── app/
│   ├── Http/
│   │   ├── Controllers/
│   │   │   ├── Landlord/        ← Super admin & marketing site
│   │   │   │   ├── Frontend/    ← Public marketing pages
│   │   │   │   └── Admin/       ← Super admin dashboard
│   │   │   └── Tenant/
│   │   │       ├── Public/      ← Customer-facing landing page
│   │   │       └── Admin/       ← Merchant dashboard
│   │   └── Middleware/
│   │       ├── IdentifyTenant.php
│   │       ├── EnsureLandlord.php
│   │       └── EnsureTenantOwner.php
│   ├── Models/
│   │   ├── User.php
│   │   ├── Tenant.php
│   │   ├── Plan.php
│   │   ├── Subscription.php
│   │   ├── LandingPage.php
│   │   ├── PageSection.php
│   │   ├── Product.php
│   │   ├── Order.php
│   │   ├── OrderItem.php
│   │   └── TenantSetting.php
│   └── Traits/
│       └── BelongsToTenant.php  ← Global scope trait
├── routes/
│   ├── web.php             ← Landlord frontend
│   ├── landlord.php        ← Super admin
│   └── tenant.php          ← Tenant public + admin
├── resources/
│   └── views/
│       ├── landlord/
│       │   ├── frontend/   ← Marketing site
│       │   └── admin/      ← Super admin
│       └── tenant/
│           ├── public/     ← Landing page (dynamic from DB)
│           ├── admin/      ← Merchant dashboard
│           └── sections/   ← Reusable section components
└── database/migrations/
```

---

## 5. Database Schema

### Core Tables

```sql
-- Users (both landlords and tenant owners)
users
  - id, name, email, password
  - role ENUM('landlord', 'tenant_owner', 'staff')
  - tenant_id (nullable, FK)
  - timestamps

-- Tenants (one per merchant business)
tenants
  - id, user_id (owner)
  - name, subdomain (unique), custom_domain (nullable)
  - logo, favicon
  - status ENUM('trial', 'active', 'suspended', 'cancelled')
  - trial_ends_at, plan_id
  - timestamps

-- Plans (Free, Starter, Growth, Business)
plans
  - id, name, slug, price, billing_cycle
  - max_pages, max_products, max_orders_per_month
  - allows_custom_domain (bool), allows_remove_branding (bool)
  - is_active

-- Subscriptions
subscriptions
  - id, tenant_id, plan_id
  - starts_at, ends_at
  - status, payment_method, last_payment_id

-- Landing Pages (each tenant can have multiple)
landing_pages
  - id, tenant_id
  - title, slug, status ENUM('draft','published')
  - theme (default, dark, modern…)
  - meta_title, meta_description, og_image
  - facebook_pixel_id, google_analytics_id
  - is_homepage (bool)
  - published_at, timestamps

-- Page Sections (Hero, Video, Benefits, Reviews, etc.)
page_sections
  - id, landing_page_id
  - type ENUM('hero','video','benefits','reviews','order_form','faq','gallery','countdown','features')
  - sort_order
  - content_json (JSON column — stores all fields)
  - is_visible (bool)
  - timestamps

-- Products
products
  - id, tenant_id
  - name, slug, sku
  - price, discount_price
  - stock, unlimited_stock (bool)
  - image, gallery_json
  - description (longtext)
  - is_active
  - timestamps

-- Orders
orders
  - id, tenant_id, landing_page_id
  - order_number (e.g., #SHF-2025-001)
  - customer_name, customer_phone, customer_email
  - shipping_address, district, area
  - subtotal, shipping_charge, discount, total
  - status ENUM('pending','confirmed','processing','shipped','delivered','cancelled','returned')
  - payment_method ENUM('cod','bkash','nagad','sslcommerz')
  - payment_status ENUM('unpaid','paid','partial','refunded')
  - notes, courier_tracking_id
  - timestamps

-- Order Items
order_items
  - id, order_id, product_id
  - product_name (snapshot), price (snapshot), qty, line_total

-- Tenant Settings (key-value for app settings)
tenant_settings
  - id, tenant_id, key, value (text)
  - UNIQUE(tenant_id, key)

-- Activity Log
activity_logs
  - id, tenant_id, user_id, action, subject_type, subject_id, properties_json
```

---

<a name="phase-1"></a>
## ⚙️ Phase 1 — Project Setup

### Step 1.1: Create Laravel Project

```bash
composer create-project laravel/laravel saas-landing
cd saas-landing
```

### Step 1.2: Install Breeze (Blade)

```bash
composer require laravel/breeze --dev
php artisan breeze:install blade
npm install
npm run build
```

### Step 1.3: Configure `.env`

```env
APP_NAME="Your SaaS Name"
APP_URL=http://yoursaas.test
APP_DOMAIN=yoursaas.test

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_DATABASE=saas_landing
DB_USERNAME=root
DB_PASSWORD=

# NO REDIS — use database/file
CACHE_STORE=file
SESSION_DRIVER=database
QUEUE_CONNECTION=database
```

### Step 1.4: Setup Wildcard Subdomain Locally

Edit `/etc/hosts` (or `C:\Windows\System32\drivers\etc\hosts`):

```
127.0.0.1   yoursaas.test
127.0.0.1   shefa.yoursaas.test
127.0.0.1   tenant1.yoursaas.test
```

For production: configure DNS with `*.yoursaas.com → your_server_ip`

### Step 1.5: Install Helper Packages

```bash
composer require spatie/laravel-permission         # roles & permissions
composer require spatie/laravel-medialibrary       # file uploads
composer require maatwebsite/excel                 # CSV/Excel export for orders
composer require barryvdh/laravel-dompdf           # invoice PDF
composer require intervention/image                # image manipulation
```

### Step 1.6: Run Initial Migrations

```bash
php artisan session:table
php artisan queue:table
php artisan migrate
```

---

<a name="phase-2"></a>
## 🔐 Phase 2 — Auth & Multi-Tenancy Setup

### Step 2.1: Create Tenant Model & Migration

```bash
php artisan make:model Tenant -m
```

`database/migrations/xxxx_create_tenants_table.php`:

```php
Schema::create('tenants', function (Blueprint $table) {
    $table->id();
    $table->foreignId('user_id')->constrained()->cascadeOnDelete();
    $table->string('name');
    $table->string('subdomain')->unique();
    $table->string('custom_domain')->nullable()->unique();
    $table->string('logo')->nullable();
    $table->enum('status', ['trial', 'active', 'suspended', 'cancelled'])->default('trial');
    $table->foreignId('plan_id')->nullable()->constrained();
    $table->timestamp('trial_ends_at')->nullable();
    $table->timestamps();
});
```

### Step 2.2: Add `tenant_id` & `role` to Users

```php
Schema::table('users', function (Blueprint $table) {
    $table->foreignId('tenant_id')->nullable()->after('id')->constrained()->nullOnDelete();
    $table->enum('role', ['landlord','tenant_owner','staff'])->default('tenant_owner');
});
```

### Step 2.3: Create `IdentifyTenant` Middleware

`app/Http/Middleware/IdentifyTenant.php`:

```php
namespace App\Http\Middleware;

use App\Models\Tenant;
use Closure;
use Illuminate\Http\Request;

class IdentifyTenant
{
    public function handle(Request $request, Closure $next)
    {
        $host = $request->getHost();
        $rootDomain = config('app.domain');

        // If accessed via custom domain
        $tenant = Tenant::where('custom_domain', $host)->first();

        // If accessed via subdomain
        if (!$tenant && str_ends_with($host, '.' . $rootDomain)) {
            $subdomain = str_replace('.' . $rootDomain, '', $host);
            if ($subdomain !== 'www') {
                $tenant = Tenant::where('subdomain', $subdomain)->first();
            }
        }

        if (!$tenant) {
            abort(404, 'Tenant not found');
        }

        if ($tenant->status === 'suspended') {
            abort(403, 'This site is currently suspended.');
        }

        // Bind tenant globally
        app()->instance('tenant', $tenant);
        view()->share('tenant', $tenant);

        return $next($request);
    }
}
```

Register in `bootstrap/app.php`:

```php
->withMiddleware(function (Middleware $middleware) {
    $middleware->alias([
        'identify.tenant' => \App\Http\Middleware\IdentifyTenant::class,
        'landlord' => \App\Http\Middleware\EnsureLandlord::class,
        'tenant.owner' => \App\Http\Middleware\EnsureTenantOwner::class,
    ]);
})
```

### Step 2.4: Helper Function for Current Tenant

`app/helpers.php`:

```php
if (!function_exists('tenant')) {
    function tenant() {
        return app()->bound('tenant') ? app('tenant') : null;
    }
}
```

Register in `composer.json`:

```json
"autoload": {
    "files": ["app/helpers.php"]
}
```

Then run: `composer dump-autoload`

### Step 2.5: `BelongsToTenant` Trait (Auto-Scope)

`app/Traits/BelongsToTenant.php`:

```php
namespace App\Traits;

trait BelongsToTenant
{
    protected static function bootBelongsToTenant()
    {
        // Auto-fill tenant_id on create
        static::creating(function ($model) {
            if (tenant() && !$model->tenant_id) {
                $model->tenant_id = tenant()->id;
            }
        });

        // Auto-scope all queries
        static::addGlobalScope('tenant', function ($query) {
            if (tenant()) {
                $query->where($query->getModel()->getTable() . '.tenant_id', tenant()->id);
            }
        });
    }
}
```

Use in every tenant-owned model:

```php
class Product extends Model
{
    use BelongsToTenant;
    // ...
}
```

### Step 2.6: Route Files

`routes/web.php` (Landlord public + auth):

```php
// Marketing site (homepage, pricing, blog)
Route::get('/', [LandlordHomeController::class, 'index'])->name('home');
Route::get('/pricing', [LandlordHomeController::class, 'pricing']);
Route::get('/about', [LandlordHomeController::class, 'about']);

// Auth (signup creates tenant)
require __DIR__ . '/auth.php';
```

`routes/landlord.php`:

```php
Route::middleware(['auth', 'landlord'])->prefix('landlord')->name('landlord.')->group(function () {
    Route::get('/dashboard', [SuperAdminController::class, 'dashboard']);
    Route::resource('tenants', TenantManagementController::class);
    Route::resource('plans', PlanController::class);
    // ...
});
```

`routes/tenant.php`:

```php
Route::domain('{subdomain}.' . config('app.domain'))
    ->middleware('identify.tenant')
    ->group(function () {

        // Public landing page
        Route::get('/', [TenantPublicController::class, 'home'])->name('tenant.home');
        Route::get('/{slug}', [TenantPublicController::class, 'show'])->name('tenant.page');
        Route::post('/order', [TenantOrderController::class, 'store'])->name('tenant.order.store');

        // Tenant admin (requires login + tenant ownership)
        Route::middleware(['auth', 'tenant.owner'])->prefix('admin')->name('tenant.admin.')->group(function () {
            Route::get('/', [TenantDashboardController::class, 'index'])->name('dashboard');
            Route::resource('pages', PageController::class);
            Route::resource('products', ProductController::class);
            Route::resource('orders', OrderController::class);
            Route::get('/settings', [SettingsController::class, 'index'])->name('settings');
            Route::post('/settings', [SettingsController::class, 'update']);
        });
    });
```

Register in `bootstrap/app.php`:

```php
->withRouting(
    web: __DIR__.'/../routes/web.php',
    commands: __DIR__.'/../routes/console.php',
    health: '/up',
    then: function () {
        Route::middleware('web')->group(base_path('routes/landlord.php'));
        Route::middleware('web')->group(base_path('routes/tenant.php'));
    },
)
```

---

<a name="phase-3"></a>
## 🌐 Phase 3 — Landlord Frontend (Marketing Site)

This is the public site at `yoursaas.com` that sells YOUR SaaS.

### Pages to Build

| Route | Purpose |
|-------|---------|
| `/` | Hero, features, testimonials, CTA |
| `/pricing` | Plan comparison table |
| `/features` | Detailed feature list |
| `/about` | About your company |
| `/blog` | (optional) marketing blog |
| `/login` | Login page |
| `/register` | Signup → creates tenant |
| `/contact` | Contact form |

### Step 3.1: Layout Template

`resources/views/landlord/frontend/layout.blade.php`:

```blade
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>@yield('title', 'Build Your Landing Page in Minutes')</title>
    @vite(['resources/css/app.css', 'resources/js/app.js'])
</head>
<body class="font-sans antialiased">
    @include('landlord.frontend.partials.navbar')
    @yield('content')
    @include('landlord.frontend.partials.footer')
</body>
</html>
```

### Step 3.2: Signup Flow Creates Tenant

`app/Http/Controllers/Auth/RegisteredUserController.php`:

```php
public function store(Request $request)
{
    $request->validate([
        'name' => 'required|string|max:255',
        'business_name' => 'required|string|max:255',
        'subdomain' => ['required', 'alpha_dash', 'min:3', 'max:30', 'unique:tenants'],
        'email' => 'required|email|unique:users',
        'password' => 'required|confirmed|min:8',
    ]);

    DB::transaction(function () use ($request) {
        $user = User::create([
            'name' => $request->name,
            'email' => $request->email,
            'password' => bcrypt($request->password),
            'role' => 'tenant_owner',
        ]);

        $tenant = Tenant::create([
            'user_id' => $user->id,
            'name' => $request->business_name,
            'subdomain' => $request->subdomain,
            'plan_id' => Plan::where('slug', 'free')->first()->id,
            'status' => 'trial',
            'trial_ends_at' => now()->addDays(14),
        ]);

        $user->update(['tenant_id' => $tenant->id]);

        // Create default landing page
        $tenant->landingPages()->create([
            'title' => 'Welcome',
            'slug' => 'home',
            'is_homepage' => true,
            'status' => 'draft',
        ]);

        Auth::login($user);
    });

    return redirect("https://{$request->subdomain}." . config('app.domain') . "/admin");
}
```

---

<a name="phase-4"></a>
## 👑 Phase 4 — Landlord Admin Panel

Super admin (you) manages all tenants from `yoursaas.com/landlord`.

### Pages

| Route | Purpose |
|-------|---------|
| `/landlord/dashboard` | Stats: total tenants, MRR, active orders today |
| `/landlord/tenants` | List, search, filter tenants |
| `/landlord/tenants/{id}` | View tenant details, suspend/activate |
| `/landlord/plans` | CRUD plans |
| `/landlord/subscriptions` | View all subscriptions, payments |
| `/landlord/payments` | Payment logs |
| `/landlord/settings` | Platform-wide settings |

### Step 4.1: `EnsureLandlord` Middleware

```php
public function handle(Request $request, Closure $next)
{
    if (!auth()->check() || auth()->user()->role !== 'landlord') {
        abort(403);
    }
    return $next($request);
}
```

### Step 4.2: Dashboard Controller

```php
class SuperAdminController extends Controller
{
    public function dashboard()
    {
        return view('landlord.admin.dashboard', [
            'totalTenants' => Tenant::count(),
            'activeTenants' => Tenant::where('status', 'active')->count(),
            'trialTenants' => Tenant::where('status', 'trial')->count(),
            'mrr' => Subscription::where('status', 'active')
                        ->join('plans', 'plans.id', '=', 'subscriptions.plan_id')
                        ->sum('plans.price'),
            'todayOrders' => Order::whereDate('created_at', today())->count(),
            'recentTenants' => Tenant::latest()->take(10)->get(),
        ]);
    }
}
```

> **NOTE:** When querying `Order` from landlord side, you must bypass the global tenant scope:
> `Order::withoutGlobalScope('tenant')->whereDate(...)`

### Step 4.3: Admin Layout

`resources/views/landlord/admin/layout.blade.php` — Sidebar with: Dashboard, Tenants, Plans, Subscriptions, Payments, Settings, Logs.

---

<a name="phase-5"></a>
## 🛠️ Phase 5 — Tenant Admin Panel

Each merchant logs in at `theirsubdomain.yoursaas.com/admin` to manage their store.

### Sidebar Menu

```
📊 Dashboard
📄 Pages
   - All Pages
   - Page Builder
🛍️ Products
📦 Orders
   - All Orders
   - Pending
   - Shipped
👥 Customers
📈 Analytics
⚙️ Settings
   - General
   - Branding
   - Domain
   - Payment
   - Shipping
   - Notifications
👤 Account
   - Profile
   - Subscription
   - Billing
```

### Step 5.1: Tenant Dashboard Controller

```php
class TenantDashboardController extends Controller
{
    public function index()
    {
        return view('tenant.admin.dashboard', [
            'todayOrders' => Order::whereDate('created_at', today())->count(),
            'pendingOrders' => Order::where('status', 'pending')->count(),
            'todayRevenue' => Order::whereDate('created_at', today())
                                ->whereIn('status', ['confirmed','shipped','delivered'])
                                ->sum('total'),
            'totalProducts' => Product::count(),
            'recentOrders' => Order::latest()->take(10)->get(),
            'topProducts' => Product::withCount('orderItems')
                                ->orderByDesc('order_items_count')
                                ->take(5)->get(),
        ]);
    }
}
```

(Global scope auto-filters by current tenant — no manual `where('tenant_id', ...)` needed.)

### Step 5.2: Page Builder Approach (Without Livewire)

Use **AlpineJS + form-based editor**. Each section is a separate form on its own row.

`resources/views/tenant/admin/pages/edit.blade.php`:

```blade
<div x-data="{ sections: @json($page->sections) }">

  {{-- Section List --}}
  <div class="space-y-3">
    <template x-for="(section, idx) in sections" :key="section.id">
      <div class="border rounded-lg p-4 bg-white" :data-id="section.id">
        <div class="flex justify-between items-center">
          <span x-text="section.type" class="font-bold capitalize"></span>
          <div class="flex gap-2">
            <button @click="editSection(section)" class="text-blue-600">Edit</button>
            <button @click="toggleVisibility(section)" class="text-gray-600">
              <span x-text="section.is_visible ? '👁️ Visible' : '🙈 Hidden'"></span>
            </button>
            <button @click="deleteSection(section)" class="text-red-600">🗑</button>
          </div>
        </div>
      </div>
    </template>
  </div>

  {{-- Add Section Button --}}
  <button @click="$dispatch('open-add-section')"
          class="mt-4 w-full py-3 border-2 border-dashed rounded-lg">
    + Add Section
  </button>

  {{-- Add Section Modal (separate Blade component) --}}
  @include('tenant.admin.pages.partials.add-section-modal')
</div>

<script>
async function editSection(section) {
    // Open edit modal with form fields based on section.type
    window.location.href = `/admin/pages/{{ $page->id }}/sections/${section.id}/edit`;
}
async function deleteSection(section) {
    if (!confirm('Delete this section?')) return;
    await fetch(`/admin/sections/${section.id}`, {
        method: 'DELETE',
        headers: {'X-CSRF-TOKEN': '{{ csrf_token() }}'}
    });
    location.reload();
}
</script>
```

For drag-drop reordering, use **SortableJS** (vanilla JS):

```html
<script src="https://cdn.jsdelivr.net/npm/sortablejs@1.15.0/Sortable.min.js"></script>
<script>
new Sortable(document.getElementById('section-list'), {
    animation: 150,
    onEnd: async (e) => {
        const ids = [...e.to.children].map(el => el.dataset.id);
        await fetch('/admin/sections/reorder', {
            method: 'POST',
            headers: {
                'Content-Type': 'application/json',
                'X-CSRF-TOKEN': '{{ csrf_token() }}'
            },
            body: JSON.stringify({ ids })
        });
    }
});
</script>
```

### Step 5.3: Section Edit Forms (Per Section Type)

Each section type has its own edit form:

`resources/views/tenant/admin/sections/edit/hero.blade.php`:

```blade
<form method="POST" action="{{ route('tenant.admin.sections.update', $section) }}"
      enctype="multipart/form-data">
    @csrf @method('PUT')

    <label>Headline</label>
    <input type="text" name="content[headline]" value="{{ $section->content_json['headline'] ?? '' }}">

    <label>Subheadline</label>
    <textarea name="content[subheadline]">{{ $section->content_json['subheadline'] ?? '' }}</textarea>

    <label>Product Image</label>
    <input type="file" name="image">

    <label>CTA Button Text</label>
    <input type="text" name="content[cta_text]" value="{{ $section->content_json['cta_text'] ?? '' }}">

    <label>Old Price</label>
    <input type="number" name="content[old_price]">

    <label>New Price</label>
    <input type="number" name="content[new_price]">

    <button type="submit">Save Changes</button>
</form>
```

Similar separate forms for: video, benefits (repeater), reviews (repeater), order_form, faq, etc.

### Step 5.4: Save Section

```php
public function update(Request $request, PageSection $section)
{
    $this->authorize('update', $section); // policy check

    $content = $request->input('content', []);

    if ($request->hasFile('image')) {
        $content['image'] = $request->file('image')->store('sections', 'public');
    }

    $section->update([
        'content_json' => $content,
        'is_visible' => $request->boolean('is_visible', true),
    ]);

    return back()->with('success', 'Section updated!');
}
```

---

<a name="phase-6"></a>
## 🎨 Phase 6 — Tenant Landing Page (Dynamic)

The customer-facing page at `shefa.yoursaas.com`.

### Step 6.1: Public Controller

```php
class TenantPublicController extends Controller
{
    public function home()
    {
        $page = LandingPage::where('is_homepage', true)
                    ->where('status', 'published')
                    ->with(['sections' => fn($q) => $q->where('is_visible', true)->orderBy('sort_order')])
                    ->firstOrFail();

        return view('tenant.public.landing', compact('page'));
    }

    public function show($slug)
    {
        $page = LandingPage::where('slug', $slug)
                    ->where('status', 'published')
                    ->with('sections')
                    ->firstOrFail();

        return view('tenant.public.landing', compact('page'));
    }
}
```

### Step 6.2: Dynamic Landing Page Template

`resources/views/tenant/public/landing.blade.php`:

```blade
<!DOCTYPE html>
<html lang="bn">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>{{ $page->meta_title ?? $page->title }}</title>
    <meta name="description" content="{{ $page->meta_description }}">

    {{-- Tenant's Facebook Pixel --}}
    @if($page->facebook_pixel_id)
        @include('tenant.public.partials.fb-pixel', ['pixelId' => $page->facebook_pixel_id])
    @endif

    @vite(['resources/css/app.css'])
    <link href="https://fonts.googleapis.com/css2?family=Hind+Siliguri:wght@300..700&display=swap" rel="stylesheet">
</head>
<body class="font-bengali">

    {{-- Render sections dynamically --}}
    @foreach($page->sections as $section)
        @includeIf('tenant.public.sections.' . $section->type, [
            'data' => $section->content_json,
            'tenant' => $tenant
        ])
    @endforeach

</body>
</html>
```

### Step 6.3: Section Partials

`resources/views/tenant/public/sections/hero.blade.php`:

```blade
<section class="hero">
    <div class="hero-inner">
        <div>
            <h1>{{ $data['headline'] ?? '' }}</h1>
            <p>{{ $data['subheadline'] ?? '' }}</p>
            <div class="price">
                <span class="old">৳{{ $data['old_price'] ?? '' }}</span>
                <span class="new">৳{{ $data['new_price'] ?? '' }}</span>
            </div>
            <a href="#order" class="cta-btn">{{ $data['cta_text'] ?? 'অর্ডার করুন' }}</a>
        </div>
        <div>
            @if(!empty($data['image']))
                <img src="{{ asset('storage/' . $data['image']) }}" alt="">
            @endif
        </div>
    </div>
</section>
```

Build similar partials for: `video.blade.php`, `benefits.blade.php`, `reviews.blade.php`, `order_form.blade.php`, etc.

> 💡 **TIP:** Take the HTML I built earlier (`landing-page.html`) and break it into these section partials. The CSS goes into `resources/css/landing.css` compiled via Vite.

---

<a name="phase-7"></a>
## 📦 Phase 7 — Order Management

### Step 7.1: Order Submission (Public)

```php
class TenantOrderController extends Controller
{
    public function store(Request $request)
    {
        $validated = $request->validate([
            'customer_name' => 'required|string|max:255',
            'customer_phone' => 'required|regex:/^01[3-9]\d{8}$/',
            'shipping_address' => 'required|string|max:500',
            'items' => 'required|array|min:1',
            'items.*.product_id' => 'required|exists:products,id',
            'items.*.qty' => 'required|integer|min:1',
        ]);

        DB::transaction(function () use ($validated, &$order) {
            $items = collect($validated['items'])->map(function ($item) {
                $product = Product::findOrFail($item['product_id']);
                return [
                    'product' => $product,
                    'qty' => $item['qty'],
                    'line_total' => $product->price * $item['qty'],
                ];
            });

            $subtotal = $items->sum('line_total');
            $shipping = $this->calculateShipping($validated['district'] ?? null);

            $order = Order::create([
                'order_number' => 'ORD-' . strtoupper(tenant()->subdomain) . '-' . strtoupper(Str::random(6)),
                'customer_name' => $validated['customer_name'],
                'customer_phone' => $validated['customer_phone'],
                'shipping_address' => $validated['shipping_address'],
                'subtotal' => $subtotal,
                'shipping_charge' => $shipping,
                'total' => $subtotal + $shipping,
                'status' => 'pending',
                'payment_method' => 'cod',
                'payment_status' => 'unpaid',
            ]);

            foreach ($items as $i) {
                $order->items()->create([
                    'product_id' => $i['product']->id,
                    'product_name' => $i['product']->name,
                    'price' => $i['product']->price,
                    'qty' => $i['qty'],
                    'line_total' => $i['line_total'],
                ]);
            }

            // Send SMS confirmation (queued)
            SendOrderConfirmationSMS::dispatch($order);
        });

        return response()->json([
            'success' => true,
            'order_number' => $order->order_number,
            'message' => 'অর্ডার সফলভাবে সম্পন্ন হয়েছে!'
        ]);
    }
}
```

### Step 7.2: Order Statuses Flow

```
pending → confirmed → processing → shipped → delivered
            ↓
        cancelled / returned
```

### Step 7.3: Tenant Orders Dashboard

Features:
- Filter by status, date range, payment method
- Bulk actions (mark confirmed, mark shipped, export)
- Click order → detail view with customer info, items, timeline
- Update status with note
- Print invoice (PDF via dompdf)
- Push to courier (Pathao/Steadfast/RedX API)
- Send SMS to customer

### Step 7.4: Export Orders to CSV/Excel

```php
use Maatwebsite\Excel\Concerns\FromQuery;

class OrdersExport implements FromQuery {
    public function query() {
        return Order::query()->with('items');
    }
}

// Controller
public function export() {
    return Excel::download(new OrdersExport, 'orders.xlsx');
}
```

---

<a name="phase-8"></a>
## ⚙️ Phase 8 — App Settings & Customization

### Step 8.1: Settings Storage Pattern

Use the `tenant_settings` table as a **flexible key-value store** so you don't need to add columns for every new setting.

```php
// Helper on Tenant model
public function setting($key, $default = null) {
    $setting = $this->settings()->where('key', $key)->first();
    return $setting?->value ?? $default;
}

public function setSetting($key, $value) {
    $this->settings()->updateOrCreate(['key' => $key], ['value' => $value]);
}

public function settings() {
    return $this->hasMany(TenantSetting::class);
}
```

### Step 8.2: Settings Categories

#### A. **General**
- Business name, tagline
- Contact email, phone, address
- Default language (bn/en)
- Timezone

#### B. **Branding**
- Logo upload
- Favicon
- Primary color, accent color
- Custom font (optional)

#### C. **Domain**
- Subdomain (read-only, set at signup)
- Custom domain (input + DNS instructions)
- SSL status

#### D. **Payment**
- Cash on Delivery toggle
- bKash merchant number
- Nagad merchant number
- SSLCommerz API keys (encrypted)

#### E. **Shipping**
- Inside Dhaka charge
- Outside Dhaka charge
- Free shipping threshold
- Courier API credentials (Pathao, Steadfast)

#### F. **Notifications**
- SMS provider (BulkSMSBD / SSL Wireless) + API key
- Order confirmation SMS template
- Order status update template
- Email notifications toggle

#### G. **Tracking & Marketing**
- Facebook Pixel ID
- Google Analytics ID
- TikTok Pixel ID
- Conversion API access token

#### H. **Advanced**
- Custom CSS injection
- Custom JS injection (header/footer)
- Webhook URLs

### Step 8.3: Settings Form Example

`resources/views/tenant/admin/settings/general.blade.php`:

```blade
<form method="POST" action="{{ route('tenant.admin.settings.update') }}"
      enctype="multipart/form-data">
    @csrf
    <input type="hidden" name="category" value="general">

    <div class="space-y-4">
        <div>
            <label>Business Name</label>
            <input name="settings[business_name]"
                   value="{{ tenant()->setting('business_name') }}">
        </div>

        <div>
            <label>Tagline</label>
            <input name="settings[tagline]"
                   value="{{ tenant()->setting('tagline') }}">
        </div>

        <div>
            <label>Contact Phone</label>
            <input name="settings[contact_phone]"
                   value="{{ tenant()->setting('contact_phone') }}">
        </div>

        <div>
            <label>Logo</label>
            <input type="file" name="logo">
            @if(tenant()->logo)
                <img src="{{ asset('storage/' . tenant()->logo) }}" class="h-16 mt-2">
            @endif
        </div>
    </div>

    <button type="submit" class="btn-primary mt-6">Save Settings</button>
</form>
```

### Step 8.4: Settings Controller

```php
public function update(Request $request)
{
    $tenant = tenant();

    if ($request->hasFile('logo')) {
        $path = $request->file('logo')->store('logos', 'public');
        $tenant->update(['logo' => $path]);
    }

    foreach ($request->input('settings', []) as $key => $value) {
        $tenant->setSetting($key, $value);
    }

    return back()->with('success', 'Settings updated successfully!');
}
```

---

<a name="phase-9"></a>
## 💳 Phase 9 — Plans & Billing (SSLCommerz)

### Step 9.1: Plan Limits Enforcement Middleware

```php
class CheckPlanLimits
{
    public function handle($request, Closure $next, $resource)
    {
        $tenant = tenant();
        $plan = $tenant->plan;

        $count = match($resource) {
            'pages' => $tenant->landingPages()->count(),
            'products' => $tenant->products()->count(),
            'orders' => $tenant->orders()->whereMonth('created_at', now()->month)->count(),
        };

        $max = match($resource) {
            'pages' => $plan->max_pages,
            'products' => $plan->max_products,
            'orders' => $plan->max_orders_per_month,
        };

        if ($max !== null && $count >= $max) {
            return back()->with('error', "You've reached your {$resource} limit. Please upgrade your plan.");
        }

        return $next($request);
    }
}
```

### Step 9.2: SSLCommerz Integration

```bash
composer require shipu/sslcommerz-laravel
```

Settings UI for tenant to upgrade their plan, redirect to SSLCommerz, handle callback, mark subscription active.

---

<a name="phase-10"></a>
## 🚀 Phase 10 — Deployment

### Recommended: Hetzner CX22 (€4.5/mo) or DigitalOcean Droplet ($6/mo)

### Stack
- Ubuntu 22.04
- Nginx
- PHP 8.3 FPM
- MySQL 8
- Supervisor (for queue worker)
- Certbot (Let's Encrypt SSL)
- Cloudflare (DNS + CDN)

### Wildcard SSL Setup

```bash
sudo certbot certonly --manual --preferred-challenges=dns \
  -d yoursaas.com -d *.yoursaas.com
```

### Nginx Config (Catch all subdomains)

```nginx
server {
    listen 443 ssl http2;
    server_name yoursaas.com *.yoursaas.com;

    ssl_certificate /etc/letsencrypt/live/yoursaas.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/yoursaas.com/privkey.pem;

    root /var/www/saas-landing/public;
    index index.php;

    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    location ~ \.php$ {
        fastcgi_pass unix:/var/run/php/php8.3-fpm.sock;
        fastcgi_index index.php;
        include fastcgi_params;
        fastcgi_param SCRIPT_FILENAME $realpath_root$fastcgi_script_name;
    }
}
```

### Cron + Queue (No Redis)

```bash
* * * * * cd /var/www/saas-landing && php artisan schedule:run >> /dev/null 2>&1
```

Supervisor config for queue worker:
```ini
[program:saas-queue]
process_name=%(program_name)s_%(process_num)02d
command=php /var/www/saas-landing/artisan queue:work database --tries=3 --timeout=90
autostart=true
autorestart=true
user=www-data
numprocs=2
```

### Custom Domains (for Growth+ tenants)

When tenant adds `mybrand.com`:
1. They point CNAME to `cname.yoursaas.com`
2. You provision SSL via Caddy or use Cloudflare for SaaS

---

<a name="bd-integrations"></a>
## 🇧🇩 Bangladesh-Specific Integrations

### SMS Providers
- **BulkSMSBD** — cheapest, simple HTTP API
- **SSL Wireless** — most reliable, official telco partner
- **Alpha SMS** — good middle ground

### Couriers (with API)
- **Pathao Courier** — most popular in Dhaka
- **Steadfast Courier** — covers all 64 districts
- **RedX** — newer but growing
- **Sundarban** — traditional, nationwide

### Payment Gateways
- **SSLCommerz** ⭐ recommended — handles ALL local methods (bKash, Nagad, Rocket, cards) with one integration
- **bKash Tokenized Checkout** — direct bKash if needed
- **Nagad Payment Gateway**

### Sample Order SMS Template (Bangla)
```
আসসালামু আলাইকুম {name},
আপনার অর্ডার #{order_number} পেয়েছি।
মোট: ৳{total}
ডেলিভারি: ৩-৫ দিন
যোগাযোগ: {tenant_phone}
- {tenant_name}
```

---

## ✅ Final Build Order (Practical Roadmap)

**Month 1:**
1. ✅ Setup + Auth + Subdomain routing (Phase 1-2)
2. ✅ Landlord marketing site (Phase 3)
3. ✅ Tenant signup flow

**Month 2:**
4. ✅ Tenant admin: products + orders (Phase 5, 7)
5. ✅ Static landing page rendering (Phase 6)
6. ✅ Order capture + COD

**Month 3:**
7. ✅ Page builder: Hero, Video, Benefits, Reviews sections (Phase 5.2)
8. ✅ Settings page (Phase 8)
9. ✅ SMS integration

**Month 4:**
10. ✅ Plans + SSLCommerz billing (Phase 9)
11. ✅ Landlord admin panel (Phase 4)
12. ✅ Production deployment (Phase 10)

**Month 5+:**
- Custom domains
- Courier API integration
- Analytics dashboard
- Facebook Pixel + CAPI
- Mobile app (future)

---

## 🎯 MVP Launch Checklist

Before going live, ensure these work:
- [ ] User can signup and get a subdomain instantly
- [ ] Default landing page is created automatically
- [ ] User can edit Hero section text/image from admin
- [ ] User can add products
- [ ] Customer can place an order via the public page
- [ ] Tenant receives the order in their dashboard
- [ ] Tenant can update order status
- [ ] SMS goes to customer on order confirmation
- [ ] Tenant can change branding (logo, colors)
- [ ] Tenant can add Facebook Pixel ID
- [ ] You (landlord) can see all tenants in super admin

---

## 💡 Pro Tips

1. **Don't over-engineer the page builder.** Start with form-based section editing. Add drag-drop later.
2. **Cache rendered landing pages** using Laravel's `Cache::remember()` with a 5-min TTL — uses file driver, no Redis needed.
3. **Use database transactions** for order creation to prevent partial saves.
4. **Always test the global tenant scope** — write a test that creates 2 tenants and ensures one can't see the other's data.
5. **Soft deletes everywhere** (`SoftDeletes` trait) — never lose data.
6. **Activity log** — log every significant action; it'll save your debugging time.
7. **Backups** — run daily `mysqldump` to S3/Spaces. Use `spatie/laravel-backup`.

---

## 🔗 Useful Packages

| Package | Use |
|---------|-----|
| `spatie/laravel-permission` | Roles & permissions |
| `spatie/laravel-medialibrary` | Image uploads with conversions |
| `spatie/laravel-backup` | Auto database backups |
| `spatie/laravel-activitylog` | Track all changes |
| `maatwebsite/excel` | Order export |
| `barryvdh/laravel-dompdf` | Invoice PDFs |
| `intervention/image` | Image optimization |
| `propaganistas/laravel-phone` | BD phone validation |
| `shipu/sslcommerz-laravel` | Payment gateway |

---

**Built with ❤️ for Bangladeshi SaaS founders. Now go build it!** 🚀
