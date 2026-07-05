# Finance Hotelistan

A comprehensive financial management system built with Laravel for Hotelistan properties.

## Features

### Core Modules

| Module | Description |
|--------|-------------|
| **Payment Requests** | Create, track, and manage payment requests with file attachments |
| **Cheques** | Full cheque lifecycle management with status tracking |
| **Bills** | Bill management and tracking |
| **Credit Cards** | Credit card management |
| **Purchasing** | Purchase requests, offers, and supplier management |
| **Personnel** | Employee cards, files, and photo management |
| **Annual Leave** | Leave requests and reporting |
| **Departments** | Department management |
| **Companies** | Company and company type management |
| **Liabilities** | Liability tracking |
| **Users & Roles** | User authentication with role-based permissions |

## Tech Stack

- **Backend**: Laravel (PHP)
- **Frontend**: Blade Templates + Laravel Mix
- **Database**: MySQL/SQL Server
- **Authentication**: Laravel Sanctum/Breeze

## Installation

### Prerequisites

- PHP >= 7.4
- Composer
- Node.js & NPM
- MySQL/SQL Server

### Setup

1. Clone the repository
   ```bash
   git clone https://github.com/your-repo/finance.hotelistan.net.git
   cd finance.hotelistan.net
   ```

2. Install PHP dependencies
   ```bash
   composer install
   ```

3. Install JavaScript dependencies
   ```bash
   npm install
   ```

4. Create environment file
   ```bash
   cp .env.example .env
   ```

5. Generate application key
   ```bash
   php artisan key:generate
   ```

6. Configure database in `.env` file
   ```
   DB_CONNECTION=mysql
   DB_HOST=127.0.0.1
   DB_PORT=3306
   DB_DATABASE=finance_hotelistan
   DB_USERNAME=your_username
   DB_PASSWORD=your_password
   ```

7. Run migrations
   ```bash
   php artisan migrate
   ```

8. Start development server
   ```bash
   php artisan serve
   ```

## Database Schema

### Key Tables

| Table | Purpose |
|-------|---------|
| `payment_requests` | Payment request records |
| `payment_request_statuses` | Status tracking for payments |
| `payment_request_categories` | Payment categories |
| `cheques` | Cheque records |
| `cheque_statuses` | Cheque status tracking |
| `bills` | Bill records |
| `credit_cards` | Credit card information |
| `purchasing_requests` | Purchase requests |
| `purchasing_offers` | Purchase offers |
| `suppliers` | Supplier information |
| `personnel_cards` | Employee cards |
| `employees` | Employee records |
| `departments` | Department information |
| `companies` | Company records |
| `liabilities` | Liability records |
| `annual_leaves` | Annual leave records |

## API Endpoints

### Authentication
- `POST /api/login` - User login
- `POST /api/logout` - User logout

### Payment Requests
- `GET /api/payment-requests` - List all payment requests
- `POST /api/payment-requests` - Create payment request
- `GET /api/payment-requests/{id}` - Get payment request details
- `PUT /api/payment-requests/{id}` - Update payment request
- `DELETE /api/payment-requests/{id}` - Delete payment request

### Cheques
- `GET /api/cheques` - List all cheques
- `POST /api/cheques` - Create cheque
- `GET /api/cheques/{id}` - Get cheque details
- `PUT /api/cheques/{id}` - Update cheque
- `DELETE /api/cheques/{id}` - Delete cheque

### Companies
- `GET /api/companies` - List all companies
- `POST /api/companies` - Create company
- `GET /api/companies/{id}` - Get company details
- `PUT /api/companies/{id}` - Update company
- `DELETE /api/companies/{id}` - Delete company

## Project Structure

```
finance.hotelistan.net/
├── app/
│   ├── Http/
│   │   ├── Controllers/
│   │   │   ├── API/           # API Controllers
│   │   │   └── Auth/          # Authentication Controllers
│   │   └── Middleware/
│   ├── Models/                # Eloquent Models
│   ├── Providers/
│   └── Mail/                  # Email templates
├── database/
│   └── migrations/            # Database migrations
├── public/
│   └── SQL/                   # SQL scripts
├── resources/
│   └── views/                 # Blade templates
├── routes/
│   ├── api.php                # API routes
│   └── web.php                # Web routes
└── vendor/                    # Composer dependencies
```

## Environment Variables

**IMPORTANT**: Never commit sensitive credentials to version control.

Configure these in your `.env` file:

```env
APP_NAME="Finance Hotelistan"
APP_ENV=local
APP_KEY=
APP_DEBUG=true
APP_URL=http://localhost:8000

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=finance_hotelistan
DB_USERNAME=your_username
DB_PASSWORD=your_password

MAIL_MAILER=smtp
MAIL_HOST=smtp.mailtrap.io
MAIL_PORT=2525
MAIL_USERNAME=null
MAIL_PASSWORD=null
```

## Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

This project is proprietary software. All rights reserved.

## Support

For support and inquiries, contact the development team.
