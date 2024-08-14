# Role:
- __init__.py makes the 'website' directory a python package which makes imports easier. The file also details the create_app() function which is a application factory function which includes registering blueprints, creating an instance 
of login manager, and linking the app to the database.

## db
- Creates an instance of SQLAlchemy. This object acts as a bridge between the Flask application and the database. The sting here is assigned to a variable that will be used as the database name later.
```python
db = SQLAlchemy()
DB_NAME = "database.db"
```

##  def create__app():

### app = Flask(__name__)
- Generates an instance of the Flask class called app. The argument is the name of the application's module or package. As __init__.py is in a package, __name__ will be the name of the package or, in this case, 'website'.
```python
app = Flask(__name__)
```

### SECRET_KEY
- Flask uses SECRET_KEY to sign cookies, particularly session cookies. This ensures that the data stored in the session (like user information) is secure and cannot be tampered with by clients. This must be changed to something random and more secure after development.
```python
app.config['SECRET_KEY'] = 'Brooklyn Nets'
```

### SQLALCHEMY_DATABASE_URI
- Configures the database URI, which tells SQLAlchemy where to find the SQLite database file.
```python
app.config['SQLALCHEMY_DATABASE_URI'] = f'sqlite:///{os.path.join(os.path.abspath(os.path.dirname(__file__)), DB_NAME)}'
```

### db.init_app(app)
- Initializes the db object with the app, linking it to the database. After this, db can interact with the SQLite database specified in SQLALCHEMY_DATABASE_URI.
```python
db.init_app(app)
```

### blueprint setup
- Imports the blueprint objects views and auth from the current package, represented by the '.', then registers the blueprints with the app. These objects are created in the views.py and auth.py files respectively. Registering them with this URL prefix means they will be accessible from the root URL.
```python
from .views import views
from .auth import auth
app.register_blueprint(views, url_prefix='/')
app.register_blueprint(auth, url_prefix='/')
```

### from .models import User
- Imports the User model from the models.py file. Models are classes that represent the structure of the database.
```python
from .models import User
```

### app_context
- In Flask, certain operations, such as interacting with the database, need to be performed within the context of a specific application instance. This is because Flask applications can be modular, and there could be multiple instances of the application running simultaneously. Flask uses a context to keep track of which application instance is currently active. The app.app_context() method is used to manually push an application context onto the context stack. When this context is active, Flask knows which application instance is currently handling requests.
- db.create_all(): When you define models with db.Model, SQLAlchemy automatically binds these models to the metadata associated with the db object. The db.create_all() method uses this metadata to generate the necessary SQL commands to create the tables in the database.
```python
with app.app_context():
        db.create_all()
```

### login_manager
- login_manager = LoginManager(): creates an instance of LoginManager. 
- login_manager.login_view = 'auth.login': This specifies the view (route) that is used for logging in users. If a user tries to access a protected route and is not authenticated, they should be redirected to this view (auth.login in this case) to log in. The string 'auth.login' matches the endpoint name of the login view in the auth blueprint.
- login_manager.init_app(app): This connects the login_manager instance to the Flask application. 
- @login_manager.user_loader: Whenever the application code or a template accesses current_user (a global proxy provided by Flask-Login), Flask-Login invokes the load_user function to ensure current_user is set to the correct User object.
```python
login_manager = LoginManager()
login_manager.login_view = 'auth.login'
login_manager.init_app(app)

@login_manager.user_loader
def load_user(id):
        return User.query.get(int(id))
```

### return app
- The create_app function returns the configured Flask application instance to main.py.
```python
return app
```