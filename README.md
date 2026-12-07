# Critical Thinking Project: Deploying a MERN Stack on an EC2 Instance

## 1. Project Objective

The objective of this project is to develop critical thinking and practical technical skills by deploying a MERN (MongoDB, Express.js, React.js and Node.js) stack application on an Amazon EC2 instance.

This project demonstrates the process of setting up a cloud server, installing the required software, configuring a database, deploying a full-stack web application and ensuring that the application runs successfully.

The project also provides practical experience in cloud computing, web development, Linux server administration and troubleshooting deployment issues.

## 2. Project Overview

For this project, I developed and deployed a **Student Management System** using the MERN stack.

The application allows users to:

- Add new student records.
- View all student records.
- Update existing student information.
- Delete student records.
- View the total number of students.

The application uses MongoDB Atlas as the cloud database and Amazon EC2 to host the application.

### Live Application

**Application URL:** http://16.170.228.49

**AWS Region:** Europe (Stockholm) – `eu-north-1`

**Operating System:** Ubuntu Linux

**Database:** MongoDB Atlas Free Tier

> Note: The application currently uses HTTP rather than HTTPS because a custom domain name has not been configured.

## 3. Technologies Used

| Technology | Purpose |
|---|---|
| MongoDB Atlas | Cloud database |
| Express.js | Backend framework |
| React.js | Frontend development |
| Node.js | JavaScript runtime |
| Vite | Frontend build tool |
| Axios | API communication |
| AWS EC2 | Cloud server hosting |
| Ubuntu | Server operating system |
| Nginx | Web server and reverse proxy |
| PM2 | Backend process management |
| Git | Version control |

## 4. Step-by-Step Deployment Process

### Step 1: Create an AWS Account

1. Visit https://aws.amazon.com/
2. Create an AWS account.
3. Sign in to the AWS Management Console.
4. Navigate to the EC2 service.
5. Select the Stockholm region (`eu-north-1`).

**Screenshot 1: AWS Management Console**

![Screenshot-1](Screenshot-1.png)

### Step 2: Launch an EC2 Instance

1. Open the EC2 dashboard.
2. Select **Launch Instance**.
3. Enter the instance name: `MERN-Student-Management-System`.
4. Select Ubuntu as the operating system.
5. Select an eligible instance type.
6. Create or select an SSH key pair.
7. Configure the network settings.
8. Launch the instance.

The EC2 instance provides the virtual server required to host the MERN application.

**Screenshot 2: EC2 Instance Configuration**

![Screenshot-2](Screenshot-2.png)

**Screenshot 3: Running EC2 Instance**

![Screenshot-3](Screenshot-3.png)

### Step 3: Configure EC2 Security Group

The security group controls incoming network traffic to the EC2 instance.

The following inbound rules were configured:

| Type | Protocol | Port | Source |
|---|---|---|---|
| SSH | TCP | 22 | Administrator IP address |
| HTTP | TCP | 80 | 0.0.0.0/0 |

SSH access was restricted to the administrator's IP address, while HTTP access was enabled to allow users to access the application through a web browser.

The backend port (5000) was not exposed publicly because Nginx forwards API requests internally.

**Screenshot 4: EC2 Security Group Inbound Rules**

![Screenshot-4](Screenshot-4.png)

### Step 4: Connect to the EC2 Instance Using SSH

The SSH private key downloaded during instance creation was used to connect to the Ubuntu server.

From Windows PowerShell, the following command was executed:

```bash
ssh -i "C:\Users\hp\Downloads\dayossh.pem" ubuntu@16.170.228.49
```

After successfully connecting, the Ubuntu terminal displayed the server command prompt.

**Screenshot 5: Successful SSH Connection**

![Screenshot-5](Screenshot-5.png)

### Step 5: Update the Ubuntu Server

After connecting to the EC2 instance, the server packages were updated.

Commands used:

```bash
sudo apt update
sudo apt upgrade -y
```

Additional development tools were installed:

```bash
sudo apt install -y curl git build-essential
```

These packages provide the tools needed to install dependencies and run the application.

### Step 6: Install Node.js and npm

Node.js is required to run the Express backend, while npm is used to install project dependencies.

Node.js was installed and verified.

Commands used to check the installation:

```bash
node -v
npm -v
```

Installed versions:

- Node.js: v22.23.5
- npm: 10.9.9

Git was also installed and verified:

```bash
git --version
```

**Screenshot 6: Software Installation and Version Verification**

![Screenshot-6](Screenshot-6.png)

### Step 7: Create a MongoDB Atlas Database

MongoDB Atlas was used to create a cloud-hosted database.

Steps followed:

1. Visit https://www.mongodb.com/atlas
2. Create an account or sign in.
3. Create a new project.
4. Create a free M0 cluster.
5. Select AWS as the cloud provider.
6. Select the Ireland region (`eu-west-1`).
7. Create a database user.
8. Configure Network Access.
9. Add the EC2 public IP address to the IP access list.
10. Copy the MongoDB connection string.

