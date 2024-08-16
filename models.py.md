# Role:
- The models.py file defines the database schema for the app, which includes the structure of the User, Deck, and Flashcard tables. Each of these classes is a model representing a table in the database, with attributes corresponding to the table's columns.

## imports
- The db object defined in __init__.py is imported as it is neeeded for all of the models. 
```python
from . import db
from flask_login import UserMixin
from sqlalchemy.sql import func
```