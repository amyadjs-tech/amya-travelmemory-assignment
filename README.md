# amya-travelmemory-assignment
travelmemory-assignment

# TravelMemory Application Deployment on AWS

## 1. Project Overview

The TravelMemory application is a full-stack web application developed using the MERN stack (MongoDB, Express.js, React.js and Node.js).

The objective of this project is to deploy the TravelMemory application on AWS EC2 instances using a highly available architecture with an Application Load Balancer, Nginx reverse proxy, MongoDB Atlas, custom domain and SSL/TLS certificate.

The application is deployed across two EC2 instances in different Availability Zones to provide load balancing, fault tolerance and application availability.

---

## 2. Table of Contents

1. Project Overview
2. Table of Contents
3. Project Objectives
4. Technologies Used
5. Architecture Diagram
6. AWS Infrastructure Configuration
7. Create EC2 Instances
8. Configure Security Groups
9. Connect to EC2 Instances
10. Install Required Packages
11. Clone TravelMemory Repository
12. Configure MongoDB Atlas
13. Configure Backend Application
14. Configure PM2
15. Configure Frontend Application
16. Configure Nginx Reverse Proxy
17. Verify Application Connectivity
18. Deploy Application on Second EC2 Instance
19. Create Target Group
20. Create Application Load Balancer
21. Configure Application Health Checks
22. Configure Server Identification Headers
23. Test Load Balancing
24. Perform Failover Testing
25. Perform Server Recovery Testing
26. Configure Custom Domain Using Hostinger
27. Generate SSL Certificate Using Certbot
28. Generate SSL Certificate Using AWS ACM
29. Configure HTTPS Listener
30. Configure HTTP to HTTPS Redirection
31. Perform Final Application Testing
32. Project Folder Structure
33. Push Project to GitHub
34. Troubleshooting
35. Security Best Practices
36. Project Screenshots
37. AWS Resource Cleanup
38. Project Conclusion
39. Author

---

## 3. Project Objectives

- Deploy a MERN stack application on AWS EC2.
- Configure Node.js backend application.
- Configure React frontend application.
- Establish connectivity with MongoDB Atlas.
- Configure Nginx as a reverse proxy.
- Manage backend processes using PM2.
- Deploy application across two Availability Zones.
- Configure AWS Application Load Balancer.
- Distribute incoming traffic between multiple EC2 instances.
- Configure application-level health checks.
- Perform failover and server recovery testing.
- Configure a custom domain using Hostinger.
- Generate an SSL/TLS certificate.
- Enable HTTPS using AWS Certificate Manager.
- Maintain deployment documentation in GitHub.

---

## 4. Technologies Used

| Category | Technology |
|----------|------------|
| Cloud Platform | Amazon Web Services (AWS) |
| Compute Service | Amazon EC2 |
| Operating System | Ubuntu Linux |
| Frontend | React.js |
| Backend | Node.js, Express.js |
| Database | MongoDB Atlas |
| Web Server | Nginx |
| Reverse Proxy | Nginx |
| Process Manager | PM2 |
| Load Balancer | AWS Application Load Balancer |
| Target Group | AWS Elastic Load Balancing |
| DNS Provider | Hostinger |
| SSL/TLS Certificate | AWS Certificate Manager |
| Alternative SSL Tool | Certbot / Let's Encrypt |
| Version Control | Git |
| Source Code Management | GitHub |
| Testing Tools | curl, Browser, dig |
| Remote Connectivity | SSH |

---

## 5. Architecture Diagram

### Application Architecture

```mermaid
flowchart TD
    USER[User / Browser]
    DNS[Hostinger DNS]
    ALB[AWS Application Load Balancer]
    ACM[AWS Certificate Manager]
    TG[TravelMemory Target Group]

    USER -. DNS Lookup .-> DNS
    DNS -. CNAME Resolution .-> ALB
    USER -->|HTTPS 443| ALB
    ACM -. SSL Certificate .-> ALB

    ALB -->|HTTP 80| TG

    TG --> EC1
    TG --> EC2

    subgraph AZ1[Availability Zone us-east-1a]
        EC1[TravelMemory-Server-01]
        NG1[Nginx Port 80]
        RE1[React Frontend]
        BE1[Node.js Backend Port 3001]
        PM1[PM2 Process Manager]

        EC1 --> NG1
        NG1 --> RE1
        NG1 --> BE1
        PM1 -. Manages .-> BE1
    end

    subgraph AZ2[Availability Zone us-east-1b]
        EC2[TravelMemory-Server-02]
        NG2[Nginx Port 80]
        RE2[React Frontend]
        BE2[Node.js Backend Port 3001]
        PM2[PM2 Process Manager]

        EC2 --> NG2
        NG2 --> RE2
        NG2 --> BE2
        PM2 -. Manages .-> BE2
    end

    BE1 --> DB[(MongoDB Atlas)]
    BE2 --> DB
```

### Application Request Flow

```text
User / Browser
       |
       | HTTPS Port 443
       |
Custom Domain
travelmemory.amyalearnings.com
       |
AWS Application Load Balancer
       |
       | SSL Termination
       |
TravelMemory Target Group
       |
       +-------------------------+
       |                         |
       v                         v
TravelMemory-Server-01    TravelMemory-Server-02
us-east-1a                us-east-1b
       |                         |
    Nginx                     Nginx
    Port 80                   Port 80
       |                         |
React + Node.js           React + Node.js
Backend Port 3001         Backend Port 3001
       |                         |
       +------------+------------+
                    |
              MongoDB Atlas
```

The architecture uses SSL termination at the Application Load Balancer. Traffic between the load balancer and EC2 instances uses HTTP on port 80.

Both backend applications connect to the same MongoDB Atlas database.

---

## 6. AWS Infrastructure Configuration

| Resource | Configuration |
|----------|---------------|
| AWS Region | us-east-1 |
| Region Name | N. Virginia |
| Number of EC2 Instances | 2 |
| EC2 Instance 1 | TravelMemory-Server-01 |
| EC2 Instance 2 | TravelMemory-Server-02 |
| Availability Zone 1 | us-east-1a |
| Availability Zone 2 | us-east-1b |
| Operating System | Ubuntu |
| Load Balancer | TravelMemory-ALB |
| Load Balancer Type | Application Load Balancer |
| Target Group | TravelMemory-TG |
| Target Type | Instance |
| Target Group Protocol | HTTP |
| Target Group Port | 80 |
| Backend Port | 3001 |
| Health Check Path | /api/health |
| Custom Domain | travelmemory.amyalearnings.com |
| Certificate Provider | AWS Certificate Manager |
| Certificate Region | us-east-1 |
| Certificate Validation | DNS |

---

## 7. Create EC2 Instances

### Step 1: Open AWS Management Console

Navigate to:

AWS Console → EC2 → Instances → Launch Instances

### Step 2: Create First EC2 Instance

Configure the following:

