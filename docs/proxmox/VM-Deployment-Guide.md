


***
### Legacy

We will create 3 VMs based on the previous created proxmox template

![image](https://github.com/user-attachments/assets/2927d91a-78d4-47bd-82d1-f7d53f820cbe)

![image](https://github.com/user-attachments/assets/00bffbd9-da9b-4d08-8d20-724ce29d9b7c)

![image](https://github.com/user-attachments/assets/90d4e276-51d9-437b-8845-98a8f8d40f70)

Start each VM one by one!
The reason for this is, because we cloned them, even if they got by proxmox automatically a new generated mac address, they still have the same hostname and vm id. Therefore we have to make the vm unique!
By default, all clones will have the same ip address (even if they would use DHCP) of the template. Therefore we can use this initially to run our playbook against it.

### Follow the same steps for each vm
Start the vm