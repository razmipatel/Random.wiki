After you log in to an Ubuntu Azure VM with your Entra ID account, start by:
1.	verifying who you are and your group/sudo rights; 2) checking OS, time, and basic health; 3) confirming network reachability; 4) reviewing storage/CPU/memory; 5) applying updates; 6) pulling Azure VM metadata (and Managed Identity if enabled); 7) reviewing SSH/auth logs.
Copy-pasteable commands are below, grouped by task.
________________________________________
1) Verify identity & access
whoami

id

groups

getent passwd "$USER"

sudo -l            # list your sudo rights (you'll be prompted for your password)

sudo -v            # validate sudo cache

2) OS, kernel, time & host basics
hostnamectl

lsb_release -a 2>/dev/null || cat /etc/os-release

uname -r

uptime

timedatectl       # check NTP sync and timezone

3) Network quick checks
ip a

ip route

resolvectl status 2>/dev/null || systemd-resolve --status

hostname -I

ss -tulpn | head  # listening sockets

ping -c 3 1.1.1.1

curl -s https://ifconfig.me ; echo   # outbound public IP

4) Storage, memory, CPU
df -h

lsblk -o NAME,SIZE,FSTYPE,MOUNTPOINT

mount | grep -E "^/dev|/mnt"

free -h

top -b -n1 | head -n 20

5) Patching & package sanity
sudo apt update

apt list --upgradable 2>/dev/null | head -n 25

# When ready:

# sudo apt upgrade -y

6) Azure-specific (IMDS & Managed Identity)

# Instance metadata (no Azure CLI required)

curl -sH "Metadata:true" \
  "http://169.254.169.254/metadata/instance?api-version=2021-02-01" \
  | python3 -m json.tool | head -n 60

# Managed Identity token (if MI is enabled on the VM)
curl -sH "Metadata:true" \
  "http://169.254.169.254/metadata/identity/oauth2/token?resource=https://management.azure.com&api-version=2018-02-01" \
  | python3 -m json.tool | head -n 40

If Azure CLI is installed:

az login --identity     # use VM’s Managed Identity

az account show

7) SSH/auth, cloud-init & agent logs

sudo systemctl status ssh

sudo journalctl -u ssh --since "1 hour ago"

sudo tail -n 100 /var/log/auth.log

sudo tail -n 100 /var/log/cloud-init.log

sudo tail -n 100 /var/log/waagent.log

sudo systemctl list-units --failed

8) Host firewall & basic hardening signals

sudo ufw status verbose

getent group sudo      # confirm who has sudo locally

# Optional quick wins:
sudo sysctl net.ipv4.ip_forward
sudo sysctl kernel.unprivileged_userns_clone
________________________________________

One-liner: quick situational snapshot
bash -lc 'echo "== Identity =="; whoami; id; echo; \
echo "== OS =="; hostnamectl; echo; \
echo "== Time =="; timedatectl | sed -n "1,12p"; echo; \
echo "== Network =="; hostname -I; ip route | sed -n "1,5p"; ss -tulpn | head -n 10; echo; \
echo "== Storage =="; df -h | head -n 15; lsblk -o NAME,SIZE,FSTYPE,MOUNTPOINT; echo; \
echo "== Updates =="; sudo apt update -qq && apt list --upgradable 2>/dev/null | head -n 20; echo; \
echo "== Azure Metadata (compute) =="; curl -sH Metadata:true http://169.254.169.254/metadata/instance?api-version=2021-02-01 | python3 -m json.tool 2>/dev/null | sed -n "/\"compute\"/,/}/p" | head -n 40'
________________________________________
Tips specific to Entra ID logins on Ubuntu VMs
•	Your ability to sudo depends on how access was assigned (e.g., via the Azure role/Entra ID group mapped to admin rights). Use sudo -l to confirm.
•	If sudo prompts fail for Entra-backed users, check /var/log/auth.log for PAM messages and verify the VM extension/setup used for Entra ID logins.
•	Prefer Managed Identity (az login --identity) for automation on the VM instead of persisting secrets.