| Parameter | Value |
|-----------|-------|
| Name | TravelMemory-Server-01 |
| AMI | Ubuntu Server |
| Instance Type | Select suitable instance type |
| Key Pair | travelmemory-key |
| Availability Zone | us-east-1a |
| Storage | As required |
| Network | VPC with suitable connectivity |

Click Launch Instance.

### Step 3: Create Second EC2 Instance

Configure the following:

| Parameter | Value |
|-----------|-------|
| Name | TravelMemory-Server-02 |
| AMI | Ubuntu Server |
| Instance Type | Select suitable instance type |
| Key Pair | travelmemory-key |
| Availability Zone | us-east-1b |
| Storage | As required |
| Network | Same VPC |

Click Launch Instance.

### Step 4: Verify Instances

Ensure that both EC2 instances are in Running state and have passed their EC2 status checks.

---

## 8. Configure Security Groups

### EC2 Security Group

Recommended inbound rules:

| Type | Protocol | Port | Source |
|------|----------|------|--------|
| SSH | TCP | 22 | Administrator IP |
| HTTP | TCP | 80 | ALB Security Group |

During initial direct application testing, HTTP access can temporarily be allowed from the administrator IP.

Remove unnecessary public access after configuring the load balancer.

### Application Load Balancer Security Group

| Type | Protocol | Port | Source |
|------|----------|------|--------|
| HTTP | TCP | 80 | 0.0.0.0/0 |
| HTTPS | TCP | 443 | 0.0.0.0/0 |

The ALB security group must allow outbound traffic to the EC2 instances on port 80.

Backend port 3001 does not need to be publicly accessible because Nginx communicates with the backend locally.

---

## 9. Connect to EC2 Instances

Open Windows PowerShell.

Navigate to the directory containing the downloaded key pair.

```powershell
cd $HOME\Downloads
```

### Connect to Server-01

```bash
ssh -i travelmemory-key.pem ubuntu@SERVER_01_PUBLIC_IP
```

### Connect to Server-02

```bash
ssh -i travelmemory-key.pem ubuntu@SERVER_02_PUBLIC_IP
```

Replace the placeholders with the current EC2 public IP addresses.

### Verify Hostname

```bash
hostname
```

### Check Public IP Address

```bash
curl -s https://checkip.amazonaws.com
```

This command is also useful for identifying the outbound public IP address that must be allowed in MongoDB Atlas.

---

## 10. Install Required Packages

Perform these steps on both EC2 instances.

### Update Packages

```bash
sudo apt update
sudo apt upgrade -y
```

### Install Git, Nginx and Utilities

```bash
sudo apt install -y git nginx curl unzip dnsutils
```

### Install Node.js

The following is an example using Node.js 22.

```bash
curl -fsSL https://deb.nodesource.com/setup_22.x | sudo -E bash -
```

```bash
sudo apt install -y nodejs
```

### Verify Installation

```bash
node -v
npm -v
git --version
nginx -v
```

### Start Nginx

```bash
sudo systemctl start nginx
sudo systemctl enable nginx
```

### Verify Nginx Status

```bash
sudo systemctl status nginx
```

---

## 11. Clone TravelMemory Repository

Original application repository:

https://github.com/UnpredictablePrashant/TravelMemory

Clone the repository.

```bash
cd ~
```

```bash
git clone https://github.com/UnpredictablePrashant/TravelMemory.git
```

Navigate to the project directory.

```bash
cd ~/TravelMemory
```

Verify the files.

```bash
ls -la
```

Expected application directories:

```text
TravelMemory/
├── backend/
├── frontend/
└── README.md
```

---

## 12. Configure MongoDB Atlas

### Step 1: Open MongoDB Atlas

Website:

https://cloud.mongodb.com/

### Step 2: Create MongoDB Cluster

- Create or select an organization.
- Create or select a project.
- Create a MongoDB database cluster.
- Select an appropriate cloud provider and region.

### Step 3: Create Database User

Navigate to:

Database Access → Database Users → Add New Database User

Configure:

- Authentication Method: Password
- Username: Database username
- Password: Strong database password
- Permissions: Required application database access

### Step 4: Configure Network Access

Navigate to:

Database & Network Access → IP Access List

Click Add IP Address.

Add the current outbound public IP addresses of both EC2 instances.

Run the following command on each server to identify its outbound IP address:

```bash
curl -s https://checkip.amazonaws.com
```

Add the returned addresses using CIDR /32.

Example:

```text
SERVER_01_OUTBOUND_IP/32
SERVER_02_OUTBOUND_IP/32
```

Wait until both entries show Active status.

### Step 5: Obtain MongoDB Connection String

Navigate to:

Database Cluster → Connect → Drivers

Copy the MongoDB connection string.

Example:

```text
mongodb+srv://USERNAME:PASSWORD@CLUSTER.mongodb.net/travelmemory?retryWrites=true&w=majority
```

Replace the placeholders with the actual MongoDB credentials and cluster hostname.

Never commit the actual connection string to GitHub.

Both EC2 instances must use the same MongoDB database.

---

## 13. Configure Backend Application

Navigate to the backend directory.

```bash
cd ~/TravelMemory/backend
```

### Install Backend Dependencies

```bash
npm install
```

### Check Application Entry Point

```bash
cat package.json
```

### Configure Environment Variables

```bash
nano .env
```

Example configuration:

```env
PORT=3001
MONGO_URI=mongodb+srv://USERNAME:PASSWORD@CLUSTER.mongodb.net/travelmemory
```

Use the environment variable names expected by the actual backend source code.

Check the source code if necessary.

```bash
grep -R -n "process.env" \
--exclude-dir=node_modules \
--exclude=.env \
--exclude=package-lock.json .
```

Save and exit.

Protect the environment file.

```bash
chmod 600 .env
```

### Start Backend Application

For initial testing:

```bash
node index.js
```

Expected successful application logs:

```text
Connected to MongoDB
Server started at http://localhost:3001
```

Stop the foreground process using Ctrl+C before starting it with PM2.

### Alternative Background Process Command

The backend can also be started using nohup.

```bash
nohup node index.js > backend.log 2>&1 &
```

Explanation:

- nohup keeps the process running after terminal disconnection.
- node index.js starts the backend application.
- backend.log stores application output.
- 2>&1 redirects standard error to standard output.
- & runs the process in the background.

For this deployment, PM2 is preferred because it provides process monitoring, automatic restart and startup management.

Do not run both nohup and PM2 versions simultaneously on the same port.

---

## 14. Configure PM2

### Install PM2

```bash
sudo npm install -g pm2
```

### Verify PM2 Installation

```bash
pm2 --version
```

### Start Backend Application

```bash
cd ~/TravelMemory/backend
```

```bash
pm2 start index.js --name travelmemory-backend
```

### Verify Process Status

```bash
pm2 list
```

Expected status:

```text
travelmemory-backend    online
```

### Check Backend Logs

```bash
pm2 logs travelmemory-backend
```

View the last 20 log lines without continuously streaming:

```bash
pm2 logs travelmemory-backend --lines 20 --nostream
```

### Restart Backend

```bash
pm2 restart travelmemory-backend
```

