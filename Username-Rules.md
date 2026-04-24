## Username rules

When a user enters the chat, the username must follow these rules:

- Length: 3 to 20 characters
- Allowed characters:
  - Uppercase letters: A-Z
  - Lowercase letters: a-z
  - Numbers: 0-9
  - Underscore: `_`
  - Hyphen: `-`
- Spaces, emojis, accents, and special characters are not allowed.

Regex used by the backend:

```python
^[A-Za-z0-9_-]{3,20}$
```

Examples of valid usernames:

- `Andre123`
- `andre_test`
- `andre-test`
- `User_123`

Examples of invalid usernames:

- `an`
- `thisusernameistoolong123`
- `andre test`
- `andré`
- `andre@123`
- `😀user`