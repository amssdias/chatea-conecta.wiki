# Celery

To launch Celery on our local machine we will use the next command inside the project virtual environment (This command is mainly for Windows):

```
celery -A chat_connect worker -l INGO --pool=solo
```