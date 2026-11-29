# 03 User Management - Mina anteckningar

Här har jag övat på att hantera användare, grupper, filrättigheter och lösenordspolicyer i Linux.

## 1. Skapa användare och grupper
*   Skapa en ny användare med hemkatalog och bash som skal:
    `sudo useradd -m -s /bin/bash student1`
*   Skapa en användare med en beskrivning (comment):
    `sudo useradd -m -c "Employee 1023" malin`
*   Sätta ett lösenord på användaren:
    `sudo passwd student1`
*   Skapa en ny grupp:
    `sudo groupadd linuxklassen`
*   Lägga till användaren i gruppen (utan att ta bort den från andra grupper, därav -aG):
    `sudo usermod -aG linuxklassen student1`

## 2. Ta bort och inspektera användare
*   Ta bort en användare och dess hemkatalog:
    `sudo userdel -r testbort`
*   Kolla information om en användare (UID, GID, grupper):
    `id malin`
    `id inyqvist` (Visar att min användare är med i gruppen "wheel" som ger sudo-rättigheter).
*   Titta i systemfilerna:
    `grep "student1" /etc/passwd`
    `grep "student1" /etc/group`
    `sudo tail -n 2 /etc/shadow` (Visar de två senaste användarnas krypterade lösenord).

## 3. Filägare och Rättigheter (chown & chmod)
*   Skapa en fil:
    `echo "Detta är en hemlig fil" > hemlig.txt`
*   Ändra ägaren på filen till student1 (chown = change owner):
    `sudo chown student1 hemlig.txt`
*   Ändra rättigheterna så att bara ägaren kan läsa, skriva och köra (chmod = change mode):
    `sudo chmod 700 hemlig.txt`

## 4. Lösenordspolicy och utgångsdatum (chage)
*   Visa information om lösenåldring (password aging):
    `sudo chage -l malin`
*   Tvinga lösenordsbyte var 90:e dag (Maximum days):
    `sudo chage -M 90 malin`
*   Sätt ett utgångsdatum för hela kontot (ÅÅÅÅ-MM-DD):
    `sudo chage -E 2026-11-30 malin`

## 5. Viktiga filer att känna till
*   `/etc/passwd` - Innehåller information om alla användare.
*   `/etc/shadow` - Innehåller krypterade lösenord (endast root har åtkomst). `!!` betyder att kontot är låst.
*   `/etc/group` - Innehåller information om alla grupper.

