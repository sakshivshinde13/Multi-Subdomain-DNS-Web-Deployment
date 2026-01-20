# Deploying Myntra Website
This project showcases the deployment of a fully responsive Myntra Clone—a front-end e-commerce website inspired by the original Myntra platform. The primary goal of this project is to understand real-world deployment practices by hosting a static website on a production-like server environment.

The website is deployed using Apache HTTP Server (httpd) on an Amazon Linux EC2 instance. Apache serves as a secure, stable, and widely used web server, making it ideal for hosting front-end applications. With Amazon Linux’s optimized performance and seamless integration with AWS services, this setup ensures a smooth, reliable, and scalable deployment workflow.
## Project Objectives
* Deploy a static front-end website using the Apache (httpd) web server.
* Host and manage the application on an Amazon Linux EC2 instance.
* Understand server configuration, file management, and deployment workflows in a real-world environment.
## Prerequisites
* Basic knowledge of Linux commands and navigating server directories.
* Familiarity with installing and configuring Apache (httpd).
* Understanding of AWS EC2, security groups, and SSH access.
## Step 1: Logging In to the Amazon Web Services Console
Log in to your AWS account using your credentials to access the EC2 dashboard and begin the deployment process.
## Step 2: Launching an Amazon Linux EC2 Instance
1. In the AWS Management Console, search for EC2 and open the service.
2. Click Launch Instance and select Amazon Linux as your operating system.
3. Choose an instance type (e.g., t2.micro) that fits your project requirements.
4. Under Key Pair (login), click Create new key pair and download the .pem file securely.
* This .pem file will be used later to SSH into your EC2 instance.
5. Configure Security Groups to allow:
* SSH (port 22) for remote login
* HTTP (port 80) for website access
6. Review and launch the instance.
## Step 3: Connecting to the EC2 Instance
Use SSH to connect to the instance using your .pem key.

ssh -i your-key.pem ec2-user@your-ec2-public-ip
## Step 4: Installing Apache (httpd)
Install and start the Apache web server:
- sudo yum install httpd -y
- sudo systemctl start httpd
- sudo systemctl enable httpd
## Step 5: Uploading the Myntra Website Files
Navigate to the Apache root directory:

* cd /var/www/html

Upload your website files using SCP, SFTP, or by editing directly inside the instance.

Ensure file permissions are properly set.
## Step 6: Accessing the Deployed Website
Once your files are uploaded and Apache is running, you can view your Myntra clone in a browser:

Open your web browser.

Enter the public IP of your EC2 instance in the address bar using HTTP:

* http://your-ec2-public-ip

![screenshot-1](./img/Screenshot%202025-11-13%20202604.png)
## Summaary
This project features a Myntra-inspired e-commerce website deployed on Amazon Linux using Apache (httpd).
It highlights skills in frontend development and responsive web design.
The deployment demonstrates real-world server setup and cloud hosting.
The website is live and accessible via HTTP, providing a functional online shopping interface.