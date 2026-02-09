# 🚀 Strapi Application – Dockerized Setup

This project demonstrates how to **containerize a Strapi application using Docker** and run it locally in a clean, reproducible environment.  
It is designed for **DevOps beginners** to understand real-world Docker workflows, environment variables, and debugging practices.

---

## 📌 Project Overview

- **Framework**: Strapi (Headless CMS)
- **Runtime**: Node.js 18 (LTS)
- **Containerization**: Docker
- **Database**: SQLite (local development)
- **Environment Management**: `.env` file (runtime injection)

---

## 🎯 Why Docker for Strapi?

Using Docker helps to:
- Avoid “works on my machine” issues
- Ensure consistent environments
- Prepare the app for CI/CD and cloud deployment
- Learn real DevOps practices

---

## 🗂️ Project Structure

```bash
my-strapi/
├── Dockerfile
├── .dockerignore
├── .env
├── .env.example
├── package.json
├── package-lock.json
├── src/
├── config/
├── database/
├── public/
└── README.md



loom link :- https://www.loom.com/share/cd8d9353c6dc4a88987ecb1060b5e1d5



1️⃣ Build Docker Image
sudo docker build -t strapi-app .

2️⃣ Run Container with Environment Variables
sudo docker run -d \
  --env-file .env \
  -p 1337:1337 \
  --name strapi-container \
  strapi-app

3️⃣ Check Logs
sudo docker logs -f strapi-container


You should see:

✔ Strapi started successfully

4️⃣ Open Strapi Admin Panel

Open your browser:

http://localhost:1337/admin

🧪 Debugging Tips (DevOps Style)

Check container status:

docker ps -a


Inspect logs:

docker logs strapi-container


Verify env variables inside container:

docker exec -it strapi-container printenv
