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
This application is a simple IT ticket dashboard that allows users to create, view, and track support tickets. Each ticket has a title, description, status, and timestamp. The application is built across three containers: Apache serves as the public-facing reverse proxy that receives all incoming traffic, Flask handles the backend API logic and communicates with the database, and MariaDB stores the ticket data persistently. A user interacts with the dashboard through their browser, submitting and viewing tickets, while Apache quietly routes their requests to Flask behind the scenes.

# Prerequisites
The following must be installed and configured on the VM before this lab will work:

- Docker (installed via the official Docker Engine guide for Ubuntu)
- Docker Compose (included with Docker Engine)
- Git (to clone the repository)
- VSCode with the Remote-SSH extension (to connect to the VM and edit files)
- A user account added to the docker group so Docker commands can run without sudo

# Getting Started
Follow these steps to bring the stack up from a fresh clone:

1. Clone the repository and navigate into it:
   git clone https://github.com/nahomeelias56/inet4031-lab13.git
   cd inet4031-lab13

2. Create your environment file from the example:
   cp .env.example .env

3. Open the .env file and replace all placeholder values with your own passwords:
   nano .env

4. Stop the system Apache service if it is running so it does not conflict with Docker on port 80:
   sudo systemctl stop apache2

5. Build and start all three containers:
   docker compose up --build

6. In a second terminal, verify the containers are healthy:
   docker compose ps

7. Open your browser and go to http://YOUR-VM-IP:80 to view the ticket dashboard.

# Configuration
The .env file holds all credentials used by the application. It is never committed to version control because it contains sensitive passwords. A teammate cloning this repository will need to create their own .env file using the provided .env.example as a template.

The following variables must be filled in:

- DB_ROOT_PASSWORD: The root password for the MariaDB instance
- DB_NAME: The name of the database (must be ticketdb to match init.sql)
- DB_USER: The username Flask uses to connect to the database
- DB_PASSWORD: The password for that user

All four values are required. If any are missing or mismatched, the Flask container will fail to connect to the database and the application will not work.

# Verification
Once the stack is running, verify it is working correctly using the following steps:

1. Check that db and app containers show a healthy status:
   docker compose ps

2. Confirm the health endpoint returns a connected status:
   curl http://localhost:80/health
   Expected: {"database": "connected", "status": "healthy"}

3. Confirm the tickets API returns data:
   curl http://localhost:80/api/tickets
   Expected: a JSON array containing at least one ticket

4. Run the automated check script to validate all conditions:
   chmod +x check-lab.sh
   ./check-lab.sh
   All checks should display PASS. If any fail, the script will print a hint describing what to fix.

# Feedback
Overall this lab was a great introduction to Docker and Docker Compose. Getting to work with a real multi-service application made the concepts much easier to understand compared to just reading about them. The wiki was detailed and helpful for walking through each step. One thing that could be improved is a heads up about potential network/DNS issues inside Docker builds, as that was a common sticking point that required extra troubleshooting. Adding a short troubleshooting section to the wiki for that specific issue would save a lot of time for future students.
