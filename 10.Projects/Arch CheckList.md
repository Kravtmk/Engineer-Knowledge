## 1. Package Management — Pacman & AUR

**Progress: 70%**

- [x] Understand Pacman  
- [x] Install packages using `pacman -S`    
- [x]  Search for packages using `pacman -Ss`
- [x]  Remove packages using `pacman -Rns`
- [x] Update the system using `pacman -Syu`
- [x] Identify orphaned dependencies using `pacman -Qdt`
- [x] Understand the difference between official repositories and AUR
- [x] Install `yay`
- [x] Install Brave from AUR
- [ ] Build a package manually using `makepkg`
- [ ] Understand `PKGBUILD`
- [ ]  Update AUR packages
- [ ] Clean the Pacman cache

## 2. Systemd — Services & Logs

**Priority: High**

- [ ]  `systemctl status`
- [ ] `systemctl start/stop/restart`
- [ ] `systemctl enable/disable`
- [ ] `journalctl -xe`
- [ ] `journalctl -u service`
- [ ] Create a custom systemd service
- [ ] Understand systemd timers

🎯 **Kata:** Create a service that automatically starts a Python HTTP server after system boot.

## 3. Filesystem & Storage

- [ ] Linux Filesystem Hierarchy Standard (FHS)
- [ ] `lsblk`, `df`, `du`, `findmnt`
- [ ] Understand `/etc/fstab`
- [ ] Mount storage devices
- [ ] File permissions: `chmod`, `chown`
- [ ] Symbolic links: `ln -s`
- [ ] Btrfs and subvolumes
- [ ] Create snapshots using Snapper or Timeshift

🎯 **Kata:** Create a snapshot, modify a file, and restore the previous state.

## 4. Networking & SSH

- [ ] `ip a`, `ip route`
- [ ] `ss -tulpn`
- [ ] `ping`, `curl`, `dig`
- [ ]  NetworkManager and `nmcli`
- [ ] Configure an SSH server
- [ ] SSH keys
- [ ] `scp` and `rsync`
- [ ] Configure a firewall using `ufw` or `nftables`

🎯 **Kata:** Transfer Brave profiles from Fedora to Arch using SSH.

## 5. Arch Maintenance

**Especially important for rolling-release distributions!**

- [ ] Understand the rolling-release model
- [ ] Read Arch News before major updates
- [ ] Understand `.pacnew` and `.pacsave` files
- [ ] Manage the package cache
- [ ] Investigate boot errors
- [ ] Configure backups
- [ ] Learn how to recover the system using Arch ISO

🎯 **Kata:** Recover the system after a failed configuration change.

## 6. Kernel & Boot

- [ ] Linux kernel and modules
- [ ] `uname -r`, `lsmod`, `modprobe`
- [ ] `mkinitcpio`
- [ ] `systemd-boot`
- [ ] Understand UEFI
- [ ] Install a fallback kernel (`linux-lts`)
- [ ] Troubleshoot boot issues

🎯 **Kata:** Boot Arch Linux using an alternative kernel.

## 7. Security

- [ ] Users and groups
- [ ] `sudo` and `visudo`
- [ ] SSH hardening
- [ ] Firewall
- [ ] Check open ports
- [ ] Investigate suspicious processes
- [ ] File permissions and AUR security
- [ ] Basic understanding of AppArmor or SELinux

🎯 **Kata:** Perform a security audit of your Arch Linux system.

## 8. Automation & DevOps

- [ ]  Bash scripting
- [ ] Environment variables and `$PATH`
- [ ] Cron vs systemd timers
- [ ] Configure Arch using Ansible
- [ ] Docker on Arch
- [ ] Store configuration files in Git
- [ ] Automate software installation
- [ ] Restore the working environment from configuration files

🎯 **Final Kata:** Write an Ansible playbook that transforms a fresh Arch Linux installation into a fully configured workstation.