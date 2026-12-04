## 7. Avancerad loggfiltrering (grep)
*   `sudo cat boot.log-YYYYMMDD | grep -inE 'systemd'` - Hittar alla systemd-händelser i uppstartsloggen.
*   `cat dnf.log | grep -Eni 'error|fail|critical'` - Hittar alla fel i dnf-loggen.
    *   `-i` = ignorera skiftläge
    *   `-n` = visa radnummer
    *   `-E` = utökad regex (gör att `|` fungerar som "eller")

