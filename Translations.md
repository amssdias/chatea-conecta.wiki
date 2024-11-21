# Adding a New Language

This wiki provides a step-by-step guide to adding a new language to your Django project. It also covers the necessary tools, commands, and best practices to ensure a smooth process.

## Prerequisites

Gettext Installation Django requires gettext to handle translations. Ensure that gettext is installed on your system.

- Installing Gettext:

  - On Ubuntu/Debian:
    ```bash
    sudo apt install gettext
    ```
  - On MacOS (via Homebrew):
    ```bash
    brew install gettext
    ```
  - Using Docker (if you're working in a containerized environment):
    ```bash
    apt-get update && apt-get install -y gettext
    ```

## Steps to Add a New Language

**1. Update the `LANGUAGES` Setting**

In your Django project's `settings.py`, add the new language code and name to the `LANGUAGES` setting:
```python
LANGUAGES = [
    ('en', 'English'),
    ('es', 'Spanish'),
    ('fr', 'French'),
    # Add more languages here
]
```

**2. Create Translation Files**

Run the following command to create a `.po` file for the new language:
```bash
django-admin makemessages -l <language_code>
```

- Replace `<language_code>` with the ISO 639-1 language code of the desired language (e.g., `fr` for French, `de` for German).
- This command scans your project for translatable strings and creates a `.po` file in the appropriate locale directory:
   ```shell
   locale/<language_code>/LC_MESSAGES/django.po
   ```

**3. Translate Strings**

Open the `.po` file in a text editor and translate the strings.
- Example:
```po
msgid "Hello, World!"
msgstr "Bonjour, le monde!"
```

**4. Compile the Translations**

After translating the `.po` file, compile it into a `.mo` file using:

```bash
django-admin compilemessages
```

This will generate the binary `.mo` file required by Django.


## Using Docker

If you're using a Docker container, install `gettext` inside the container and run the commands:

### 1. Install gettext inside the container:
```bash
apt-get update && apt-get install -y gettext
```

### 2. Run the translation commands inside the container:
```bash
django-admin makemessages -l <language_code>
django-admin compilemessages
```

## Tips and Best Practices

### 1. Version Control:

- Add only `.po` files to your version control (e.g., Git).
- Exclude `.mo` files.

### 2. Testing Translations:

- Set the new language in your `settings.py` file:
```python
LANGUAGE_CODE = 'fr'
```
- Ensure the translations appear correctly in your templates.

### 3. Updating Translations:

If you update strings in your code, run `makemessages` again to update the `.po` files:
```bash
django-admin makemessages -l <language_code>
```

### 4. Common Commands Recap:

- Create `.po` files: `django-admin makemessages -l <language_code>`
- Compile `.mo` files: `django-admin compilemessages`

## Common Issues

### 1. "Command not found: makemessages"

- Ensure the `django-admin` command is accessible in your environment. Use `python manage.py` as an alternative:
```bash
python manage.py makemessages -l <language_code>
```

### 2. "No files found for processing"

- Ensure you’ve wrapped all translatable strings in `_()` or `{% trans %}` in your templates.

### 3. Docker Considerations

- Ensure `gettext` is installed in your container image.
- Commit and push `.po` files regularly, as `.mo` files are generated at runtime.
