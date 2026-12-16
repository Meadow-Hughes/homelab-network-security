# Management hardening

This covers the changes I made to how the lab is administered and why I made those changes.
Throughout the process, I kept my laptop (`admin-laptop`) connected directly into a router LAN port so that I would have a way back in if I got locked out by any of the changes made.

## SSH: key-only access
I generated an ed25519 key pair on MonsterMash and deployed the public key to each host: Proxmox, Pi-hole, docker-host, the Suricata VM, and `lab-test`.
Once I had confirmed that key-based login worked on each host, I then disabled password authentication by setting `PasswordAuthentication no`in `sshd_config`. I did this one host at a time so I could check access before moving on to the next.

Two hosts needed extra steps and troubleshooting:
- **Pi-hole** had no `meadow` account at all, only `root`. The password I had been previously trying was incorrect for that account.
I accessed the container directly from Proxmox using `pct enter <id>` which meant I didn't need SSH access to fix it. I reset the root password for `Pi-hole` and added the public key manually to `/root/.authorized_keys`. Root login access over SSH was also already restricted to key-only authentication with `PermitRootLogin prohibit-password`. I couldn't use `ssh-copy-id` which requires an existing password-based login to install the key.

- **`lab-test`** This VM uses `meadow` instead of `root` for SSH access, which I had completely forgotten. After failing multiple times to login, I checked which account I had been using in my sessions. The `root@` login attempts were being rejected simply because that isn't the account I use to access the VM.


## Router: named admin account
I added a seperate named account called `meadow` with full permissions. I then confirmed it works and has full access, and then disabled the default `admin` account. This leaves me with the option to re-enable it later if need be.

## Router: service restrictions
Before making changes, I checked the existing services using `/ip service print`. I then made the following chnages:
- Disabled `telnet`, `ftp`, `api`, `api-ssl` and `www`.
- Restricted `ssh` and `winbox` to the Admin subnet (192.168.88.0/24). These are the only services that I need for my router administration, and they should only be accessible from the management network.

## Why this matters
Previously, several management services were accessible through the router, including unencrypted protocols such as Telnet and FTP. Even though I had already confirmed that the router wasn't exposed to the internet through WAN access, there were no equivalent restrictions in place to ensure no devices on the internal network could reach management services.

Most of the hosts still accepted password-based SSH logins from devices that could reach them. None of these weaknesses had been exploited, but it still posed an unnecessary security risk.

These changes give the lab a much more controlled management setup, with SSH key-based authentication on the hosts, a separate router admin account and fewer services now exposed to the rest of the network.
