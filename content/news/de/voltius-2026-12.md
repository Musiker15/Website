---
title: "Voltius: warum ich SSHCraft eingestellt habe und jetzt dort mitarbeite"
description: "Zwei Wochen nach dem ersten Release habe ich meinen eigenen SSH-Client SSHCraft eingestellt. Der Grund heißt Voltius. Was der Client kann und was ich als Contributor dazu beitrage."
metaTitle: "Voltius statt SSHCraft: ich arbeite jetzt dort mit"
metaDescription: "Warum ich meinen SSH-Client SSHCraft eingestellt habe, was Voltius kann und welche Funktionen ich dort als Contributor beigetragen habe."
date: 2026-12-05
author: "Moritz Kohm"
tags: ["voltius", "sshcraft", "ssh", "rust", "open-source", "self-hosting"]
---

Mitte November habe ich hier [SSHCraft](/de/news/sshcraft-2026-11) vorgestellt,
meinen eigenen SSH-Client mit Sync über den eigenen Server. Kurz danach bin ich
auf **[Voltius](https://voltius.app)** gestoßen, und seitdem entwickle ich
SSHCraft nicht mehr weiter. Stattdessen arbeite ich jetzt an Voltius mit.

## Warum ich SSHCraft beendet habe

Voltius hatte schon fast alles, was auf meiner Liste für SSHCraft stand, und
einiges davon, was ich erst für später geplant hatte. SFTP, bei SSHCraft der
nächste große Schritt, ist dort fertig. Eine App für Android gibt es auch. Und
den Datenbank-Client, den ich als eigene App neben SSHCraft bauen wollte, bringt
Voltius seit Version 0.90 gleich mit.

Dazu kommt, dass an Voltius mehrere Leute arbeiten und fast jeden Tag eine neue
Version erscheint. Allein wäre ich da lange nicht hingekommen. Sinnvoller war
es, das, was SSHCraft Voltius voraushatte, dort einzubringen.

Der Quellcode von SSHCraft bleibt auf
[GitHub](https://github.com/Musiker15/sshcraft) liegen, neue Versionen wird es
aber nicht mehr geben.

## Was Voltius ist

Voltius ist ein SSH-, SFTP- und Serial-Client für Windows, Linux, macOS und
Android, gebaut mit Rust und Tauri, quelloffen unter der AGPL-3.0. Die
Grundfunktionen gibt es ohne Konto und kostenlos. Was ich daran schätze:

- Hosts, Schlüssel und Snippets liegen zuerst auf dem Gerät. Synchronisiert
  wird Ende-zu-Ende verschlüsselt, im lokalen Netz direkt von
  Gerät zu Gerät oder über Speicher, den man selbst kontrolliert (Gist,
  Cloudflare, S3).
- Im Terminal: Jump-Hosts, Agent-Weiterleitung, Proxys, geteilte Bereiche mit
  Broadcast, Snippets mit Variablen und Sitzungen, die über tmux oder screen
  einen Neustart der App überleben.
- SFTP, FTP und WebDAV in zwei Spalten, auch von Host zu Host, mit
  fortsetzbaren Übertragungen.
- Docker, Podman und Proxmox-LXC, dazu Live-Werte für CPU, Speicher und
  Platte.
- Ein MCP-Server, über den Claude Code, Cursor oder VS Code Voltius steuern
  können. Ab Werk ist er aus und nur lokal erreichbar.
- Plugins und Themes aus einem eigenen Marketplace.

Den Serverteil von Voltius betreibe ich selbst auf meinem Server, als
Docker-Container mit PostgreSQL hinter Apache, genau wie vorher den Sync-Server
von SSHCraft.

## Was ich bisher beigetragen habe

Als Erstes habe ich die Funktionen nach Voltius gebracht, die SSHCraft hatte und
Voltius noch nicht. Jede davon als eigenen Pull Request, alle 13 sind
inzwischen gemergt:

- Verbindungen über `ProxyCommand`
- eine gemeinsame Verbindung für alle Tabs eines Hosts
- Wake-on-LAN, um schlafende Rechner aufzuwecken
- Portweiterleitung auf einen Unix-Socket auf dem Server
- `ssh://`-Links und Desktop-Verknüpfungen für Hosts
- Podman, wo ein Host kein Docker hat
- Anmeldung mit OpenSSH-Benutzerzertifikaten
- Host-Zertifikate von einer Zertifizierungsstelle und `UpdateHostKeys`
- Prüfcodes bei der Anmeldung, auf Wunsch mit TOTP aus dem Tresor
- Import von SSH-Schlüsseln und Zugangsdaten aus 1Password, Bitwarden und
  Proton Pass
- die deutsche Übersetzung der Oberfläche

Danach ging es an Dinge, die mir im Alltag aufgefallen sind. Der neue
Datenbank-Client zeigte Datenbanken in Containern fälschlich als offline an, und
bei MariaDB hingen Abfragen, weil das Schema aller Datenbanken des Servers
gelesen wurde statt nur der verbundenen. Dazu kommen zwei neue Funktionen:
Voltius findet jetzt auch Datenbanken, die direkt auf dem Host installiert sind,
und verbindet sich auf Wunsch über einen Unix-Socket auf dem Sprunghost.

Ein Nutzer hatte gemeldet, dass SFTP im lokalen Netz bei rund 10 MB/s hängen
bleibt. Ursache war, dass immer nur eine Anfrage unterwegs war. Mein Fix hält
jetzt mehrere Lese- und Schreibanfragen gleichzeitig offen. Außerdem habe ich
alle Abhängigkeiten auf den neuesten Stand gebracht, aufgeteilt nach Bereich,
damit sich jeder Schritt einzeln prüfen lässt.

Zuletzt habe ich am Admin-Dashboard gearbeitet, mit dem man einen eigenen
Voltius-Server verwaltet: neues Aussehen im Stil des Web-Portals, Teams,
angemeldete Geräte, laufende Terminal-Sitzungen, ein filterbares Audit-Log,
Zwei-Faktor-Verwaltung und einiges mehr. Die passenden Endpunkte dafür stecken
in eigenen Pull Requests für den Server.

Diese Pull Requests sind noch offen, Stand heute über 30. Alle meine Beiträge
findest Du in der
[Liste meiner Pull Requests](https://github.com/pulls?q=is%3Apr+author%3AMusiker15+org%3AVoltiusApp).

## Selbst ausprobieren

Voltius gibt es für alle Plattformen auf [voltius.app](https://voltius.app), den
Quellcode auf [GitHub](https://github.com/VoltiusApp/voltius) und die
Dokumentation unter [docs.voltius.app](https://docs.voltius.app). Unter Linux
reicht ein Befehl, der das Paketquellen-Repository einrichtet:

```bash
curl -fsSL https://repo.voltius.app/setup.sh | sudo bash
```

Voltius liest beim ersten Start die Hosts aus der `~/.ssh/config` ein. Wer
SSHCraft die Hosts dorthin hat zurückschreiben lassen, ist damit schnell
umgezogen. Diesen Beitrag gibt es auch auf
[Englisch](/en/news/voltius-2026-12).
