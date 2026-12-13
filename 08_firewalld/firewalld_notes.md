# 08 Firewalld - Mina anteckningar

Firewalld är en dynamisk brandväggshanterare som använder "zoner" för att bestämma vilken trafik som släpps igenom.

## 1. Hantera firewalld-tjänsten
*   `sudo systemctl status firewalld` - Kolla status.
*   `sudo systemctl start firewalld` - Starta.
*   `sudo systemctl stop firewalld` - Stoppa.
*   `sudo systemctl enable firewalld` - Starta automatiskt vid uppstart.
*   `sudo systemctl disable firewalld` - Stäng av autostart.

## 2. Inspektera brandväggen
*   `sudo firewall-cmd --state` - Visar om brandväggen körs (running).
*   `sudo firewall-cmd --list-all` - Visar alla regler för standardzonen (public).
    *   Här ser man öppna tjänster (services), portar, interface etc.

## 3. Hantera tjänster (t.ex. http, ssh)
*   `sudo firewall-cmd --add-service=http` - Lägg till en tjänst (tillfälligt).
*   `sudo firewall-cmd --remove-service=cockpit` - Ta bort en tjänst.
*   `sudo firewall-cmd --permanent --add-service=http` - Gör ändringen beständig (överlever omstart).
*   `sudo firewall-cmd --reload` - Laddar om reglerna (krävs efter --permanent).

## 4. Kolla information om tjänster
*   `sudo firewall-cmd --info-service=ssh` - Visar vilka portar/protokoll en tjänst använder.
*   `sudo firewall-cmd --get-services` - Listar alla tjänster som firewalld känner igen.

## 5. Zoner
*   `sudo firewall-cmd --get-default-zone` - Visar standardzonen (oftast public).
*   `sudo firewall-cmd --get-active-zones` - Visar vilka zoner som är aktiva på vilka interface.
*   `sudo firewall-cmd --get-zones` - Visar alla tillgängliga zoner.
*   `sudo firewall-cmd --list-all --zone=work` - Visar regler för en specifik zon.

