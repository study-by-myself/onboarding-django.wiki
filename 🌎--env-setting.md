### make virtual env
    
    ```bash
    # make virtual env
    python3 -m venv venv
    
    # activate virtual env
    . venv/bin/activate
    
    # deactivate virtual env
    deactivate
    ```
    

### django download
    
    ```bash
    pip install django
    ```
    

### start project
    
    ```bash
    django-admin startproject config .
    ```
    

### db
    
    ```bash
    python manage.py migrate
    ```
    

### superuser
    
    ```bash
    python manage.py createsuperuser
    ID : admin
    email : admin@admin.com
    PW : admin
    ```
    

### run server
    
    ```bash
    python manage.py runserver
    ```