The database was named:

```text
mern_project
```

The MongoDB connection string was stored in the backend `.env` file.

Example configuration:

```env
PORT=5000
MONGODB_URI=your_mongodb_connection_string
```

**Important:** The actual database password and connection credentials must not be shared publicly or uploaded to GitHub.

**Screenshot 7: MongoDB Atlas Cluster**

![Screenshot-7](Screenshot-7.png)

**Screenshot 8: MongoDB Atlas Network Access**

![Screenshot-8](Screenshot-8.png)

### Step 8: Set Up the Project Directory

The project directory was created on the EC2 server.

The main project directory was:

```bash
mkdir -p ~/mern-project
cd ~/mern-project
```

The project was organised into two main directories:

```text
mern-project/
│
├── backend/
│
└── frontend/
```

The backend contains the Express server, database model and API routes.

The frontend contains the React application and user interface.

### Step 9: Configure the Backend

The backend was developed using Node.js and Express.js.

The following packages were installed:

```bash
cd ~/mern-project/backend

npm init -y

npm install express mongoose dotenv cors

npm install --save-dev nodemon
```

The backend was configured to connect to MongoDB Atlas using Mongoose.

#### Student Model

The Student model was created in:

```text
backend/models/Student.js
```

The model contains the following fields:

- Name
- Email
- Course
- Age
- Created and updated timestamps

#### Student Routes

The API routes were created in:

```text
backend/routes/studentRoutes.js
```

The following CRUD operations were implemented:

| Method | Endpoint | Function |
|---|---|---|
| POST | /api/students | Create student |
| GET | /api/students | Retrieve all students |
| GET | /api/students/:id | Retrieve one student |
| PUT | /api/students/:id | Update student |
| DELETE | /api/students/:id | Delete student |

#### Server Configuration

The main backend file was:

```text
backend/server.js
```

The server was configured to:

1. Import Express, Mongoose, dotenv and CORS.
2. Enable JSON request handling.
3. Connect to MongoDB Atlas.
4. Register the student API routes.
5. Start the Express server on port 5000.

The backend listens on:

```text
0.0.0.0:5000
```

**Screenshot 9: Backend Project Files**

![Screenshot-9](Screenshot-9.png)

### Step 10: Configure the Frontend

The frontend was created using React and Vite.

The following commands were used:

```bash
cd ~/mern-project

npm create vite@latest frontend -- --template react

cd frontend

npm install

npm install axios
```

The React application was developed to provide a simple interface for managing student records.

The main frontend files include:

```text
frontend/src/
│
├── App.jsx
├── App.css
├── index.css
└── main.jsx
```

The frontend communicates with the backend API using Axios.

The Vite development proxy was configured in `vite.config.js` to forward API requests to the backend during development.

**Screenshot 10: Student Management System Frontend**

![Screenshot-10](Screenshot-10.png)

### Step 11: Test the Application Locally on the EC2 Server

Before production deployment, the backend and frontend were tested.

The backend was started using:

```bash
node server.js
```

The frontend development server was started using:

```bash
npm run dev -- --host 0.0.0.0
```

The application was accessed through an SSH tunnel during development.

After testing, the development servers were stopped and the production deployment process began.

### Step 12: Test the Backend API

The backend API was tested using curl.

Command:

```bash
curl http://localhost:5000/api/students
```

The response was:

```json
[]
```

This indicated that the API was responding successfully and the database contained no student records at that point.

### Step 13: Build the React Application for Production

The React frontend was built into static production files using Vite.

Commands used:

```bash
cd ~/mern-project/frontend

npm run build
```

The build generated the following output:

```text
dist/
├── index.html
└── assets/
```

The production files were generated successfully.

**Screenshot 11: Successful Vite Production Build**

![Screenshot-11](Screenshot-11.png)

### Step 14: Install and Configure Nginx

Nginx was used as the production web server.

Installation command:

```bash
sudo apt install -y nginx
```

Nginx was enabled and started:

```bash
sudo systemctl enable --now nginx
```

The production frontend files were copied to the Nginx web directory:

```bash
sudo mkdir -p /var/www/student-management-system

sudo cp -r ~/mern-project/frontend/dist/. /var/www/student-management-system/

sudo chown -R www-data:www-data /var/www/student-management-system
```

The default Nginx configuration file was edited:

```bash
sudo nano /etc/nginx/sites-available/default
```

The following configuration was used:

