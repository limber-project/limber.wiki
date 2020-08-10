This page discusses how to handle requests.

# Routes
Routes can be found under the _routes_ folder, with each module containing a set of routes.
A new route can be established inside a route module, as described in the [FastAPI docs](https://fastapi.tiangolo.com/tutorial/first-steps/#step-3-create-a-path-operation).

## Create a New Routes Module
To establish a new set of routes create a new module under the _routes_ folder.
Inside the module, create a new [APIRouter](https://fastapi.tiangolo.com/pt/advanced/custom-request-and-route/#custom-apiroute-class-in-a-router) instance.

```python
from fastapi import APIRouter

router = APIRouter()

@router.get('/')
def root(request: Request):
    return 'Hello, World!'
```

Next, register the APIRouter with the application.

```python
from limber.routes.web import router as web_router
...

# Register routes
app.include_router(api_router)
app.include_router(web_router)

...
```

# Controllers
Controllers can be created to handle processing a request and can be found under the _app/http/controllers_.
These controllers can be used inside a route.

```python
from fastapi import APIRouter, Request
from limber.app.http.controllers import welcome_controller

router = APIRouter()

@router.get('/')
def welcome(request: Request):
    return welcome_controller.get()
```

# Middleware
Middleware can be used to handle a request before any processing is performed and handle a response before being sent to the client.
Middleware can be found under the _app/http/middleware_ folder.
These middleware can be added to the application in the _main.py_ file.

```python
from limberframework.database.middleware import DatabaseSessionMiddleware
...

app.add_middleware(DatabaseSessionMiddleware)

...
```