### Restart After Environment Changes

```bash
pm2 restart travelmemory-backend --update-env
```

### Save PM2 Process Configuration

```bash
pm2 save
```

### Configure Automatic Startup

```bash
pm2 startup
```

Execute the sudo command generated by PM2.

Then run:

```bash
pm2 save
```

This configuration allows PM2 to restore the saved application processes after an EC2 reboot.

### Useful PM2 Commands

| Command | Purpose |
|---------|---------|
| pm2 list | List running processes |
| pm2 logs | Display application logs |
| pm2 restart travelmemory-backend | Restart backend |
| pm2 stop travelmemory-backend | Stop backend |
| pm2 delete travelmemory-backend | Remove process |
| pm2 monit | Monitor application resources |
| pm2 save | Save process configuration |
| pm2 startup | Configure startup service |

---

## 15. Configure Frontend Application

Navigate to the frontend directory.

```bash
cd ~/TravelMemory/frontend
```

### Install Frontend Dependencies

```bash
npm install
```

### Configure Backend API URL

The frontend should communicate with the backend using the same domain through Nginx.

Recommended API base path:

```text
/api
```

Locate the existing API configuration.

```bash
grep -R -nE "localhost|3001|baseUrl|baseURL" src
```

Update the relevant frontend configuration to use the Nginx API path.

Example:

```javascript
export const baseUrl = "/api";
```

Adapt this configuration to the actual frontend source code to avoid duplicate API prefixes.

Using a relative API URL allows the frontend to work with:

- EC2 instance addresses during testing
- Application Load Balancer DNS name
- Custom domain
- HTTPS

### Build React Application

```bash
npm run build
```

### Verify Build Files

```bash
ls -la
```

For a Create React App project:

```bash
ls -la build/
```

For a Vite project, the generated directory may be dist/ instead.

### Deploy Frontend Build

Example using the build directory:

```bash
sudo mkdir -p /var/www/travelmemory
```

```bash
sudo cp -r build/. /var/www/travelmemory/
```

```bash
sudo chown -R www-data:www-data /var/www/travelmemory
```

```bash
sudo chmod -R 755 /var/www/travelmemory
```

Use the actual frontend build directory configured in the project.

---

## 16. Configure Nginx Reverse Proxy

Nginx serves the React frontend and forwards backend API requests to the Node.js application.

### Create Nginx Configuration

```bash
sudo nano /etc/nginx/sites-available/travelmemory
```

Example configuration for Server-01:

```nginx
server {
    listen 80 default_server;

    server_name _;

    root /var/www/travelmemory;
    index index.html;

    add_header X-Served-By TravelMemory-Server-01 always;

    location / {
        try_files $uri $uri/ /index.html;
    }

    location /api/ {
        proxy_pass http://127.0.0.1:3001/;

        proxy_http_version 1.1;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $http_x_forwarded_proto;
    }
}
```

This configuration assumes that the backend routes do not contain the /api prefix.

For example:

```text
External Request: /api/health
Backend Request:  /health
```

If the actual backend routes already contain /api, adjust proxy_pass accordingly.

### Enable Nginx Configuration

```bash
sudo ln -s /etc/nginx/sites-available/travelmemory \
/etc/nginx/sites-enabled/travelmemory
```

If the symbolic link already exists, do not create it again.

Disable the default Nginx website if it conflicts with the application configuration.

```bash
sudo rm -f /etc/nginx/sites-enabled/default
```

### Validate Nginx Configuration

```bash
sudo nginx -t
```

Expected output:

```text
syntax is ok
test is successful
```

### Reload Nginx

```bash
sudo systemctl reload nginx
```

### Verify Nginx Status

```bash
sudo systemctl status nginx
```

---

## 17. Verify Application Connectivity

### Check Backend Directly

```bash
curl http://localhost:3001/health
```

Expected output:

```json
{
  "status": "ok",
  "db": "connected"
}
```

### Check Backend Through Nginx

```bash
curl http://localhost/api/health
```

Expected output:

```json
{
  "status": "ok",
  "db": "connected"
}
```

### Check Frontend

```bash
curl -I http://localhost/
```

Expected output:

```text
HTTP/1.1 200 OK
```

### Check Listening Ports

```bash
sudo ss -lntp
```

Expected application ports:

```text
22    SSH
80    Nginx
3001  Node.js Backend
```

### Application Health Check Endpoint

The backend application uses a health check endpoint to report application and database connectivity.

Illustrative Express.js implementation:

```javascript
app.get("/health", (req, res) => {
    const connected = mongoose.connection.readyState === 1;

    res.status(connected ? 200 : 503).json({
        status: connected ? "ok" : "error",
        db: connected ? "connected" : "disconnected"
    });
});
```

When MongoDB is connected:

```json
{
  "status": "ok",
  "db": "connected"
}
```

When MongoDB is disconnected, the endpoint should return HTTP 503 so the load balancer can detect the unhealthy application.

---

## 18. Deploy Application on Second EC2 Instance

Repeat the application deployment steps on TravelMemory-Server-02.

- Install required packages.
- Clone the application repository.
- Configure MongoDB environment variables.
- Install backend dependencies.
- Start backend using PM2.
- Build React frontend.
- Configure Nginx.
- Verify application health endpoint.

Both instances must use the same application version and MongoDB database.

For Server-02, configure the following Nginx response header:

```nginx
add_header X-Served-By TravelMemory-Server-02 always;
```

Validate and reload Nginx.

```bash
sudo nginx -t
sudo systemctl reload nginx
```

Verify the application:

```bash
curl http://localhost/api/health
```

Expected output:

```json
{
  "status": "ok",
  "db": "connected"
}
```

Verify server identification:

```bash
curl -sI http://localhost/ | grep -i x-served-by
```

Expected output:

```text
X-Served-By: TravelMemory-Server-02
```

---

## 19. Create Target Group

Navigate to:

AWS Console → EC2 → Load Balancing → Target Groups

Click Create Target Group.

### Target Group Configuration

| Parameter | Value |
|-----------|-------|
| Target Type | Instances |
| Target Group Name | TravelMemory-TG |
| Protocol | HTTP |
| Port | 80 |
| VPC | Same VPC as EC2 instances |
| Health Check Protocol | HTTP |
| Health Check Path | /api/health |

Click Next.

### Register Targets

Select:

- TravelMemory-Server-01
- TravelMemory-Server-02

Configure port 80.

Click Include as pending below.

Click Create Target Group.

---

## 20. Create Application Load Balancer

Navigate to:

AWS Console → EC2 → Load Balancers → Create Load Balancer

Select Application Load Balancer.

### Load Balancer Configuration

| Parameter | Value |
|-----------|-------|
| Name | TravelMemory-ALB |
| Scheme | Internet-facing |
| IP Address Type | IPv4 |
| VPC | Same VPC as EC2 instances |
| Availability Zone 1 | us-east-1a |
| Availability Zone 2 | us-east-1b |
| Listener Protocol | HTTP |
| Listener Port | 80 |
| Default Action | Forward to TravelMemory-TG |

