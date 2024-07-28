![Screenshot 2024-07-27 at 09 27 52](https://github.com/user-attachments/assets/b4a6ec30-9544-4c1f-b41f-4eede299e5d4)

![Screenshot 2024-07-27 at 09 30 29](https://github.com/user-attachments/assets/4aaa82e8-6b95-44a1-851b-75cdd654958d)

![Screenshot 2024-07-27 at 09 34 31](https://github.com/user-attachments/assets/44fc3547-16cd-4bb9-8ec7-b376525fc566)

![image](https://github.com/user-attachments/assets/8493547b-9f1d-41ba-839e-6140bd3afedb)

In order to proceed, you need to upload your pub key to the server.

### Simple
`ssh-copy-id -i ~/.ssh/id_ed25519.pub root@192.168.1.210`

### Advanced (Yubikey)

`ssh-copy-id -i ~/.ssh/id_ecdsa_sk.pub root@192.168.1.210`

Hint!
For the highest security, YubiKey is recommended. YubiKey requires touch!

## Manual Configuration

To avoid overextended automation for one time configuration, I will let it uncomplicated. Therefore you have to configure some parts manually. In the future, I will probably also automate this part but for now, it will remain a manual process. Therefore, the Password at the installation should remain `Temp#1234` to have the opportunity to automate this part also.

### Set Repositories
- Disable enterprise repositories for proxmox and ceph.
- Enable non-subscription repositories.
![image](https://github.com/user-attachments/assets/c6117d40-ee80-458b-a780-2e3d2fd5d6dc)

### Update / Upgrade

- Refresh, Upgrade and restart your proxmox
![image](https://github.com/user-attachments/assets/40249c2c-0813-4d8b-bef4-2fb44c95541a)

### Password

Set a rly strong password. You can also enable TFA(2fa) if you want.

![image](https://github.com/user-attachments/assets/298e6512-93fe-4a82-bf0f-44c13d4b001e)

### System hardening

Now, we will disable ssh password auth, change the port and many more. Therefore you will not be able to ssh into the vm with your password!
Your strong password will be only valid for your https login.
Therefore ssh into your pve with your key, or use the Web GUI.

```sh
nano /etc/ssh/sshd_config.d/10-custom-settings.conf
```

```sh
Port 2222
PasswordAuthentication no
PermitEmptyPasswords no
GSSAPIAuthentication no
X11Forwarding no
UseDNS no
PermitRootLogin yes
ChallengeResponseAuthentication no
```

```sh
chmod 600 /etc/ssh/sshd_config.d/10-custom-settings.conf
systemctl restart ssh
```

#### Hint
When using `Include /etc/ssh/sshd_config.d/*.conf`, the first obtained value for each configuration parameter is used, even if it appears later in the configuration files. So in this example, if 10-settings has Port 22 and 20-settings has Port 2222, the effective port will be 22 because it appears first in the configuration files.
So in summary, when using the Include directive to load additional configuration files, the order of the files matters. The settings in the file that is processed first will take precedence, even if a different value for the same setting appears in a file processed later.

### Enabling Snippets
We will need this later on for our cloud-init vms.

![image](https://github.com/user-attachments/assets/f40c426f-3408-43ef-869d-b642223dbca9)

## Networking

Now it depends if you want an simple or an advanced (recommended) setup. In this guide, I will always use the advanced mode. Therefore you have to set some configurations. First of all, you have to make sure, your proxmox gets the 2 vlan tags. One for infrastructure management, and one for a dmz network.
![Untitled Diagram](https://github.com/user-attachments/assets/b4aa2b16-3f3d-4f49-85f7-a1cbaff322c2)

Therefore initially your setup would looks like this:
![image](https://github.com/user-attachments/assets/5a87b2a3-2abe-4039-9802-1e63ee4e07ff)

We will now set up the advanced version. !WARNING! Changing this can lead to an unreachable pve server over the network. (serial / direct attachment will still work).
Also note, I have in this setup only one physical network port. A bond would still work even with one port. We will just create the requirements if in the future we would add an additional network card.

1. Remove the vmbr0

![image](https://github.com/user-attachments/assets/4bb9ced1-f58f-49cd-99ce-133998393dc9)

2. Creating the Linux Bond

![image](https://github.com/user-attachments/assets/f9ffe1cb-965a-4d41-ad01-35cff0ad860f)

3. Creating the Linux VLANs

![image](https://github.com/user-attachments/assets/5e6db81c-df41-4bcb-a2d8-274b498ac2b8)
![image](https://github.com/user-attachments/assets/f9ba9ede-3f48-4f0d-b542-91fcadb1513f)

4. Create the Linux Bridges

![image](https://github.com/user-attachments/assets/df402fff-2fb7-41d3-8b66-8605251c8468)
![image](https://github.com/user-attachments/assets/65806cec-b42e-4e90-9cec-b0806ae31bc2)

5. Apply Configuration, and now you should be able to access the Web GUI of Proxmox under the address => https://10.0.5.10:8006
