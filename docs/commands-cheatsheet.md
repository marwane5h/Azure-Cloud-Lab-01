# 🧰 Commands Cheatsheet — Azure Cloud Lab 01

All commands from the lab, each with a one-line explanation. Replace `<VM_PUBLIC_IP>` with the real public IP of your VM.

> [!NOTE]
> Commands that start with `sudo` run with admin rights inside the Ubuntu VM.

## 1. Connect to the VM

```bash
# Connect to the VM as the admin user over SSH
ssh azureadmin@<VM_PUBLIC_IP>
```

## 2. Install and check Nginx

```bash
# Download the latest package information
sudo apt update

# Install Nginx without asking for confirmation
sudo apt install -y nginx

# Show the current status of the Nginx service
systemctl status nginx --no-pager
```

## 3. Local firewall (UFW)

```bash
# Allow SSH so UFW does not lock me out
sudo ufw allow OpenSSH

# Allow normal web traffic (HTTP port 80)
sudo ufw allow 'Nginx HTTP'

# Enable the firewall without the interactive prompt
sudo ufw --force enable

# Show the rules with extra detail
sudo ufw status verbose

# Show the rules with numbers (useful to delete a rule later)
sudo ufw status numbered
```

## 4. Fail2Ban

```bash
# Install Fail2Ban without asking for confirmation
sudo apt install -y fail2ban

# Enable Fail2Ban now and at every boot
sudo systemctl enable --now fail2ban

# Show the status of the SSH jail (failed and banned IPs)
sudo fail2ban-client status sshd
```

## 5. FinOps clean-up

```bash
# Delete the whole resource group and everything inside it
az group delete --name rg-cloud-lab-01 --yes --no-wait
```

> [!WARNING]
> The last command deletes **everything** in `rg-cloud-lab-01`. There is no undo.