Select suitable public subnets in both Availability Zones.

Select the Application Load Balancer security group.

Click Create Load Balancer.

### Verify Load Balancer Status

Wait until the load balancer status becomes Active.

### Application Load Balancer DNS Name

```text
travelmemory-alb-1752902369.us-east-1.elb.amazonaws.com
```

### Application URL

```text
http://travelmemory-alb-1752902369.us-east-1.elb.amazonaws.com
```

### Verify Load Balancer Connectivity

```bash
curl -I http://travelmemory-alb-1752902369.us-east-1.elb.amazonaws.com
```

### Verify Backend Connectivity

```bash
curl http://travelmemory-alb-1752902369.us-east-1.elb.amazonaws.com/api/health
```

Expected output:

```json
{
  "status": "ok",
  "db": "connected"
}
```

---

## 21. Configure Application Health Checks

Navigate to:

EC2 → Target Groups → TravelMemory-TG → Health Checks

Click Edit.

### Health Check Configuration

| Parameter | Value |
|-----------|-------|
| Health Check Protocol | HTTP |
| Health Check Path | /api/health |
| Health Check Port | Traffic Port |
| Healthy Threshold | 5 |
| Unhealthy Threshold | 2 |
| Timeout | 5 seconds |
| Interval | 30 seconds |
| Success Codes | 200 |

Save the changes.

### Health Check Explanation

Healthy Threshold:

The target must pass five consecutive health checks to recover from an unhealthy state.

Unhealthy Threshold:

The target must fail two consecutive health checks before being marked unhealthy.

Timeout:

The load balancer waits up to five seconds for a health check response.

Interval:

The load balancer performs health checks approximately every 30 seconds.

Success Code:

HTTP 200 indicates a successful health check.

### Verify Target Health

Navigate to:

TravelMemory-TG → Targets

Observed result:

| Instance | Availability Zone | Port | Status |
|----------|-------------------|------|--------|
| TravelMemory-Server-01 | us-east-1a | 80 | Healthy |
| TravelMemory-Server-02 | us-east-1b | 80 | Healthy |

---

## 22. Configure Server Identification Headers

To identify which EC2 instance serves each request, custom HTTP response headers are configured in Nginx.

### Server-01 Configuration

```bash
sudo cp /etc/nginx/sites-available/travelmemory \
/etc/nginx/sites-available/travelmemory.bak
```

```bash
sudo nano /etc/nginx/sites-available/travelmemory
```

Add the following inside the server block:

```nginx
add_header X-Served-By TravelMemory-Server-01 always;
```

Validate and reload Nginx.

```bash
sudo nginx -t
sudo systemctl reload nginx
```

Verify:

```bash
curl -sI http://localhost/ | grep -i x-served-by
```

Expected output:

```text
X-Served-By: TravelMemory-Server-01
```

### Server-02 Configuration

Add the following header:

```nginx
add_header X-Served-By TravelMemory-Server-02 always;
```

Validate and reload Nginx.

```bash
sudo nginx -t
sudo systemctl reload nginx
```

Verify:

```bash
curl -sI http://localhost/ | grep -i x-served-by
```

Expected output:

```text
X-Served-By: TravelMemory-Server-02
```

---

## 23. Test Load Balancing

Execute the following command from an EC2 terminal:

```bash
for i in {1..20}
do
    curl -sI http://travelmemory-alb-1752902369.us-east-1.elb.amazonaws.com/ \
    | grep -i x-served-by

    sleep 1
done
```

Sample output:

```text
X-Served-By: TravelMemory-Server-01
X-Served-By: TravelMemory-Server-02
X-Served-By: TravelMemory-Server-01
X-Served-By: TravelMemory-Server-02
```

### Count Requests Served by Each Instance

```bash
for i in {1..20}
do
    curl -sI http://travelmemory-alb-1752902369.us-east-1.elb.amazonaws.com/ \
    | grep -i x-served-by
done | sort | uniq -c
```

### Actual Observed Test Result

```text
11 X-Served-By: TravelMemory-Server-01
 9 X-Served-By: TravelMemory-Server-02
```

| Server | Requests | Percentage |
|--------|----------|------------|
| TravelMemory-Server-01 | 11 | 55% |
| TravelMemory-Server-02 | 9 | 45% |
| Total | 20 | 100% |

### Result

Load balancing was successfully verified.

Both EC2 instances received application traffic through the Application Load Balancer.

An exact 50/50 distribution is not required for a small number of requests.

---

## 24. Perform Failover Testing

The objective of failover testing is to verify that the application remains accessible when one EC2 instance or backend process becomes unavailable.

### Step 1: Stop Backend on Server-02

Connect to TravelMemory-Server-02.

```bash
pm2 stop travelmemory-backend
```

Verify:

```bash
pm2 list
```

Expected status:

```text
travelmemory-backend    stopped
```

### Step 2: Verify Local Health Check Failure

```bash
curl -i http://localhost/api/health
```

Nginx may return HTTP 502 Bad Gateway because the backend process is unavailable.

### Step 3: Check Target Group Health

Navigate to:

EC2 → Target Groups → TravelMemory-TG → Targets

Wait for the configured unhealthy threshold to be reached.

Expected result:

| Server | Status |
|--------|--------|
| TravelMemory-Server-01 | Healthy |
| TravelMemory-Server-02 | Unhealthy |

### Step 4: Verify Traffic Routing

```bash
for i in {1..20}
do
    curl -sI http://travelmemory-alb-1752902369.us-east-1.elb.amazonaws.com/ \
    | grep -i x-served-by
done | sort | uniq -c
```

Actual observed result during failover:

```text
20 X-Served-By: TravelMemory-Server-01
```

### Step 5: Verify Application Health

```bash
curl -i http://travelmemory-alb-1752902369.us-east-1.elb.amazonaws.com/api/health
```

Observed successful response:

```text
HTTP/1.1 200 OK
X-Served-By: TravelMemory-Server-01
```

```json
{
  "status": "ok",
  "db": "connected"
}
```

### Step 6: Test Application Functionality

Open the Application Load Balancer URL in the browser.

Create a new travel experience.

Example test data used during the assignment:

| Field | Value |
|-------|-------|
| Experience Title | AWS Failover Recovery Test |
| Start Date | December 7, 2026 |
| End Date | December 10, 2026 |
| Total Cost | 25000 |
| Hotel | Taj Hotel |
| Places Visited | Bangalore |
| Trip Type | Business |

Verify that the experience is saved and can be retrieved.

### Failover Result

The application remained accessible through the healthy EC2 instance during the failover test.

The load balancer routed requests to the available target.

MongoDB Atlas continued to provide access to the shared application data.

A short interruption may occur before the load balancer detects an unhealthy target.

---

## 25. Perform Server Recovery Testing

### Step 1: Restart Backend on Server-02

```bash
pm2 restart travelmemory-backend --update-env
```

### Step 2: Verify Backend Status

```bash
pm2 list
```

