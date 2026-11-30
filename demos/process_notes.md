# 04 Processes - Mina anteckningar

Här har jag övat på att hantera processer i Linux.

## 1. Visa processer
*   `ps` - Visar processer för aktuell terminal.
*   `ps -a` - Visar alla processer med terminal.
*   `ps aux` - Visar ALLA processer i hela systemet.
*   `ps aux | grep inyqvist` - Filtrerar ut mina egna processer.
*   `top` - Visar processer i realtid (som en aktivitetshanterare).

## 2. Jobba i bakgrunden och pausa
*   `ping google.com` - Startar en process i förgrunden.
*   `Ctrl + Z` - Pausar processen och lägger den i bakgrunden (Stopped).
*   `jobs` - Visar alla pausade/bakgrundsjobb.
*   `bg %1` - Startar jobb nummer 1 i bakgrunden igen.
*   `sleep 500 &` - Startar en process direkt i bakgrunden (&).

## 3. Döda processer (kill)
*   `kill <PID>` - Skickar en snäll förfrågan om att avsluta processen (SIGTERM).
*   `kill -9 <PID>` - Tvingar processen att dö omedelbart (SIGKILL). Används om den inte lyssnar.

