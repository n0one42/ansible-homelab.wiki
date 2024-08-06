## 📚 Table of Contents

- [Overview](#-overview)
- [Prerequisites](#-prerequisites)
- [SSH Key Generation Methods](#-ssh-key-generation-methods)
  - [Standard SSH Key Generation](#-standard-ssh-key-generation)
  - [SSH Key Generation with YubiKey](#-ssh-key-generation-with-yubikey)
- [Verifying SSH Key Generation](#-verifying-ssh-key-generation)

## 🌟 Overview

This section provides a step-by-step guide on generating SSH keys. SSH keys are essential for secure communication and authentication between your control node and the Proxmox servers and VMs.

## 📋 Prerequisites

- A terminal application (Linux, macOS, or Windows with a compatible terminal emulator)
- Basic understanding of terminal commands

## 🔒 SSH Key Generation Methods

### Standard SSH Key Generation

1. **Open a terminal on your local machine**.
2. **Run the following command** to generate a new SSH key pair:

```sh
ssh-keygen -o -a 100 -t ed25519 -C "HomeLab" -f ~/.ssh/id_ed25519
```

3. **When prompted**, you can enter a secure passphrase. However, for demonstration purposes and based on our security requirements, we’ll leave the passphrase empty. Simply press `Enter` to skip the passphrase.
4. **Your SSH keys will be generated** in the location `~/.ssh/id_ed25519` and `~/.ssh/id_ed25519.pub`.

### SSH Key Generation with YubiKey

1. **Install required software**:
   - On Linux, you can install `yubikey-manager` and `ykman`:
     
     |||sh
     sudo apt-get install yubikey-manager yubikey-personalization
     |||

   - On macOS, you can use Homebrew:

     |||sh
     brew install yubikey-manager yubikey-personalization
     |||

2. **Insert your YubiKey** into a USB port on your local machine.
3. **Run the following command** to generate a new SSH key pair stored on your YubiKey:

```sh
ykman piv generate-key --algorithm RSA2048 --slot 9a --pin-policy ALWAYS --touch-policy ALWAYS
ykman piv generate-certificate --slot 9a --subject "CN=HomeLab" --valid-days 365 --pin 123456
ykman piv export-certificate --slot 9a ~/.ssh/yubikey-cert.pem
ssh-keygen -D /usr/local/lib/libykcs11.dylib -e > ~/.ssh/id_yubikey.pub
```

4. **When prompted**, enter the PIN for your YubiKey. The default PIN is `123456`.
5. **Your SSH keys will be generated** and stored on your YubiKey, with the public key saved to `~/.ssh/id_yubikey.pub`.

## 🔍 Verifying SSH Key Generation

After generating the SSH keys, you can verify their existence by listing the files in the `.ssh` directory:

```sh
ls -l ~/.ssh/id_ed25519* ~/.ssh/id_yubikey.pub
```

You should see the following output (or similar):

```sh
-rw------- 1 user user  411 Dec  1 12:34 /home/user/.ssh/id_ed25519
-rw-r--r-- 1 user user  101 Dec  1 12:34 /home/user/.ssh/id_ed25519.pub
-rw-r--r-- 1 user user   85 Dec  1 12:35 /home/user/.ssh/id_yubikey.pub
```

This confirms that your SSH keys have been generated and are ready for use.

For more detailed information on using SSH keys with your Proxmox setup, refer to the [Setup Guide](Setup-Guide).




---
---
---

# SSH Key Generation Guide

This guide will walk you through the process of generating SSH keys for secure access to your VMs. We'll also cover the use of a YubiKey for enhanced security.

## Standard SSH Key Generation

1. Open a terminal on your local machine.
2. Run the following command:

```bash
   ssh-keygen -o -a 100 -t ed25519 -C "HomeLab" -f ~/.ssh/id_ed25519
```

3. When prompted, you can enter a secure passphrase. However, for demonstration purposes and based on our security requirements, we’ll leave the passphrase empty. Simply press Enter to skip the passphrase.
4. Your SSH keys will be generated in the location (`~/.ssh/id_ed25519` and `~/.ssh/id_ed25519.pub`).

# W.I.P

## Using a YubiKey for SSH Authentication

For enhanced security, you can use a YubiKey to store your SSH keys:

1. Insert your YubiKey into your computer.
2. Install the required software:

```bash
   sudo apt install yubikey-manager
```

3. Generate a new key on your YubiKey:

```bash
   ykman openpgp keys set-touch aut on
   gpg --card-edit
```

4. Follow the prompts to generate a new key.
5. Export your public key:

```bash
   gpg --export-ssh-key your_key_id
```

Remember to keep your YubiKey and its PIN secure, as they will be required for SSH authentication.

## Next Steps

Once you have generated your SSH keys, you'll use them in the VM template creation and deployment processes. Make sure to add your public key to the authorized_keys file on your VMs for passwordless authentication.
