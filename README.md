# A-CyberSec-Platform-for-Students
A personal recreation of a platform one of my a university assistants made for my class. A platform from which we could practice CTFs.
Both of us hosted it using **proxmox** except it whereas his used the prxxmox' firewall and netbird mine uses a VM running **pfsense** (opensense works too), for bigger 
control and customizebility so onto the lab:

# Proxmox CTF Lab
Students connect over **OpenVPN** file, then ssh into their **own jump box**, and attack **vulnerable targets** from there. They cannot reach the Proxmox host, the home/office LAN, or each other's machines.
This repository documents how to rebuild the lab from a freshly installed Proxmox host, using 4 students and 2 targets as the example.

## Contents

- [Architecture](#architecture)
- [Addressing plan](#addressing-plan)
- [Requirements](#requirements)
- [Placeholders used in this guide](#placeholders-used-in-this-guide)
- [Setup](#setup)
  - [1. Prepare the Proxmox host](#1-prepare-the-proxmox-host)
  - [2. Create the isolated bridges](#2-create-the-isolated-bridges)
  - [3. Install pfSense](#3-install-pfsense)
  - [4. Configure pfSense](#4-configure-pfsense)
  - [5. Firewall rules](#5-firewall-rules)
  - [6. OpenVPN](#6-openvpn)
  - [7. Jump boxes](#7-jump-boxes)
  - [8. Proxmox firewall](#8-proxmox-firewall)
  - [9. Target machines](#9-target-machines)
- [Testing](#testing)
- [Operating the lab](#operating-the-lab)
- [Troubleshooting](#troubleshooting)
- [Security notes](#security-notes)

## Architecture

```mermaid
flowchart LR
    S["Student (OpenVPN client)<br/>192.168.230.1N"] -->|"UDP 1194"| PF["pfSense VM<br/>WAN / JUMP / CTF"]
    PF -->|"TCP 22 only, one host per student"| J["Jump boxes jump1-4<br/>vmbr10 - 192.168.210.0/24"]
    J -->|"allowed"| T["Targets vuln1, vuln2<br/>vmbr20 - 192.168.220.0/24"]
    T -.->|"replies and reverse shells only"| J
```

All traffic between the networks is routed by the pfSense VM. There is no physical NIC on `vmbr10` or `vmbr20`, so nothing can leave the host except through pfSense.

### Firewall summary

| Interface | Rule |
|---|---|
| WAN | Pass UDP 1194 (OpenVPN). Pass TCP 443 from the admin PC only. |
| OpenVPN | Pass TCP 22 from `192.168.230.1N` to `192.168.210.1N`, for each student N. Everything else denied. |
| JUMP | 1. Block to *This Firewall*. 2. Pass to CTF subnet. 3. Block to RFC1918. 4. Pass to any (internet, optional). |
| CTF | Pass to JUMP subnet only. Everything else denied. |

**Sidenote:** Considering this is a platform for students and that you have access to monitor all of them you don't need the rule for each VPN → JUMP, and
could just avoid by just enforcing the rule that each student may only access their JUMP.

## Addressing plan

| Network | Subnet | pfSense address | Proxmox bridge |
|---|---|---|---|
| WAN | your existing LAN | DHCP (reserve it) | `vmbr0` |
| JUMP | `192.168.210.0/24` | `192.168.210.1` | `vmbr10` |
| CTF | `192.168.220.0/24` | `192.168.220.1` | `vmbr20` |
| VPN tunnel | `192.168.230.0/24` | n/a | n/a |

| Machine | VM ID | Address |
|---|---|---|
| pfSense | 100 | WAN: from your LAN |
| jump-template | 200 | `192.168.210.10` (build only) |
| jump1 to jump4 | 201 to 204 | `192.168.210.11` to `.14` |
| student1 to student4 (VPN) | n/a | `192.168.230.11` to `.14` |
| vuln1 (Metasploitable 2) | 301 | `192.168.220.21` |
| vuln2 (DVWA) | 302 | `192.168.220.22` |

**Rule:** student *N* always gets VPN address `192.168.230.1N`, jump box `192.168.210.1N`, in VM `20N`.
**Sidenote:** the WAN side of pfsense points to your home LAN network, so just don't get confused when WAN is mentioned in this context its still just your home LAN.

## Setup

### 1. Prepare the Proxmox host (Skip if you already have a hardened proxmox host)

1. Log in at `https://<PROXMOX_IP>:8006` (user `root`, realm *Linux PAM*). Ignore the subscription pop-up.
2. **Repositories:** Node → Updates → Repositories. Disable every `enterprise.proxmox.com` entry, then Add → **No-Subscription**.
3. **Update:**
   ```bash
   apt update && apt full-upgrade -y
   reboot
   ```
4. **Sanity checks:**
   ```bash
   pveversion
   pvesm status
   ip -br addr
   timedatectl
   ```
5. **Secure the host:** Datacenter → Permissions → Users → Add an `admin` user (realm *Proxmox VE authentication server*), grant it the `Administrator` role on path `/` (enable TOTP two-factor if you wish).
   Use the admin account from now on.
6. **ISOs:** Node → `local` → ISO Images.
   - Debian netinst (current stable).
   - pfSense CE.

### 2. Create the isolated bridges

GUI: Node → System → Network → Create → Linux Bridge. Name `vmbr10`, leave IP, gateway and **bridge ports empty**, tick *Autostart*. Repeat for `vmbr20`, then **Apply Configuration**.
(Or through /etc/network/intefaces on pve console)
```
auto vmbr10
iface vmbr10 inet manual
    bridge-ports none
    bridge-stp off
    bridge-fd 0

auto vmbr20
iface vmbr20 inet manual
    bridge-ports none
    bridge-stp off
    bridge-fd 0
```

*Don't put an IP address on these bridges.*

### 3. Install pfSense

**Create the VM (ID 100):**

| Setting | Value |
|---|---|
| General | name `pfsense`, *Start at boot* |
| OS | pfSense ISO, type *Other* |
| Disk | SCSI, 16 GiB, *Discard* |
| CPU | 2 cores, type `host` |
| Memory | 2048 MiB |
| Network `net0` | `vmbr0`, VirtIO, **Firewall unticked** |

>Firewall unticked referse to proxmox' firewall we untick it because we want to use pfsenses firewall instead

Before starting, add two more NICs (VirtIO, Firewall unticked): `net1` on `vmbr10` and `net2` on `vmbr20`. The order matters: they become `vtnet0` (WAN (your home LAN)), `vtnet1` (JUMP) and `vtnet2` (CTF).
**Install:** accept the copyright, choose *Install*, default keymap, *Auto (UFS)* or *Auto (ZFS)*, no manual configuration, reboot. Then set the CD/DVD drive to *Do not use any media*.

**Console setup:**

1. VLANs now? **n**
2. WAN = `vtnet0`, LAN = `vtnet1`, Optional 1 = `vtnet2`. Confirm.
3. Menu option **2** → LAN: DHCP **n**, address `192.168.210.1`, bits `24`, no upstream gateway, no IPv6, DHCP server **n**, revert to HTTP **n**.
4. Note the **WAN IP** and reserve it in your router.

### 4. Configure pfSense

**Reach the GUI.** The WAN blocks it by default. At the pfSense console choose option **8** (Shell) and run `pfctl -d` to switch the packet filter off temporarily, then browse to `https://<PFSENSE_WAN_IP>` (default login `admin` / `pfsense`).

**Setup wizard:** hostname `pfsense`, DNS `1.1.1.1` and `9.9.9.9`, correct timezone, and on the WAN page **untick** *Block RFC1918 Private Networks* and *Block bogon networks*. Set a strong admin password (I didn't :P).

**Permanent admin rule.** Firewall → Rules → WAN → Add:

| Field | Value |
|---|---|
| Action / Protocol | Pass / TCP |
| Source | your `<ADMIN_PC_IP>/32` |
| Source port | **any** (a common mistake is putting 443 here) |
| Destination | WAN address, port 443 |

Apply, then run `pfctl -e` in the console shell and check the GUI still loads. If it doesn't, also check Interfaces → WAN: *Block private networks* and *Block bogon networks* must both be unticked.
(This is so that the web GUI may only be accessed by your admin computer on your home network)

**Interfaces:**
- Interfaces → LAN: description `JUMP`.
- Interfaces → Assignments → OPT1: enable, description `CTF`, static IPv4 `192.168.220.1/24`.

**System → Advanced → Networking:** tick *Disable hardware checksum offload*, *Disable hardware TCP segmentation offload* and *Disable hardware large receive offload*. This avoids odd VirtIO problems.

**System → Advanced → Admin Access:** tick *Disable webConfigurator anti-lockout rule* (otherwise anything on JUMP can reach the GUI). Do this only after the WAN admin rule works. Leave SSH disabled.

**Packages** (System → Package Manager): install `openvpn-client-export`.

**NAT:** Firewall → NAT → Outbound must be *Automatic*.

**DHCP:** Services → DHCP Server → CTF: enable, range `192.168.220.100` to `.200`. Leave DHCP **off** on JUMP.

Reboot pfSense.

### 5. Firewall rules

Rules are evaluated per interface on traffic *entering* it, first match wins, default deny. Replies pass through state tracking.

**Alias:** Firewall → Aliases → IP: `RFC1918` = `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`.

**JUMP tab:** delete the two default allow rules, then add (IPv4, any protocol, source *JUMP subnets*), in this order:

| # | Action | Destination | Purpose |
|---|---|---|---|
| 1 | Block | This Firewall (self) | students can't touch pfSense |
| 2 | Pass | CTF subnets | jump boxes attack targets |
| 3 | Block | alias `RFC1918` | blocks LAN, Proxmox host, VPN clients |
| 4 | Pass | Any | internet (optional, delete for none) |

Enable logging on rules 1 and 3. Rule 2 must come before rule 3.

**CTF tab:** one rule: Pass, source *CTF subnets*, destination *JUMP subnets* (allows reverse shells back to the jump box).

### 6. OpenVPN

**Wizard:** VPN → OpenVPN → Wizards → *Local User Access*.

| Step | Setting |
|---|---|
| Certificate Authority | name `CTF-CA`, 2048-bit, lifetime **1095** days |
| Server certificate | name `CTF-Server`, 2048-bit, lifetime **825** days (must be shorter than the CA) |
| Server | interface WAN, **UDP on IPv4 only**, port 1194, TLS authentication on, DH 2048 |
| Encryption | AES-256-GCM, AES-128-GCM, CHACHA20-POLY1305; fallback AES-256-GCM; digest SHA256 |
| Tunnel network | `192.168.230.0/24` |
| Redirect gateway | **off** |
| Local network | `192.168.210.0/24` |
| Inter-client communication, duplicate connections | **off** |
| Firewall rules | tick *Firewall Rule* (WAN UDP 1194), **untick** *OpenVPN rule* (allow-all) |

Optionally tick *Strict User-CN Matching* in the server's settings.

**Users.** System → User Manager → Users → Add, for `student1` to `student4`: set a password, no group membership, tick *Click to create a user certificate*, name it the same as the user, CA `CTF-CA`, 2048-bit, lifetime 825.

**Fixed IPs.** VPN → OpenVPN → Client Specific Overrides → Add, one per student. *Common Name* must exactly match the certificate name. In *Advanced*:

```
ifconfig-push 192.168.230.1N 255.255.255.0;
```

**OpenVPN rules.** Firewall → Rules → OpenVPN, four rules, each: Pass, TCP, source single host `192.168.230.1N`, destination single host `192.168.210.1N`, destination port 22.

**Export configs.** VPN → OpenVPN → Client Export. Host name resolution *Other*, host name `<PUBLIC_HOST>` (or pfSense's WAN IP if students are on the same LAN). Download *Inline Configurations → Most Clients* for each student. Each file contains a private key: send it only to that student.

If students connect from the internet, forward **UDP 1194** on your router to `<PFSENSE_WAN_IP>`.
>Only works if your ISP provides you with a public IP
>mine doesn't :( 

### 7. Jump boxes

**Create the template VM (ID 200, `jump-template`):** Debian netinst ISO, 1 to 2 cores, 1 to 2 GiB RAM, 10 to 20 GiB disk, NIC on `vmbr10`, VirtIO, **Firewall unticked**, QEMU guest agent on.
(You may provide them more computing power but I have limited hardware)

In the installer: set the network to **manual** (`192.168.210.10/24`, gateway `192.168.210.1`, DNS `1.1.1.1`), choose no desktop environment, and select only **SSH server** and **standard system utilities**.

**Install tools** (as root, or with `sudo`; if `sudo` is missing, run `apt install sudo` as root and add your user to the `sudo` group):

```bash
apt update && apt full-upgrade -y
apt install -y qemu-guest-agent nmap netcat-openbsd socat hydra john \
    sqlmap curl wget git tmux tcpdump net-tools dnsutils python3-pip pipx
apt install -y gobuster ffuf nikto || echo 'install the missing ones from GitHub releases'
git clone --depth 1 https://github.com/danielmiessler/SecLists /opt/SecLists
```

Check internet access with `curl -I https://example.com` (if you allowed them access).
Note that `ping 192.168.210.1` needs to fail **by design**.

**Prepare for cloning** (clones must not share a machine ID or SSH host keys):

```bash
# unique machine-id per clone (regenerated at boot)
truncate -s 0 /etc/machine-id
ls -l /var/lib/dbus/machine-id     # should be a symlink to /etc/machine-id

# regenerate SSH host keys on the first boot of each clone
rm -f /etc/ssh/ssh_host_*
tee /etc/systemd/system/regen-ssh-hostkeys.service >/dev/null <<'EOF'
[Unit]
Description=Regenerate SSH host keys if missing
Before=ssh.service ssh.socket
ConditionPathExistsGlob=!/etc/ssh/ssh_host_*_key

[Service]
Type=oneshot
ExecStart=/usr/bin/ssh-keygen -A

[Install]
WantedBy=multi-user.target
EOF
systemctl enable regen-ssh-hostkeys.service

apt clean
cat /dev/null > ~/.bash_history; history -c
shutdown -h now
```

Run all of the above **inside the template VM**. Then, in Proxmox, right-click VM 200 → **Convert to template**.

**Clone it four times:** *Full Clone*, IDs `201` to `204`, names `jump1` to `jump4`. For each clone tick **Firewall** on its network device (Hardware → Network Device → Edit).

**Configure each clone, one at a time** (they all start with the template's address). On `jumpN`:

```bash
hostnamectl set-hostname jump1
nano /etc/hosts
nano /etc/network/interfaces
systemctl restart networking
```

`/etc/hosts`:
```
127.0.0.1       localhost
192.168.210.11  jump1.localdomain jump1
```

`/etc/network/interfaces` (confirm the interface name with `ip a`):
```
source /etc/network/interfaces.d/*

auto lo
iface lo inet loopback

allow-hotplug ens18
iface ens18 inet static
    address 192.168.210.11/24
    gateway 192.168.210.1
```

`/etc/resolv.conf`:
```
nameserver 1.1.1.1
nameserver 9.9.9.9
```

| | jump1 | jump2 | jump3 | jump4 |
|---|---|---|---|---|
| hostname | `jump1` | `jump2` | `jump3` | `jump4` |
| `address` | `192.168.210.11/24` | `192.168.210.12/24` | `192.168.210.13/24` | `192.168.210.14/24` |
| student user | `student1` | `student2` | `student3` | `student4` |

**Student accounts.** Each student generates a key (`ssh-keygen -t ed25519`) and sends you the **public** key. On their jump box:

```bash
adduser --disabled-password --gecos '' student1
mkdir -p /home/student1/.ssh
echo 'PASTE student1 PUBLIC KEY HERE' > /home/student1/.ssh/authorized_keys
chown -R student1:student1 /home/student1/.ssh
chmod 700 /home/student1/.ssh
chmod 600 /home/student1/.ssh/authorized_keys

# optional: let them install tools (isolation is enforced outside the VM)
echo 'student1 ALL=(ALL) NOPASSWD:ALL' > /etc/sudoers.d/student1
chmod 440 /etc/sudoers.d/student1

# key-only SSH
cat > /etc/ssh/sshd_config.d/10-ctf.conf <<'EOF'
PasswordAuthentication no
PermitRootLogin no
EOF
systemctl restart ssh
```

When a box is configured, take a snapshot named `ready`.

### 8. Proxmox firewall

Now i said we were just using pfSense, I lied. Beacuse pfSense cannot see traffic between VMs on the same bridge, and students with root could change their IP or MAC.
The Proxmox firewall filters at each VM's virtual NIC, outside the guest, so it fixes both.

1. **Protect your access first.** Datacenter → Firewall → Add: direction `in`, `ACCEPT`, `tcp`, source `<ADMIN_PC_IP>`, destination ports `8006` and `22` (two rules). If you also administer through Tailscale (which i do), add the same
   pair with your remotes tailnet IP as the source.
3. **Enable it:** Datacenter → Firewall → Options → Firewall: **Yes**.
4. **Write the per-VM rules** on the Proxmox shell:

```bash
for i in 1 2 3 4; do
  vmid=$((200+i))
  cat > /etc/pve/firewall/${vmid}.fw <<EOF
[OPTIONS]
enable: 1
policy_in: DROP
policy_out: ACCEPT
ipfilter: 1
macfilter: 1

[IPSET ipfilter-net0]
192.168.210.1${i}

[RULES]
IN ACCEPT -source 192.168.230.1${i} -p tcp -dport 22
IN ACCEPT -source 192.168.220.0/24
IN ACCEPT -source 192.168.210.1
OUT ACCEPT -dest 192.168.210.1
OUT DROP -dest 192.168.210.0/24
EOF
done
```

| Part | Effect |
|---|---|
| `ipfilter` + IP set, `macfilter` | each VM is pinned to its own IP and MAC (no IP or ARP spoofing) |
| first `IN` rule | SSH accepted only from that student's VPN address |
| second `IN` rule | targets may connect back (reverse shells) |
| `OUT` rules | the box can reach its gateway but not the other jump boxes |

Verify with `pve-firewall status`.

### 9. Target machines

Targets live only on `vmbr20`, with **Firewall unticked** on their NICs.

**vuln1: Metasploitable 2.** Download it, copy the `.vmdk` to the host (`scp Metasploitable.vmdk root@<PROXMOX_IP>:/root/`), then on the pve console:

```bash
qm create 301 --name vuln1 --memory 1024 --cores 1 --ostype l26 \
    --net0 e1000,bridge=vmbr20
qm importdisk 301 /root/Metasploitable.vmdk local-lvm
qm set 301 --ide0 local-lvm:vm-301-disk-0 --boot order=ide0
```

(`--ostype l26` is a lowercase L, not a one. `e1000` and IDE are used because the old kernel does not cope with VirtIO.) Default login: `msfadmin` / `msfadmin`. It gets an address from the CTF DHCP pool.

**vuln2: DVWA.** Choose one option.

*Option A: OCI container (Proxmox 9.1+, lightweight).*

```bash
pvesh create /nodes/<NODE_NAME>/storage/local/oci-registry-pull \
    --reference docker.io/vulnerables/web-dvwa:latest
pveam list local          # note the exact template file name

pct create 302 local:vztmpl/<TEMPLATE_FILE>.tar \
    --hostname vuln2 --memory 1024 --cores 1 \
    --rootfs local-lvm:4 \
    --net0 name=eth0,bridge=vmbr20,ip=dhcp \
    --unprivileged 1
```

An application container has no DHCP client of its own. If it gets no address, set a static one from the Proxmox side and **keep `host-managed=1`**:

```bash
pct config 302 | grep net0       # copy the hwaddr
pct set 302 --net0 name=eth0,bridge=vmbr20,hwaddr=<MAC>,host-managed=1,ip=192.168.220.22/24,gw=192.168.220.1,type=veth
pct stop 302; pct start 302
lxc-info -n 302 -iH               # shows its IP
```

Keep it unprivileged, with no nesting and no bind mounts. A container shares the host's kernel, so if students will get a shell on a target, prefer a VM (Option B). This image is old and untested as an unprivileged container; if MySQL fails to start, use Option B.

*Option B: Debian VM with Docker.* Create VM 302 (1 core, 2 GiB, 16 GiB disk) with its NIC temporarily on `vmbr10` and address `192.168.210.30/24`. Then:

```bash
apt install -y docker.io qemu-guest-agent
systemctl enable --now docker
docker run -d --restart unless-stopped --name dvwa -p 80:80 vulnerables/web-dvwa
```

Edit `/etc/network/interfaces` to the final static address (`192.168.220.22/24`, gateway `192.168.220.1`), shut down, move the NIC to `vmbr20`, and start it.

DVWA login: `admin` / `password`. On first visit open `/setup.php` and click *Create / Reset Database*.

**Fixed addresses (optional).** For DHCP targets, add a static mapping in pfSense (Services → DHCP Server → CTF → Static Mappings, matching the MAC) so addresses survive reboots and rebuilds. Keep reserved addresses outside the DHCP pool.

**Snapshot the targets clean:** `qm snapshot 301 clean` (and `pct snapshot 302 clean` for a container).

## Operating the lab

**Reset a student's box:** `qm stop 201; qm rollback 201 ready; qm start 201`.
**Reset a target:** `qm stop 301; qm rollback 301 clean; qm start 301`.

**Backups.** Snapshot pfSense before rule changes and export its config (Diagnostics → Backup & Restore). Schedule real backups under Datacenter → Backup, ideally to an external disk or NAS.

**Certificate renewal.** Put the server certificate's expiry date in your calendar. When it expires, *every* student is locked out. Renew it under System → Certificate Manager. pfSense can warn you ahead of time under System → Advanced → Notifications.

### Adding a student

1. Create the user and certificate, and a client override with the next address (`192.168.230.15`).
2. Add an OpenVPN rule `192.168.230.15` to `192.168.210.15`, TCP 22. Raise *Concurrent Connections* if needed.
3. Clone the template as VM `205`, configure it with `192.168.210.15`, create the student account, snapshot `ready`.
4. Create `/etc/pve/firewall/205.fw` as in step 8 (write the address out in full for numbers above 9).
5. Export the new `.ovpn` file.

### End of course

Delete the users, create a CRL listing their certificates (System → Certificate Manager → Revocation), and select it in the OpenVPN server settings.

## Security notes

- **The targets are vulnerable on purpose.** They must only ever be attached to `vmbr20`, and the CTF network must never be bridged to a real network.
- **Containers share the host kernel.** A VM is a stronger boundary than an LXC container. Use VMs for anything students get a shell on.
- **Students have root on their jump boxes** by design. The isolation is enforced by pfSense and the Proxmox firewall, outside the guests.
- **Don't advertise the lab subnets** (`192.168.210.0/24`, `192.168.220.0/24`) through Tailscale or any other overlay, and don't install one on a jump box or target. That would bypass pfSense.
- Tell students the rules: attack only the listed targets, and only from the jump box.

