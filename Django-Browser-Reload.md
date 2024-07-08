# Django Browser Reload Documentation

`django_browser_reload` is a Django application that automatically reloads your browser when changes are made to your Django project during development. This enhances the development workflow by providing instant feedback on your changes.

## Installation

`django_browser_reload` is already set up in the development environment. The necessary configurations are included in the settings_development.py file and the Pipfile under development dependencies. Here’s a brief overview of the setup:

### Settings Configuration

In `settings_development.py`, the package is included as follows:

```python
# Used for auto reload CSS and HTML
INSTALLED_APPS += ["django_browser_reload"]
MIDDLEWARE += ["django_browser_reload.middleware.BrowserReloadMiddleware"]
```

### URL Configuration

The necessary URL configuration is already added in the main `urls.py` file:

```python
from django.conf import settings
from django.urls import include, path

if settings.DEBUG:
    # Used for auto reload CSS and HTML
    urlpatterns += path("__reload__/", include("django_browser_reload.urls")),
```

### HTML Template

The browser reload script is included in the base HTML template, typically `base.html`:

```html
{% if settings.DEBUG %}
    <script src="{% url 'django_browser_reload:reload' %}"></script>
{% endif %}
```

## Enabling/Disabling Django Browser Reload

If you need to disable `django_browser_reload`, you can simply comment out the relevant lines in your `settings_development.py`:

```python
# INSTALLED_APPS += ["django_browser_reload"]
# MIDDLEWARE += ["django_browser_reload.middleware.BrowserReloadMiddleware"]
```

## Notes

- Ensure your development server is running on the default port (8000). If you use a different port, adjust the script URL accordingly in your HTML template.
- This tool is intended for development purposes only and should not be used in production environments.

