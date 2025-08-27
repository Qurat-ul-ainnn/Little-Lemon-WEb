# 🍋 Little Lemon Restaurant API

A complete Django REST API for managing a restaurant's menu and booking system.

## Features

- **Menu Management**: CRUD operations for restaurant menu items
- **Booking System**: Table reservation management with user authentication
- **JWT Authentication**: Secure token-based authentication using Djoser
- **RESTful API**: Modern API with pagination, filtering, and search
- **Admin Interface**: Django admin for easy data management
- **Responsive UI**: Beautiful web interface for API exploration

## Tech Stack

- **Backend**: Django 5.2.5 + Django REST Framework
- **Authentication**: Djoser + JWT tokens
- **Database**: SQLite (default) / MySQL (configurable)
- **Frontend**: HTML5 + CSS3 with responsive design
- **CORS**: Cross-origin resource sharing support

## Quick Start

### Prerequisites

- Python 3.8+
- pip
- Virtual environment (recommended)

### Installation

1. **Clone the repository**

   ```bash
   git clone <repository-url>
   cd capstone
   ```

2. **Create and activate virtual environment**

   ```bash
   python -m venv .venv
   # On Windows
   .venv\Scripts\activate
   # On macOS/Linux
   source .venv/bin/activate
   ```

3. **Install dependencies**

   ```bash
   pip install -r requirements.txt
   ```

4. **Set up environment variables** (optional)
   Create a `.env` file in the project root:

   ```env
   DB_ENGINE=mysql
   DB_NAME=littlelemon
   DB_USER=root
   DB_PASSWORD=your_password
   DB_HOST=127.0.0.1
   DB_PORT=3306
   ```

5. **Run migrations**

   ```bash
   python manage.py makemigrations
   python manage.py migrate
   ```

6. **Create superuser** (optional)

   ```bash
   python manage.py createsuperuser
   ```

7. **Run the development server**

   ```bash
   python manage.py runserver
   ```

8. **Access the application**
   - Main page: http://127.0.0.1:8000/
   - Admin interface: http://127.0.0.1:8000/admin/
   - API endpoints: http://127.0.0.1:8000/api/

## API Endpoints

### Authentication

- `POST /api/auth/users/` - User registration
- `POST /api/auth/jwt/create/` - Obtain JWT token
- `POST /api/auth/jwt/refresh/` - Refresh JWT token
- `POST /api/auth/jwt/verify/` - Verify JWT token

### Menu Items

- `GET /api/menu/` - List all menu items
- `POST /api/menu/` - Create new menu item (authenticated)
- `GET /api/menu/{id}/` - Retrieve specific menu item
- `PUT /api/menu/{id}/` - Update menu item (authenticated)
- `DELETE /api/menu/{id}/` - Delete menu item (authenticated)

### Bookings

- `GET /api/bookings/` - List user's bookings (authenticated)
- `POST /api/bookings/` - Create new booking (authenticated)
- `GET /api/bookings/{id}/` - Retrieve specific booking (authenticated)
- `PUT /api/bookings/{id}/` - Update booking (authenticated)
- `DELETE /api/bookings/{id}/` - Delete booking (authenticated)

## API Features

- **Pagination**: 10 items per page with customizable page size
- **Search**: Search by title and description for menu items
- **Filtering**: Filter by price, featured status, and dates
- **Ordering**: Sort by various fields
- **Permissions**: Read-only for anonymous users, full access for authenticated users

## Models

### MenuItem

- `title`: Item name (max 120 characters)
- `description`: Item description (optional)
- `price`: Decimal price with 2 decimal places
- `inventory`: Available quantity
- `featured`: Boolean flag for featured items
- `created_at`: Creation timestamp
- `updated_at`: Last update timestamp

### Booking

- `user`: Foreign key to User model
- `name`: Customer name
- `no_of_guests`: Number of guests
- `booking_date`: Date and time of reservation
- `table_number`: Table assignment
- `special_requests`: Additional requirements (optional)
- `created_at`: Creation timestamp
- `updated_at`: Last update timestamp

## Usage Examples

### Creating a Menu Item

```bash
curl -X POST http://127.0.0.1:8000/api/menu/ \
  -H "Authorization: Bearer <your-jwt-token>" \
  -H "Content-Type: application/json" \
  -d '{
    "title": "Margherita Pizza",
    "description": "Classic tomato and mozzarella pizza",
    "price": "14.99",
    "inventory": 50,
    "featured": true
  }'
```

### Making a Booking

```bash
curl -X POST http://127.0.0.1:8000/api/bookings/ \
  -H "Authorization: Bearer <your-jwt-token>" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "John Doe",
    "no_of_guests": 4,
    "booking_date": "2024-01-15T19:00:00Z",
    "table_number": 5,
    "special_requests": "Window seat preferred"
  }'
```

## Development

### Project Structure

```
capstone/
├── littlelemon/          # Main project settings
├── menu/                 # Menu app
│   ├── models.py        # MenuItem model
│   ├── views.py         # API views
│   ├── serializers.py   # Data serialization
│   └── urls.py          # URL routing
├── bookings/             # Bookings app
│   ├── models.py        # Booking model
│   ├── views.py         # API views
│   ├── serializers.py   # Data serialization
│   └── urls.py          # URL routing
├── templates/            # HTML templates
├── static/               # CSS and static files
├── requirements.txt      # Python dependencies
└── manage.py            # Django management script
```

### Running Tests

```bash
python manage.py test
```

### Code Quality

- Follow PEP 8 style guidelines
- Use meaningful variable and function names
- Add docstrings for complex functions
- Keep functions small and focused

## Deployment

### Production Settings

1. Set `DEBUG = False`
2. Configure proper `ALLOWED_HOSTS`
3. Use environment variables for sensitive data
4. Set up proper database (MySQL recommended)
5. Configure static file serving
6. Set up HTTPS

### Environment Variables

```env
SECRET_KEY=your-secret-key
DEBUG=False
ALLOWED_HOSTS=yourdomain.com,www.yourdomain.com
DB_ENGINE=mysql
DB_NAME=littlelemon_prod
DB_USER=db_user
DB_PASSWORD=secure_password
DB_HOST=localhost
DB_PORT=3306
```

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests if applicable
5. Submit a pull request

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Support

For support and questions, please open an issue in the repository or contact the development team.

---

**Happy coding! 🚀**
