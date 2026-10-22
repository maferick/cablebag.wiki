# Vault and passwords

This page explains the two places a login can live, Vaultwarden or this PC, how each is protected, and the SSH key generator and backup that go with them.

## Vaultwarden, unlocked with Windows Hello

Settings, **Vault (Vaultwarden)**: fill in the **Server** (your Vaultwarden, or another Bitwarden-compatible server) and the **Email address of the account**, then **Save** and **Unlock**. Two-step login with an authenticator or email code is supported. The opened vault stays in memory only.

**When Cablebag starts** chooses how the vault opens:

- **Windows Hello (PIN, fingerprint or face)**: this PC keeps the key, readable only by your Windows account; Windows Hello confirms it is you once per start. Not offered when Windows Hello is not set up on this PC.
- **Without asking**: the key is kept and used without a prompt, so anyone using your Windows account can open the vault.
- **The master password every time**: safest; nothing about the vault stays on this PC.

The page shows whether the vault is open, how many logins it holds and when it last synced, with **Sync now** and **Lock**. The search box also has Unlock the vault, Lock the vault and Sync the vault.

A vault item can be linked wherever a login is needed, with the **Login from the vault** picker: in a session, in a folder's settings, as a Proxmox API token (user name = token ID, password = secret), as an AI host's key, as a WireGuard private key, and as the access token for Sync. The picker searches by name, user or address and suggests items that match the host.

## Passwords kept on this PC

A password you type when connecting can be remembered. Settings, **Saved passwords** lists them, with the protocol, user and host, a **Show** button and **Forget**. They are encrypted so that only your Windows account on this PC can read them. They never go into [[Sync|Sync]], and the [[Assistant|Assistant]] never sees them.

Passwords are not decoded out of other programs' files on import; Cablebag finds them in the vault or asks once.

## Key passphrases

The passphrase of an encrypted private key is asked when it is first used and can be kept; it then appears under Settings, Saved passwords as **Key passphrase**, with the same protection.

## Trusted servers

Settings, **Trusted servers** lists the SSH servers whose identity you confirmed, with the key type, fingerprint and date. **Forget** one to be asked again on the next connection.

## SSH key generator

Tools, **SSH key generator** creates a key pair and puts it on a server in one go:

1. **Create a key**: Ed25519 (recommended), ECDSA 256 or 384, or RSA 3072 or 4096 for older servers, with a comment. Or **Open existing key** to load one you already have.
2. **Save it**, with an optional passphrase, as a private key file plus its `.pub`. Use the private key file in your session settings.
3. **Put it on a server**: choose a saved SSH session and click **Add to the server**. Cablebag logs in once the usual way and adds the public key to `~/.ssh/authorized_keys`, without duplicates.

**Copy public key** copies it for a server you manage another way.

## Backup and restore

Settings, **About Cablebag**, under Your data:

- **Data folder**, with **Open**: where sessions, settings, saved passwords (encrypted) and what the assistant remembers are kept, in one folder on this PC.
- **Back up...** writes everything to one file. Saved passwords in it only open on this PC, with your Windows account.
- **Restore...** takes a backup; it replaces the current data when Cablebag starts again, and the current data is kept in the data folder.
