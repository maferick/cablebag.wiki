# Troubleshooting and FAQ

The problems people run into most, what to check, and how to report a bug or a security issue.

## Remote Desktop tabs do not open

Remote Desktop needs the [.NET 8 Desktop Runtime](https://dotnet.microsoft.com/download/dotnet/8.0) (x64). Settings, About Cablebag shows **Remote Desktop needs .NET 8** with a Download button when it is missing. Install it and open the tab again.

## "Confirm the server's identity" or "The server's identity has changed"

On the first connection to an SSH server, Cablebag shows the server's SHA-256 and MD5 fingerprints and asks you to confirm them. Compare them with what the server's administrator gave you.

"The server's identity has changed" means the key differs from the one you confirmed earlier. That happens after a reinstall or a new host key, and also when something sits between you and the server. Check with whoever manages the server before you accept it. Settings, **Trusted servers** lists the confirmed servers; **Forget** one to be asked again.

## A WireGuard network does not answer

Open Tools, Tunnels and click **Test** on the network. "The server answered." means the tunnel works; otherwise check, in this order:

1. **Server (endpoint)**: the right host name or address and the UDP port, reachable from this PC.
2. **Public key of the server** and **Private key of this side**: they must be the pair the server expects. A "no private key" tag means Cablebag has no key for the network: open it with Edit and fill one in, or link the Vaultwarden item.
3. **The peer on the server**: when you made a key pair of Cablebag's own, its public key must be added on the server as a peer, with the address you filled in under Address of this side in the tunnel.
4. **The WireGuard app**: with the same `.conf` in both, the server talks to one of them only. Cablebag warns on the Tunnels page when it sees the app has the same tunnel switched on. Switch it off there, or give Cablebag a peer of its own.
5. **Names**: a host name that only resolves inside the customer's network needs **DNS servers in the tunnel** in the network's settings, or use the IP address.

Sessions through a WireGuard network get no reachability dot in the tree; that is expected. See [[WireGuard per session|WireGuard-per-session]].

## Proxmox says the token is refused, or an action is not allowed

"Proxmox refused the API token" means the token ID (`user@realm!name`) or the secret is wrong. For actions that fail with a missing privilege, give the token the roles from the table in [[Proxmox|Proxmox]]: PVEAuditor to see the machines, PVEVMUser or VM.PowerMgmt to start and stop, VM.Snapshot and VM.Snapshot.Rollback for snapshots, VM.GuestAgent.Unrestricted for the assistant inside a VM. With "Privilege Separation" on, the roles go on the token itself.

## The assistant does nothing

It needs an AI host: Settings, Assistant, **Add an AI host**, then **Save and test**. If the test fails, check the address of the API (usually ending in `/v1`) and the key. Settings, Assistant, **What was sent** shows every request and error.

## Updates

Updates come only from the GitHub releases page and are installed only when they carry the Cablebag signature. If **Update to ...** does not appear, Settings, About Cablebag, **Check now** says what it found. A copy you built from source is unsigned and does not accept updates; that is intended.

## Where is my data?

Everything is in one folder on this PC: `%APPDATA%\Cablebag`. Settings, About Cablebag shows the **Data folder** with an **Open** button. Sessions, settings, saved passwords (encrypted under your Windows account) and the assistant's memory are in `cablebag.db` there. **Back up...** and **Restore...** are on the same page; see [[Vault and passwords|Vault-and-passwords]].

Terminal logs, when switched on under Settings, Logging, go to the folder you chose (Documents\Cablebag logs by default).

## FAQ

**Is it free?** Yes, for private and work use, on as many PCs as you like. It is not open source: you may install and use it, but not share copies, change it or build on its code. See the [licence](https://github.com/maferick/cablebag/blob/main/LICENSE).

**Does it need admin rights?** No. The installer, the app and WireGuard inside it all run under your own Windows account.

**Does it change my network settings?** No. WireGuard runs inside Cablebag only for the sessions that choose a network. No adapter is created and no route is added.

**Does it work on Linux or macOS?** No, Windows 10 and 11 only. Version 0.15.1 made the non-Windows parts build and test on Linux, but there is no Linux release.

**Where are my passwords kept?** In Vaultwarden, unlocked with Windows Hello, or on this PC, encrypted under your Windows account. They never go into Sync and are hidden from the assistant.

**Where does the assistant send my data?** Only to the AI host you configured yourself, after secrets are removed. Without a host it does nothing.

**Can I use my existing WireGuard config?** Yes, import the `.conf`. Use it in Cablebag or in the WireGuard app, not both at once; or make a key pair of Cablebag's own and add it to the server as a second peer.

## Reporting a bug

Open an issue with the **Bug report** form on the [issues page](https://github.com/maferick/cablebag/issues). Settings, About Cablebag has **Copy details**, which puts the Cablebag version, Windows version, WebView2 and .NET versions on the clipboard; paste them into the report. Say what kind of session it concerns, what happened, what you expected and how to make it happen again.

Do not paste passwords, private keys, tokens, or host names and addresses you want to keep private; use placeholders such as `server1` or `10.0.0.x`.

For a question or an idea, use [Discussions](https://github.com/maferick/cablebag/discussions) rather than an issue.

## Reporting a security issue

Cablebag holds the keys to other people's servers, so a security problem matters more than most bugs. Do not open a public issue for it. Use the repository's [Security tab](https://github.com/maferick/cablebag/security) and choose **Report a vulnerability**; only you and the maintainer can read it. See [SECURITY.md](https://github.com/maferick/cablebag/blob/main/SECURITY.md) for what to include. Only the latest release is supported; fixes ship as a new release.
