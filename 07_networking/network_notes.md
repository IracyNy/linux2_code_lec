## 5. DNS och Traceroute
*   `nslookup <domän>` - Slår upp IP-adressen för en domän (t.ex. google.com).
*   `traceroute <domän>` - Visar vägen (alla routrar) till målet.
    *   `* * *` betyder att en router blockerar ICMP-paket (vanligt av säkerhetsskäl).

## 6. Pakethantering (dnf)
*   `sudo dnf install <paket>` - Installerar ett program (kräver sudo).
    *   Exempel: `sudo dnf install traceroute`
*   `dnf` är pakethanteraren i Oracle Linux/Fedora.

