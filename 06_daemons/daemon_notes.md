## 7. Avancerad loggfiltrering (grep)
*   `sudo cat boot.log-YYYYMMDD | grep -inE 'systemd'` - Hittar alla systemd-händelser i uppstartsloggen.
*   `cat dnf.log | grep -Eni 'error|fail|critical'` - Hittar alla fel i dnf-loggen.
    *   `-i` = ignorera skiftläge
    *   `-n` = visa radnummer
    *   `-E` = utökad regex (gör att `|` fungerar som "eller")
# Daemons (systemd)

## 1. Hantera tjänster
*   `systemctl status <tjänst>` - Kolla status (t.ex. sshd).
*   `systemctl start <tjänst>` - Starta.
*   `systemctl stop <tjänst>` - Stoppa.
*   `systemctl restart <tjänst>` - Starta om.
*   `systemctl enable <tjänst>` - Starta automatiskt vid uppstart.
*   `systemctl disable <tjänst>` - Stäng av automatisk start.

## 2. Lista alla aktiva tjänster
*   `systemctl list-units --type=service --state=running`
    *   Visar t.ex. accounts-daemon, auditd, chronyd, crond, cups, firewalld, sshd, etc.

## 3. Konfigurationsfiler
*   Ligger oftast i `/etc/`.
*   Exempel: `/etc/ssh/sshd_config` (SSH-serverns inställningar).
*   Exempel: `/etc/ssh/ssh_config` (SSH-klientens inställningar).

## 4. Viktigt att veta
*   `enabled` betyder att tjänsten startar automatiskt vid uppstart.
*   `active (running)` betyder att den körs just nu.

