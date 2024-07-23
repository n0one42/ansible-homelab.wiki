We are using the Ubuntu 24.04 Server for this purpose.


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
- DHCP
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
# paste id_ecdsa_sk.pub into /home/qwertz/.ssh/authorized_keys 


```