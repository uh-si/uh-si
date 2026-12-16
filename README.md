# Home Assistant and other useful projects by uh-si

Custom integrations for [Home Assistant](https://www.home-assistant.io/) – made for families, fully local, no cloud – and a self-hosted VPN server.
Each Home Assistant project installs with one click through the **Home Assistant Marketplace** (Home Assistant 2026.11 or newer).

*Deutsch weiter unten.*

---

## 📅 Familienkalender

**A shared family calendar for the wall tablet, the phone and the PC.**
Up to 10 people with their own colours, month/week/day/agenda view, recurring events, birthdays, reminders as push or voice announcement, public and school holidays for every German state.

[![Open in your Home Assistant Marketplace](https://img.shields.io/badge/Home%20Assistant-Open%20in%20Marketplace-18BCF2?logo=homeassistant&logoColor=white&style=for-the-badge)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=uh-si&repository=familienkalender&category=integration)
[![Repository](https://img.shields.io/badge/GitHub-familienkalender-24292f?logo=github&style=for-the-badge)](https://github.com/uh-si/familienkalender)

[![Familienkalender](https://raw.githubusercontent.com/uh-si/familienkalender/main/images/overview.png)](https://github.com/uh-si/familienkalender)

---

## 💬 HA Chat

**A private messenger for Home Assistant – for the family on the phone, tablet and PC.**
Direct chats and groups, photos, files and location, reactions and replies, push notifications through the Companion app, and a "Home" channel where your automations can ask questions with answer buttons. In English and German.

[![Open in your Home Assistant Marketplace](https://img.shields.io/badge/Home%20Assistant-Open%20in%20Marketplace-18BCF2?logo=homeassistant&logoColor=white&style=for-the-badge)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=uh-si&repository=ha-chat&category=integration)
[![Repository](https://img.shields.io/badge/GitHub-ha--chat-24292f?logo=github&style=for-the-badge)](https://github.com/uh-si/ha-chat)

[![HA Chat](https://raw.githubusercontent.com/uh-si/ha-chat/main/images/overview.png)](https://github.com/uh-si/ha-chat)

---

## 🔐 VPN-Panel

**Your own WireGuard & OpenVPN server with a web interface – installed from Windows with one click.**
A Windows program sets up an Ubuntu or Debian server over SSH. Then you manage everything in the browser: users, two-factor sign-in, schedules and access rules, site-to-site links, backups and self-healing. In English and German.

[![Download](https://img.shields.io/badge/Download-Latest%20release-1f6f5c?logo=windows&logoColor=white&style=for-the-badge)](https://github.com/uh-si/vpn-panel/releases/latest)
[![Repository](https://img.shields.io/badge/GitHub-vpn--panel-24292f?logo=github&style=for-the-badge)](https://github.com/uh-si/vpn-panel)

[![VPN-Panel](https://raw.githubusercontent.com/uh-si/vpn-panel/main/assets/promo-overview-en.png)](https://github.com/uh-si/vpn-panel)

---

## How to install

1. Select **Open in Marketplace** for the project you want – or open **Settings → Marketplace → Add from link** in Home Assistant and enter the repository link.
2. Select **Install** and restart Home Assistant.
3. Add the integration under **Settings → Devices & services → Add integration**.

Updates then appear under **Settings → Updates**. Problems and ideas: please use the issue tracker of the project.

**VPN-Panel** is not a Home Assistant integration: download `VPN-Installer-<version>.zip` from its [releases](https://github.com/uh-si/vpn-panel/releases/latest), start `VPN-Installer.exe` and follow the manual included.

---

## Deutsch

**Integrationen für Home Assistant – für die Familie gemacht, komplett lokal, ohne Cloud – und ein selbst gehosteter VPN-Server.**
Jedes Home-Assistant-Projekt lässt sich mit einem Klick über den **Marketplace** von Home Assistant installieren (ab Home Assistant 2026.11).

| Projekt | Beschreibung | Installation |
|---|---|---|
| **[Familienkalender](https://github.com/uh-si/familienkalender)** | Gemeinsamer Familienkalender fürs Wandtablet, Handy und den PC – mit Erinnerungen, Sprachansagen, Feiertagen und Schulferien. | [Im Marketplace öffnen](https://my.home-assistant.io/redirect/marketplace_repository/?owner=uh-si&repository=familienkalender&category=integration) |
| **[HA Chat](https://github.com/uh-si/ha-chat)** | Privater Messenger für die Familie – Chats, Gruppen, Fotos, Standort und Push-Mitteilungen, dazu der Kanal „Home“ für Automationen. | [Im Marketplace öffnen](https://my.home-assistant.io/redirect/marketplace_repository/?owner=uh-si&repository=ha-chat&category=integration) |
| **[VPN-Panel](https://github.com/uh-si/vpn-panel)** | Eigener WireGuard- und OpenVPN-Server mit Weboberfläche, per Klick von Windows auf Ubuntu/Debian installiert – Benutzer, 2FA, Site-to-Site, Backups, Selbstheilung. | [Download (Release)](https://github.com/uh-si/vpn-panel/releases/latest) |

So geht's: **Im Marketplace öffnen** antippen (oder in Home Assistant **Einstellungen → Marketplace → Über Link hinzufügen** und den Repository-Link eingeben), **Installieren**, Home Assistant neu starten und unter **Einstellungen → Geräte & Dienste → Integration hinzufügen** einrichten. Updates erscheinen danach unter **Einstellungen → Updates**.

Das **VPN-Panel** ist keine Home-Assistant-Integration: `VPN-Installer-<Version>.zip` unter [Releases](https://github.com/uh-si/vpn-panel/releases/latest) herunterladen, `VPN-Installer.exe` starten und der beiliegenden Anleitung folgen.

Die ausführlichen Bedienungsanleitungen (PDF) liegen jeweils im Ordner `docs` des Projekts.

