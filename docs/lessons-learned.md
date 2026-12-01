# 📝 Lessons Learned — Azure Cloud Lab 01

A short and honest list of what I learned and what was hard.

## What I learned

- **A VM is just a rented computer.** Azure gives me the machine, and I still have to set up the software myself.
- **SSH keys are simpler than I thought.** I create a key pair, keep the private part safe, and give the public part to Azure.
- **A resource group is a box.** It holds related resources, and deleting the box deletes everything inside.
- **Security has layers.** The NSG filters traffic in Azure, and UFW does a similar job inside the VM. Using both is stronger.
- **Fail2Ban is a guard.** It watches failed SSH logins and bans an IP after too many tries.
- **Clean-up is part of the lab.** Deleting the resource group is the fastest way to stop paying.

## What was hard

- **The region policy blocked me.** My first VM creation failed. I did not know about the *Allowed resource deployment regions* policy. I found it in **Policy → Assignments** and chose **Belgium Central**. Next time, I will read the error before retrying.
- **Remembering two firewalls.** I had to check the NSG in Azure **and** UFW inside the VM. It is easy to forget one of them.
- **The SSH source was "Any".** Azure showed a warning. It was okay for a short lab, but I want to restrict it to my own IP or a bastion next time.
- **No HTTPS yet.** The site used plain HTTP, so traffic was not encrypted. Let's Encrypt is on my list.

## What I would do differently

- Restrict SSH to my own IP from the start.
- Add HTTPS before showing the site to anyone.
- Write the commands down while I work, not after.
- Use Infrastructure as Code (Terraform or Bicep) so I can rebuild the lab faster.
