# 🚀 Automated Deployment Available

This project already supports automated deployment via a GitHub Actions workflow. You can trigger it manually from the "Actions" tab in GitHub by selecting the 🚀 Deploy to VPS job. It allows you to:

Pull the latest code from the specified branch.

Rebuild and restart Docker containers.

Optionally run database migrations, clear Redis, and collect static files.

Manual steps below are still documented in case you need to do it manually or debug the process.

## 1. Connect to the Remote Server
To access the remote server, use ssh:
```
ssh username@your-server-ip
```
Replace:
- `username` with your server's username.
- `your-server-ip` with your server's public IP address.

## 2. Navigate to the Project Directory
Once connected, navigate to the directory where your project is located:
```
cd /var/www/your-project-name
```
Ensure you’re in the correct path by listing the files:
```
ls
```
You should see your project files, including the `docker-compose.prod.yml`.

## 3. Pull the Latest Code
Update the codebase to the latest version from your Git repository:
```
git pull origin master
```
Replace main with your branch name if it’s different.

## 4. Relaunch Docker-Compose
Rebuild and restart the Docker containers to reflect the latest changes:
```
sudo docker-compose -f docker-compose.prod.yml up --build -d
```

This will:
- Use the `docker-compose.prod.yml` configuration file.
- Build updated Docker images if needed.
- Launch the containers in detached mode.

## 5. Run collectstatic (If Needed)
If static files have been updated, enter the Django app container to collect them:

1. Access the Django app container:
```
sudo docker exec -it chat-app /bin/bash
```
Run the collectstatic command:
```
python manage.py collectstatic --noinput
```
Exit the container:
```
exit
```

## Notes
These steps assume you’ve already set up your .env file and SSL certificates. If these steps haven’t been completed, see the Extras section for more details.
Always test the application after deployment to ensure everything is working as expected.

## 🔧 About the GitHub Deployment Workflow

The GitHub workflow (🚀 Deploy to VPS) uses appleboy/ssh-action to remotely connect to the server and execute the deployment steps automatically. It does the following:

- Connects to the VPS via SSH using your saved GitHub Secrets.
- Navigates to the project directory.
- Pulls the latest code from the master branch (or any other you specify).
- Rebuilds the Docker containers and restarts the services.
- Runs compilemessages automatically.
- Restarts NGINX at the end.

Optionally:

- Runs **collectstatic** if selected.
- **Clears the Redis** database if selected.
- Applies **database migrations** if selected.

You can customize whether to run collectstatic, migrate, or clear Redis by selecting the corresponding checkboxes when dispatching the workflow manually in GitHub.

