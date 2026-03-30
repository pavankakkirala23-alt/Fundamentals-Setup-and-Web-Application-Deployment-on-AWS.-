Fundamentals & Setup and Web Application Deployment on AWS. 
________________________________________
 Part 1: Fundamentals & Setup
Objective
Understand cloud basics and set up your first AWS server.
________________________________________
🔹 1. Create an AWS Account
•	Go to Amazon Web Services official site
•	Sign up with:
o	Email
o	Phone number
o	Debit/Credit card (for verification)
•	Choose Free Tier
________________________________________
🔹 2. Learn Basic Cloud Concepts
2.1. IaaS (Infrastructure as a Service)
•	Provides virtual machines, storage, networking
•	Example: Amazon EC2
 You control OS, apps
2.2.  PaaS (Platform as a Service)
•	Platform to run apps without managing servers
 Example: AWS Elastic Beanstalk
2.3.  SaaS (Software as a Service)
•	Ready-to-use software
 Example: Gmail, Dropbox
________________________________________
🔹 3. Launch an EC2 Instance
Steps:
1.	Go to AWS Console → EC2
2.	Click Launch Instance
3.	Choose:
o	OS: Amazon Linux / Ubuntu
o	Instance type: t2.micro (Free Tier)
4.	Create/download Key Pair (.pem)
5.	Configure:
o	Allow SSH (port 22)
o	Allow HTTP (port 80)
6.	Launch instance
________________________________________
🔹 4. Connect to EC2 via SSH
From terminal:
chmod 400 your-key.pem
ssh -i your-key.pem ec2-user@your-public-ip
For Ubuntu:
ssh -i your-key.pem ubuntu@your-public-ip
________________________________________
🔹 5. Install Web Server
Apache:
sudo yum update -y
sudo yum install httpd -y
sudo systemctl start httpd
sudo systemctl enable httpd
OR Nginx:
sudo yum install nginx -y
sudo systemctl start nginx
________________________________________
🔹 6. Host a Simple Webpage
echo "<h1>Hello from AWS EC2</h1>" | sudo tee /var/www/html/index.html
Now open:
http://your-public-ip
________________________________________
 Outcome
✔ You understand cloud basics
✔ You deployed your first EC2 web server
________________________________________

 Part 2: Web Application Deployment
 Objective
Deploy a real application (WordPress + Database)
________________________________________
🔹 1. Launch EC2 for Application
•	Same steps as before
•	Ensure ports open:
o	22 (SSH)
o	80 (HTTP)
o	443 (HTTPS)
________________________________________
🔹 2. Install WordPress
sudo yum install httpd php php-mysqlnd -y
sudo systemctl start httpd
sudo systemctl enable httpd
Download WordPress:
wget https://wordpress.org/latest.tar.gz
tar -xzf latest.tar.gz
sudo cp -r wordpress/* /var/www/html/
________________________________________
🔹 3. Configure Amazon RDS (MySQL)
1.	Go to RDS → Create Database
2.	Choose:
o	MySQL
o	Free Tier
3.	Set:
o	DB name
o	Username
o	Password
4.	Allow public access (for testing)
 Service: Amazon RDS
________________________________________
🔹 4. Connect WordPress to RDS
Edit config:
sudo nano /var/www/html/wp-config.php
Update:
define('DB_NAME', 'your-db-name');
define('DB_USER', 'username');
define('DB_PASSWORD', 'password');
define('DB_HOST', 'rds-endpoint');
________________________________________
🔹 5. Configure Security Groups
EC2 Security Group:
•	Allow:
o	HTTP (80)
o	HTTPS (443)
o	SSH (22)
RDS Security Group:
•	Allow MySQL (3306) from EC2 IP
________________________________________
🔹 6. Assign Elastic IP
  Service: Amazon Elastic IP
Steps:
1.	Go to EC2 → Elastic IPs
2.	Allocate new IP
3.	Associate with your instance
________________________________________
🔹 7. Access WordPress
Open browser:
http://elastic-ip
Complete WordPress setup via UI.
________________________________________
 Final Outcome
✔ You deployed a full web application
✔ EC2 → Web server
✔ RDS → Database
✔ Elastic IP → Static access.



