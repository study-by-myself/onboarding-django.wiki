### make virtual env
    
    
    # make virtual env
    python3 -m venv venv
    
    # activate virtual env
    . venv/bin/activate
    
    # deactivate virtual env
    deactivate
    
    

### django download
    
    
    pip install django
        

### start project
    
    
    django-admin startproject config .
    
    

### db
    
    
    python manage.py migrate
    
    

### superuser
    
    
    python manage.py createsuperuser
    ID : admin
    email : admin@admin.com
    PW : admin
    
    

### run server
    
    
    python manage.py runserver
    