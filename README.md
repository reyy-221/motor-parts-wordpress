# 🚗 Motor Parts WordPress E-Commerce Store

Website e-commerce untuk penjualan spare part motor, terinspirasi dari ESR Motor Parts.

## 📋 Daftar Isi
- [Fitur](#fitur)
- [Instalasi](#instalasi)
- [Struktur Project](#struktur-project)
- [Setup Database](#setup-database)
- [Plugins Required](#plugins-required)
- [Theme Customization](#theme-customization)

## ✨ Fitur

- ✅ WooCommerce Integration
- ✅ Advanced Product Filtering (Brand, Category, Price)
- ✅ Vehicle Compatibility Filter (Tahun, Merk, Model)
- ✅ Product Comparison
- ✅ Advanced Search
- ✅ Shopping Cart & Checkout
- ✅ Multiple Payment Gateway (Stripe, PayPal, Transfer Bank)
- ✅ Inventory Management
- ✅ Customer Reviews & Ratings
- ✅ Mobile Responsive
- ✅ SEO Optimized
- ✅ Admin Dashboard

## 🔧 Instalasi

### Requirements
- WordPress 6.0+
- PHP 7.4+
- MySQL 5.7+
- WooCommerce 7.0+

### Step 1: Clone Repository
```bash
git clone https://github.com/reyy-221/motor-parts-wordpress.git
cd motor-parts-wordpress
```

### Step 2: Install WordPress
1. Download WordPress dari wordpress.org
2. Setup di hosting Anda
3. Install WooCommerce plugin

### Step 3: Upload Custom Files
```bash
# Copy custom plugin ke wp-content/plugins/
cp -r plugins/motor-parts-plugin wp-content/plugins/

# Copy custom theme ke wp-content/themes/
cp -r themes/motor-parts-child-theme wp-content/themes/
```

### Step 4: Activate Plugin & Theme
1. Login ke WordPress Admin
2. Activate "Motor Parts Plugin"
3. Set "Motor Parts Child Theme" sebagai active theme

### Step 5: Import Sample Data
1. Go to WordPress Admin → Tools → Import
2. Import sample-products.xml

## 📁 Struktur Project

```
motor-parts-wordpress/
├── plugins/
│   └── motor-parts-plugin/
│       ├── motor-parts-plugin.php (Main plugin file)
│       ├── includes/
│       │   ├── class-vehicle-filter.php
│       │   ├── class-product-filter.php
│       │   └── class-admin-settings.php
│       ├── admin/
│       │   └── settings-page.php
│       └── assets/
│           ├── css/
│           │   └── style.css
│           └── js/
│               └── filter.js
├── themes/
│   └── motor-parts-child-theme/
│       ├── style.css
│       ├── functions.php
│       ├── template-parts/
│       │   ├── hero-banner.php
│       │   ├── product-filters.php
│       │   └── product-grid.php
│       ├── woocommerce/
│       │   ├── archive-product.php
│       │   └── single-product.php
│       └── assets/
│           ├── css/
│           └── js/
├── database/
│   ├── sample-products.xml
│   ├── categories.json
│   └── schema.sql
├── docs/
│   ├── SETUP.md
│   ├── API.md
│   └── CUSTOMIZATION.md
└── README.md
```

## 🗄️ Setup Database

### Import Sample Categories
File: `database/categories.json`

Kategori produk:
- Engine Parts
- Suspension & Steering
- Brakes & Cooling
- Transmission & Drivetrain
- Accessories
- Filters & Fluids
- Electrical Components

### Import Sample Products
File: `database/sample-products.xml`

Gunakan WordPress Import Tool untuk import sample products.

## 📦 Plugins Required

### Wajib:
1. **WooCommerce** - E-commerce platform
2. **Motor Parts Plugin** - Custom plugin (included)

### Recommended:
1. **Elementor** - Page builder
2. **Rank Math** - SEO optimization
3. **WP Rocket** - Performance optimization
4. **Wordfence** - Security
5. **Yith WooCommerce Product Add-ons** - Product options
6. **Yith WooCommerce Compare** - Product comparison

### Optional:
1. **MailChimp** - Email marketing
2. **Google Analytics** - Analytics

## 🎨 Theme Customization

### Warna & Branding
Edit file: `themes/motor-parts-child-theme/style.css`

```css
:root {
  --primary-color: #1f2937;
  --secondary-color: #ff6b35;
  --text-color: #111827;
  --bg-color: #ffffff;
}
```

### Homepage
Edit: `themes/motor-parts-child-theme/front-page.php`

### Product Template
Edit: `themes/motor-parts-child-theme/woocommerce/single-product.php`

## 🔌 API Integration

### Payment Gateway Setup
Edit: `plugins/motor-parts-plugin/includes/class-payment-gateway.php`

Supported:
- Stripe
- PayPal
- Manual Transfer

### Shipping Configuration
Edit: `plugins/motor-parts-plugin/includes/class-shipping.php`

## 📖 Dokumentasi Lengkap
- [Setup Guide](./docs/SETUP.md)
- [API Documentation](./docs/API.md)
- [Customization Guide](./docs/CUSTOMIZATION.md)

## 🚀 Deployment

### Production Checklist:
- [ ] Setup SSL Certificate
- [ ] Configure Backups
- [ ] Enable Caching (W3 Total Cache)
- [ ] Setup CDN
- [ ] Configure Email
- [ ] Test Payment Gateway
- [ ] Optimize Images
- [ ] Setup Security (Wordfence)

## 📞 Support

Untuk pertanyaan & support, hubungi tim development.

## 📄 License

MIT License - see LICENSE file for details

---

**Made with ❤️ for Motor Parts E-Commerce**