Expected status:

```text
travelmemory-backend    online
```

### Step 3: Verify Backend Connectivity

```bash
curl http://localhost:3001/health
```

### Step 4: Verify Nginx Connectivity

```bash
curl http://localhost/api/health
```

Expected output:

```json
{
  "status": "ok",
  "db": "connected"
}
```

### Step 5: Save PM2 Configuration

```bash
pm2 save
```

### Step 6: Verify Target Recovery

Navigate to:

EC2 → Target Groups → TravelMemory-TG → Targets

Wait until the required successful health checks are completed.

Actual observed result after recovery:

| Server | Status |
|--------|--------|
| TravelMemory-Server-01 | Healthy |
| TravelMemory-Server-02 | Healthy |

### Step 7: Verify Load Distribution Again

```bash
for i in {1..20}
do
    curl -sI http://travelmemory-alb-1752902369.us-east-1.elb.amazonaws.com/ \
    | grep -i x-served-by
done | sort | uniq -c
```

Both server identification headers should appear again.

### Recovery Result

Both targets became healthy after the application was restarted.

The load balancer automatically returned the recovered target to traffic routing.

Note:

This demonstrates application failover and automatic target reintegration.

The backend was restarted manually for the recovery test. Automatic EC2 instance replacement would require additional configuration such as an Auto Scaling Group.

---

## 26. Configure Custom Domain Using Hostinger

### Registered Domain

```text
amyalearnings.com
```

### Application Subdomain

```text
travelmemory.amyalearnings.com
```

### Step 1: Open Hostinger

Website:

https://hpanel.hostinger.com/

Navigate to:

Domains → amyalearnings.com → DNS / Nameservers

### Step 2: Add CNAME Record

Configure the following DNS record:

| Parameter | Value |
|-----------|-------|
| Type | CNAME |
| Name | travelmemory |
| Target | travelmemory-alb-1752902369.us-east-1.elb.amazonaws.com |
| TTL | 300 |

Click Add Record.

The existing root domain and www records do not need to be modified.

### Step 3: Verify DNS Resolution

```bash
dig +short CNAME travelmemory.amyalearnings.com
```

Expected output:

```text
travelmemory-alb-1752902369.us-east-1.elb.amazonaws.com.
```

Alternatively:

```bash
nslookup travelmemory.amyalearnings.com
```

### Step 4: Test Custom Domain

```bash
curl -I http://travelmemory.amyalearnings.com
```

Open in browser:

```text
http://travelmemory.amyalearnings.com
```

### Why CNAME Instead of A Record?

An Application Load Balancer has a DNS hostname whose underlying IP addresses can change.

A CNAME record points the application subdomain to the load balancer hostname.

This avoids manually updating DNS records whenever load balancer IP addresses change.

---

## 27. Generate SSL Certificate Using Certbot

Let's Encrypt was initially explored as an alternative method for generating the SSL certificate.

Website:

https://letsencrypt.org/

### Install Certbot

```bash
sudo apt update
sudo apt install -y certbot
```

### Verify Installation

```bash
certbot --version
```

### Request SSL Certificate Using DNS Validation

```bash
sudo certbot certonly --manual \
--preferred-challenges dns \
-d travelmemory.amyalearnings.com
```

Certbot generates a DNS TXT challenge.

Example:

```text
_acme-challenge.travelmemory.amyalearnings.com
```

### Add TXT Record in Hostinger

| Parameter | Value |
|-----------|-------|
| Type | TXT |
| Name | _acme-challenge.travelmemory |
| TXT Value | Current token generated by Certbot |
| TTL | 300 |

Do not reuse a token from an expired or failed Certbot request.

### Verify TXT Record

Open another terminal without closing the active Certbot process.

```bash
dig +short TXT _acme-challenge.travelmemory.amyalearnings.com
```

Alternatively:

```bash
dig @8.8.8.8 +short TXT \
_acme-challenge.travelmemory.amyalearnings.com
```

Only press Enter in the Certbot terminal after the correct TXT record is publicly visible.

### Issues Encountered

The following errors occurred during Certbot DNS validation:

```text
DNS problem: NXDOMAIN looking up TXT
```

```text
Incorrect TXT record found
```

```text
Another instance of Certbot is already running
```

### Check Running Certbot Processes

```bash
ps -ef | grep '[c]ertbot'
```

Cancel the previous interactive Certbot process using Ctrl+C in its original terminal before starting a new request.

### Final Decision

Due to DNS validation difficulties and the existing AWS Application Load Balancer architecture, AWS Certificate Manager was selected instead.

The Let's Encrypt certificate was not successfully issued during these attempts.

AWS ACM provides direct integration with Application Load Balancers and managed certificate renewal when eligibility requirements are satisfied.

---

## 28. Generate SSL Certificate Using AWS ACM

### Step 1: Open AWS Certificate Manager

Navigate to:

AWS Console → Certificate Manager (ACM)

Ensure that the selected region is:

```text
us-east-1
```

The ACM certificate must be in the same region as the Application Load Balancer.

### Step 2: Request Public Certificate

Click Request Certificate.

Select:

```text
Request a public certificate
```

### Step 3: Configure Certificate

| Parameter | Value |
|-----------|-------|
| Fully Qualified Domain Name | travelmemory.amyalearnings.com |
| Validation Method | DNS Validation |
| Key Algorithm | RSA 2048 |
| Export Option | Disabled |

Click Request.

### Step 4: Obtain DNS Validation Records

The initial certificate status is:

```text
Pending validation
```

Open the certificate details.

Navigate to Domain Validation.

Copy the generated CNAME name and CNAME value.

### Step 5: Add ACM Validation CNAME in Hostinger

Navigate to:

Hostinger → Domains → amyalearnings.com → DNS / Nameservers

Add a new DNS record.

| Parameter | Value |
|-----------|-------|
| Type | CNAME |
| Name | ACM-generated name without .amyalearnings.com |
| Target | ACM-generated CNAME validation value |
| TTL | 300 |

Example structure:

```text
Name:
_RANDOM_TOKEN.travelmemory

Target:
_RANDOM_TOKEN.acm-validations.aws.
```

Use the actual values generated by AWS.

Do not delete the existing travelmemory CNAME record pointing to the Application Load Balancer.

### Step 6: Verify DNS Validation

```bash
dig +short CNAME ACM_VALIDATION_RECORD_NAME
```

Replace ACM_VALIDATION_RECORD_NAME with the full validation hostname generated by AWS.

### Step 7: Verify Certificate Status

Return to AWS Certificate Manager.

Refresh the certificate details page.

Actual observed certificate status:

```text
Issued
```

### Certificate Details

| Parameter | Status |
|-----------|--------|
| Certificate Provider | Amazon Issued |
| Domain Validation | Successful |
| Certificate Status | Issued |
| Key Algorithm | RSA 2048 |
| Validation Method | DNS |
| Region | us-east-1 |

At the time of certificate issuance, the certificate was not yet attached to the load balancer.

