# High-Availability 3-Tier Web Architecture on AWS

## 📌 Project Overview
This project demonstrates the deployment of a highly available, self-healing 3-tier web application architecture on Amazon Web Services (AWS). Built entirely from the command line, it features a custom Linux web server front-end (Apache/PHP) communicating with a self-hosted database backend (MySQL). The architecture is made resilient and scalable using an Application Load Balancer and an Auto Scaling Group.

## 🛠️ Technology Stack
* **Cloud Infrastructure:** Amazon Web Services (EC2, VPC, Application Load Balancer, Auto Scaling Groups, AMIs)
* **Operating System:** Ubuntu Linux
* **Web Server:** Apache, PHP
* **Database:** MySQL / MariaDB
* **Scripting & Administration:** Bash, SSH, Linux Systemd

---

## 🏗️ Architecture Breakdown & Execution

### Phase 1: Database Tier Configuration
Provisioned a dedicated Ubuntu Linux instance to serve as the database backend. Bypassed managed services (like RDS) to manually configure the database engine and security rules.
* Installed and secured MySQL via the command line.
* Configured network binding (`0.0.0.0`) to allow internal VPC traffic.
* Created a custom database (`dbms_project`) and provisioned a dedicated application user with restricted privileges.

> <img width="1920" height="1028" alt="1 1" src="https://github.com/user-attachments/assets/2be76e9c-e609-4f33-872f-fcbe87522ec0" />


### Phase 2: Application Tier & Internal Networking
Launched a separate EC2 instance for the application tier, demonstrating distributed architecture.
* Installed Apache web server and PHP modules.
* Developed a PHP script (`index.php`) configured to securely connect to the Database Tier using its Private IPv4 address.
* Configured strict AWS Security Group rules: Database only accepts traffic on Port 3306 from the internal network, while the Web Server accepts HTTP (Port 80) traffic.

<img width="249" height="218" alt="2 1" src="https://github.com/user-attachments/assets/eb02bc46-2e44-4877-9705-42bf44fdf599" />
**FOR VERIFYING THAT DATABASE SERVER INSTANCE IS RUNNING**
<img width="1920" height="1027" alt="2 2" src="https://github.com/user-attachments/assets/ffbeab4e-d2c4-44e9-a2a0-ec18f7abbcdf" />


### Phase 3: High Availability & Auto Scaling (Self-Healing)
To prevent a single point of failure, the single web server was transformed into an enterprise-grade, highly available fleet.
* **Golden Image:** Created an Amazon Machine Image (AMI) of the fully configured web server.
* **Load Balancing:** Deployed an Application Load Balancer (ALB) across multiple Availability Zones to distribute incoming web traffic.
* **Auto Scaling:** Configured a Launch Template and Auto Scaling Group (ASG) set to a minimum of 2 instances. 

<img width="1920" height="1027" alt="3 1" src="https://github.com/user-attachments/assets/6c90d0a3-3b5b-4df6-90c9-bce0724f5159" />

### Phase 4: Disaster Recovery Simulation
Simulated a catastrophic server failure by manually terminating an active web instance to test the architecture's resilience. The Auto Scaling Group successfully detected the health check failure and provisioned a replacement instance automatically.

<img width="1919" height="1029" alt="4 1" src="https://github.com/user-attachments/assets/d87ec57f-7f95-403a-b083-4df84d9b1e1f" />
**PROOF THAT IT IS SELF HEALING USING AUTO SCALING GROUP.**
<img width="1916" height="1023" alt="4 2" src="https://github.com/user-attachments/assets/12d2612f-0ee6-4a57-9d84-035d1ad97d99" />

---

## 🚀 Key Learnings & Skills Demonstrated
* **Cloud Networking:** Managing Security Groups, Private vs. Public IPs, and VPC routing.
* **Linux Administration:** Package management (`apt`), service troubleshooting (`systemctl`, `journalctl`), and memory management (creating swap files to bypass low-RAM hardware limitations).
* **System Resilience:** Designing fault-tolerant systems that automatically recover from infrastructure degradation without human intervention.
