We are using the Ubuntu 24.04 Server for this purpose.
I am not using cloud-init because I got some problems in the past and I do not like it. Also this is a one time process which is fast enough to do.


### Upload the latest image to the proxmox server
https://mirror.init7.net/ubuntu-releases/24.04/ubuntu-24.04-live-server-amd64.iso

![image](https://github.com/user-attachments/assets/dab48eac-964f-4540-ae73-d196fd7522c7)

### Create the vm template

![image](https://github.com/user-attachments/assets/f7070e0f-d650-4cf4-8aa8-6405d46a7625)
![image](https://github.com/user-attachments/assets/6835489a-3072-418f-a5b7-d9e17741c4e2)
![image](https://github.com/user-attachments/assets/91b88add-64ec-4b99-860e-8a404fdb6515)
![image](https://github.com/user-attachments/assets/7c9a42cf-342f-4bab-b59a-05fec09ffb25)
![image](https://github.com/user-attachments/assets/4d8d194e-f9c0-4b58-a01e-8f3bf58f7098)
![image](https://github.com/user-attachments/assets/4de0d391-f524-4177-a614-2f39f3a56cc8)
![image](https://github.com/user-attachments/assets/573eeea8-14d0-4a2c-88f4-f0913a87d212)

### Start the VM and Install everything
- [X] Ubuntu Server
- [ ] Ubuntu Server (minimized)
- [ ] Search for third-party drivers

![image](https://github.com/user-attachments/assets/4693ae32-bb9d-4214-8ba1-d1a6881feef9)

- [X] Use an entire disk
- [ ] Set up this disk as an LVM group
- [X] Install OpenSSH server

![image](https://github.com/user-attachments/assets/e870cdad-0f82-485e-a9e5-a249a6107bb0)
- Password: `Temp#1234`
- [X] Install OpenSSH server

### SSH into and configure it
To make it easier for copy / pasting, it its best to login and to get the ip of it. Then ssh into it.

```bash
ssh tempuser@10.0.100.x

sudo apt update && sudo apt upgrade -y
sudo apt install qemu-guest-agent -y
sudo groupadd -g 1022 qwertz 
sudo useradd -u 1022 -g 1022 -m -s /bin/bash qwertz
sudo mkdir -p /home/qwertz/.ssh
# paste your id_ed25519.pub / id_ecdsa_sk.pub content into /home/qwertz/.ssh/authorized_keys
echo 'YOUR_FILE_PUB_KEY_CONTENT_HERE' | sudo tee -a /home/qwertz/.ssh/authorized_keys > /dev/null
sudo chmod 600 /home/qwertz/.ssh/authorized_keys
sudo chown -R qwertz:qwertz /home/qwertz/.ssh
openssl passwd -6
# Enter your rly strong password twice and remember it!
sudo usermod -aG sudo qwertz
sudo usermod --password 'PASTE_HASHED_PW_STARTING_WITH_$6$' qwertz
```

#### Hardening
`sudo nano /etc/ssh/sshd_config.d/10-custom-settings.conf`

```bash
Port 2222
PasswordAuthentication no
PermitEmptyPasswords no
GSSAPIAuthentication no
X11Forwarding no
UseDNS no
PermitRootLogin no
ChallengeResponseAuthentication no
AllowUsers qwertz
```

```bash
sudo chmod 600 /etc/ssh/sshd_config.d/10-custom-settings.conf
sudo systemctl restart ssh
```

#### Adding to passwordless sudo
`EDITOR=nano sudo visudo -f /etc/sudoers.d/qwertz`
```bash
# Allow passwordless sudo for specific user
qwertz ALL=(ALL) NOPASSWD:ALL
```

```bash
sudo chmod 440 /etc/sudoers.d/qwertz
sudo chown root:root /etc/sudoers.d/qwertz
sudo reboot
```

### Login as qwertz with the key (id_ecdsa_sk / id_ed25519) and continue the configuration 
`ssh -o IdentitiesOnly=yes -o IdentityFile=~/.ssh/id_ecdsa_sk qwertz@10.0.100.x -p 2222`
- Check if the password works with sudo -v to ensure the password matches. (No output is a good output).
- `sudo userdel -r tempuser`
sudo poweroff

### Configure vm
- Remove CD Drive
- Enable Protection under options
- Convert to template

### Note
Even if its called a "template" I will not convert it to a template. The reason is simple. This way, I have the opportunity to still 