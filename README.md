# Linux Server Web Hosting & Troubleshooting Lab

## 📌 Project Overview

This project demonstrates the basic setup, configuration, testing, and troubleshooting of a web server on a Linux system.

Nginx was installed and configured on an Ubuntu Linux environment to host a custom HTML webpage. The project also includes a practical troubleshooting scenario where the Nginx service was intentionally stopped, investigated using service status and logs, restarted, and verified using `curl`.

## 🎯 Objectives

* Set up a basic web server on Linux
* Install and manage Nginx
* Host a custom HTML webpage
* Verify the Nginx service
* Check whether port 80 is listening
* Test the webpage using `curl`
* Monitor Nginx service logs
* Troubleshoot a stopped web service
* Restart and verify the service recovery

## 🛠️ Technologies and Tools

* Ubuntu Linux
* Nginx
* Bash/Linux Terminal
* systemctl
* journalctl
* curl
* ss
* HTML
* Killercoda Linux Environment

## 🏗️ Project Workflow

```text
Linux Server
     |
     v
Install Nginx
     |
     v
Verify Nginx Service
     |
     v
Check Port 80
     |
     v
Create Custom HTML Page
     |
     v
Test with curl
     |
     v
Check Service Logs
     |
     v
Simulate Nginx Failure
     |
     v
Troubleshoot
     |
     v
Restart Nginx
     |
     v
Verify Web Server Recovery
```

## 🔧 Implementation

### 1. Initial Server Checks

The Linux server was checked before making any changes.

Commands used:

```bash
hostname
ip a
df -h
free -h
```

These commands were used to check the server hostname, network configuration, disk space, and memory.

### 2. Check for Existing Web Server

The system was checked to determine whether Nginx or Apache was already installed.

```bash
which nginx
which apache2
systemctl status nginx
systemctl status apache2
```

Neither web server was installed, so Nginx was selected for the project.

### 3. Install Nginx

Package information was updated and Nginx was installed.

```bash
sudo apt update
sudo apt install nginx -y
```

### 4. Verify Nginx

The Nginx service was checked:

```bash
systemctl status nginx
```

The service was confirmed to be active and running.

Port 80 was also checked:

```bash
ss -lntp | grep 80
```

### 5. Test the Default Web Server

The web server was tested locally using:

```bash
curl http://localhost
```

The default Nginx welcome page was returned successfully.

### 6. Create a Custom Webpage

The default webpage was replaced with a custom HTML page located at:

```text
/var/www/html/index.html
```

The page contains a simple message confirming that the Linux web server is running.

### 7. Test the Custom Webpage

The custom webpage was verified using:

```bash
curl http://localhost
```

The custom webpage content was returned successfully.

## 🔍 Troubleshooting Scenario

A realistic web-server failure was simulated by stopping Nginx:

```bash
sudo systemctl stop nginx
```

The service status was checked:

```bash
systemctl status nginx
```

The service showed:

```text
inactive (dead)
```

The website was then tested:

```bash
curl http://localhost
```

The request failed because Nginx was no longer running.

### Log Investigation

Nginx logs were checked using:

```bash
sudo journalctl -u nginx --no-pager -n 20
```

The logs confirmed that the Nginx service had been stopped successfully.

### Service Recovery

Nginx was started again:

```bash
sudo systemctl start nginx
```

The service was verified:

```bash
systemctl status nginx
```

The service returned to an active running state.

Finally, the webpage was tested again:

```bash
curl http://localhost
```

The custom webpage responded successfully.

## 🧪 Troubleshooting Flow

```text
Website Not Responding
        |
        v
curl http://localhost
        |
        v
Connection Failed
        |
        v
systemctl status nginx
        |
        v
Nginx Inactive
        |
        v
journalctl -u nginx
        |
        v
Confirm Service Stopped
        |
        v
systemctl start nginx
        |
        v
Verify Service
        |
        v
curl http://localhost
        |
        v
Website Working
```

## 📸 Screenshots

Screenshots demonstrating the project implementation and troubleshooting process are included in the `screenshots` directory.

Recommended screenshots:

1. Nginx service running
2. Port 80 listening
3. Custom webpage response using curl
4. Nginx service logs
5. Nginx service stopped
6. Nginx service recovered and webpage responding

## 📚 What I Learned

Through this project, I practiced:

* Basic Linux server checks
* Installing software using APT
* Nginx service management
* Checking service status with `systemctl`
* Checking service logs with `journalctl`
* Checking listening ports with `ss`
* Testing web services using `curl`
* Basic HTML webpage hosting
* Identifying a service failure
* Troubleshooting and recovering a Linux web service

## 🚀 Future Improvements

Possible future improvements include:

* Hosting the webpage using a custom domain
* Adding HTTPS
* Configuring a firewall
* Adding more pages to the website
* Deploying the setup on an AWS EC2 instance

## 👩‍💻 Author

**Divya Vemulapalli**

B.Tech ECE | AWS Cloud | Linux | Docker | Networking
