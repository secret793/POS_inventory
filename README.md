# sikapa.org - POS & Inventory Management System

<div align="center">
  <img src="public/images/logo-logo.jpg" alt="sikapa.org Logo" width="200"/>
  
  [![Laravel](https://img.shields.io/badge/Laravel-10.x-red.svg)](https://laravel.com)
  [![Vue.js](https://img.shields.io/badge/Vue.js-2.6-green.svg)](https://vuejs.org)
  [![PHP](https://img.shields.io/badge/PHP-8.1+-blue.svg)](https://php.net)
  [![License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
</div>

## 📋 Table of Contents
- [Overview](#overview)
- [Features](#features)
- [Technology Stack](#technology-stack)
- [System Requirements](#system-requirements)
- [Installation](#installation)
  - [Local Installation](#local-installation)
  - [VPS/Production Installation](#vpsproduction-installation)
- [Configuration](#configuration)
- [API Documentation](#api-documentation)
- [Module Structure](#module-structure)
- [Contributing](#contributing)
- [Support](#support)

## 🎯 Overview

sikapa.org is a comprehensive POS (Point of Sale) and Inventory Management System built with Laravel and Vue.js. It provides businesses with powerful tools to manage sales, inventory, customers, suppliers, and generate detailed reports. The system supports multiple warehouses, payment methods, and includes advanced features like recurring invoices and real-time notifications.

### Key Capabilities
- 🏪 **Multi-Warehouse Management** - Manage inventory across multiple locations
- 💰 **POS System** - Fast and intuitive point of sale interface
- 📊 **Advanced Reporting** - Comprehensive sales, inventory, and financial reports
- 🌍 **Multi-Language Support** - Database-powered translation system
- 📱 **SMS & Email Notifications** - Automated customer communications
- 🔄 **Recurring Invoices** - Automated invoice generation and delivery
- 👥 **HRM Module** - Employee management, attendance, payroll
- 📦 **Stock Management** - Real-time inventory tracking and alerts

## ✨ Features

### Version 5.0 Highlights

✅ **Dynamic Appearance Settings**
- Customize logo, favicon, and page title without code changes
- Full branding control from admin panel

🌐 **Database-Powered Translations**
- Add and manage languages directly from admin interface
- No coding required for new language additions

🔁 **Recurring Invoices**
- Automatically generate and send invoices at scheduled intervals
- Customizable billing cycles

📲 **SMS Gateway Integration**
- Termii SMS Gateway support
- Twilio SMS support
- Nexmo SMS support

📦 **Enhanced Inventory Features**
- Category filter in count stock
- Opening stock import via Excel
- Low stock alerts
- Barcode generation

📊 **Comprehensive Reports**
- Sales by category and brand
- Payment method breakdowns
- Customer and supplier reports
- Error logs for communication failures
- SMS delivery status tracking

💳 **Payment Management**
- Multiple payment methods (Cash, Card, Transfer, Cheque)
- Stripe payment gateway integration
- Payment history tracking

🛒 **E-commerce Ready**
- Customer portal module
- Online ordering capabilities
- Product catalog management

## 🛠 Technology Stack

### Backend
- **Framework:** Laravel 10.x
- **Language:** PHP 8.1+
- **Authentication:** Laravel Passport (OAuth2)
- **Database:** MySQL 5.7+ / MariaDB
- **PDF Generation:** DomPDF
- **Excel Export/Import:** Maatwebsite Excel
- **Image Processing:** Intervention Image
- **SMS Gateways:** Twilio, Nexmo, Termii, Infobip

### Frontend
- **Framework:** Vue.js 2.6
- **UI Components:** Bootstrap Vue
- **State Management:** Vuex
- **HTTP Client:** Axios
- **Form Validation:** VeeValidate
- **Charts:** ECharts
- **PDF Generation:** jsPDF

### Additional Technologies
- **Module System:** nWidart Laravel Modules
- **Task Scheduling:** Laravel Scheduler
- **Queue Management:** Laravel Queue
- **Real-time Features:** Laravel Broadcasting
- **Payment Gateway:** Stripe

## 📦 System Requirements

### Minimum Requirements
- **PHP:** 8.1 or higher
- **MySQL:** 5.7+ or MariaDB 10.3+
- **Composer:** Latest version
- **Node.js:** 14.x or 16.x (for asset compilation)
- **NPM/Yarn:** Latest version
- **Web Server:** Apache 2.4+ or Nginx 1.18+
- **PHP Extensions:**
  - OpenSSL
  - PDO
  - Mbstring
  - Tokenizer
  - XML
  - Ctype
  - JSON
  - BCMath
  - Fileinfo
  - GD or Imagick

### Recommended VPS Specifications
- **CPU:** 2+ cores
- **RAM:** 2GB minimum, 4GB+ recommended
- **Storage:** 20GB+ SSD
- **Bandwidth:** Unmetered or 1TB+

## 🚀 Installation

### Local Installation (Development)

1. **Clone the repository**
```bash
git clone https://github.com/secret793/POS_inventory.git
cd POS_inventory
```

2. **Install PHP dependencies**
```bash
composer install
```

3. **Install Node.js dependencies**
```bash
npm install
```

4. **Configure environment**
```bash
cp .env.example .env
php artisan key:generate
```

5. **Configure database in `.env`**
```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=falconpos
DB_USERNAME=root
DB_PASSWORD=your_password
```

6. **Run the setup wizard**
```bash
php artisan serve
```
Navigate to `http://127.0.0.1:8000/setup` and follow the installation wizard.

### VPS/Production Installation

#### Step 1: Server Preparation

**Update system packages**
```bash
sudo apt update && sudo apt upgrade -y
```

**Install required packages**
```bash
sudo apt install -y software-properties-common
sudo add-apt-repository ppa:ondrej/php
sudo apt update
```

**Install PHP 8.1 and extensions**
```bash
sudo apt install -y php8.1 php8.1-fpm php8.1-mysql php8.1-xml php8.1-mbstring \
php8.1-curl php8.1-zip php8.1-gd php8.1-bcmath php8.1-intl php8.1-cli
```

**Install MySQL**
```bash
sudo apt install -y mysql-server
sudo mysql_secure_installation
```

**Install Nginx**
```bash
sudo apt install -y nginx
```

**Install Composer**
```bash
curl -sS https://getcomposer.org/installer | php
sudo mv composer.phar /usr/local/bin/composer
```

**Install Node.js and NPM**
```bash
curl -fsSL https://deb.nodesource.com/setup_16.x | sudo -E bash -
sudo apt install -y nodejs
```

#### Step 2: Application Deployment

**Clone repository**
```bash
cd /var/www
sudo git clone https://github.com/secret793/POS_inventory.git sikapa
cd sikapa
```

**Set permissions**
```bash
sudo chown -R www-data:www-data /var/www/sikapa
sudo chmod -R 755 /var/www/sikapa
sudo chmod -R 775 /var/www/sikapa/storage
sudo chmod -R 775 /var/www/sikapa/bootstrap/cache
```

**Install dependencies**
```bash
composer install --optimize-autoloader --no-dev
npm install --production
npm run prod
```

**Configure environment**
```bash
cp .env.example .env
php artisan key:generate
```

**Create database**
```bash
sudo mysql -u root -p
```
```sql
CREATE DATABASE falconpos CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'sikapa_user'@'localhost' IDENTIFIED BY 'strong_password_here';
GRANT ALL PRIVILEGES ON falconpos.* TO 'sikapa_user'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```

**Update `.env` with database credentials**
```env
APP_NAME="sikapa.org"
APP_ENV=production
APP_DEBUG=false
APP_URL=https://yourdomain.com

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=falconpos
DB_USERNAME=sikapa_user
DB_PASSWORD=strong_password_here
```

#### Step 3: Nginx Configuration

**Create Nginx configuration**
```bash
sudo nano /etc/nginx/sites-available/sikapa
```

**Add configuration:**
```nginx
server {
    listen 80;
    server_name yourdomain.com www.yourdomain.com;
    root /var/www/sikapa/public;

    add_header X-Frame-Options "SAMEORIGIN";
    add_header X-Content-Type-Options "nosniff";

    index index.php;

    charset utf-8;

    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    location = /favicon.ico { access_log off; log_not_found off; }
    location = /robots.txt  { access_log off; log_not_found off; }

    error_page 404 /index.php;

    location ~ \.php$ {
        fastcgi_pass unix:/var/run/php/php8.1-fpm.sock;
        fastcgi_param SCRIPT_FILENAME $realpath_root$fastcgi_script_name;
        include fastcgi_params;
    }

    location ~ /\.(?!well-known).* {
        deny all;
    }

    client_max_body_size 100M;
}
```

**Enable site**
```bash
sudo ln -s /etc/nginx/sites-available/sikapa /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl restart nginx
```

#### Step 4: SSL Certificate (Let's Encrypt)

```bash
sudo apt install -y certbot python3-certbot-nginx
sudo certbot --nginx -d yourdomain.com -d www.yourdomain.com
```

#### Step 5: Complete Installation

Navigate to `https://yourdomain.com/setup` and complete the installation wizard.

#### Step 6: Configure Laravel Scheduler (Cron Jobs)

```bash
sudo crontab -e -u www-data
```

Add:
```
* * * * * cd /var/www/sikapa && php artisan schedule:run >> /dev/null 2>&1
```

#### Step 7: Configure Queue Worker (Optional)

```bash
sudo nano /etc/systemd/system/sikapa-worker.service
```

Add:
```ini
[Unit]
Description=sikapa Queue Worker
After=network.target

[Service]
User=www-data
Group=www-data
Restart=always
ExecStart=/usr/bin/php /var/www/sikapa/artisan queue:work --sleep=3 --tries=3

[Install]
WantedBy=multi-user.target
```

Enable and start:
```bash
sudo systemctl enable sikapa-worker
sudo systemctl start sikapa-worker
```

## ⚙️ Configuration

### Environment Variables

Key configuration options in `.env`:

```env
# Application
APP_NAME="sikapa.org"
APP_ENV=production
APP_DEBUG=false
APP_URL=https://yourdomain.com

# Database
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=falconpos
DB_USERNAME=root
DB_PASSWORD=

# Mail Configuration
MAIL_MAILER=smtp
MAIL_HOST=smtp.mailtrap.io
MAIL_PORT=2525
MAIL_USERNAME=null
MAIL_PASSWORD=null
MAIL_ENCRYPTION=null
MAIL_FROM_ADDRESS=noreply@sikapa.org
MAIL_FROM_NAME="${APP_NAME}"

# SMS Gateways
TWILIO_SID=your_twilio_sid
TWILIO_TOKEN=your_twilio_token
TWILIO_FROM=your_twilio_number

NEXMO_KEY=your_nexmo_key
NEXMO_SECRET=your_nexmo_secret

TERMI_KEY=your_termii_key
TERMI_SECRET=your_termii_secret
TERMI_SENDER=your_sender_id

# Payment Gateway
STRIPE_KEY=your_stripe_public_key
STRIPE_SECRET=your_stripe_secret_key
```

### Cache Configuration

**Optimize for production:**
```bash
php artisan config:cache
php artisan route:cache
php artisan view:cache
```

**Clear cache:**
```bash
php artisan cache:clear
php artisan config:clear
php artisan route:clear
php artisan view:clear
```

## 📡 API Documentation

### Authentication

The API uses Laravel Passport for OAuth2 authentication.

**Base URL:** `https://yourdomain.com/api`

**Authentication Header:**
```
Authorization: Bearer {access_token}
```

### Authentication Endpoints

#### Login
```http
POST /login
Content-Type: application/json

{
  "email": "admin@example.com",
  "password": "password"
}

Response:
{
  "sikapa_token": "access_token_here",
  "username": "admin",
  "status": true
}
```

#### Logout
```http
POST /logout
Authorization: Bearer {access_token}

Response:
"success"
```

### Core API Endpoints

#### Products
- `GET /api/products` - List all products
- `GET /api/products/{id}` - Get product details
- `POST /api/products` - Create product
- `PUT /api/products/{id}` - Update product
- `DELETE /api/products/{id}` - Delete product
- `GET /api/Products/Barcode/{barcode}` - Search by barcode

#### Sales
- `GET /api/sales` - List sales
- `POST /api/sales` - Create sale
- `GET /api/sales/{id}` - Get sale details
- `PUT /api/sales/{id}` - Update sale
- `DELETE /api/sales/{id}` - Delete sale
- `GET /api/sales/payment/{id}` - Get sale payments

#### Customers
- `GET /api/customers` - List customers
- `POST /api/customers` - Create customer
- `GET /api/customers/{id}` - Get customer details
- `PUT /api/customers/{id}` - Update customer
- `DELETE /api/customers/{id}` - Delete customer

#### Suppliers
- `GET /api/providers` - List suppliers
- `POST /api/providers` - Create supplier
- `GET /api/providers/{id}` - Get supplier details
- `PUT /api/providers/{id}` - Update supplier
- `DELETE /api/providers/{id}` - Delete supplier

#### Purchases
- `GET /api/purchases` - List purchases
- `POST /api/purchases` - Create purchase
- `GET /api/purchases/{id}` - Get purchase details
- `PUT /api/purchases/{id}` - Update purchase
- `DELETE /api/purchases/{id}` - Delete purchase

#### Inventory
- `GET /api/adjustments` - List adjustments
- `POST /api/adjustments` - Create adjustment
- `GET /api/transfers` - List transfers
- `POST /api/transfers` - Create transfer

#### Reports
- `GET /api/report/sales` - Sales report
- `GET /api/report/purchases` - Purchase report
- `GET /api/report/stock` - Stock report
- `GET /api/report/customers` - Customer report
- `GET /api/report/providers` - Supplier report
- `GET /api/report/profit-and-loss` - P&L report

#### Settings
- `GET /api/settings` - Get system settings
- `PUT /api/settings` - Update settings
- `GET /api/get-logo-setting` - Get logo configuration

### API Rate Limiting

The API is rate-limited to 60 requests per minute per user.

## 📁 Module Structure

The application follows Laravel's modular architecture:

```
app/
├── Console/          # Artisan commands
├── Exceptions/       # Exception handlers
├── Exports/          # Excel export classes
├── Http/
│   ├── Controllers/  # API & Web controllers
│   └── Middleware/   # Custom middleware
├── Mail/             # Email templates
├── Models/           # Eloquent models
├── Policies/         # Authorization policies
└── utils/            # Helper utilities

Modules/              # Modular features
├── Settings/
├── Products/
├── Sales/
└── ...

resources/
├── src/
│   ├── views/        # Vue components
│   ├── store/        # Vuex store
│   ├── router.js     # Vue router
│   └── plugins/      # Vue plugins
└── views/            # Blade templates

database/
├── migrations/       # Database migrations
└── seeders/          # Database seeders

routes/
├── api.php           # API routes
└── web.php           # Web routes
```

## 🤝 Contributing

We welcome contributions! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

### Code Standards
- Follow PSR-12 coding standards for PHP
- Use Vue.js best practices
- Write clear commit messages
- Add tests for new features
- Update documentation as needed

## 📞 Support

- **Website:** [sikapa.org](https://sikapa.org)
- **GitHub Issues:** [Report a bug](https://github.com/secret793/POS_inventory/issues)
- **Email:** support@sikapa.org

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- Laravel Framework
- Vue.js Community
- All contributors and supporters

---

<div align="center">
  Made with ❤️ by sikapa.org
  
  ⭐ Star us on GitHub if you find this project useful!
</div>

+ Updated the documentation for better clarity.
+ Resolved several other bugs to improve performance and stability.