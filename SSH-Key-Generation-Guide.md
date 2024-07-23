# SSH Key Generation Guide

This guide will walk you through the process of generating SSH keys for secure access to your VMs. We'll also cover the use of a YubiKey for enhanced security.

## Standard SSH Key Generation

1. Open a terminal on your local machine.
2. Run the following command:
   ```
   ssh-keygen -o -a 100 -t ed25519 -C "HomeLab" -f ~/.ssh/id_ed25519
   ```
3. When prompted, you can enter a secure passphrase. However, for demonstration purposes and based on our security requirements, we’ll leave the passphrase empty. Simply press Enter to skip the passphrase.
4. Your SSH keys will be generated in the location (`~/.ssh/id_ed25519` and `~/.ssh/id_ed25519.pub`).

# W.I.P.
## Using a YubiKey for SSH Authentication

For enhanced security, you can use a YubiKey to store your SSH keys:

1. Insert your YubiKey into your computer.
2. Install the required software:
   ```
   sudo apt install yubikey-manager
   ```
3. Generate a new key on your YubiKey:
   ```
   ykman openpgp keys set-touch aut on
   gpg --card-edit
   ```
4. Follow the prompts to generate a new key.
5. Export your public key:
   ```
   gpg --export-ssh-key your_key_id
   ```

Remember to keep your YubiKey and its PIN secure, as they will be required for SSH authentication.

## Next Steps

Once you have generated your SSH keys, you'll use them in the VM template creation and deployment processes. Make sure to add your public key to the authorized_keys file on your VMs for passwordless authentication.