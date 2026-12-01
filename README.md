<div align="center">

# ☁️ Azure Cloud Lab 01

### My First Secure Web Server on Azure

*Ubuntu VM + SSH key + Nginx + NSG least privilege + FinOps clean-up*

[![Microsoft Azure](https://img.shields.io/badge/Microsoft-Azure-0078D4?logo=microsoftazure&logoColor=white)](https://azure.microsoft.com/)
[![Ubuntu 24.04](https://img.shields.io/badge/Ubuntu-24.04%20LTS-E95420?logo=ubuntu&logoColor=white)](https://ubuntu.com/)
[![Nginx](https://img.shields.io/badge/Web%20Server-Nginx-009639?logo=nginx&logoColor=white)](https://nginx.org/)
[![Learning Lab](https://img.shields.io/badge/Type-Learning%20Lab-blue)](#)
[![FinOps Cleaned](https://img.shields.io/badge/FinOps-Cleaned-brightgreen)](#)

</div>

---

**Table of contents**

1. [Overview](#1-overview-)
2. [What I built](#2-what-i-built-)
3. [Architecture](#3-architecture-)
4. [Lab at a glance](#4-lab-at-a-glance-)
5. [Prerequisites](#5-prerequisites-)
6. [Step-by-step](#6-step-by-step-)
7. [Validation (proof it works)](#7-validation-proof-it-works-)
8. [Security notes](#8-security-notes-)
9. [FinOps clean-up](#9-finops-clean-up-)
10. [Results](#10-results-)
11. [What I learned](#11-what-i-learned-)
12. [Next steps](#12-next-steps-)
13. [About the author](#13-about-the-author-)

> 📖 New to the words in this lab? See the [quick glossary](docs/glossary.md).

---

## 1. Overview 🌍

This is my first Azure lab as a student. I put a real web server on the internet, kept it reasonably safe, and then deleted everything so it costs nothing.

The whole build took about 13 minutes. This repository is my notes: what I did, the commands I used, and the proof that it worked.

> [!NOTE]
> **In simple words**
> A **VM** is a computer I rent in a Microsoft data center. **Nginx** turns that computer into a website. The **firewall** decides who can knock on which door.

---

## 2. What I built 🛠️

1. Deployed an **Ubuntu Linux VM** on Azure with **SSH key** authentication (no password).
2. Installed **Nginx**, checked the service, and opened the website from the internet using the VM public IP.
3. Configured the Azure firewall (**NSG**) with the **least privilege** idea: only **HTTP 80** and **SSH 22** are open.
4. Added a second protection layer inside the VM: **UFW** (local firewall) and **Fail2Ban** (bans IPs after repeated failed SSH logins).
5. Enabled **Auto-shutdown** (11:00 PM, Casablanca time) to avoid forgotten running costs.
6. Did a **FinOps clean-up** right after validation: deleted the whole resource group.

---

## 3. Architecture 🏗️

![Architecture diagram of the lab](images/00-architecture-diagram.png)

*Figure 1 — The big picture of my lab (diagram).*

The same flow, as a text diagram:

```mermaid
flowchart LR
    U["You<br/>Browser + SSH"] --> NSG["Azure NSG<br/>Allows only 80 and 22"]
    NSG --> VM["Ubuntu 24.04 VM"]
    subgraph VM_BOX["Inside the VM"]
        UFW["UFW<br/>Local firewall"]
        F2B["Fail2Ban<br/>Stops bad SSH logins"]
        NGINX["Nginx<br/>Web server on port 80"]
    end
    VM --> UFW
    VM --> F2B
    VM --> NGINX
```

I used **two security layers** (this is called *defense in depth*). The NSG in Azure filters traffic before it reaches the VM, and UFW + Fail2Ban protect the VM from the inside.

---

## 4. Lab at a glance 📋

| Item | Value |
|---|---|
| Cloud | Microsoft Azure (Azure for Students) |
| Region | Belgium Central |
| Resource group | `rg-cloud-lab-01` |
| VM name | `azure-lab-01` |
| OS | Ubuntu 24.04 LTS |
| Size | Standard B2ats v2 (2 vCPUs, 1 GiB memory) |
| Admin user | `azureadmin` (SSH key login) |
| Created | 23 November 2026 |
| Web server | Nginx (HTTP port 80) |

**Timeline (UTC)**

| Time | What happened |
|---|---|
| 16:30 | VM deployment complete |
| 16:33 | First SSH login |
| 16:43 | Nginx running |

From nothing to a working web server: about **13 minutes**.

---

## 5. Prerequisites ✅

- An **Azure for Students** subscription (or any Azure subscription).
- A terminal with the `ssh` client.
- A web browser.

---

## 6. Step-by-step 🪜

### Step 1 — The region problem

My first VM creation was **blocked**. The reason was an **Azure Policy** called *Allowed resource deployment regions* on my student subscription. It only allows some regions (for example Switzerland North, Belgium Central, Austria East). I found it in **Policy → Assignments** and chose **Belgium Central**.

![Azure Policy allowed regions](images/01-azure-policy-allowed-regions.png)

*Figure 2 — The policy that blocked my first try.*

> [!TIP]
> When a deployment fails, **read the error first**. Check **Policy → Assignments** before you retry.

### Step 2 — Create the VM with an SSH key

I created the resource group `rg-cloud-lab-01` and the VM `azure-lab-01` in **Belgium Central**, with Ubuntu 24.04 LTS and SSH key login.

![VM deployment complete](images/02-vm-deployment-complete.png)

*Figure 3 — The VM deployment is complete.*

![VM overview showing status Running](images/03-vm-overview.png)

*Figure 4 — The VM overview, status Running.*

![Resource view: VM, OS disk and network interface](images/04-resource-view.png)

*Figure 5 — The main pieces: VM, OS disk, and network interface.*

> [!NOTE]
> I used an **SSH key** instead of a password. A key is a file with a private part (keep it secret) and a public part (safe to share with Azure).

### Step 3 — Connect over SSH

```bash
# Connect to the VM
ssh azureadmin@<VM_PUBLIC_IP>
```

The first login worked and showed the Ubuntu 24.04.5 LTS welcome screen (low load, about 6.5% disk used, about 31% memory used).

![First SSH login to the VM](images/05-ssh-first-login.png)

*Figure 6 — My first SSH login worked.*

### Step 4 — Install Nginx

```bash
# Update the package list
sudo apt update

# Install Nginx
sudo apt install -y nginx

# Check that the service is running
systemctl status nginx --no-pager
```

Nginx was `active (running)` and `enabled`, which means it starts again after a reboot.

![Nginx status running](images/06-nginx-status-running.png)

*Figure 7 — Nginx is active and enabled.*

### Step 5 — Configure the NSG (least privilege)

The Azure firewall (**NSG**) opens only what the lab needs: HTTP 80 and SSH 22.

| Priority | Name | Port | Protocol | Source | Action |
|---|---|---|---|---|---|
| 300 | HTTP | 80 | TCP | Any | Allow |
| 320 | SSH | 22 | TCP | Any | Allow |
| 65500 | DenyAllInBound | Any | Any | Any | Deny (default Azure rule) |

![NSG inbound rules](images/07-nsg-inbound-rules.png)

*Figure 8 — My NSG inbound rules.*

> [!WARNING]
> Azure shows a warning icon on the SSH rule because the source is **Any**. It was acceptable for a short lab (SSH keys, UFW, and Fail2Ban were active), but it is not ideal. In **Lab 02** I restricted SSH to my own IP / a bastion subnet.

### Step 6 — Validate in the browser

I opened `http://<VM_PUBLIC_IP>` and saw the classic **"Welcome to nginx!"** page. I also made a custom styled landing page as a bonus (it shows the lab title, my name, and the stack: Azure + Ubuntu 24.04 + NSG + UFW + Fail2Ban).

![Nginx welcome page in the browser](images/08-nginx-welcome-page.png)

*Figure 9 — The default "Welcome to nginx!" page.*

![My custom styled landing page](images/09-custom-landing-page.png)

*Figure 10 — My custom landing page (bonus).*

> [!TIP]
> If the page does not load, check two things: the **NSG** rule for port 80, and the local **UFW** status inside the VM.

### Step 7 — Harden with UFW and Fail2Ban

```bash
# Local firewall: allow SSH and web traffic
sudo ufw allow OpenSSH
sudo ufw allow 'Nginx HTTP'

# Turn it on without asking a question
sudo ufw --force enable

# Show the current rules
sudo ufw status verbose
sudo ufw status numbered

# Fail2Ban: ban IPs after repeated failed SSH logins
sudo apt install -y fail2ban
sudo systemctl enable --now fail2ban
sudo fail2ban-client status sshd
```

UFW was **active**, with default **deny incoming / allow outgoing**, and only 22/tcp and 80/tcp allowed (IPv4 + IPv6). The Fail2Ban `sshd` jail showed **0 failed, 0 banned** — the guard is on duty.

![Installing and enabling UFW and Fail2Ban](images/10-ufw-rules-and-fail2ban-install.png)

*Figure 11 — Installing and enabling UFW and Fail2Ban.*

![UFW status numbered](images/11-ufw-status-numbered.png)

*Figure 12 — The numbered UFW rules.*

![Fail2Ban sshd status](images/12-fail2ban-sshd-status.png)

*Figure 13 — The Fail2Ban sshd jail.*

> [!NOTE]
> UFW is the firewall **inside** the VM. The NSG is the firewall **in front** of it. They are two separate layers, and I wanted both.

### Step 8 — Enable auto-shutdown

I enabled **Auto-shutdown** at **11:00 PM, Casablanca time**. It turns the VM off if I forget it.

![Auto-shutdown configured](images/13-auto-shutdown.png)

*Figure 14 — Auto-shutdown configured for 11:00 PM.*

> [!TIP]
> Auto-shutdown stops the VM but does not delete the disks. That is why I still did a full clean-up (next-but-one section).

---

## 7. Validation (proof it works) ✅

| Goal | Result |
|---|---|
| VM deployed in Belgium Central | ✅ |
| SSH key login (no password) | ✅ |
| Nginx `active (running)` and `enabled` | ✅ |
| Website reachable on `http://<VM_PUBLIC_IP>` | ✅ |
| NSG allows only 80 and 22 | ✅ |
| UFW active with 22 and 80 only | ✅ |
| Fail2Ban `sshd` jail running | ✅ |
| Auto-shutdown set to 11:00 PM | ✅ |
| Whole resource group deleted | ✅ |

---

## 8. Security notes 🔐

**What is good**

- **SSH key** login instead of a password.
- **Least privilege** on the NSG: only ports 80 and 22.
- **Two layers**: NSG outside, UFW + Fail2Ban inside.
- **Auto-shutdown** to limit cost and exposure.

**What I would improve**

- The SSH rule source is **Any**. I want to restrict it to my own IP or a bastion.
- There is **no HTTPS** yet. HTTP sends traffic in clear text.
- I should **disable password login** completely in `sshd_config` (I used keys, but I want to make sure passwords are off).

---

## 9. FinOps clean-up 💸

The safest way to remove everything is to **delete the whole resource group**. One command removes the VM, the disk, the network interface, the NSG, and the public IP. Nothing stays behind to cost money.

```bash
# FinOps clean-up: this deletes EVERYTHING in the group
az group delete --name rg-cloud-lab-01 --yes --no-wait
```

> [!WARNING]
> This command deletes **everything** in the resource group. Make sure the group only contains lab resources before you run it. There is no undo.

---

## 10. Results 🎉

| Goal | Final result |
|---|---|
| Learn the Azure portal and VM basics | ✅ Done |
| Put a web server on the internet | ✅ Done |
| Apply least privilege with the NSG | ✅ Done |
| Add a second security layer (UFW + Fail2Ban) | ✅ Done |
| Avoid surprise costs (auto-shutdown) | ✅ Done |
| Clean up everything after the lab | ✅ Done |

---

## 11. What I learned 🎓

- **Cloud basics:** a VM is just a rented computer, and a resource group is a box that holds related resources.
- **Linux basics:** how to connect with SSH, install packages with `apt`, and check a service with `systemctl`.
- **Layers of security:** the NSG and UFW do similar jobs at different levels, and using both is better than using one.
- **Read the error:** my first deployment failed because of a policy. Reading the message saved time.
- **Always clean up:** deleting the resource group is the fastest way to stop paying.
- **Write it down:** taking screenshots and notes made the lab easier to explain.

> 📖 Not sure about a word? Check the [quick glossary](docs/glossary.md).

---

## 12. Next steps 🚀

These are **ideas I want to try**, not promises:

- **Lab 02 — private network + bastion + NAT Gateway:** [Azure-Cloud-Lab-02](https://github.com/marwane5h/Azure-Cloud-Lab-02).
- **HTTPS with Let's Encrypt**, so traffic is encrypted.
- **Disable password login** fully in the SSH server config.
- **Infrastructure as Code** with Terraform or Bicep, so I can rebuild the lab with code.

---

## 13. About the author 👤

**HAMOUYAT Marwane — Systems & Cloud Administration student (2026–2027), ENSET Mohammedia**

I enjoy studying cloud computing and systems administration, and I have access to an Azure student environment where I practice hands-on.

Instead of only reading theory, I am building a series of small practical labs. This is how I test ideas, write down what I learn, and improve step by step. I am still a student, so feedback and corrections are very welcome.

---

<div align="center">

**Azure Cloud Lab 01 — My First Secure Web Server on Azure**

A hands-on learning lab: built, tested, documented, and cleaned up.

[![ENSET](https://img.shields.io/badge/ENSET-Mohammedia-blue)](#)
[![Cloud Student](https://img.shields.io/badge/Cloud%20Student-Learning-9cf)](#)
[![Lab 01](https://img.shields.io/badge/Lab%2001-Made%20with-orange)](#)
[![Azure Portal & Linux](https://img.shields.io/badge/Azure%20Portal%20%26%20Linux-0078D4?logo=linux&logoColor=white)](#)

</div>
