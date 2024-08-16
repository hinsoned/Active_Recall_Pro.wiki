# Role:
- The models.py file defines the database schema for the app, which includes the structure of the User, Deck, and Flashcard tables. Each of these classes is a model representing a table in the database, with attributes corresponding to the table's columns.
- Note that when you define a column as Integer and primary_key=True in SQLAlchemy, SQLite treats this column as an AUTOINCREMENT primary key by default. This means that SQLite will automatically generate a unique value for the id column for each new record inserted into the table. That's why I do not address creating values for this field elsewhere in the code.

## imports
- The db object defined in __init__.py is imported as it is neeeded for all of the models. 
- UserMixin is a class provided by Flask-Login that includes default implementations of the required methods for a user class when using Flask-Login. By inheriting from UserMixin, these four methods are all automatically defined so I don't have to define them by hand. 
- func is an SQLAlchemy module that allows you to use SQL functions, like func.now(), to get the current date and time directly from the database.
```python
from . import db
from flask_login import UserMixin
from sqlalchemy.sql import func
```

## The User Model
- The User model inherits from UserMixin which provides default implementations for authentication-related methods.
- The backref='user' part allows you to access the user who created a flashcard via flashcard.user. The same is true for decks.
```python
class User(db.Model, UserMixin):
    id = db.Column(db.Integer, primary_key=True)
    email = db.Column(db.String(150), unique=True)
    password = db.Column(db.String(150))
    first_name = db.Column(db.String(150))
    flashcards = db.relationship('Flashcard', backref='user')
    decks = db.relationship('Deck', backref='user')
```

## The Deck Model
-
```python
class Deck(db.Model):
    id = db.Column(db.Integer, primary_key=True)
    name = db.Column(db.String(100), nullable=False)
    date = db.Column(db.DateTime(timezone=True), default=func.now())
    user_id = db.Column(db.Integer, db.ForeignKey('user.id'))
    flashcards = db.relationship('Flashcard', backref='deck')
```