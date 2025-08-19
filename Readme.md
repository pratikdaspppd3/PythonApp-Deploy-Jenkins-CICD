
# 🐍 Python Application Deployment via Jenkins CI/CD

## 📌 Introduction
This project demonstrates how to deploy a **Python web application** using a **CI/CD pipeline with Jenkins**.  
The pipeline is designed to automatically pull the latest code from GitHub, install dependencies, run tests, and deploy the application to an **AWS EC2 Ubuntu server**.  
Using Jenkins, the deployment process becomes **automated, reliable, and repeatable**, minimizing human error and ensuring faster software delivery.

---

## 🛠️ Prerequisites
Before starting, make sure you have:
- **Python 3 & pip** installed on the server  
- **GitHub repository** with your Python application  
- **Jenkins server** running on AWS EC2 (Ubuntu)  
- **Flask** or Django (for Python web app)  
- **Gunicorn** + **NGINX** for production setup  
- **SSH key-based authentication** between Jenkins and Deployment server  
- **PM2 / Systemd** (optional) for process management  

---

## 🚀 Step 1: Launch Python App Server
1. Launch an **AWS EC2 Instance** (Ubuntu, t2.micro).  
2. Configure:
   - Name → `Python-App-Server`
   - Enable **port 5000** (Flask default) in **Security Group**
   - Enable **port 8080** for Jenkins server  

![vpc](screenshots/server.png)

![vpc](screenshots/Sg.png)
---

## 🔑 Step 2: Copy PEM File to Jenkins Server
On your local machine (Git Bash or terminal), copy the key file to the Jenkins server:  

```bash
scp -i <key-file-name> <key-file-name> ubuntu@<jenkins-public-ip>:/home/ubuntu
```

✔️ This allows Jenkins to connect to your Python app server.  

---

## 🔌 Step 3: Install Required Jenkins Plugins
Go to Jenkins → `Manage Jenkins` → `Manage Plugins` → `Available Plugins`  
Install:
- **SSH Agent**
- **Pipeline**
- **GitHub Integration**
- **SSH Build Agent**  

Restart Jenkins after installation.  

---

## ⚙️ Step 4: Create Jenkins Job
1. Click **New Item**  
2. Name → `Python-App-Deployment`  
3. Choose → **Pipeline**  
4. Source code → GitHub repository containing your Python app + `Jenkinsfile`  

![vpc](screenshots/job.png)
---

## 🔑 Step 5: Configure Jenkins Credentials
1. Go to **Manage Jenkins → Credentials → Global**  
2. Add new credential:  
   - Kind → **SSH Username with private key**  
   - ID → `ssh-key-credential`  
   - Username → `ubuntu`  
   - Private Key → Paste PEM key contents  

✔️ Jenkins can now connect to the deployment server.  

![vpc](screenshots/credential.png)
---

## 📜 Step 6: Configure Jenkins Pipeline
1. Go to your job `Python-App-Deployment` → Configure  
2. Select:  
   - **Pipeline from SCM**  
   - SCM → Git  
   - Repository URL → `https://github.com/<your-username>/<repo>.git`  
   - Branch → `main` or `master`  
   - Script Path → `Jenkinsfile`  

Click **Save** → **Build Now** ✅  

![vpc](screenshots/configire.png)


---

## 🔄 Step 7: Setup GitHub Webhook
1. Go to GitHub → Your Repo → Settings → Webhooks  
2. Add webhook:  

```
http://<jenkins-public-ip>:8080/github-webhook/
```

Now every code push triggers Jenkins automatically.  

![vpc](screenshots/webhook.png)

![vpc](screenshots/output.png)
---

## ✅ Deployment Workflow
1. Developer pushes code to GitHub  
2. GitHub triggers Jenkins (via webhook)  
3. Jenkins pulls latest code  
4. Installs dependencies (`pip install -r requirements.txt`)  
5. Runs tests  
6. Deploys app on EC2 server with **Gunicorn + NGINX**  

---

## 📖 Summary
- **Fully automated CI/CD pipeline** for Python app deployment  
- **Jenkins + GitHub Webhook** for continuous integration  
- **SSH Authentication** for secure server access  
- **NGINX + Gunicorn** for production-ready environment  
- Ensures **fast, reliable, and repeatable deployments** 🚀  

---

## 🤝 Connect With Me

📬 [LinkedIn](www.linkedin.com/in/pratik-das-a47493231)  
💬 Open to discussions on AWS, Linux, Web App Hosting, and DevOps!