```nginx
server {
    listen 80 default_server;
    listen [::]:80 default_server;

    server_name _;

    root /var/www/student-management-system;
    index index.html;

    location / {
        try_files $uri $uri/ /index.html;
    }

    location /api/ {
        proxy_pass http://127.0.0.1:5000/api/;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

The configuration allows Nginx to:

- Serve the React frontend.
- Handle frontend routes.
- Forward API requests to the Express backend.
- Keep the backend accessible internally rather than exposing port 5000 publicly.

The Nginx configuration was tested:

```bash
sudo nginx -t
```

Nginx was reloaded:

```bash
sudo systemctl reload nginx
```

**Screenshot 12: Nginx Configuration**

![Screenshot-12](Screenshot-12.png)

**Screenshot 13: Successful Nginx Configuration Test**

![Screenshot-13](Screenshot-13.png)

### Step 15: Resolve the Nginx Configuration Conflict

During deployment, the API requests initially returned the React HTML page instead of the expected JSON response.

Further investigation showed that Nginx was using an older configuration called `mern-app`.

The old configuration pointed to a different frontend directory and backend port.

The active configuration was investigated using:

```bash
sudo nginx -T 2>/dev/null | grep -n -E 'server_name|listen 80|root |location /api|proxy_pass'
```

The enabled Nginx sites were checked:

```bash
ls -l /etc/nginx/sites-enabled/
```

The old configuration was disabled and the correct default configuration was enabled:

```bash
sudo rm /etc/nginx/sites-enabled/mern-app

sudo ln -s /etc/nginx/sites-available/default /etc/nginx/sites-enabled/default
```

The configuration was tested and Nginx was reloaded:

```bash
sudo nginx -t

sudo systemctl reload nginx
```

The API was tested again:

```bash
curl http://localhost/api/students
```

The expected JSON response was received:

```json
[]
```

This confirmed that Nginx was forwarding API requests to the correct backend.

### Step 16: Install and Configure PM2

PM2 was installed globally to manage the Node.js backend process.

Installation command:

```bash
sudo npm install -g pm2
```

The backend was started using PM2:

```bash
cd ~/mern-project/backend

pm2 start server.js --name student-backend
```

The process status was checked:

```bash
pm2 status
```

The backend appeared with the status:

```text
student-backend    online
```

### Step 17: Configure Automatic Backend Startup

PM2 was configured to start automatically whenever the EC2 instance restarts.

First, the startup command was generated:

```bash
pm2 startup
```

PM2 displayed a systemd command, which was copied and executed:

```bash
sudo env PATH=$PATH:/usr/bin /usr/lib/node_modules/pm2/bin/pm2 startup systemd -u ubuntu --hp /home/ubuntu
```

The current process list was saved:

```bash
pm2 save
```

The backend status was verified:

```bash
pm2 status
```

The `student-backend` process was confirmed as online.

**Screenshot 14: PM2 Process Status**

![Screenshot-14](Screenshot-14.png)

### Step 18: Test the Live Application

The application was opened in a web browser using the EC2 public IP address:

http://16.170.228.49

The following tests were completed:

#### Test 1: Add Student

A new student record was created using the web interface.

Test student:
       
- Name:   David Wilson
- Email:  david@example.com
- Course: Computer Science
- Age:    21

**Result:** Student record was successfully added.

![Screenshot-15](Screenshot-15.png)

#### Test 2: Update Student

The student's course was changed from Computer Science to Information Technology.

**Result:** The updated information appeared in the student records table.

![Screenshot-16](Screenshot-16.png)

#### Test 3: Delete Student

The student record was deleted using the Delete button.

**Result:** The record was removed successfully and the total student count returned to zero.

![Screenshot-17](Screenshot-17.png)

## 5. Challenges Faced and Solutions

During the deployment process, several technical issues were identified and resolved.

| Challenge | Solution |
|---|---|
| SSH connection was unsuccessful initially | Checked and corrected the EC2 security group SSH inbound rule. |
| Backend stopped running during development | Used PM2 to manage the backend process. |
| API initially returned React HTML instead of JSON | Investigated the active Nginx configuration and identified an older enabled site. |
| Nginx was pointing to an incorrect frontend directory and backend port | Disabled the old `mern-app` configuration and enabled the correct default configuration. |
| Frontend needed production hosting | Built the React application using Vite and copied the files to the Nginx web directory. |
| Website displayed Not Secure in the browser | Identified that the application uses HTTP and does not currently have an SSL certificate. |

These challenges helped develop troubleshooting skills and a better understanding of how different parts of a full-stack application communicate in a cloud environment.

## 6. Final Testing Results

The following tests were completed successfully:

| Test | Result |
|---|---|
| EC2 instance running | Successful |
| SSH connection | Successful |
| Node.js installation | Successful |
| npm installation | Successful |
| MongoDB Atlas connection | Successful |
| Backend API | Successful |
| React frontend build | Successful |
| Nginx configuration | Successful |
| Nginx API reverse proxy | Successful |
| Add student | Successful |
| View student records | Successful |
| Update student | Successful |
| Delete student | Successful |
| PM2 process management | Successful |
| PM2 automatic startup | Configured |
| Public application access | Successful |

## 7. Final Application Details

| Item | Details |
|---|---|
| Project | Student Management System |
| Stack | MERN |
| Cloud platform | Amazon Web Services |
| Hosting service | EC2 |
| Operating system | Ubuntu |
| AWS region | eu-north-1 |
| Database | MongoDB Atlas |
| Web server | Nginx |
| Process manager | PM2 |
| Backend port | 5000 (internal) |
| Public HTTP port | 80 |
| Application URL | http://16.170.228.49 |

## Deployment Testing

The MERN Student Management System was successfully deployed on an AWS EC2 Ubuntu server. The backend API, MongoDB database connection, and Nginx reverse proxy were tested.

### 1. MongoDB Connection Test

**Command:**
```bash
pm2 logs student-backend --lines 30 --nostream
```

**Expected output:**
```text
MongoDB connected successfully!
Server running on port 5000
```

**Result:** PASSED

MongoDB successfully connected to the backend application, allowing the server to start.

### 2. Create Student Test (POST)

**Command:**
```bash
TEST_EMAIL="deploy-test-$(date +%s)@example.com"

