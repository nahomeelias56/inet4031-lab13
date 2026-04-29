# Docker Lab: Containerizing a Three-Tier Application
**INET 4031 - Introductions to Systems**
This lab introduces Docker and Docker Compose by having you containerize a
real, multi-service application. You will package three components: Apache,
Flask, and MariaDB. These will be packaged into separate containers and wired together so they function as a complete application.
The application code and scaffolding are provided. Your job is to complete the Dockerfiles, verify the stack runs correctly, and document your work below.
> **Directions and explanations for this lab are on the repository Wiki.**
> Refer to the Wiki pages for step-by-step instructions.
---

# Project Overview
In this lab I containerized a three-tier IT ticket dashboard application using Docker and Docker Compose. The application lets users create, view, and track support tickets through a browser. Each ticket has a title, description, status, and timestamp. I packaged three services into separate containers: Apache acts as the public-facing reverse proxy that receives all incoming traffic, Flask handles the backend API logic and talks to the database, and MariaDB stores the ticket data persistently. From the user's perspective, they just see a dashboard in their browser, but behind the scenes Apache is quietly routing their requests to Flask, which reads and writes to the database.

# Prerequisites
Before this lab will work, I made sure the following were installed and configured on my VM:

- Docker (installed via the official Docker Engine guide for Ubuntu)
- Docker Compose (included with Docker Engine)
- Git (to clone the repository)
- VSCode with the Remote-SSH extension (to connect to my VM and edit files)
- My user account added to the docker group so I could run Docker commands without sudo

# Getting Started
Here are the steps I followed to bring the stack up from a fresh clone:

1. I cloned the repository and navigated into it:
   git clone https://github.com/nahomeelias56/inet4031-lab13.git
   cd inet4031-lab13

2. I created my environment file from the example:
   cp .env.example .env

3. I opened the .env file and replaced all placeholder values with my own passwords:
   nano .env

4. I stopped the system Apache service so it would not conflict with Docker on port 80:
   sudo systemctl stop apache2

5. I built and started all three containers:
   docker compose up --build

6. In a second terminal, I verified the containers were healthy:
   docker compose ps

7. I opened my browser and navigated to http://MY-VM-IP:80 to view the ticket dashboard.

# Configuration
The .env file holds all the credentials the application needs to run. I never committed it to version control because it contains sensitive passwords. I kept it out of GitHub by adding it to my .gitignore file. A teammate cloning this repository would need to create their own .env file using the provided .env.example as a template.

The variables I had to fill in were:

- DB_ROOT_PASSWORD: The root password for the MariaDB instance
- DB_NAME: The name of the database (I set this to ticketdb to match init.sql)
- DB_USER: The username Flask uses to connect to the database
- DB_PASSWORD: The password for that user

All four values are required. I learned the hard way that if DB_NAME does not match what init.sql creates, Flask will connect to the wrong database and the tickets table will not exist.

# Verification
Once my stack was running, I verified it was working correctly by doing the following:

1. I checked that the db and app containers showed a healthy status:
   docker compose ps

2. I confirmed the health endpoint returned a connected status:
   curl http://localhost:80/health
   Expected: {"database": "connected", "status": "healthy"}

3. I confirmed the tickets API returned data:
   curl http://localhost:80/api/tickets
   Expected: a JSON array containing at least one ticket

4. I ran the automated check script to validate all conditions:
   chmod +x check-lab.sh
   ./check-lab.sh
   All checks displayed PASS.

# Feedback
I really enjoyed this lab. Working with a real multi-service application made Docker concepts click in a way that just reading about them never would have. The wiki was thorough and easy to follow. The one thing I would suggest improving is adding a troubleshooting section specifically for DNS issues inside Docker builds, since that was the biggest sticking point I ran into and it took a while to figure out. A short note pointing students toward the daemon.json DNS fix would save a lot of time.