Keep the ACM validation CNAME record in Hostinger to support managed certificate renewal.

---

## 29. Configure HTTPS Listener

This section describes the remaining HTTPS configuration procedure.

### Step 1: Open Application Load Balancer

Navigate to:

EC2 → Load Balancers → TravelMemory-ALB

Open Listeners and Rules.

Click Add Listener.

### Step 2: Configure HTTPS Listener

| Parameter | Value |
|-----------|-------|
| Protocol | HTTPS |
| Port | 443 |
| Default Action | Forward to target group |
| Target Group | TravelMemory-TG |

### Step 3: Configure SSL Certificate

| Parameter | Value |
|-----------|-------|
| Certificate Source | From ACM |
| Certificate | travelmemory.amyalearnings.com |
| Security Policy | ELBSecurityPolicy-TLS13-1-2-2021-06 or suitable newer policy |

Click Add Listener.

### Step 4: Update ALB Security Group

Allow inbound HTTPS traffic.

| Type | Protocol | Port | Source |
|------|----------|------|--------|
| HTTPS | TCP | 443 | 0.0.0.0/0 |

Save the security group rules.

### Step 5: Verify HTTPS

```bash
curl -I https://travelmemory.amyalearnings.com
```

Expected output:

```text
HTTP/2 200
```

Verify backend connectivity.

```bash
curl https://travelmemory.amyalearnings.com/api/health
```

Expected output:

```json
{
  "status": "ok",
  "db": "connected"
}
```

### SSL Termination

SSL termination occurs at the Application Load Balancer.

```text
Browser → HTTPS 443 → ALB → HTTP 80 → Nginx
```

The SSL certificate does not need to be installed separately on both EC2 instances for this architecture.

Traffic between the ALB and EC2 instances remains HTTP.

---

## 30. Configure HTTP to HTTPS Redirection

Navigate to:

EC2 → Load Balancers → TravelMemory-ALB → Listeners and Rules

Select the HTTP port 80 listener.

Edit the default action.

Configure the following:

| Parameter | Value |
|-----------|-------|
| Action | Redirect to URL |
| Protocol | HTTPS |
| Port | 443 |
| Host | #{host} |
| Path | /#{path} |
| Query | #{query} |
| Status Code | HTTP 301 |

Save changes.

### Verify Redirection

```bash
curl -I http://travelmemory.amyalearnings.com
```

Expected output:

```text
HTTP/1.1 301 Moved Permanently
Location: https://travelmemory.amyalearnings.com/
```

### Final Listener Configuration

| Listener | Action |
|----------|--------|
| HTTP:80 | Redirect to HTTPS:443 |
| HTTPS:443 | Forward to TravelMemory-TG |

---

## 31. Perform Final Application Testing

### Application URL

```text
https://travelmemory.amyalearnings.com
```

### Test Frontend

```bash
curl -I https://travelmemory.amyalearnings.com
```

### Test Backend

```bash
curl https://travelmemory.amyalearnings.com/api/health
```

### Test Load Balancing Over HTTPS

```bash
for i in {1..20}
do
    curl -sI https://travelmemory.amyalearnings.com/ \
    | grep -i x-served-by
done | sort | uniq -c
```

### Test HTTP Redirection

```bash
curl -I http://travelmemory.amyalearnings.com
```

### Test SSL Certificate

```bash
openssl s_client \
-connect travelmemory.amyalearnings.com:443 \
-servername travelmemory.amyalearnings.com \
</dev/null
```

### Test Application Functionality

- Open the application homepage.
- Create a new travel experience.
- Verify that the experience is saved.
- Retrieve the saved experience.
- Verify that both instances access the same database.
- Verify that the application works over HTTPS.
- Verify that HTTP redirects to HTTPS.
- Verify that both target instances are healthy.

### Project Testing Summary

| Test Case | Status |
|-----------|--------|
| EC2 Instance Deployment | Verified |
| Node.js Backend | Verified |
| React Frontend | Verified |
| MongoDB Atlas Connectivity | Verified |
| Nginx Reverse Proxy | Verified |
| PM2 Process Management | Verified |
| Application Load Balancer | Verified |
| Target Group Health | Verified |
| Load Balancing | Verified |
| Application Failover | Verified |
| Server Recovery | Verified |
| Custom Domain DNS Record | Configured |
| ACM Certificate Validation | Verified |
| ACM Certificate Issuance | Verified |
| HTTPS Listener | Pending final verification |
| HTTP to HTTPS Redirection | Pending final verification |
| Final HTTPS Application Testing | Pending final verification |
| GitHub Push | Pending final verification |

Update the pending statuses after successfully completing the respective steps.

---

## 32. Project Folder Structure

Recommended GitHub repository structure:

```text
amya-travelmemory-assignment/
│
├── backend/
│   ├── index.js
│   ├── package.json
│   ├── package-lock.json
│   ├── .env.example
│   └── Other backend source files
│
├── frontend/
│   ├── src/
│   ├── public/
│   ├── package.json
│   ├── package-lock.json
│   └── Other frontend source files
│
├── deployment/
│   ├── nginx/
│   │   ├── server-01.conf
│   │   └── server-02.conf
│   │
│   ├── aws/
│   │   └── aws-configuration.md
│   │
│   └── pm2/
│       └── ecosystem.config.js
│
├── screenshots/
│   └── Deployment screenshots
│
├── .gitignore
└── README.md
```

### Create Deployment Directories

```bash
cd ~/TravelMemory
```

```bash
mkdir -p deployment/nginx
mkdir -p deployment/aws
mkdir -p deployment/pm2
mkdir -p screenshots
```

### Copy Server-01 Nginx Configuration

```bash
sudo cp /etc/nginx/sites-available/travelmemory \
deployment/nginx/server-01.conf
```

```bash
sudo chown ubuntu:ubuntu deployment/nginx/server-01.conf
```

Collect the actual Server-02 configuration separately and save it as:

```text
deployment/nginx/server-02.conf
```

Review both configuration files before committing them.

### Create Example Environment File

```bash
nano backend/.env.example
```

Example:

```env
PORT=3001
MONGO_URI=YOUR_MONGODB_CONNECTION_STRING
```

Never include actual database credentials.

### Optional PM2 Ecosystem Configuration

Create:

```bash
nano deployment/pm2/ecosystem.config.js
```

Example:

```javascript
module.exports = {
    apps: [
        {
            name: "travelmemory-backend",
            cwd: "/home/ubuntu/TravelMemory/backend",
            script: "index.js",
            instances: 1,
            exec_mode: "fork",
            autorestart: true,
            watch: false,
            max_memory_restart: "500M",
            env: {
                NODE_ENV: "production",
                PORT: 3001
            }
        }
    ]
};
```

This is an optional reproducible configuration.

It does not contain MongoDB credentials.

---

## 33. Push Project to GitHub

### Assignment Repository

```text
https://github.com/amyadjs-tech/amya-travelmemory-assignment.git
```

### Step 1: Navigate to Project Directory

```bash
cd ~/TravelMemory
```

