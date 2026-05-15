# Online Shopping Portal (PHP & MySQL)

A full-featured e-commerce web application with a customer-facing storefront and a separate admin panel.

---

## Features

**Storefront**
- User registration & login
- Product browsing by category / subcategory
- Product search
- Shopping cart & wishlist
- Checkout with address management
- Order tracking & order history
- Password recovery

**Admin Panel** (`/shopping/admin`)
- Dashboard with sales overview
- Product & category management (add / edit / delete with images)
- Order management (pending → packed → dispatched → in-transit → delivered / cancelled)
- User management & logs
- Sales reports & date-range reports

---

## Tech Stack

| Layer    | Technology |
|----------|------------|
| Backend  | PHP 7.4+ |
| Database | MySQL 5.7+ / MariaDB |
| Frontend | Bootstrap 3 / Bootstrap 5, jQuery |
| Server   | Apache / Nginx (XAMPP / WAMP / LAMP) |

---

## Local Setup

### 1. Clone the repository

```bash
git clone https://github.com/your-username/online-shopping-portal.git
cd online-shopping-portal
```

### 2. Copy the project into your web server root

```bash
# XAMPP (Windows / macOS)
cp -r shopping /Applications/XAMPP/htdocs/
# or for WAMP: cp -r shopping C:/wamp64/www/
# or for LAMP: sudo cp -r shopping /var/www/html/
```

### 3. Configure the database

Copy the example environment file and fill in your credentials:

```bash
cp .env.example .env
# Edit .env with your DB_SERVER, DB_USER, DB_PASS, DB_NAME
```

> **How credentials are loaded:** `shopping/includes/config.php` reads from PHP environment variables via `getenv()`. Set them in your `.env`, your web server's virtual host config, or a hosting control panel.
>
> **Quick local override:** If you don't want to set env vars, you can temporarily edit `config.php` directly — but **never commit credentials**.

### 4. Import the database

Open **phpMyAdmin** → Create a database named `shopping` → Import `shopping.sql`.

```bash
# Or from the command line:
mysql -u root -p -e "CREATE DATABASE shopping;"
mysql -u root -p shopping < shopping.sql
```

### 5. Run the app

| URL | Purpose |
|-----|---------|
| `http://localhost/shopping` | Customer storefront |
| `http://localhost/shopping/admin` | Admin panel |

---

## Default Login Credentials

> ⚠️ **Change these immediately after first login.**

**Customer account**

| Field    | Value |
|----------|-------|
| Email    | johndeo@gmail.com |
| Password | Test@123 |

**Admin account**

| Field    | Value |
|----------|-------|
| Username | admin |
| Password | Test@123 |

---

## Project Structure

```
online-shopping-portal/
├── shopping/               # Main application
│   ├── includes/           # Shared PHP components (header, footer, config)
│   ├── assets/             # CSS, JS, fonts, images
│   ├── admin/              # Admin panel
│   │   ├── include/        # Admin-specific includes
│   │   ├── assets/         # Admin assets & plugins
│   │   └── productimages/  # Uploaded product images (git-ignored)
│   └── *.php               # Page controllers
├── shopping.sql            # Database schema + seed data
├── .env.example            # Environment variable template
├── .gitignore
└── README.md
```

---

## Security Notes

This project is intended as a **learning/portfolio project**. Before deploying to production, address the following:

- [ ] Replace `md5()` password hashing with `password_hash()` / `password_verify()`
- [ ] Use **prepared statements** (PDO or `mysqli_prepare`) to prevent SQL injection
- [ ] Enable HTTPS and set secure/HttpOnly cookie flags
- [ ] Remove `error_reporting(0)` in production; log errors server-side instead
- [ ] Replace hardcoded `http://localhost/` links in templates
- [ ] Add CSRF protection to all forms
- [ ] Restrict file upload types and sizes in the admin product image upload

---

## Contributing

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/my-feature`
3. Commit your changes: `git commit -m "Add my feature"`
4. Push: `git push origin feature/my-feature`
5. Open a Pull Request

---

## License

This project is open-source and available under the [MIT License](LICENSE).
