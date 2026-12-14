# 09 NFS (Network File System) - Mina anteckningar

## 1. NFS-server (på maskinen `nfs`) 
*   Installera: `sudo dnf install nfs-utils`
*   Skapa mapp att dela ut: `sudo mkdir -p /srv/nfs/share`
*   Konfigurera `/etc/exports`:
```text
/srv/nfs/share 192.168.1.0/24(rw,sync,no_subtree_check,no_root_squash)

## 2. Host-Only-nätverk för NFS
*   VirtualBox: NIC 2 = Host-Only Adapter på båda maskinerna.
*   IP-konfiguration (statisk):
        *   nfs: `192.168.56.10/24` på `enp0s8`
        *   dab26: `192.168.56.20/20` på `enp0s8`
*   `/etc/expots` på nfs: `/srv/nfs/share 192.168.56.0/24(rw,sync,no_subtree_check,no_root_squash)`
*   Montering på dba26: `sudo mount -t nfs 192.168.56.10:/srv/nfs/share /mnt/share`
*   SSH fortsätter fungera via NAT (`127.0.0.1:2222`) parallellt med NFS över Host-Only.
 
