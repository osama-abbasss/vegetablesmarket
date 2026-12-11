# Vegetables Market

A small grocery shop built with Django in 2020, while I was learning web development alongside my IT job.

## What it does

- Signup and login (django-allauth), with a custom user model
- Product catalogue with categories and filtering (django-filter)
- Cart and quantity handling per user
- Checkout with a shipping address form and a generated order reference code
- Contact page

## Stack

Django 3.1, SQLite, Bootstrap, django-allauth, django-filter, django-countries, django-ckeditor.

## Running it

```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

Then open http://127.0.0.1:8000/ and add products from the admin at /admin/.

Configuration is read from the environment: `DJANGO_SECRET_KEY` and `DJANGO_DEBUG` (defaults are for local development only).

## Note

This is a learning project from 2019-2020 and is kept as it was written. There are no automated tests, and it was never deployed.