### Step 2: Verify Git Repository

```bash
git status
git remote -v
```

### Step 3: Create or Update .gitignore

```bash
nano .gitignore
```

Add the following entries while preserving existing rules:

```gitignore
# Dependencies
node_modules/

# Environment variables
.env
.env.*
!.env.example

# Private keys and certificates
*.pem
*.key
*.p12
*.pfx

# Credentials
.aws/
credentials

# Build directories
build/
dist/

# Logs
*.log
logs/
.pm2/

# Terraform
.terraform/
*.tfstate
*.tfstate.*
*.tfvars

# Operating system files
.DS_Store
Thumbs.db
```

### Step 4: Check for Previously Tracked Secrets

```bash
git ls-files | grep -Ei '(^|/)\.env($|\.)|\.pem$|\.key$|credentials'
```

If a sensitive environment file is already tracked, remove it from the Git index without deleting the local file.

Example:

```bash
git rm --cached backend/.env
```

Run this command only if backend/.env is tracked.

Important:

Removing a file from the current Git index does not remove it from previous commits.

Review Git history for credentials before pushing.

If credentials were previously committed, rotate them and remove them from the history before publishing the repository.

### Step 5: Configure Git Username

```bash
git config user.name "Amya Prakash Behera"
```

### Step 6: Configure Git Email

```bash
git config user.email "YOUR_GITHUB_EMAIL"
```

### Step 7: Configure Remote Repository

If origin already exists:

```bash
git remote set-url origin \
https://github.com/amyadjs-tech/amya-travelmemory-assignment.git
```

If origin does not exist:

```bash
git remote add origin \
https://github.com/amyadjs-tech/amya-travelmemory-assignment.git
```

### Step 8: Verify Remote Repository

```bash
git remote -v
```

Expected output:

```text
origin https://github.com/amyadjs-tech/amya-travelmemory-assignment.git (fetch)
origin https://github.com/amyadjs-tech/amya-travelmemory-assignment.git (push)
```

### Step 9: Add Project Files

```bash
git add .
```

### Step 10: Verify Staged Files

```bash
git status
```

```bash
git diff --cached --stat
```

Review staged changes:

```bash
git diff --cached
```

Ensure that credentials, private keys, environment files and sensitive screenshots are not included.

### Step 11: Commit Project

```bash
git commit -m "Deploy TravelMemory MERN application on AWS with ALB, MongoDB Atlas, Nginx and ACM"
```

### Step 12: Rename Branch

```bash
git branch -M main
```

### Step 13: Push Project

```bash
git push -u origin main
```

### Step 14: GitHub Authentication

If GitHub requests authentication, use:

```text
Username: amyadjs-tech
Password: GitHub Personal Access Token
```

Generate a fine-grained token from:

https://github.com/settings/personal-access-tokens

Required configuration:

| Parameter | Value |
|-----------|-------|
| Repository Access | Only selected repository |
| Repository | amya-travelmemory-assignment |
| Contents | Read and Write |
| Metadata | Read-only |

Do not store the token in source code or commit it to GitHub.

### Step 15: Verify Git Push

```bash
git status
```

```bash
git log -1 --oneline
```

Expected Git status:

```text
On branch main
Your branch is up to date with 'origin/main'.

nothing to commit, working tree clean
```

Open the repository:

https://github.com/amyadjs-tech/amya-travelmemory-assignment

If the remote repository already contains commits, inspect and reconcile the remote history before pushing.

Do not use git push --force without understanding the impact.

---

## 34. Troubleshooting

### Issue 1: MongoDB Atlas Connection Failure

Error:

```text
Could not connect to MongoDB Atlas cluster
```

Possible causes:

- EC2 outbound public IP not allowed.
- Incorrect database username or password.
- Incorrect MongoDB connection string.
- DNS or network connectivity issue.
- EC2 public IP changed after restart.

Resolution:

Check the outbound public IP.

```bash
curl -s https://checkip.amazonaws.com
```

Add the returned IP address to MongoDB Atlas IP Access List.

Restart the backend.

```bash
pm2 restart travelmemory-backend --update-env
```

Verify:

```bash
curl http://localhost:3001/health
```

---

### Issue 2: Backend Process Restarting Repeatedly

Check PM2 status.

```bash
pm2 list
```

Check logs.

```bash
pm2 logs travelmemory-backend --lines 30 --nostream
```

Check backend dependencies, environment variables and database connectivity.

Restart after resolving the issue.

```bash
pm2 restart travelmemory-backend --update-env
```

---

### Issue 3: Nginx 502 Bad Gateway

Possible causes:

- Backend process is stopped.
- Incorrect backend port.
- Incorrect proxy_pass configuration.
- Backend application crashed.

Check backend status.

```bash
pm2 list
```

Check backend port.

```bash
sudo ss -lntp | grep 3001
```

Test backend directly.

```bash
curl http://localhost:3001/health
```

Validate Nginx.

```bash
sudo nginx -t
```

Check Nginx logs.

```bash
sudo tail -n 50 /var/log/nginx/error.log
```

---

### Issue 4: Target Group Unhealthy

Possible causes:

- Incorrect health check path.
- Backend unavailable.
- Nginx unavailable.
- Security group blocking traffic.
- Health endpoint returning a non-200 response.
- Database connection failure.

Verify:

```bash
curl -i http://localhost/api/health
```

```bash
sudo systemctl status nginx
```

```bash
pm2 list
```

Confirm that the ALB security group can access EC2 port 80.

---

### Issue 5: Custom Domain Not Resolving

Check DNS records.

```bash
dig +short CNAME travelmemory.amyalearnings.com
```

Verify the Hostinger CNAME target.

Wait for DNS propagation.

Ensure that the domain is using the expected authoritative nameservers.

---

### Issue 6: Certbot DNS Validation Failure

Error:

```text
NXDOMAIN looking up TXT
```

Resolution:

- Create the correct DNS TXT record.
- Use the current Certbot challenge token.
- Wait for DNS propagation.
- Verify the record using dig.
- Continue Certbot only after successful DNS verification.

---

### Issue 7: Another Certbot Instance Running

Error:

```text
Another instance of Certbot is already running
```

Check running processes.

```bash
ps -ef | grep '[c]ertbot'
```

Return to the original Certbot terminal and cancel the process if it is no longer needed.

Do not remove Certbot lock files while an active process is running.

---

### Issue 8: ACM Certificate Pending Validation

Possible causes:

- Incorrect CNAME name.
- Incorrect CNAME target.
- DNS propagation delay.
- Duplicate domain suffix in the record name.

Resolution:

Verify the generated CNAME record in Hostinger.

Use the AWS-generated validation values.

Keep the record after certificate issuance.

---

### Issue 9: HTTPS Connection Failure

Possible causes:

- HTTPS listener not configured.
- Port 443 blocked by ALB security group.
- Incorrect certificate selected.
- DNS resolution failure.

Verify:

```bash
curl -v https://travelmemory.amyalearnings.com
```

Check ALB listeners and ACM certificate status.

---

