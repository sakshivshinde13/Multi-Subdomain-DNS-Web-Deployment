# Multi-Subdomain DNS and Web Deployment Implementation
## Project Overview
This project involves the deployment of a website using a three-subdomain architecture to ensure clear separation of functionality and efficient system management. Each subdomain is configured to handle a specific role within the application, enabling better scalability, maintainability, and performance.

The deployment is implemented following industry best practices for DNS configuration, hosting, and production deployment. By utilizing multiple subdomains, the project achieves improved traffic routing, enhanced security boundaries, and flexibility for future expansion. This setup reflects a real-world, production-ready approach to deploying modern web applications.
## Project Deployment Architecture
![alt text](<ChatGPT Image Feb 10, 2026, 08_09_04 PM.png>)
## Technologies Used

1. Amazon EC2 – For hosting the web server and project files.
2. Nginx – As the web server to handle HTTP requests and route traffic to different subdomains.

3. Linux (Amazon Linux) – Operating system for the EC2 instance.

4. GitHub – To store and download project code as ZIP files.

5. GoDaddy DNS – To manage the main domain and subdomains using A and CNAME records.

6. SSH – To securely connect to the EC2 instance for deployment.

7. HTML / CSS / JavaScript – For the frontend of the websites.

8. Wget & Unzip – To download and extract project files directly on the server.

## Production Website Deployment Process 
This section details the end-to-end deployment workflow, including EC2 instance provisioning, server configuration, application deployment, and multi-subdomain routing for a production-ready web environment.
## Step 1 : Provision EC2 Instance
Provision an Amazon EC2 instance with an appropriate instance type (e.g., t3.micro) to host the website. During setup, create and securely store an SSH key pair to enable secure access to the server. Additionally, configure the security group to allow inbound HTTP traffic on port 80, ensuring the website is publicly accessible. The instance is assigned a public IPv4 address for external connectivity.

![Screenshot-2025-12-16-151948.png](https://i.postimg.cc/mDRddKvt/Screenshot-2025-12-16-151948.png)

## Step 2 : Connect to EC2 Instance via SSH
Use PowerShell to securely access the EC2 instance by running the SSH command with your private key and the instance’s public IP. This allows you to remotely manage and deploy your website.

ssh -i /path/to/your-key.pem ec2-user@ip

![alt text](<Screenshot 2025-12-14 210948.png>)
## Step 3 : Install and Configure Nginx Web Server
Update the package manager, install Nginx, and start the service on the EC2 instance. Verify that Nginx is running to ensure the server is ready to host the website and handle HTTP requests.

* sudo yum update
* sudo yum install nginx -y
* sudo service nginx start
* sudo service nginx status
## Step 4 : Retrieve and Extract Project Files from GitHub
Copy the ZIP link from GitHub, use wget on the EC2 instance to download it, and then unzip the file into the ec2-user directory to prepare the application for deployment.Rename and organize the project directory by moving the extracted files into a folder named megaprojects for easier management.

![alt text](<Screenshot 2025-11-13 200052.png>)

![alt text](<Screenshot 2025-12-14 211046.png>)
![alt text](<Screenshot 2025-12-16 164110.png>)
## Step 5 : Organize and Deploy Project Subdirectories
Move the three project folders—classic_cars, apple_ecommerce, and foods—from the megaprojects directory into the web server’s html directory. This makes the projects accessible through Nginx, enabling them to be served as live websites.

* sudo mv /home/ec2-user/megaprojects/classic_cars /var/www/html/
* sudo mv /home/ec2-user/megaprojects/apple_ecommerce /var/www/html/
* sudo mv /home/ec2-user/megaprojects/foods /var/www/html/
## Step 6 : Update Nginx Configuration
The Nginx server blocks for classic_cars, apple_ecommerce, and foods are configured to listen on port 80 and respond to both their specific subdomains as well as the base domain sakshishinde.shop. Each block serves files from its respective directory (e.g., /usr/share/nginx/html/classic_cars), with index.html set as the default page. Additionally, custom error pages for 404 and 50x errors are configured to ensure consistent and user-friendly error handling across all sites.

![alt text](<Screenshot 2025-12-16 165803.png>)
![alt text](image-2.png)
## Step 7 : Configure Domain and Subdomains in GoDaddy

Access the GoDaddy DNS management console to point your main domain to the EC2 instance’s public IP address using an A record. Then, create CNAME records for each of the three subdomains (e.g., classic_cars.sakshishinde.shop) that point to the main domain. This setup ensures all subdomains correctly resolve to your hosted website on the EC2 instance.

![alt text](image-1.png)
## step 8 : Verify Deployment and Access Websites
Reload Nginx to apply all configuration changes.
* sudo service nginx reload 

 then open the browser and visit 
 * http://classic_cars.sakshishinde.shop 
 * http://apple_ecommerce.sakshishinde.shop
 * http://foods.sakshishinde.shop 
 
 to confirm that all projects are live and accessible. This step ensures that the server and DNS configurations are working correctly.
## Step 9 : Final Output
![alt text](image-6.png)
![
](image-7.png)
![alt text](image-8.png)
## Final Summary : 
This project showcases the deployment of three websites—classic_cars, apple_ecommerce, and foods—on an EC2 instance using a multi-subdomain setup under sakshishinde.shop. The process included server provisioning, Nginx configuration, file deployment, and DNS setup, resulting in a live, fully functional, and production-ready environment.