curl -i -X POST http://localhost/api/students \
-H "Content-Type: application/json" \
-d "{\"name\":\"Deployment Test\",\"email\":\"$TEST_EMAIL\",\"course\":\"Testing\",\"age\":20}"
```

**Expected response:** `HTTP/1.1 201 Created`

**Result:** PASSED

A new student record was successfully created and stored in MongoDB. The API returned the student details, including a unique MongoDB ID.

### 3. Retrieve Student Test (GET)

**Command:**
```bash
curl -i http://localhost/api/students/6b16e578129dd4f72a79407a
```

**Expected response:** `HTTP/1.1 200 OK`

**Result:** PASSED

The application successfully retrieved the previously created student record from MongoDB.

### 4. Update Student Test (PUT)

**Command:**
```bash
curl -i -X PUT http://localhost/api/students/6b16e578129dd4f72a79407a \
-H "Content-Type: application/json" \
-d '{"name":"Deployment Test","email":"deploy-test-1796662646@example.com","course":"Computer Science","age":21}'
```

**Expected response:** `HTTP/1.1 200 OK`

**Result:** PASSED

The student record was successfully updated. The course was changed to `Computer Science`, and the age was changed to `21`.

### 5. Delete Student Test (DELETE)

**Command:**
```bash
curl -i -X DELETE http://localhost/api/students/6b16e578129dd4f72a79407a
```

**Expected response:** `HTTP/1.1 200 OK`

**Response body:**
```json
{
  "message": "Student deleted successfully"
}
```

**Result:** PASSED

The student record was successfully deleted from MongoDB.

### 6. Nginx Reverse Proxy Test

The API requests were sent through Nginx using:

```text
http://localhost/api/students
```

**Result:** PASSED

Nginx successfully forwarded API requests to the Node.js backend running on port `5000`.

### 7. Test Summary

| Test | HTTP Status | Result |
|---|---|---|
| MongoDB Connection | Connected | PASSED |
| Create Student (POST) | 201 Created | PASSED |
| Retrieve Student (GET) | 200 OK | PASSED |
| Update Student (PUT) | 200 OK | PASSED |
| Delete Student (DELETE) | 200 OK | PASSED |
| Nginx Reverse Proxy | 200 OK | PASSED |

### Conclusion

All backend deployment tests were completed successfully. The MongoDB database connection was verified, and all CRUD operations (Create, Read, Update, and Delete) worked as expected.

The Nginx reverse proxy also successfully forwarded API requests to the Node.js backend.

**Overall Backend Testing Status: SUCCESSFUL**

The project successfully demonstrated the deployment of a MERN stack application on an Amazon EC2 instance.

Throughout the project, I gained practical experience in creating and configuring a cloud server, installing software, connecting to MongoDB Atlas, configuring a backend API, building a React frontend and deploying the application using Nginx.

I also learned how to manage backend processes using PM2 and how to investigate and resolve deployment issues involving SSH connectivity, Nginx configuration and API communication.

The final application is publicly accessible through the EC2 public IP address and all main CRUD operations have been tested successfully.

This project improved my understanding of cloud computing, full-stack web development, Linux administration and real-world deployment troubleshooting.

## Reference

MongoDB MERN Stack Tutorial:

https://www.mongodb.com/resources/languages/mern-stack-tutorial

AWS EC2 Documentation:

https://docs.aws.amazon.com/ec2/

Nginx Documentation:

https://nginx.org/en/docs/

PM2 Documentation:

https://pm2.keymetrics.io/docs/

---

**Project Status: Successfully Deployed**

**Live Application:** http://16.170.228.49
