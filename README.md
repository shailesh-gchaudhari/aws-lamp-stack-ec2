# 🚀 AWS LAMP Stack Hosting on EC2

## 📌 Project Overview

This project demonstrates deployment of a LAMP stack application on AWS EC2.

LAMP Stack:
- Linux (Ubuntu)
- Apache
- MySQL
- PHP

The application is hosted on an EC2 instance and accessed publicly using the instance public IP.

---

## 🧰 AWS Services Used

- Amazon EC2
- Security Groups

---

## ⚙️ Technologies Used

- Ubuntu 22.04
- Apache2
- MySQL
- PHP

---

## 🚀 Setup Steps

### Update Server

```bash
sudo apt update -y
```

### Install Apache

```bash
sudo apt install apache2 -y
```

### Install MySQL

```bash
sudo apt install mysql-server -y
```

### Install PHP

```bash
sudo apt install php libapache2-mod-php php-mysql -y
```

---

## 🌐 Access Application

```text
http://<EC2-PUBLIC-IP>
```

---

## 📁 Project Architecture

```text
User Browser
     ↓
EC2 Instance
     ↓
Apache Web Server
     ↓
PHP Application
     ↓
MySQL Database
```

---

## 🎯 Learning Outcomes

- EC2 provisioning
- Linux server management
- Apache configuration
- PHP deployment
- MySQL installation
- Security group configuration

---

## 👨‍💻 Author

Shailesh Chaudhari