# Little Lemon App


## Main Steps
1. **Create an environment:**

    **Windows:**
    ```
    python -m venv env
    ```
    **MacOS:**
    ```
    python3 -m venv env
    ```

2. **Environment activate:**

    **Windows:**
    ```
    .\env\Scripts\activate
    ```
    **MacOS:**
    ```
    source env/bin/activate
    ```

3. **Install Django:**

    **Windows:**
    ```
    pip install django
    ```
    **MacOS:**
    ```
    pip3 install django
    ```

    **Verify Django Version:**

    **Windows:**
    ```
    python -m django version
    ```
    **MacOS:**
    ```
    python3 -m django version
    ```

4. **Install Django Rest Framework:**

    **Windows:**
    ```
    pip install djangorestframework
    ```
    **MacOS:**
    ```
    pip3 install djangorestframework
    ```

5. **Start Project:**

    ```
    django-admin startproject <name> .
    ```

6. **Create APP:**

    **Windows:**
    ```
    python -m django startapp <name>
    ```
    **MacOS:**
    ```
    python3 -m django startapp <name>
    ```

    **OR**

    **Windows:**
    ```
    python manage.py startapp <name>
    ```
    **MacOS:**
    ```
    python3 manage.py startapp <name>
    ```

7. **Run Server:**

    **Windows:**
    ```
    python manage.py runserver
    ```
    **MacOS:**
    ```
    python3 manage.py runserver
    ```

8. **Migrations:**

    ```
    python manage.py migrate
    ```

9. **Create Super User**

    ```
    python manage.py createsuperuser
    ```

    ```
    admin
    Email address: django@python.com
    Password: 12345678A@
    ```


