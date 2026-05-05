# 🖥️ Network Supervision & Audit System

> Implementation of a network monitoring and auditing solution  
> Final Year Project — Bachelor's Degree in Computer Systems Engineering  
> Faculty of Sciences of Sfax · 2023–2024

---

## 📋 Table of Contents

- [Overview](#-overview)
- [Tech Stack](#-tech-stack)
- [Architecture](#-architecture)
- [Features](#-features)
- [Prerequisites](#-prerequisites)
- [Installation](#-installation)
- [Configuration](#️-configuration)
- [Screenshots](#-screenshots)


---

## 🔍 Overview

This project was developed during an internship at **SCPC (Hammami Group)** in Sfax, Tunisia. The goal was to design and deploy a **complete monitoring and auditing system** to supervise network infrastructure in real time.

### Problem

The company had a heterogeneous infrastructure (Windows/Linux servers, network devices, printers) without centralized monitoring, making fault detection and performance management difficult.

### Solution

A full monitoring stack was implemented using:

- **Nagios** for monitoring and alerting  
- **Grafana** for data visualization  
- **InfluxDB** for time-series data storage  

---

## 🛠️ Tech Stack

| Component | Role |
|----------|------|
| Nagios | Monitoring & alerting engine |
| Grafana | Visualization dashboards |
| InfluxDB | Time-series database |
| Nagflux | Connector (Nagios → InfluxDB) |
| Histou | Grafana templates for Nagios |
| NSClient++ | Windows monitoring agent |
| NRPE | Linux monitoring agent |
| Postfix | Email notifications |
| Ubuntu Server | Hosting environment |

---

## 🏗️ Architecture


```
┌─────────────────────────────────────────────────────────┐
│                     SERVEUR NAGIOS                       │
│                                                          │
│  ┌──────────┐    ┌──────────┐    ┌──────────────────┐   │
│  │  Nagios  │───▶│ Nagflux  │───▶│    InfluxDB      │   │
│  │  Core    │    │          │    │  (time-series)   │   │
│  └────┬─────┘    └──────────┘    └────────┬─────────┘   │
│       │                                    │             │
│       │ Alerting                           ▼             │
│       ▼                          ┌──────────────────┐   │
│  ┌──────────┐                    │     Grafana      │   │
│  │ Postfix  │                    │   Dashboards     │   │
│  │  (SMTP)  │                    └──────────────────┘   │
│  └──────────┘                                            │
└──────────────────────────────────┬──────────────────────┘
                                   │ Supervision via :
          ┌────────────────────────┼────────────────────┐
          ▼                        ▼                    ▼
   ┌─────────────┐         ┌─────────────┐    ┌──────────────┐
   │  Serveurs   │         │  Serveurs   │    │  Équipements │
   │  Windows    │         │   Linux     │    │  Réseau      │
   │ (NSClient)  │         │  (NRPE)     │    │ (SNMP/ICMP)  │
   └─────────────┘         └─────────────┘    └──────────────┘
```

---

---

## ✨ Features

### Monitoring
- Real-time monitoring of Windows and Linux servers  
- Supervision of network devices (switches, printers)  
- Resource tracking: CPU, RAM, disk, processes  

### Alerting
- Automated email notifications (SMTP)  
- Status levels: OK / WARNING / CRITICAL / UNKNOWN  
- Real-time failure detection  

### Visualization
- Interactive Grafana dashboards  
- Historical performance metrics  
- Centralized infrastructure view  

---

## 📦 Prerequisites

- Ubuntu Server (20.04 LTS recommended)  
- Root or sudo access  
- Network connectivity to monitored devices  
- Email account (for alerts)  

---

## 🚀 Installation

### 1. Install Nagios Core

```bash
sudo apt update
sudo apt install -y autoconf gcc libc6 make wget unzip apache2 php libapache2-mod-php7.4 libgd-dev


cd /tmp
wget https://assets.nagios.com/downloads/nagioscore/releases/nagios-4.4.6.tar.gz
tar xzf nagios-4.4.6.tar.gz
cd nagios-4.4.6
./configure --with-httpd-conf=/etc/apache2/sites-enabled
make all
sudo make install-groups-users
sudo make install
sudo make install-init
sudo make install-commandmode
sudo make install-config
sudo make install-webconf
```

### 2. Install Plugins

```bash
cd /tmp
wget https://nagios-plugins.org/download/nagios-plugins-2.4.0.tar.gz
tar xzf nagios-plugins-2.4.0.tar.gz
cd nagios-plugins-2.4.0
./configure --with-nagios-user=nagios --with-nagios-group=nagios
make
sudo make install
```

### 3. Install InfluxDB
```bash
wget -qO- https://repos.influxdata.com/influxdb.key | sudo apt-key add -
echo "deb https://repos.influxdata.com/ubuntu focal stable" | sudo tee /etc/apt/sources.list.d/influxdb.list
sudo apt update && sudo apt install influxdb
sudo systemctl enable --now influxdb
```

### 4. Install Grafana

```bash
sudo apt install -y apt-transport-https software-properties-common
wget -q -O - https://packages.grafana.com/gpg.key | sudo apt-key add -
echo "deb https://packages.grafana.com/oss/deb stable main" | sudo tee /etc/apt/sources.list.d/grafana.list
sudo apt update && sudo apt install grafana
sudo systemctl enable --now grafana-server
```

### 5. Install Nagflux + Histou

```bash

wget https://github.com/Griesbacher/nagflux/releases/latest/download/nagflux_linux_amd64.tar.gz
tar xzf nagflux_linux_amd64.tar.gz
sudo mv nagflux /usr/local/bin/


wget https://github.com/Griesbacher/histou/releases/latest/download/histou.tar.gz
tar xzf histou.tar.gz
```

### 6. Install NRPE 

```bash

cd ~
curl -L -O https://github.com/NagiosEnterprises/nrpe/releases/download/nrpe-3.2.1/nrpe-3.2.1.tar.gz
tar zxf nrpe-3.2.1.tar.gz
cd nrpe-3.2.1
./configure
make check_nrpe
sudo make install-plugin
```

---

## ⚙️ Configuration

### Configure NRPE for Linux hostsConfigure NRPE for Linux hosts

```bash
# In /usr/local/nagios/etc/nagios.cfg — uncomment the following line:
cfg_dir=/usr/local/nagios/etc/servers

# Create the required directory
sudo mkdir /usr/local/nagios/etc/servers

#  Add the check_nrpe command definition in commands.cfg
define command {
    command_name check_nrpe
    command_line $USER1$/check_nrpe -H $HOSTADDRESS$ -c $ARG1$

```

### Set up Postfix for email alerts

```bash
#  Install Postfix for email notifications
sudo apt install postfix libsasl2-modules

# Create SMTP authentication file for email configuration
sudo nano /etc/postfix/sasl/sasl_passwd
# Example SMTP authentication content: [smtp.gmail.com]:587 your.email@gmail.com:yourpassword

#  Secure and hash the authentication file for safety
sudo postmap /etc/postfix/sasl/sasl_passwd
sudo chown root:root /etc/postfix/sasl/sasl_passwd /etc/postfix/sasl/sasl_passwd.db
sudo chmod 0600 /etc/postfix/sasl/sasl_passwd /etc/postfix/sasl/sasl_passwd.db

#  Restart the service
sudo service postfix restart
```

### Define hosts and services in Nagios

```bash
sudo systemctl start nagios
sudo systemctl start influxdb
sudo systemctl start grafana-server
sudo systemctl enable nagios influxdb grafana-server
```

---

## 📸 Screenshots

### Nagios dashboard (hosts & services status)
>  Central dashboard displaying the real-time status of all monitored hosts (OK / WARNING / CRITICAL).

### Grafana dashboards (real-time monitoring)
>  Historical visualization of CPU, RAM, and bandwidth usage for each monitored device.

### Network devices supervision Windows (NSClient++)
>  Real-time monitoring of Windows system health, including disk, CPU, memory, and processes.

### Network devices supervision Linux (NRPE)
> Real-time monitoring of remote Linux server metrics via the NRPE agent.

### Network Monitoring — Switches & Printers
> Real-time monitoring of network device availability using SNMP and ICMP, ensuring quick detection of connectivity issues.

### Email alert examples
> Example of an automated email alert triggered during a network or system failure.

---

This project is for academic purposes. All tools used are open-source.

---

<div align="center">
  <sub>Projet de Fin d'Études · FSS · 2024</sub>
</div>
