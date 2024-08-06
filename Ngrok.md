# Setting Up Ngrok with Docker

To use Ngrok in your local environment with Docker, follow these steps:

## 1. Launch Docker-Compose

First, make sure your Docker-Compose setup is running. Navigate to your project directory and use the following command to start your Docker containers:

```bash
docker-compose up
```

## 2. Create an Ngrok Tunnel

Next, create an Ngrok tunnel to expose your local server to the internet. You need to have an Ngrok account and an authentication token. Run the following command, replacing <your_token> with your Ngrok authentication token:

```docker
docker run --net=host -it -e NGROK_AUTHTOKEN=<your_token> ngrok/ngrok:latest http 8000
```

This command sets up an Ngrok tunnel to forward traffic from a public URL to your local server running on port 8000.

## 3. Update Project Settings

Finally, update your project settings to allow traffic from the Ngrok domain. Modify the ALLOWED_HOSTS and CSRF_TRUSTED_ORIGINS settings in your configuration (e.g., settings.py for a Django project):

```python
ALLOWED_HOSTS = ['<your_ngrok_subdomain>.ngrok.io', 'localhost', '127.0.0.1']
CSRF_TRUSTED_ORIGINS = ['https://<your_ngrok_subdomain>.ngrok.io']
```

Replace <your_ngrok_subdomain> with your actual Ngrok subdomain.

