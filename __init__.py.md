# Role:
- __init__.py makes the 'website' directory a python package which makes imports easier. The file also details the create_app() function which is a application factory function which includes registering blueprints, creating an instance of login manager, and linking the app to the database.

## db
- Creates an instance of SQLAlchemy. This object acts as a bridge between the Flask application and the database. The sting here is assigned to a variable that will be used as the database name later.
```python
db = SQLAlchemy()
DB_NAME = "database.db"
```

## def create__app():
- Generates an instance of the Flask class called app. The argument is the name of the application's module or package. As __init__.py is in a package, __name__ will be the name of the package or, in this case, 'website'.
```python
app = Flask(__name__)
```

## 