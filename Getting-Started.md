- poetry shell to start your virtual environment
- poetry install to install dependencies
- create .env file inside 'forecaster_project'
- python manage.py makemigrations - to generate DB schema
- python manage.py migrate - to create DB schema
- python manage.py createsuperuser - to create user with admin access
- python manage.py collectstatic - to collect apps static files
- python manage.py runserver - to run server


.env
SECRET_KEY=86$kmp^1vy97)8h1mt4h9fkd0c*c(t5s(h_$64(%cv0tz1bdn_
DEBUG=True
ALLOWED_HOSTS=localhost,127.0.0.1
API_NEWS=7gpiwdl093v2hqsgqwdvimetw6wvjlcg6nzysfuj
FINNHUB=bua9lb748v6q418gd0i0