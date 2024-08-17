# Notes

## This section is like a glossary of notes on languages, ideas, methods and more that I have created to explain things to myself.

- __init__.py :It tells python that the directory this file is in is a package. You can import modules from files in this package to other files using import statments and more. It facilitates the reuse of components within the package. https://www.youtube.com/watch?v=mWaMSGwiSB0

- Blueprints: Effectively this allows you to create url routes that return different things that can then be used in a different file using the .register_blueprint( ) function. https://www.youtube.com/watch?v=_LMiUOYDxzE&t=24s

- Jinja2: This is a templating language that allows you to put some python in html files. It makes use of {%%} to create blocks that can be overwritten in a base file by elements of other files. This isincluded with the flask install. https://www.youtube.com/watch?v=4yaG-jFfePc For documentation see: https://jinja.palletsprojects.com/en/3.1.x/

- render_template: When you call render_template('home.html'), Flask looks for the home.html file in the templates directory. By default Flask expects the templates to be located in a directory named templates within your application's directory structure.

- request (the flask object): The request object is used to handle incoming request data. It provides access to the request data sent by the client, such as form data, query parameters, and more. https://www.youtube.com/watch?v=9MHYHgh4jYc

- flash (the flask object): After importing the flash object, you can flash messages on the screen for the user too see. The categories are not necessary but chages the css associated with the messages. https://www.youtube.com/watch?v=qbnqNWXf_tU

- SQLAlchemy: This is a ORM (Object-Relational Mapping) tool for Python. SQLAlchemy simplifies interactions with databases by allowing you to work with Python objects rather than SQL statements directly. https://www.youtube.com/watch?v=AKQ3XEDI9Mw

- Virtual environments: Isolated environment for a python project. This allows you to avoid conflicts between different versions of libraries used by different projects. https://www.youtube.com/watch?v=Y21OR1OPC9A&t=47s

- UserMixin: This is a class provided by the flask_login extension for Flask. IT includes the required methods that Flask-Login needs for managing user sessions. By inheriting from UserMixin, a user model automatically implements these methods.

- GitHub Desktop: https://www.youtube.com/watch?v=8Dd7KRpKeaE

- __name__ :This is a special built-in variable that represents the name of the current module. When a module is run directly, __name__ is set to '__main__'. When the module is imported, __name__ is set to the module's name. By passing __name__ to Flask, you tell Flask that the root path of the application is the directory containing app.py. This way, Flask knows to look for templates in the templates directory and static files in the static directory.

- login_user(user, remember=True) : The remember parameter, when set to True, uses a secure cookie to remember the user after the session ends. This allows the user to stay logged in even after closing the browser.

- python decorators: Decorators ( or the @ symbol fllowed by text) can be used on functions, classes, or methods. It is a function that accepts a function and returns a function. Functions in python can be nested in python, think of a decorator as a function in to which the function, classe, or method it is above is passed in to. https://www.youtube.com/watch?v=WpF6azYAxYg https://www.youtube.com/watch?v=BE-L7xu8pO4

- LoginManager: The LoginManager keeps track of the logged-in user during a session. It provides a way to "remember" the user between requests and handle login/logout functionality. login_manager.init_app(app) links the LoginManager instance to the Flask app, enabling its functionality within the application. This will automatically add a "Please log in to access this page" flash message.

- Secret Key (as seen in __init__py): (From the flask website) A secret key that will be used for securely signing the session cookie and can be used for any other security related needs by extensions or your application. It should be a long random bytes or str.

- __pyache__ : When you run a Python script, the Python interpreter compiles it into bytecode. This bytecode is a lower-level, platform-independent representation of your source code. If Python had to compile your scripts every time you ran them, it would slow things down. Instead, it stores the compiled bytecode in the __pycache__ directory. The next time you run your script, Python can skip the compilation step if the bytecode is already up-to-date

- The DOM (Document Object Model): The web browser constructs the DOM when it loads an HTML element. https://www.youtube.com/watch?v=KShnPYN-voI

- DOM manipulation: https://www.youtube.com/watch?v=y17RuWkWdn8

- Fetch: https://www.youtube.com/watch?v=cuEtnrL9-H0&t=82s