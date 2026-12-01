# 📖 Quick Glossary — Azure Cloud Lab 01

Simple definitions, in plain words. This is what I needed to understand while doing the lab.

| Term | Simple meaning |
|---|---|
| **VM (Virtual Machine)** | A computer I rent in a cloud data center. It runs like a normal computer, but I reach it over the internet. |
| **SSH** | A safe way to open a text terminal on a remote computer. I use it to log in to the VM and type commands. |
| **SSH key** | A pair of files used instead of a password. The **private** key stays on my computer and must stay secret. The **public** key goes to Azure. |
| **NSG (Network Security Group)** | The firewall in Azure. It has rules that say which ports are open and who can connect. |
| **UFW (Uncomplicated Firewall)** | A simple firewall inside the Ubuntu VM. It is a second layer after the NSG. |
| **Fail2Ban** | A tool inside the VM that watches logins and bans an IP address after too many failed SSH attempts. |
| **Nginx** | A web server. It receives requests and sends web pages back to the browser. |
| **Port** | A numbered door on a computer. Web traffic uses port **80** (HTTP), and SSH uses port **22**. |
| **Least privilege** | Only open what you really need, and nothing more. In this lab: only ports 80 and 22. |
| **FinOps** | The practice of watching cloud costs and avoiding waste. For me, it means deleting the lab when I am done. |
| **Resource Group** | A container in Azure that holds related resources. Deleting the group deletes everything inside it. |
| **Auto-shutdown** | An Azure setting that turns a VM off at a chosen time, so it does not run by mistake. |
| **Azure Policy** | A rule set by an administrator. For example, a policy can allow only some regions for deployments. |
| **Region** | A physical location of Azure data centers, for example **Belgium Central**. |
| **Bastion** | A small, protected entry point used to reach private machines without exposing them directly. (Planned for Lab 02.) |
