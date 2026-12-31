# First AWS EC2 Lab

I launched my first Amazon EC2 instance and connected to it securely using SSH.

## What I did

- Launched an Ubuntu EC2 instance in the US East (N. Virginia) region.
- Selected a free-tier eligible instance type.
- Created an ED25519 key pair for SSH authentication.
- Configured the Security Group to allow SSH only from my IP address.
- Connected from Windows PowerShell using the private key.
- Verified the Linux system with `whoami`, `hostname`, and `ls /`.
- Stopped the instance after the lab to control cost.

## What I learned

- A Security Group works like a firewall policy for the cloud server.
- SSH should be restricted to a trusted source IP.
- An IPv6 rule cannot be edited into an IPv4 rule; a new rule is required.
- Stopping an instance after practice helps control cloud cost.

## Screenshots

![EC2 Ubuntu login](images/01-ec2-ubuntu-login.png)

![Linux commands on EC2](images/02-ec2-linux-commands.png)

![AWS credits](images/03-aws-credits.png)
