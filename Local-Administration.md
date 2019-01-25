If the server administrator wishes to inspect/modify the database directly, this can be done locally while the server is offline. The steps to do this include:

1. Ensure you have the correct Python version installed and in the path on your system (v3.5.4 for our project). 
2. Ensure you have `pipenv` installed and available.
3. Navigate to the `back/` directory in a terminal and run `pipenv install` to collect required modules.
4. Run `pipenv shell` to start a python 3.5 shell.
5. Run `python manage.py runserver`. (or possibly `py` or `python3`)
6. Open `http://localhost:8000/admin/` and log in with username `admin` and password `admin`.