# Setting up a web server on AWS EC2

*Project notes – 1 December 2026*

Today I set up an Ubuntu server on AWS EC2 and used NGINX to host a basic website. I also pointed my domain, adanlb.com, at the instance using Cloudflare DNS. All I wanted was to type my domain into a browser and see the default NGINX page.

## What I used

- AWS EC2 for the virtual machine
- Ubuntu for the server operating system
- NGINX to serve the web page
- Cloudflare to manage the domain's DNS record
- SSH to get into the EC2 instance
- Ubuntu terminal commands to install and check everything

## What I did

### 1. Pointed my domain at the server

I started in Cloudflare. I've got one A record for adanlb.com pointing at 13.60.183.17, which is my EC2 instance's public IP, and the proxy status is set to DNS only. This was due to the connectivity issues I faced at the start when loading the domain.

![My Cloudflare A record pointing at the EC2 instance](images/01-cloudflare-dns.png)

*My Cloudflare A record pointing at the EC2 instance.*

### 2. Made sure the EC2 instance was running

Next, I checked the EC2 console. My instance is called My web server, it's showing as Running, and all 3 status checks passed. I blacked out the IDs and addresses because they're private.

![EC2 instance running with all status checks passed](images/02-ec2-instance.png)

*Screenshot: EC2 instance running with all status checks passed.*

### 3. Logged in over SSH

Then I logged in to the server from Ubuntu in WSL using my SSH key. It didn't work the first time because SSH said the key's permissions were too open. I fixed that by copying the key into my Ubuntu `.ssh` folder and running `chmod 400` on it, and after that it connected fine.

```bash
ssh -i ~/.ssh/aws_ec2.pem ubuntu@13.60.183.17
```

![Logged in to the EC2 server over SSH](images/03-ssh-login.png)

*Screenshot: logged in to the EC2 server over SSH (18:48).*

### 4. Ran an update

Before installing anything I updated the package list so Ubuntu knew which versions were available. It finished with no problems. It said a few packages could be upgraded, but I didn't need to do that for this.

```bash
sudo apt update
```

![apt update finished](images/04-apt-update.png)

*Screenshot: apt update finished.*

### 5. Installed NGINX

Then I installed NGINX with apt. It ran through and dropped me back at the prompt with no errors.

```bash
sudo apt install nginx -y
```

![NGINX install finished](images/05-nginx-install.png)

*Screenshot: NGINX install finished.*

### 6. Checked NGINX was running

I ran `systemctl status nginx` to see if it had started. It showed active (running), so the web server was up.

```bash
sudo systemctl status nginx
```

### 7. Tested it locally

From inside the instance I ran curl against localhost. It sent back the default NGINX HTML page, so NGINX was responding on the server itself.

```bash
curl http://localhost
```

### 8. Tested the domain

Finally I opened http://adanlb.com in my browser and the NGINX welcome page loaded. That was the main thing I wanted to get working, so it was good to see it come up.

For this to work, the Cloudflare A record had to point at the instance's public IPv4 address, and the EC2 security group needed an inbound HTTP rule on port 80 so browser traffic could actually get through.

## Result

It worked! The site loads through my domain. I got into the EC2 instance over SSH, installed NGINX, checked it was running, and tested the default page both locally and through the public domain.

![The NGINX welcome page loading at adanlb.com](images/06-nginx-welcome-page.png)

*Screenshot: the NGINX welcome page loading at http://adanlb.com.*

## What I could do next

- Set up HTTPS so the site is secure.
- Swap the default NGINX page for my own HTML page.
- Add a www DNS record so www.adanlb.com works too.
