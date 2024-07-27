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
For most security, I will always use yubikey. Therefore, you have to adapt your code!
