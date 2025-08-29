# Django Ecommerce Site

This repository contains a fully-featured Ecommerce web application built using Django. It provides a foundational platform for building online stores, including product management, cart functionality, user authentication, checkout, orders, and more. The project is ideal for learning Django, customizing for your own store, or extending with additional features.

## Features

- Product catalog with categories
- Product detail pages
- Shopping cart (add, update, remove items)
- User authentication (register, login, logout)
- Secure checkout and order creation
- Order history for users
- Admin interface for managing products, categories, and orders
- Responsive design (compatible with mobile and desktop)
- Customizable templates

## Technologies Used

- **Backend:** Django (Python)
- **Database:** SQLite (default, easily switchable to PostgreSQL/MySQL)
- **Frontend:** HTML, CSS, Bootstrap
- **Other:** Django Admin, Django ORM

## Getting Started

### Prerequisites

- Python 3.7+
- pip
- (Optional) virtualenv for isolated Python environments

### Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/Aaditya514/Django-Ecommerce-site.git
   cd Django-Ecommerce-site
   ```

2. **Create and activate a virtual environment (optional but recommended):**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows use `venv\Scripts\activate`
   ```

3. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

4. **Apply migrations:**
   ```bash
   python manage.py migrate
   ```

5. **Create a superuser (for admin access):**
   ```bash
   python manage.py createsuperuser
   ```

6. **Run the development server:**
   ```bash
   python manage.py runserver
   ```

7. Open [http://127.0.0.1:8000/](http://127.0.0.1:8000/) in your browser.

## Usage

- Browse products, add them to your cart, and proceed to checkout.
- Register an account to view your order history.
- Log in as an admin at `/admin/` to manage products, categories, and orders.

## Project Structure

```
Django-Ecommerce-site/
├── ecommerce/        # Main Django app
├── products/         # Products app
├── orders/           # Orders app
├── cart/             # Cart functionality
├── templates/        # HTML templates
├── static/           # Static files (CSS, JS, images)
├── manage.py         # Django management script
└── requirements.txt  # Python dependencies
```

## Customization

- Add new apps for features like reviews, wishlists, payment integration, etc.
- Update templates for your branding and UI.
- Switch to PostgreSQL/MySQL by updating `settings.py`.

## Contributing

Contributions are welcome! Please fork the repository and submit a pull request.

## License

This project is licensed under the MIT License.

## Author

- [Aaditya514](https://github.com/Aaditya514)

---

Feel free to open issues or contact for support and suggestions!
