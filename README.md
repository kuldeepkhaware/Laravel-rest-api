# 🚀 Laravel REST API

<p align="center">
  <img src="https://img.shields.io/badge/Laravel-Framework-FF2D20?style=for-the-badge&logo=laravel&logoColor=white" />
  <img src="https://img.shields.io/badge/PHP-Backend-777BB4?style=for-the-badge&logo=php&logoColor=white" />
  <img src="https://img.shields.io/badge/MySQL-Database-4479A1?style=for-the-badge&logo=mysql&logoColor=white" />
  <img src="https://img.shields.io/badge/REST-API-009688?style=for-the-badge&logo=fastapi&logoColor=white" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/JSON-Data%20Format-000000?style=flat-square&logo=json&logoColor=white" />
  <img src="https://img.shields.io/badge/Postman-API%20Testing-FF6C37?style=flat-square&logo=postman&logoColor=white" />
  <img src="https://img.shields.io/badge/Composer-Dependency%20Manager-885630?style=flat-square&logo=composer&logoColor=white" />
</p>

## 📌 Project Overview

A professional RESTful API developed using Laravel and MySQL, following REST architecture principles. This project provides structured JSON responses, API-based CRUD operations, request validation, and secure data handling.

## ✨ Features

- 🔗 RESTful API Architecture
- ➕ Create Records (POST)
- 📖 Read Records (GET)
- ✏️ Update Records (PUT / PATCH)
- 🗑️ Delete Records (DELETE)
- 📦 JSON Request and Response Handling
- ✅ Server-side Request Validation
- ⚠️ Error Handling and HTTP Status Codes
- 🗄️ MySQL Database Integration
- 🔐 Secure API Development
- 🧪 Postman API Testing

## 🛠️ Technologies Used

<p>
  <img src="https://skillicons.dev/icons?i=laravel,php,mysql,postman,git,github,composer,vscode" />
</p>

| Technology | Purpose |
|---|---|
| 🟥 Laravel | Backend Framework |
| 🐘 PHP | Server-side Programming |
| 🐬 MySQL | Database Management |
| 🔗 REST API | Client-Server Communication |
| 📄 JSON | Data Exchange Format |
| 🧪 Postman | API Testing |
| 📦 Composer | Dependency Management |
| 🐙 Git & GitHub | Version Control |

## 📂 Project Structure

```text
laravel-rest-api/
├── app/
│   ├── Http/
│   │   ├── Controllers/
│   │   ├── Middleware/
│   │   └── Requests/
│   └── Models/
├── bootstrap/
├── config/
├── database/
│   ├── migrations/
│   └── seeders/
├── routes/
│   ├── api.php
│   └── web.php
├── resources/
├── storage/
├── tests/
├── .env.example
├── .gitignore
├── artisan
├── composer.json
└── README.md
```

## ⚙️ Installation & Setup

**1. Clone Repository**

```bash
git clone https://github.com/kuldeepkhaware/laravel-rest-api.git
```

**2. Navigate to Project**

```bash
cd laravel-rest-api
```

**3. Install Dependencies**

```bash
composer install
```

**4. Environment Configuration**

```bash
cp .env.example .env
```

Configure your database credentials in the `.env` file.

**5. Generate Application Key**

```bash
php artisan key:generate
```

**6. Run Database Migrations**

```bash
php artisan migrate
```

**7. Start Development Server**

```bash
php artisan serve
```

🌐 **API Base URL**

```text
http://127.0.0.1:8000/api
```

## 🔗 HTTP Methods

| Method | Operation | Description |
|---|---|---|
| 🟢 GET | Read | Retrieve records |
| 🔵 POST | Create | Create new records |
| 🟠 PUT | Update | Update existing records |
| 🟡 PATCH | Partial Update | Update selected fields |
| 🔴 DELETE | Delete | Remove records |

## 🧪 API Testing with Postman

- 📌 Test API endpoints.
- 📤 Send GET, POST, PUT and DELETE requests.
- 📄 Send JSON request bodies.
- 📥 Verify JSON responses.
- ✅ Check HTTP status codes.
- 🔍 Test validation and error responses.

## 📦 Sample JSON Response

```json
{
    "status": true,
    "message": "Data retrieved successfully",
    "data": []
}
```

## 🔐 Security

- Environment-based configuration.
- Server-side request validation.
- Secure database operations.
- Proper HTTP response codes.
- Safe handling of application credentials.

## 👨‍💻 Developer

**Kuldeep Khaware**

💼 Laravel / PHP Backend Developer

🌐 GitHub: [@kuldeepkhaware](https://github.com/kuldeepkhaware)

📁 Repository: [Laravel REST API](https://github.com/kuldeepkhaware/laravel-rest-api)

---

<p align="center">
  <b>⭐ If you find this project useful, please give it a star!</b>
</p>

<p align="center">
  Made with ❤️ by Kuldeep Khaware
</p>
