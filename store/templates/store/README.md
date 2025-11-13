# Django Mini Store Project 🛍️

A simple Django-based store app where you can view products and see details.  
- Built with Django 5.2  
- Uses Models, Views, Templates, and Admin panel  
- Clean URL routing and modular structure (apps: store, playground, tags)  
- Responsive UI styled with Bootstrap  

## Features
- Product List & Detail View (public)  
- Admin Management (add/edit/delete products)  
- MVC-style Django structure demonstrating best practices  
- Ready for sharing on GitHub and easy to deploy  

## How to Run Locally
```bash
git clone <YOUR-REPO-URL>
cd storefront
pip install pipenv        # or use virtualenv + pip
pipenv install            # installs dependencies listed in Pipfile
pipenv shell              # activate virtual environment
python manage.py migrate  # apply migrations
python manage.py createsuperuser  # to create admin user
python manage.py runserver
