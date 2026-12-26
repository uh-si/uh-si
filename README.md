# Home Assistant and other useful projects by uh-si

Custom integrations for [Home Assistant](https://www.home-assistant.io/) – made for home and family, fully local, no cloud – plus a self-hosted VPN server and a self-hosted service for sending large files and confidential messages securely.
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

## ☢️ Radiacode Analysis

**Your Radiacode radiation detector in Home Assistant – with its own Bluetooth connection and nuclide identification.**
Readings and device settings, which source is behind the radiation, live analysis against your own background, sample measurements in becquerels per kilogram for food and mushrooms, a radon indicator, PDF measurement reports, a spectrogram and imports from the Radiacode app. In English and German.

[![Open in your Home Assistant Marketplace](https://img.shields.io/badge/Home%20Assistant-Open%20in%20Marketplace-18BCF2?logo=homeassistant&logoColor=white&style=for-the-badge)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=uh-si&repository=ha-radiacode-analysis&category=integration)
[![Repository](https://img.shields.io/badge/GitHub-ha--radiacode--analysis-24292f?logo=github&style=for-the-badge)](https://github.com/uh-si/ha-radiacode-analysis)

[![Radiacode Analysis](https://raw.githubusercontent.com/uh-si/ha-radiacode-analysis/main/images/en/overview.png)](https://github.com/uh-si/ha-radiacode-analysis)

---

## 🔐 VPN-Panel

**Your own WireGuard & OpenVPN server with a web interface – installed from Windows with one click.**
A Windows program sets up an Ubuntu or Debian server over SSH. Then you manage everything in the browser: users, two-factor sign-in, schedules and access rules, site-to-site links, backups and self-healing. In English and German.

[![Download](https://img.shields.io/badge/Download-Latest%20release-1f6f5c?logo=windows&logoColor=white&style=for-the-badge)](https://github.com/uh-si/vpn-panel/releases/latest)
[![Repository](https://img.shields.io/badge/GitHub-vpn--panel-24292f?logo=github&style=for-the-badge)](https://github.com/uh-si/vpn-panel)

[![VPN-Panel](https://raw.githubusercontent.com/uh-si/vpn-panel/main/assets/promo-overview-en.png)](https://github.com/uh-si/vpn-panel)

---

## ✉️ email. einfach. sicher.

**Send large files and confidential messages securely – from your own server, with your own e-mail address.**
Large files as download links, encrypted messages that open only with a password, upload requests for your customers, electronic signatures with the finger, document scanning with the smartphone, letters and mail merge, virus scanning and two-factor sign-in. Recipients need no account and no app. A program for Windows, macOS or Linux installs it on an Ubuntu server with one click. Web interface in German, recipient pages in German and English.

[![Download](https://img.shields.io/badge/Download-Latest%20release-1f6f5c?logo=windows&logoColor=white&style=for-the-badge)](https://github.com/uh-si/email-einfach-sicher/releases/latest)
[![Repository](https://img.shields.io/badge/GitHub-email--einfach--sicher-24292f?logo=github&style=for-the-badge)](https://github.com/uh-si/email-einfach-sicher)

[![email. einfach. sicher.](https://raw.githubusercontent.com/uh-si/email-einfach-sicher/main/assets/promo-overview-en.png)](https://github.com/uh-si/email-einfach-sicher)

---

## How to install

1. Select **Open in Marketplace** for the project you want – or open **Settings → Marketplace → Add from link** in Home Assistant and enter the repository link.
2. Select **Install** and restart Home Assistant.
3. Add the integration under **Settings → Devices & services → Add integration**.

Updates then appear under **Settings → Updates**. Problems and ideas: please use the issue tracker of the project.

**VPN-Panel** is not a Home Assistant integration: download `VPN-Installer-<version>.zip` from its [releases](https://github.com/uh-si/vpn-panel/releases/latest), start `VPN-Installer.exe` and follow the manual included.

**email. einfach. sicher.** is not a Home Assistant integration either: download `email-einfach-sicher-<version>.zip` from its [releases](https://github.com/uh-si/email-einfach-sicher/releases/latest), start the installer for your computer from the folder `installer-programme` and follow the installation manual included.

---

## Deutsch

**Integrationen für Home Assistant – für Zuhause und Familie gemacht, komplett lokal, ohne Cloud – dazu ein selbst gehosteter VPN-Server und ein selbst gehosteter Dienst für den sicheren Versand großer Dateien und vertraulicher Nachrichten.**
Jedes Home-Assistant-Projekt lässt sich mit einem Klick über den **Marketplace** von Home Assistant installieren (ab Home Assistant 2026.11).

| Projekt | Beschreibung | Installation |
|---|---|---|
| **[Familienkalender](https://github.com/uh-si/familienkalender)** | Gemeinsamer Familienkalender fürs Wandtablet, Handy und den PC – mit Erinnerungen, Sprachansagen, Feiertagen und Schulferien. | [Im Marketplace öffnen](https://my.home-assistant.io/redirect/marketplace_repository/?owner=uh-si&repository=familienkalender&category=integration) |
| **[HA Chat](https://github.com/uh-si/ha-chat)** | Privater Messenger für die Familie – Chats, Gruppen, Fotos, Standort und Push-Mitteilungen, dazu der Kanal „Home“ für Automationen. | [Im Marketplace öffnen](https://my.home-assistant.io/redirect/marketplace_repository/?owner=uh-si&repository=ha-chat&category=integration) |
| **[Radiacode Analyse](https://github.com/uh-si/ha-radiacode-analysis)** | Dein Radiacode-Strahlenmessgerät in Home Assistant – mit eigener Bluetooth-Anbindung, Nuklid-Erkennung, Bq/kg für Lebensmittel und Pilze, Radon-Anzeige, Messprotokollen als PDF und Importen aus der Radiacode-App. | [Im Marketplace öffnen](https://my.home-assistant.io/redirect/marketplace_repository/?owner=uh-si&repository=ha-radiacode-analysis&category=integration) |
| **[VPN-Panel](https://github.com/uh-si/vpn-panel)** | Eigener WireGuard- und OpenVPN-Server mit Weboberfläche, per Klick von Windows auf Ubuntu/Debian installiert – Benutzer, 2FA, Site-to-Site, Backups, Selbstheilung. | [Download (Release)](https://github.com/uh-si/vpn-panel/releases/latest) |
| **[email. einfach. sicher.](https://github.com/uh-si/email-einfach-sicher)** | Große Dateien und vertrauliche Nachrichten sicher versenden – vom eigenen Server, mit der eigenen Mailadresse. Mit Upload-Anfragen, elektronischer Unterschrift, Scannen per Smartphone, Serienversand, Virenprüfung und 2FA. | [Download (Release)](https://github.com/uh-si/email-einfach-sicher/releases/latest) |

So geht's: **Im Marketplace öffnen** antippen (oder in Home Assistant **Einstellungen → Marketplace → Über Link hinzufügen** und den Repository-Link eingeben), **Installieren**, Home Assistant neu starten und unter **Einstellungen → Geräte & Dienste → Integration hinzufügen** einrichten. Updates erscheinen danach unter **Einstellungen → Updates**.

Das **VPN-Panel** ist keine Home-Assistant-Integration: `VPN-Installer-<Version>.zip` unter [Releases](https://github.com/uh-si/vpn-panel/releases/latest) herunterladen, `VPN-Installer.exe` starten und der beiliegenden Anleitung folgen.

Auch **email. einfach. sicher.** ist keine Home-Assistant-Integration: `email-einfach-sicher-<Version>.zip` unter [Releases](https://github.com/uh-si/email-einfach-sicher/releases/latest) herunterladen, im Ordner `installer-programme` das passende Installationsprogramm (Windows, macOS oder Linux) starten und der beiliegenden Installationsanleitung folgen.

Die ausführlichen Bedienungsanleitungen (PDF) liegen jeweils im Ordner `docs` des Projekts, bei **email. einfach. sicher.** im Hauptordner und im Release-ZIP.

