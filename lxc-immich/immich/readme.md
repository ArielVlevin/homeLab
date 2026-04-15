README — Immich on Proxmox LXC with ZFS

Overview

This setup runs Immich inside an LXC on Proxmox, while storing the photo library on a ZFS mirror mounted from the Proxmox host into the container.

Final architecture
	•	Proxmox host
	•	ZFS pool: tank
	•	Dataset for Immich uploads: /tank/immich
	•	LXC container
	•	CTID: 110
	•	Hostname: immich
	•	Debian 12
	•	Docker + Docker Compose
	•	Immich upload path inside the LXC
	•	/mnt/immich

⸻

Why this setup

Using LXC + bind mount from ZFS is a strong fit for a homelab because:
	•	Lower overhead than a VM
	•	Direct access to ZFS storage
	•	Easier storage management in Proxmox
	•	Better performance than NFS-to-VM for this use case

⸻

Storage layout

The ZFS pool was recreated as a mirror of two 4TB drives for photos and files.

Example pool creation

zpool create -o ashift=12 tank mirror /dev/sdb /dev/sdc

Dataset for Immich

zfs create tank/immich
zfs set compression=lz4 tank/immich
zfs set atime=off tank/immich

Verify

zfs list
zpool status


⸻

Create the LXC

Recommended container settings
	•	Debian 12 template
	•	Unprivileged container
	•	Nesting enabled
	•	Keyctl enabled
	•	4 CPU cores
	•	4–6 GB RAM
	•	Root disk on fast storage (for example local-lvm / NVMe-backed storage)

Example create command

pct create 110 local:vztmpl/debian-12-standard_12.7-1_amd64.tar.zst \
  --hostname immich \
  --ostype debian \
  --rootfs local-lvm:16 \
  --memory 4096 \
  --swap 1024 \
  --cores 4 \
  --net0 name=eth0,bridge=vmbr0,ip=dhcp \
  --unprivileged 1 \
  --features nesting=1,keyctl=1 \
  --password 'CHANGEME'


⸻

Mount the ZFS dataset into the LXC

On the Proxmox host:

pct set 110 -mp0 /tank/immich,mp=/mnt/immich


⸻

Permissions for unprivileged LXC

Because the container is unprivileged, the host path needs mapped ownership.

On the Proxmox host:

chown -R 100000:100000 /tank/immich
chmod 755 /tank
chmod 755 /tank/immich


⸻

Start the container

pct start 110
pct exec 110 -- bash

Inside the container, verify the mount:

df -h /mnt/immich
touch /mnt/immich/test-write
ls -l /mnt/immich

Expected result:
	•	The filesystem should be tank/immich
	•	Capacity should show around 3.6T usable
	•	Writing a test file should succeed

⸻

Network troubleshooting notes

During setup, the container initially had network issues.

Problems seen
	•	Temporary failure resolving 'deb.debian.org'
	•	eth0 was initially down / route was incomplete

Checks

ip a
ip r
cat /etc/resolv.conf

Things to verify
	•	eth0 is UP
	•	The container has an IP address
	•	There is a default route
	•	DNS servers exist in /etc/resolv.conf

Quick DNS test

ping -c 3 1.1.1.1
ping -c 3 deb.debian.org

If DNS needs to be forced temporarily:

printf 'nameserver 1.1.1.1\nnameserver 8.8.8.8\n' > /etc/resolv.conf

If needed from Proxmox host:

pct set 110 --nameserver 1.1.1.1


⸻

Install Docker inside the LXC

Inside the LXC:

apt update
apt install -y ca-certificates curl gnupg wget nano
install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/debian/gpg | gpg --dearmor -o /etc/apt/keyrings/docker.gpg
chmod a+r /etc/apt/keyrings/docker.gpg
. /etc/os-release
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/debian $VERSION_CODENAME stable" > /etc/apt/sources.list.d/docker.list
apt update
apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

Verify:

docker --version
docker compose version


⸻

Download Immich files

Inside the LXC:

mkdir -p /opt/immich
cd /opt/immich
wget -O docker-compose.yml https://github.com/immich-app/immich/releases/latest/download/docker-compose.yml
wget -O .env https://github.com/immich-app/immich/releases/latest/download/example.env
mkdir -p /var/lib/immich-postgres


⸻

Configure Immich

Edit the environment file:

nano /opt/immich/.env

Set at least:

UPLOAD_LOCATION=/mnt/immich
DB_DATA_LOCATION=/var/lib/immich-postgres
TZ=Asia/Jerusalem

Important note

Do not use:

UPLOAD_LOCATION=/tank/immich

inside the LXC, because /tank/immich exists on the Proxmox host, not inside the container.

Inside the LXC, the correct mounted path is:

/mnt/immich


⸻

Start Immich

Inside /opt/immich:

docker compose up -d
docker compose ps

Expected services:
	•	immich_server
	•	immich_machine_learning
	•	immich_postgres
	•	immich_redis

⸻

Verify the stack

Container status

docker compose ps

Check Immich upload mount inside the container

docker inspect immich_server | grep -A 20 Mounts
docker exec -it immich_server df -h /usr/src/app/upload

Expected result:
	•	/usr/src/app/upload should point to the mounted storage
	•	Available space should reflect the ZFS mirror capacity, not the small root disk

⸻

Access Immich

By default, Immich listens on port 2283.

Open in a browser:

http://<LXC-IP>:2283

Example:

http://10.25.10.50:2283

Important

Use HTTP, not HTTPS, unless you put it behind a reverse proxy.

⸻

If Immich is running but not reachable

Check locally inside the LXC

wget -qO- http://127.0.0.1:2283
ss -tulpn | grep 2283
docker logs immich_server --tail 50
``