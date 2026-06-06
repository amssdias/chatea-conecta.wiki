# Chatea Conecta Wiki

Welcome to the **Chatea Conecta** project wiki.  
This space contains the main technical documentation for setting up, running, and maintaining the project.

## Documentation Index

### Setup and Environment

- [Installation Guide](./Installation-Guide)  
  Steps required to install the project locally and run it in a development environment.

- [Docker](./Docker)  
  Information about Docker, Docker Compose, containers, and local service orchestration.

- [Ngrok](./Ngrok)  
  Guide for exposing the local project to the internet for testing or external integrations.

### Development

- [Celery](./Celery)  
  Notes about background tasks, workers, and asynchronous processing in the project.

- [Translations](./Translations)  
  Documentation related to translation management and multilingual support.

- [Django Browser Reload](./Django-Browser-Reload)  
  Setup and usage details for browser auto-reload during development.

- [Username Rules](./Username-Rules)  
  Rules applied when a user enters the chat, including allowed characters, length limits, and examples of valid and invalid usernames.

- [Email Notifications](./email-notifications)
  All emails sent
### Deployment

- [Deployment](./Deployment)  
  Instructions and notes for deploying the application to a server or production environment.

### Architecture

- [Redis Keys and Chat State](./Redis-Keys-Reference)  
  Reference for Redis keys used by the application, including username storage, chat presence, notification groups, private chat groups, and task locking.

## Purpose

The goal of this wiki is to keep all relevant technical documentation in one place, making it easier for developers to understand, install, run, and maintain the project.

## Notes

- Documentation should stay focused on technical implementation and project maintenance.
- Sensitive information such as secrets, credentials, tokens, or production-only infrastructure details should never be included in the wiki.
