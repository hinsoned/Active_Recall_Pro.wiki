# Role: 
- main.py launches the app by importing the create_app function from the website package, __init__.py specifically, and running it.

## import sys
- This import exists purely to print out the directories python searches when finding modules to import. This is for debugging help.
```python
import sys
print(sys.path)
```

## app = create
- This imports the create_app function from the website package then runs it to create an instance of the flask application. It then attaches it to the variable 'app'.
```python
from website import create_app
app = create_app()
```

## if __name__ == '__main__':
- This conditional makes use of the special __name__ variable in Python that changes itself to "__main__" if run directly. If the script is being imported as a module, __name__ will be set to the name of the script, and this block won't execute. 
- If the conditional is true, app.run() starts the Flask development server.
- debug=True: Turns on Flask's debugger and automatically reloads the server when code changes are made.
- use_reloader=False: Turns off the reloader to avoid a conflict with watchdog.
```python
if __name__ == '__main__':
    app.run(debug=True, use_reloader=False)
```