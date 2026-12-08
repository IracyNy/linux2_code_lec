## 5. DNS och Traceroute
*   `nslookup <domän>` - Slår upp IP-adressen för en domän (t.ex. google.com).
*   `traceroute <domän>` - Visar vägen (alla routrar) till målet.
    *   `* * *` betyder att en router blockerar ICMP-paket (vanligt av säkerhetsskäl).

## 6. Pakethantering (dnf)
*   `sudo dnf install <paket>` - Installerar ett program (kräver sudo).
    *   Exempel: `sudo dnf install traceroute`
*   `dnf` är pakethanteraren i Oracle Linux/Fedora.

# Networking

## 1. IP-adresser och interface
*   `ip a` - Visar alla nätverkskort och IP-adresser.
    *   `lo` = loopback (127.0.0.1)
    *   `enp0s3` = fysiskt nätverkskort (IP: 10.0.2.15)

## 2. Routing
*   `ip route` - Visar routing-tabellen.
    *   `default via 10.0.2.2` = gateway (routern).

## 3. Testa anslutning
*   `ping -c 3 8.8.8.8` - Pingar Google DNS 3 gånger (0% packet loss = bra).
*   `ping 127.0.0.1` - Pingar dig själv (loopback). Bra för att testa nätverksstacken.
*   `nslookup google.com` - Slår upp IP-adressen för en domän (DNS).

## 4. Portar och tjänster
*   `sudo ss -tulpn` - Visar alla lyssnande portar och vilka processer som äger dem.
    *   `0.0.0.0:22` = SSH (sshd)
    *   `127.0.0.1:631` = CUPS (utskrift)
    *   `0.0.0.0:5353` = Avahi (mDNS)

## 5. DNS och Traceroute
*   `nslookup <domän>` - Slår upp IP-adressen för en domän (t.ex. google.com).
*   `traceroute <domän>` - Visar vägen (alla routrar) till målet.
    *   `* * *` betyder att en router blockerar ICMP-paket (vanligt av säkerhetsskäl).

## 6. Pakethantering (dnf)
*   `sudo dnf install <paket>` - Installerar ett program (kräver sudo).
    *   Exempel: `sudo dnf install traceroute`
*   `dnf` är pakethanteraren i Oracle Linux/Fedora.

## 7. Wireshark (Paketanalys)
*   `sudo wireshark` - Startar grafiskt program för att fånga nätverkstrafik.
*   *Tips:* I terminalen kan man använda `tcpdump` eller `tshark` istället.

## 8. Felsökning i praktiken
*   `ping -c 5 linkedin.com` - Testar anslutning till en extern tjänst.
*   `traceroute linkedin.com` - I VirtualBox NAT-läge fastnar den ofta på `* * *` efter gatewayen, vilket är normalt.