### Issue 10: GitHub Authentication Failure

Possible causes:

- Incorrect Personal Access Token.
- Expired token.
- Repository not selected in token permissions.
- Missing Contents Read and Write permission.

Generate a new token with the correct repository permissions.

---

## 35. Security Best Practices

- Restrict SSH access to the administrator IP address.
- Allow EC2 application traffic only from the ALB security group.
- Do not publicly expose backend port 3001.
- Use strong MongoDB Atlas credentials.
- Restrict MongoDB Atlas network access to required IP addresses.
- Do not allow 0.0.0.0/0 in MongoDB Atlas unless temporarily necessary for controlled testing.
- Store application credentials in environment variables or a secrets management service.
- Do not commit .env files.
- Do not commit AWS credentials or SSH private keys.
- Do not commit SSL private keys.
- Use HTTPS for public application traffic.
- Keep the ACM DNS validation record for managed renewal.
- Regularly update operating system packages.
- Monitor backend application logs.
- Use least-privilege IAM permissions.
- Redact AWS account IDs, email addresses and sensitive information from screenshots.
- Review application authentication and authorization before production use.

---

## 36. Project Screenshots

The following screenshots can be included as deployment evidence.

```text
screenshots/
├── 01-ec2-instances.png
├── 02-ec2-security-group.png
├── 03-mongodb-atlas-cluster.png
├── 04-mongodb-network-access.png
├── 05-backend-deployment.png
├── 06-pm2-process-status.png
├── 07-frontend-build.png
├── 08-nginx-configuration.png
├── 09-application-health-check.png
├── 10-target-group.png
├── 11-application-load-balancer.png
├── 12-both-targets-healthy.png
├── 13-load-balancing-test.png
├── 14-failover-test.png
├── 15-failover-application-test.png
├── 16-server-recovery.png
├── 17-hostinger-dns-configuration.png
├── 18-acm-pending-validation.png
├── 19-acm-dns-validation.png
├── 20-acm-certificate-issued.png
├── 21-https-listener.png
├── 22-http-https-redirection.png
├── 23-final-https-application.png
└── 24-github-repository.png
```

The filenames above are suggested names.

Add the actual screenshots to the repository and update the filenames if required.

### EC2 Instances

![EC2 Instances](screenshots/01-ec2-instances.png)

### Target Group Health

![Target Group Health](screenshots/12-both-targets-healthy.png)

### Load Balancing Test

![Load Balancing Test](screenshots/13-load-balancing-test.png)

### Failover Testing

![Failover Testing](screenshots/14-failover-test.png)

### Application Failover Test

![Application Failover Test](screenshots/15-failover-application-test.png)

### Server Recovery

![Server Recovery](screenshots/16-server-recovery.png)

### Hostinger DNS Configuration

![Hostinger DNS](screenshots/17-hostinger-dns-configuration.png)

### ACM Certificate Issued

![ACM Certificate](screenshots/20-acm-certificate-issued.png)

### Final HTTPS Application

![HTTPS Application](screenshots/23-final-https-application.png)

Remove or update image references for screenshots that have not yet been uploaded.

---

## 37. AWS Resource Cleanup

Perform resource cleanup only after completing the assignment, capturing screenshots and pushing the project to GitHub.

Deleting the resources will make the deployed application unavailable.

### Step 1: Delete Application Load Balancer

Navigate to:

EC2 → Load Balancers → TravelMemory-ALB

Select Actions → Delete Load Balancer.

### Step 2: Delete Target Group

Navigate to:

EC2 → Target Groups → TravelMemory-TG

Delete the target group after the load balancer is removed.

### Step 3: Terminate EC2 Instances

Navigate to:

EC2 → Instances

Select:

- TravelMemory-Server-01
- TravelMemory-Server-02

Select:

Instance State → Terminate Instance

### Step 4: Delete Unused Security Groups

Delete only the security groups created specifically for this assignment after their dependencies are removed.

### Step 5: Release Elastic IP Addresses

If any Elastic IP addresses were allocated specifically for this project, release them when no longer required.

### Step 6: Review EBS Volumes and Snapshots

Check for unused EBS volumes and snapshots.

Delete only resources that are no longer required.

### Step 7: Delete ACM Certificate

If the certificate is no longer required, delete it after removing its association with the load balancer.

### Step 8: Remove Hostinger DNS Records

If the application is permanently decommissioned, remove:

- Application CNAME record pointing to the deleted ALB.
- ACM validation CNAME record, if the certificate is permanently retired.
- Obsolete Certbot TXT challenge records.

Do not delete unrelated root domain or www records.

### Step 9: Clean MongoDB Atlas Resources

If the database was created only for this assignment:

- Back up required application data.
- Remove unused EC2 IP access entries.
- Remove unused database users.
- Delete the cluster only if its data is no longer required.

### Step 10: Verify AWS Billing

Navigate to:

AWS Console → Billing and Cost Management

Review active resources and charges.

Stopping EC2 instances alone does not stop all AWS charges.

Load balancers, storage, public IPv4 addresses and other resources may continue to incur costs.

---

## 38. Project Conclusion

The TravelMemory MERN stack application was deployed on AWS using two EC2 instances across separate Availability Zones.

Nginx was configured to serve the React frontend and act as a reverse proxy for the Node.js backend.

PM2 was used to manage the backend application processes.

MongoDB Atlas was integrated as a shared database for both EC2 instances.

An AWS Application Load Balancer was configured to distribute application traffic between the instances.

Application-level health checks were configured using the /api/health endpoint.

Load balancing was verified by observing traffic distribution across both instances.

During failover testing, application requests were successfully routed to the remaining healthy instance.

After server recovery, both registered targets returned to Healthy status.

A custom subdomain was configured using Hostinger DNS.

AWS Certificate Manager successfully issued an SSL/TLS certificate for the application domain.

The remaining HTTPS listener, redirection and GitHub publication steps are documented for final implementation and verification.

This project demonstrates practical knowledge of:

- AWS EC2 deployment
- Linux administration
- MERN stack deployment
- MongoDB Atlas integration
- Nginx reverse proxy
- PM2 process management
- Application Load Balancing
- Multi-Availability Zone architecture
- Application health monitoring
- High availability
- Failover and recovery testing
- DNS configuration
- SSL/TLS certificate management
- Git and GitHub integration
- Production application troubleshooting

---

## 39. Author

**Amya Prakash Behera**

### GitHub

https://github.com/amyadjs-tech

### Project Repository

https://github.com/amyadjs-tech/amya-travelmemory-assignment

### Application Domain

https://travelmemory.amyalearnings.com

### Original Application Repository

https://github.com/UnpredictablePrashant/TravelMemory

---

## Acknowledgements

- Amazon Web Services
- MongoDB Atlas
- Hostinger
- Nginx
- Node.js
- React.js
- PM2
- Let's Encrypt
- GitHub
- Original TravelMemory application contributors

---

**Project: TravelMemory Application Deployment on AWS**

**Developed and Deployed by Amya Prakash Behera**


