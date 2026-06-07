# X-Shop Marketplace

X-Shop is a small Django marketplace application where users can browse items, create listings, edit or delete their own listings, and manage their posted items from a personal dashboard.

The project is built with Django, SQLite, Django templates, and Tailwind CSS loaded from the CDN.

## Features

- Browse all unsold marketplace items
- Search listings by name or description
- View item detail pages with seller, price, description, and related items
- Sign up and log in with Django authentication
- Create new item listings with image uploads
- Edit, delete, or mark your own listings as sold
- View your own listings in the dashboard
- Manage categories and items through the Django admin

## Project Structure

```text
marketplace_django/
├── config/          # Django project settings and root URLs
├── core/            # Homepage, contact page, signup, login templates/forms
├── item/            # Marketplace item models, forms, views, URLs, templates
├── dashboard/       # Authenticated user dashboard
├── conversation/    # Placeholder app for future messaging work
├── media/           # Uploaded item images for local development
├── db.sqlite3       # Local SQLite database
└── manage.py
```

## Requirements

- Python 3.9+
- Django 4.2+
- Pillow, required by Django image uploads

Install the project dependencies from `requirements.txt`.

## Getting Started

Clone the project and move into the project directory:

```bash
git clone <repository-url>
cd marketplace_django
```

Create and activate a virtual environment:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Apply database migrations:

```bash
python manage.py migrate
```

Create an admin user:

```bash
python manage.py createsuperuser
```

Start the development server:

```bash
python manage.py runserver
```

Open the app at:

```text
http://127.0.0.1:8000/
```

## Common Routes

- `/` - Homepage with newest items and categories
- `/items/` - Browse and search marketplace items
- `/items/new/` - Create a new item listing
- `/items/<id>/` - View an item detail page
- `/items/<id>/edit/` - Edit one of your own listings
- `/dashboard/` - View your listings
- `/signup/` - Create an account
- `/login/` - Log in
- `/logout/` - Log out
- `/admin/` - Django admin

## Development Notes

This project is configured for local development:

- `DEBUG` is enabled in `config/settings.py`
- SQLite is used as the default database
- Uploaded images are served from the local `media/` directory
- Tailwind CSS is loaded from `http://cdn.tailwindcss.com`

Before deploying, move secrets into environment variables, set `DEBUG = False`, configure `ALLOWED_HOSTS`, use a production database, and serve static/media files through a production-ready setup.

## Known TODOs

- Build views and templates for the conversation inbox and seller contact flow
- Add tests for item creation, search, dashboard permissions, and authentication flows
- Improve production settings for static files, media files, secrets, and allowed hosts
