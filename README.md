Dockerized Strapi with PostgreSQL & Nginx (TASK-3)
📌 Project Overview

This project demonstrates how to set up a Dockerized microservices environment using:

Strapi – Headless CMS

PostgreSQL – Relational Database

Nginx – Reverse Proxy

Docker & Docker Compose – Container orchestration

All services run on a user-defined Docker bridge network and the Strapi Admin Dashboard is accessible via:

http://localhost/admin

🧱 Architecture Overview
Client (Browser)
      |
      v
Nginx (Port 80)
      |
      v
Strapi (Port 1337, internal)
      |
      v
PostgreSQL (Port 5432, internal)

Key Points:

Nginx acts as a reverse proxy

Strapi connects to PostgreSQL using environment variables

All containers run on the same Docker network (strapi-net)

No direct exposure of Strapi or PostgreSQL ports to the host

📁 Project Structure
docker-strapi/
│
├── docker-compose.yml
│
├── my-strapi/              # Strapi application source code
│
├── strapi/
│   └── Dockerfile
│
├── postgres/
│   └── Dockerfile
│
└── nginx/
    ├── Dockerfile
    └── nginx.conf

⚙️ Prerequisites

Make sure the following are installed on your system:

Docker

Docker Compose

Node.js (v18+) → required only to create Strapi app once

🛠️ Step-by-Step Setup Guide
1️⃣ Install Docker
sudo apt update
sudo apt install -y docker.io
sudo systemctl start docker
sudo systemctl enable docker


Add your user to Docker group:

sudo usermod -aG docker $USER
newgrp docker


Verify:

docker --version

2️⃣ Install Docker Compose Plugin
sudo apt install -y docker-compose-plugin


Verify:

docker compose version

3️⃣ Install Node.js (Only for Strapi Creation)
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt install -y nodejs


Verify:

node -v
npm -v
npx -v

4️⃣ Create the Strapi Application (One-Time Step)

From project root:

npx create-strapi-app my-strapi --quickstart


When prompted:

Login / Sign up → Skip

Verify creation:

ls my-strapi


You should see:

package.json
src
config
database
node_modules

5️⃣ Build and Run Containers

From the project root:

docker compose down -v
docker compose build --no-cache
docker compose up -d

6️⃣ Verify Containers
docker compose ps


Expected:

postgres   Up
strapi     Up
nginx      Up

7️⃣ Access the Application

Open browser:

http://localhost/admin


On first load:

Strapi builds the Admin UI (may take 1–5 minutes)

Create your admin user

Login to Strapi Dashboard

🔐 Environment Variables Used
PostgreSQL
POSTGRES_USER=strapi
POSTGRES_PASSWORD=strapi123
POSTGRES_DB=strapidb

Strapi Database Configuration
DATABASE_CLIENT=postgres
DATABASE_HOST=postgres
DATABASE_PORT=5432
DATABASE_NAME=strapidb
DATABASE_USERNAME=strapi
DATABASE_PASSWORD=strapi123
DATABASE_SSL=false

🌐 Docker Network

Network Name: strapi-net

Type: Bridge

Purpose: Internal communication between container


Loom Video Demonstration

🎥 Loom Video Link:
👉 https://www.loom.com/share/068532368eac472c8f60bff57a108209

The Loom video demonstrates:

Project structure

Docker Compose execution

Running containers

Accessing Strapi Admin Dashboard

📦 Submission Details

Pull Request Link: (Add GitHub PR link here)

Loom Video Link: (Add Loom link here)

🧠 Key Learnings

Docker build context and COPY behavior

Container networking using service names

Reverse proxy with Nginx

Database driver requirements for Strapi (pg)

Debugging real-world Docker & Strapi issues

✅ Task Completion Checklist

 User-defined Docker network created

 PostgreSQL container configured

 Strapi connected to PostgreSQL

 Nginx reverse proxy configured

 Strapi Admin accessible via /admin

 README documentation completed

 Loom video recorded

👨‍💻 Author

Name: Piyush
Role: DevOps Engineer (Training Task)
Task: TASK-3 – Dockerized Strapi Environment
