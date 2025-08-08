# UFW-firewall-Setup-Linux

## 📌 Objective
Configure and test basic firewall rules using **UFW (Uncomplicated Firewall)** on Ubuntu.  
Demonstrate blocking and then allowing a network service (Telnet) and verify the results from a separate attacker machine (Kali Linux VM).  
Also allow and test SSH to ensure secure remote access remains available.

---

## 🛠 Tools & Environment
- **Target VM:** Ubuntu with UFW installed
- **Attacker VM:** Kali Linux
- **Network Mode:** Nat Network (VMs can communicate)
- **Services Tested:** Telnet (Port 23) & SSH (Port 22)
- **Firewall Tool:** UFW (Uncomplicated Firewall)

---

## 📂 Steps Performed

### 1️⃣ Install & Enable UFW on Target VM
```bash
sudo apt update
sudo apt install ufw -y
sudo ufw enable
sudo ufw status verbose
```
### 2️⃣ Install & Start Telnet Service on Target VM (Optional if telnet is not installed already)
```bash

sudo apt install telnetd -y
sudo apt install openbsd-inetd -y
sudo systemctl enable inetd
sudo systemctl start inetd
```
Verify Telnet is listening:

```bash
sudo ss -tulnp | grep :23
```
Expected Output:
```bash
LISTEN 0 5 0.0.0.0:23 ...
```
### 3️⃣ Block Telnet Port (Port 23/TCP) First
```bash
sudo ufw deny 23/tcp
sudo ufw status
```

Test from Kali VM:

```bash
telnet <Ubuntu_VM_IP> 23
```
Expected Result:
```bash
Connection refused or timeout — Telnet is blocked.
```
📸 Screenshot: <img width="872" height="547" alt="UFW_setup" src="https://github.com/user-attachments/assets/7fe84f6f-ccf2-4be6-8e48-271fe2a281a2" />

📸 Screenshot: <img width="1077" height="432" alt="telnet_connection_refused" src="https://github.com/user-attachments/assets/24eaf239-b857-4e4c-bcb1-9c429d6a3dd2" />


### 4️⃣ Allow SSH (Port 22/TCP) and Test
```bash
sudo ufw allow 22/tcp
sudo ufw status
```
Test from Kali VM:
```bash
ssh <username>@<Ubuntu_VM_IP>
```
Expected Result: 
```bash
Successful SSH login prompt.
```

📸 Screenshot: <img width="1412" height="766" alt="ssh_connection" src="https://github.com/user-attachments/assets/26bd707e-43af-4b32-8fee-30c29c300626" />


### 5️⃣ Allow Telnet Port (Port 23/TCP)
```bash
sudo ufw allow 23/tcp
sudo ufw status
```
Test from Kali VM:
```bash
telnet <Ubuntu_VM_IP> 23
```
Expected Result: 
```bash
Successful connection with login prompt.
```

📸 Screenshot: <img width="948" height="570" alt="telnet_connection_success" src="https://github.com/user-attachments/assets/feef3d8f-269a-42e9-bcb7-c61f5f4c7dd3" />


### 6️⃣ (Optional) Remove Telnet Rule
```bash
sudo ufw delete allow 23/tcp
```
### 📖 Key Learnings
Firewalls control network traffic based on defined rules.

UFW simplifies management of complex iptables rules.

Inbound rules protect services from unwanted access.

Always allow critical services (like SSH) before applying restrictive firewall rules to avoid being locked out.

Blocking insecure services like Telnet is an important security measure.
