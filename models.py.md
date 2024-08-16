# Role:
- The models.py file defines the database schema for the app, which includes the structure of the User, Deck, and Flashcard tables. Each of these classes is a model representing a table in the database, with attributes corresponding to the table's columns.

## imports
- The db object defined in __init__.py is imported as it is neeeded for all of the models. 
- UserMixin is a class provided by Flask-Login that includes default implementations of the required methods for a user class. By inheriting from UserMixin, these four methods are all automatically defined so I don't have to define them by hand. 
- func is an SQLAlchemy module that allows you to use SQL functions, like func.now(), to get the current date and time directly from the database.
```python
from . import db
from flask_login import UserMixin
from sqlalchemy.sql import func
```