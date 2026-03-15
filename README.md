# Simple Website with Apache / Nginx on EC2
This repository is a simple documentation on how to launch EC2 instances in the cloud and host simple web applications in them. 
## Security Group Setup

Assuming you are inside your AWS Management Console, go to the EC2 section. Before you launch the instance, go to security group. Ensure your security group has the following rules

- Rule 1:  SSH    | Port 22  | Source: My IP
-  Rule 2:  HTTP   | Port 80  | Source: 0.0.0.0/0 (Anywhere)

Port 80 is the default for web servers.
![Sec-Group Image](images/ec2-1.png)

### Launch instance and install apache
Now proceed to launch your instance. A t3 micro will do the job perfectly. You could choose Amazon Linux or Ubuntu as the Amazon Machine Image.

After your instance is successfully provisioned, ssh into it and intall apache using the following commands
```
sudo dnf update -y
sudo dnf install -y httpd
```
That's it. Apache starts automatically after installation. Open your browser and go to:
`http://<your-ec2-public-ip>`
Use reference from image to copy your public ip
![Sec-Group Image](images/ec2-2.png)
You should see the default apache page

## Replace with Your Own Website
It's now time to replace what is showing in the default page with your own website.
The default website files are stored in /var/www/html/
Use this command to edit the files `sudo vim /var/www/html/index.html`
Place what is inside index.html of this repo in here
Save and exit.
Now, go back to your url and refresh, and you'll see your application working.
This is how your webpage will look like
![Sec-Group Image](images/ec2-3.png) 

### Useful Commands
sudo systemctl status httpd
sudo systemctl restart httpd
sudo systemctl stop httpd
sudo systemctl start httpd