## Create Your First VPC, Subnet, Route tables and Getway
- ![[Pasted image 20260301173440.png]]
- ![[Pasted image 20260301173457.png]]
- Internet Gateway + Subnets
- ![[Pasted image 20260301173842.png]] Route Table 
- ![[Pasted image 20260301173903.png]] Route table private
- ![[Pasted image 20260301173916.png]] Route table public
## Launch an EC2 Instance
- ![[Pasted image 20260301174236.png]] Instance Details
- ![[Pasted image 20260301174328.png]] Instance Security Group
- `#!/bin/bash# Use this for your user data (script from top to bottom)# install httpd (Linux 2 version)yum update -y
  `yum install -y httpd
  `systemctl start httpd
  `systemctl enable httpdecho "``<h1>Hello World from $(hostname -f)</h1>`"` > /var/www/html/index.html`
  Running Script
- ![[Pasted image 20260301174620.png]] Ec2 SSH in terminal 
- ![[Pasted image 20260301174649.png]] Ec2 Visit Site

## VPC Peering

- Create VPC2 
- ![[Pasted image 20260301174840.png]]
- ![[260301_16h21m06s_screenshot.png]] vpc-1 Peering with vpc-2

|:LiBanknote: Note Error when creating peering.