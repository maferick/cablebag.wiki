# Containers

The containers on a server with Docker, in a tab of their own: a bit like Portainer, but inside Cablebag and over
the SSH login you already have. New in 0.19.0.

## Opening it

- Right-click an SSH session in the tree and choose **Containers**. Servers where Cablebag found Docker before say
  "Docker" next to it.
- Or right-click an open SSH tab: **Containers on this server**.
- In the search box (**Ctrl+K**), servers that have Docker show as **Containers on ...**.

The tab makes its own SSH connection with the session's login, jump hosts and network, and asks Docker there with
the `docker` command. No Docker port is opened on the server. While the tab is on screen it looks again every 10
seconds; **Refresh** looks straight away.

## What it shows

Containers are grouped by **compose project**, with the containers that are not part of one at the end. A project
shows how many of its containers run and its compose file. Each container shows:

- a dot and in words: running (and for how long), stopped, restarting, paused; healthy or unhealthy when the
  container has a health check; how often it restarted;
- its image;
- its published ports as `server:container` (`/udp` for UDP). Click one to open it in a web tab: https for ports
  443, 8443 and 9443, http for the rest;
- buttons for **Logs**, **Shell inside**, **Restart** (or **Start**), and **...** for the rest.

The box at the top finds a container, image or project by a few letters.

## Compose files

Docker remembers for every container started with Docker Compose which project it belongs to, in which folder and
with which compose files. Cablebag shows that file next to the project, so you no longer need to remember where it
was.

- **A file on the server** opens in Cablebag's editor (see [[Remote files and editing|Remote-files-and-editing]]):
  before anything is written you see the changes, and the server keeps a `.bak`. Then use the project's **...**
  menu:
  - **Apply the compose file** runs `docker compose up -d` in the project's folder, after your yes;
  - **Pull new images** downloads newer images (apply the compose file afterwards to use them);
  - **Restart all**, **Stop all** (after your yes) and **Start all**.
  
  What Docker Compose answered is shown afterwards.
- **A stack made in Portainer** is marked **Portainer**. Portainer keeps its compose files inside its own data
  (`/data/compose/<number>/...` inside the Portainer container). Cablebag shows the file read-only, with where it
  is on the server (usually under `/var/lib/docker/volumes/portainer_data`, only root can change it there), and a
  button to open Portainer. Change and redeploy such a stack in Portainer, so Portainer knows about the change.

## Logs and a shell

- **Logs** opens a terminal tab with `docker logs -f` for the container: the last 300 lines, then whatever comes.
  Ctrl+C ends it and the tab closes.
- **Shell inside** opens a terminal tab inside the running container, with bash when the container has it, sh
  otherwise. `exit` closes the tab.

Both are ordinary SSH tabs on the same server, so copy, find and the assistant work as in any terminal.

## Who may use Docker

Cablebag uses Docker as the login of the session. When that login may not use Docker but may use `sudo` without
a password, Cablebag goes through sudo, and the tab says so. When neither works, the tab says so too: add the user
to the docker group (`sudo usermod -aG docker <user>`, then log in again) or log in as root. Being in the docker
group is as good as being root on that server.
