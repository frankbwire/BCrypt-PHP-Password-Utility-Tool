# PHP Password Utility Tool

A simple PHP-based utility for generating secure password hashes and verifying passwords against existing hashes using PHP's built-in password hashing functions.

---

## Features

- Generate secure BCrypt password hashes
- Verify plain text passwords against existing hashes
- Simple and responsive Bootstrap 5 interface
- Lightweight and easy to use
- No database required

---

## Technologies Used

- PHP
- Bootstrap 5
- BCrypt Password Hashing

---

## How It Works

### Generate Password Hash

The application generates a secure BCrypt hash using:

```php
password_hash($plain_text, PASSWORD_DEFAULT);
```

### Verify Password

The application verifies passwords using:

```php
password_verify($plain_text, $existing_hash);
```

---

## Installation

### 1. Create Project Folder

```bash
mkdir password-utility
```

### 2. Save the File

Save the PHP code as:

```text
index.php
```

### 3. Run Local PHP Server

```bash
php -S localhost:8000
```

### 4. Open in Browser

```text
http://localhost:8000
```

---

## Requirements

- PHP 7.4 or higher
- Modern web browser
- Internet connection (Bootstrap CDN)

---

## Project Structure

```text
password-utility/
│
└── index.php
```

---

## Security Notes

- Password hashes cannot be reversed or decoded.
- BCrypt automatically salts passwords for better security.
- Never store plain text passwords in a database.

---

## Example Hash

```text
$2y$10$EixZaYVK1fsbw1ZfbX3OXePaWxn96p36cK8N0q1m4w8dYjW5H5K9K
```

---

## Future Improvements

- Copy hash button
- Dark mode support
- Argon2 support
- API integration
- Password strength meter

---

## Author

Developed by **Frankline Bwire**

© 2026 All Rights Reserved.