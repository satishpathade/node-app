# Node.js Application Deployment with Jenkins Freestyle Pipeline

This project demonstrates how to deploy a **Node.js application using Jenkins Freestyle jobs** by breaking the CI/CD process into **four simple jobs**. 

---


### Required Software
| Requirement | Description |
|-------------|-------------|
| Jenkins | Automation server used to run CI/CD jobs |
| Node.js | Runtime environment for running the Node.js application |
| npm | Package manager used to install Node.js dependencies |
| Git | Version control system to pull source code |
| PM2 | Process manager for Node.js (`npm install -g pm2`) |
| Application Port | Required port must be open ( 3000) |
| Jenkins User Permissions | Jenkins user must have required read/write permissions |

---

## Deployment Flow

The deployment is handled using **4 Jenkins Freestyle jobs** executed in sequence (Build other project):

- **01-setup-env** – Prepare the server environment  
- **02-node-pull** – Pull source code from Git  
- **03-install-dependency** – Install Node.js dependencies  
- **04-deploy-node** – Deploy the app using PM2  

Each job has a **single responsibility**, which makes troubleshooting easier.

---

## Pipeline Flow

## Job: 01-setup-env
Prepare and verify the server environment.
```
sudo apt update 
sudo apt install nodejs -y
sudo apt install npm -y
sudo npm install -g pm2

```
## Job: 02-node-pull
Pull Node.js application code from the Git repository using git plugin.

## Job: 03-install-dependency
Install required Node.js dependencies using npm.
```
cd /var/lib/jenkins/workspace/02-node-pull /
cd "$JENKINS_HOME"/workspace/02-node-pull
npm install
```
## Job: 04-deploy-node
Start or restart the Node.js application using PM2.
```
cd /var/lib/jenkins/workspace/02-node-pull
sudo pm2 start app.js --name node-app || pm2 restart node-app
```

## Jenkins Job Execution Order
    01-setup-env
        ↓
    02-node-pull
        ↓
    03-install-dependency
        ↓
    04-deploy-node

---

## Run the Pipeline

1. Go to Jenkins Dashboard
2. Click on `01-setup-env`
3. Click "Build Now"
4. Watch the pipeline progress through all 4 jobs
5. Check logs for any errors

---

## Accessing the Application
Once deployed, access the application using:
```
http://<server-ip>:3000
```
**Make sure**
- The port **3000** is open in the security group
- The app is listening on **0.0.0.0**

----

## Author
Satish Pathade 
Jenkins | DevOps Engineer