## 5. systemd-loggar och journalctl
Moderna Linux-system använder `systemd` för att hantera tjänster, och loggarna sparas i ett binärt format (inte text). Därför använder man `journalctl`.

*   `journalctl` - Visa ALLA loggar (bläddra med piltangenter, avsluta med 'q').
*   `journalctl -n 50` - Visa de senaste 50 raderna.
*   `journalctl --no-pager` - Visa i terminalen utan att öppna en bläddrare.
*   `journalctl -u sshd` - Visa loggar för en specifik tjänst (unit), t.ex. SSH.
*   `journalctl -u gdm --since yesterday` - Visa loggar för GDM sedan igår.
*   `journalctl --since "2026-11-30"` - Visa loggar från ett specifikt datum.
*   `journalctl --disk-usage` - Se hur mycket plats loggarna tar.

