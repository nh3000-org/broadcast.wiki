# Static IP

nano /etc/netplan/50-clout-init.yaml

network:

  version: 2

  ethernets:

    eth0:

      optional: true

      dhcp4: false

      addresses: [192.168.88.231/24]

      routes: 

        - to: default

          via: 192.168.88.1

      nameservers:

        addresses: [1.1.1.1, 8.8.8.8]

netplan apply

reboot

# SSH Access

Out of the box ssh is setup to use ssh keys.  I turn this off for local network access.

Nano /etc/ssh/sshd_config

#PubkeyAuthentication yes - Comment Out

PasswordAuthentication yes

KbdInteractiveAuthentication yes

systemctl restart ssh

or 

SH Key Access on Ubuntu enables secure, passwordless login to your Ubuntu server using cryptographic key pairs. 

Step 1: Generate SSH Key Pair
On your local machine (client), generate a key pair using:

ssh-keygen -t ed25519 -C "your_email@example.com"

Press Enter to accept the default file location (~/.ssh/id_ed25519).
Strongly recommended: Set a passphrase for added security. 
Step 2: Copy Public Key to Ubuntu Server
Use ssh-copy-id for the easiest method (requires temporary password access):

ssh-copy-id username@server_ip

If ssh-copy-id is unavailable, manually copy the public key:

cat ~/.ssh/id_ed25519.pub | ssh username@server_ip "mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys"

Step 3: Test Key-Based Authentication
Attempt to log in:

ssh username@server_ip

You will be prompted for your private key's passphrase (if set). 
If successful, you are now logged in without a password. 
Step 4: Enhance Security (Recommended)
Disable password authentication to prevent brute-force attacks:

Log in to your Ubuntu server via SSH (using the key).
Edit the SSH daemon config:
sudo nano /etc/ssh/sshd_config

Set:
PasswordAuthentication no
PermitRootLogin no

Save and exit, then restart SSH:
sudo systemctl restart ssh

Warning: Ensure you have another working access method (e.g., console) before disabling password authentication. If you lose access, you may be locked out. 


# HTTPS Web Server

go to broadcast/cmd/servehttp

execute httpstls.sh to create certificate

sign in to GUI and update the configuration for the web access

# Install Postgresql 

apt install postgresql 

change user postgres passwod to postgres

sudo -u postgres psql

alter user postgres with password 'xxxxxxx'

# Setup Postgresql Replication

Physical (Streaming) Replication

Configure the Primary Node:

Edit the postgresql.conf file to set wal_level to replica or logical, max_wal_senders to a value greater than 0, and hot_standby to on.

Modify the pg_hba.conf file to allow replication connections from the replica node.
Create a replication user with the necessary privileges.

Set Up the Replica Node:

Install PostgreSQL on the replica node.

Use the pg_basebackup utility to create a backup of the primary node's data directory.

Configure the replica node to start streaming replication by setting up the recovery.conf file.

Start Replication:

Ensure the primary node is running and the replica node is configured correctly.

Start the PostgreSQL service on the replica node to begin streaming replication.


# Install Cloudflare WARP

# Install NoMachine

# Install NATS

# Generate KEYS using cloudflare ssh tools

# Install GO

# Install broadcast

# Setup autostarts

# update postgresql with schedule

# setup DNS







