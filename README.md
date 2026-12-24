# Netzwerke und Internet

Interaktive Einführung in Netzwerke und das Internet für Schülerinnen und Schüler: IP-Adressen (intern und extern), DNS, Pakete, Schichtenmodell und Protokolle, mit Simulationen, praktischen Übungen für Windows, Mac und iPad, Quiz und Glossar.

- `index.html`: Startseite mit Übersicht über die Kapitel
- `einfuehrung.html`: die Einführung selbst (Überblick über alle Themen)

Vertiefungen in der empfohlenen Reihenfolge (unten auf jeder Seite führt «Weiter» zur nächsten):

- `mac-ip.html`: Vertiefung zu MAC- und IP-Adressen
- `zusammenspiel.html`: Zusammenspiel von MAC und IP (ARP, Switch, DHCP, Fehlerdetektiv)
- `intern-extern.html`: interne und externe IP-Adressen, warum NAT so viele öffentliche Adressen spart (Adressraum, Strasse ohne/mit NAT, Port-Labor, Provider-NAT)
- `subnetting.html`: Subnetting-Trainer mit zufälligen Aufgaben, Rückmeldung und Lösungsweg
- `routing.html`: Routing und Pakete mit Paket-Simulator (Routingtabellen, TTL, Traceroute)
- `dns.html`: Vertiefung DNS, Schritt-für-Schritt-Animation der Namensauflösung
- `schichten.html`: Vertiefung zum Schichtenmodell (TCP/IP) mit Kapselung zum Anklicken

Werkzeug:

- `ip-rechner.html`: IPv4-Rechner (Netz, Broadcast, Wildcard, Adressbereich, Subnetze, Supernetz) mit Bit-Darstellung; Link mit Eingaben: `ip-rechner.html#192.168.1.0/24/26`

Alle Seiten sind eigenständige HTML-Dateien ohne Build-Schritt. Sie laden nur die Schriften von Google Fonts.

## Veröffentlichen mit GitHub Pages

Settings › Pages › Source: «Deploy from a branch», Branch `main`, Ordner `/ (root)`.
