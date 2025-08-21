Setting Up Ansible Controller and Managed Nodes on AWS (Professional Guide)
1. Launch EC2 Instances

Provision two EC2 instances from the AWS Console:

Controller Node → where Ansible will be installed

Managed Node → target machine managed by Ansible

2. Generate and Use Key Pairs

For each instance, create or use an existing key pair.

If you download the key in .ppk format (for PuTTY), ensure you later convert it into .pem for Linux/Ansible usage.

3. Connect to Instances

Connect via SSH client or the AWS EC2 Console.

Example (Linux/macOS):

ssh -i my-key.pem ubuntu@<public-ip>

4. Switch to Root (Optional)

For administrative tasks:

sudo su -   # or sudo -i

5. Set a Local Password for Ubuntu (Optional)

Not required for Ansible (since it uses SSH keys), but can be done if needed:

passwd ubuntu

6. Transfer Keys Between Instances (if required)

If your .ppk is on another machine, transfer it to the controller node:

scp ansible1.ppk ubuntu@<controller-node-ip>:~/ansible1.ppk

7. Assign Hostnames (for clarity)

On each instance:

sudo hostnamectl set-hostname controller-node   # for controller
sudo hostnamectl set-hostname managed-node      # for managed

8. Install Ansible on Controller Node
sudo apt update -y
sudo apt install ansible -y

9. Install PuTTY Tools (if converting PPK → PEM)

On the controller node:

sudo apt install putty-tools -y
puttygen ansible1.ppk -O private-openssh -o my-key.pem
chmod 400 my-key.pem

10. Create Ansible Project Files

Inside your controller node (~/ansible-project):

hosts.ini

[mymachine]
<managed-node-ip> ansible_user=ubuntu ansible_ssh_private_key_file=~/my-key.pem


ansible.cfg

[defaults]
inventory = ./hosts.ini
remote_user = ubuntu
private_key_file = ~/my-key.pem
host_key_checking = False

11. Test Connectivity

Run an Ansible ping test:

ansible mymachine -m ping


✅ Expected result:

<managed-node-ip> | SUCCESS => {
    "changed": false,
    "ping": "pong"
}

12. Run Ad-hoc Commands (Example)

Check system uptime:

ansible mymachine -m command -a "uptime"

