# 09 NFS (Network File System) - Mina anteckningar

## 1. NFS-server (på maskinen `nfs`) 
*   Installera: `sudo dnf install nfs-utils`
*   Skapa mapp att dela ut: `sudo mkdir -p /srv/nfs/share`
*   Konfigurera `/etc/exports`:
```text
/srv/nfs/share 192.168.1.0/24(rw,sync,no_subtree_check,no_root_squash)

