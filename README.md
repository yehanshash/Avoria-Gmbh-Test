# 🚀 DevOps Test Deployment with Docker & NGINX

This project demonstrates how to deploy a custom HTML page using **Docker** and the official **NGINX** container.

---

## 📋 Prerequisites

Before starting, make sure you have:

* macOS / Windows / Linux
* **Docker Desktop** installed

Download Docker from:
👉 https://www.docker.com/products/docker-desktop/

After installation, verify Docker is working:

```bash
docker --version
```
```bash
docker ps
```

---

## 📥 Step 1 – Clone the Repository

```bash
git clone https://github.com/yehanshash/Avoria-Gmbh-Test.git
```
```bash
cd YOUR_CLONED_FOLDER
```

---

## 🐳 Step 2 – Pull NGINX Image

```bash
docker pull nginx
```

---

## ▶️ Step 3 – Run NGINX Container

```bash
docker run --name my-nginx -p 8080:80 -d nginx
```


Check container status:

```bash
docker ps
```

---

## 📂 Step 4 – Replace Default NGINX Page with Project Index File

Copy your repository's `index.html` into the running container:

```bash
docker cp index.html my-nginx:/usr/share/nginx/html/index.html
```

Restart container to apply changes:

```bash
docker restart my-nginx
```

---

## 🌐 Step 5 – Access the Website

Open your browser and visit:

```
http://localhost:8080
```
OR
```
http://127.0.0.1:8080
```

You should see:

```
🚀 DevOps Test Deployment
```

---

# 🛠 Troubleshooting

## ❌ Port 8080 Already in Use

Error example:

```
Bind for 0.0.0.0:8080 failed: port is already allocated
```

Solution:

```bash
docker ps
docker stop my-nginx
docker rm my-nginx
```

Or run on a different port:

```bash
docker run --name my-nginx -p 9090:80 -d nginx
```

Then access:

```
http://localhost:9090
```

---

## ❌ Container Not Running

Check:

```bash
docker ps -a
```

Start container:

```bash
docker start my-nginx
```

---

## ❌ Changes Not Showing

Try hard refresh in browser:

* Mac: `Cmd + Shift + R`
* Windows: `Ctrl + Shift + R`

Or restart container:

```bash
docker restart my-nginx
```

---

## 🧹 Cleanup (Optional)

Stop and remove container:

```bash
docker stop my-nginx
docker rm my-nginx
```

Remove nginx image:

```bash
docker rmi nginx
```

---

# 📌 Alternative (Recommended for Real Projects)

Instead of copying files manually, you can mount the project folder:

```bash
docker run --name my-nginx \
  -p 8080:80 \
  -v $(pwd):/usr/share/nginx/html:ro \
  -d nginx
```

This automatically serves your repository files.

---

# 🎯 Result

You have successfully:

* Installed Docker
* Pulled the NGINX image
* Ran a container
* Deployed a custom HTML page
* Accessed it via browser

---

## 👨‍💻 Author

**Your Name Here**

---

## ⭐ If this project helped you, give it a star!
