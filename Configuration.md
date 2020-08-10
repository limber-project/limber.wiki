The **config** folder holds a variety of settings to configure Limber.

# .env
A **.env** file containing configuration settings can be placed at the root of the project.
These settings will then be read and stored in the service container for easy access throughout the project.

To establish new settings, create a new class that inherits from _limberframework.config.config.BaseConfig_.

```python
from limberframework.config.config import BaseConfig

class RoutesConfig(BaseConfig):
    pass
```

Inside of the new config class, list the new settings as attributes using the [Pydantic notation](https://pydantic-docs.helpmanual.io/usage/settings/).

```python
from typing import Optional
from limberframework.config.config import BaseConfig
from pydantic import Field

class RoutesConfig(BaseConfig):
    version: Optional[str] = Field(..., env='ROUTES_VERSION')
```

> _limberframework.config.config.BaseConfig_ inherits from _pydantic.BaseSettings_, therefore it receives its functionality as well.

Finally, register the new config class with the service container in _main.py_.

```python
from limber.config.routes_config import RoutesConfig

...

# Load configurations
app['config']['app'] = AppConfig().dict()
app['config']['auth'] = auth
app['config']['cache'] = CacheConfig().dict()
app['config']['cors'] = cors
app['config']['database'] = DatabaseConfig().dict()
app['config']['routes'] = RoutesConfig().dict()

...
```

Now **ROUTES_VERSION** will be read from the _.env_ file when the application starts and stored in the service container.

```python
app['config']['routes']['version']

# or

request.app['config']['routes']['version']
```