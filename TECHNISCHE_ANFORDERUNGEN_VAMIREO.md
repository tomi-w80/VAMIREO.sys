# Technische Anforderungen VAMIREO

| | |
|---|---|
| **Dokument** | Technische Anforderungen VAMIREO – verbindliche Grundausstattung aller Anwendungen der VAMIREO-Reihe |
| **Fassung** | 1.3, Stand 11.12.2026 |
| **Status** | Mit dem Auftraggeber abgestimmt am 11.12.2026 (Abschnitt 17). Noch offen sind nur Einzelheiten zum zentralen Anmeldedienst (TA-OE-11). |
| **Ablage** | Repository `tomi-w80/VAMIREO.sys` – die einzige gültige Fassung. Anwendungen verweisen darauf, statt sie zu kopieren. |
| **Grundlage** | Erfahrungen aus VAMIREO.recruiting (0.1.0–0.5.5) und dem VAMIREO-Gesamtsystem mit VAMIREO.doku, .project, .erp und .sys (bis 0.37.5) |
| **Geltungsbereich** | Jede **neue** Anwendung der Reihe (im Folgenden „Anwendung“, z. B. VAMIREO.xyz). Bestehende Anwendungen werden schrittweise angeglichen (Abschnitt 16). |

**Änderungsverlauf**

| Fassung | Datum | Änderung |
|---|---|---|
| 1.0 | 11.12.2026 | Erster Entwurf |
| 1.1 | 11.12.2026 | Entscheidungen des Auftraggebers eingearbeitet: Administration nur lokal mit Zwei-Faktor (immer an), Logo austauschbar mit VAMIREO als Branding, eigenständige Anwendungen, Technik nach dem Muster von recruiting, E-Mail statt Push; Abschnitt 7.5 zur gemeinsamen Anmeldung |
| 1.2 | 11.12.2026 | Gemeinsame Anmeldung über einen zentralen Anmeldedienst als Anforderung (Abschnitt 7.5); Lizenz GNU GPL v3 für alle Anwendungen (TA-G11) |
| 1.3 | 11.12.2026 | Windows-Anmeldung (Kerberos) direkt in der Anwendung für Terminalserver und Domänen-PCs als erste Stufe der gemeinsamen Anmeldung (Abschnitt 7.5.1, TA-SSO19–SSO27); Abgleich mit VAMIREO.recruiting 0.5.5 (Abschnitt 16.1) |

## 0. Zweck und Verbindlichkeit

Alle VAMIREO-Anwendungen sollen sich **gleich anfühlen und gleich betreiben lassen**. Wer eine Anwendung
kennt, findet sich in jeder anderen sofort zurecht. Wer eine kennt, kann alle installieren, sichern und
aktualisieren. Dieses Dokument beschreibt den **gemeinsamen Rahmen**. Die fachlichen Anforderungen jeder
Anwendung stehen weiterhin in ihrem eigenen Pflichtenheft. Widerspricht ein Pflichtenheft diesem Dokument,
ist die Abweichung dort ausdrücklich zu begründen und vom Auftraggeber freizugeben.

**Verbindlichkeit der Anforderungen**

| Wort | Bedeutung |
|---|---|
| **MUSS** | Ohne diese Eigenschaft wird eine Anwendung nicht abgenommen. |
| **SOLL** | Regelfall. Abweichen nur mit Begründung in der Architektur-Dokumentation der Anwendung. |
| **KANN** | Empfehlung bzw. Ausbaustufe. |

Jede Anforderung hat eine Kennung (`TA-…`), damit sie in Anforderungsmatrix, Tests und Abnahme
nachverfolgt werden kann.

**Begriffe**

| Begriff | Bedeutung |
|---|---|
| **Anwendungsbereich** | Die fachlichen Seiten einer Anwendung (z. B. Bewerbungen, Lager, Dokumentation). |
| **Sys** | Der Verwaltungsbereich jeder Anwendung: Benutzer, Rechte, Organisation, Anbindungen, Einstellungen, Info. |
| **Systemadministration** | Personen mit Rechten im Sys-Bereich. Sie haben dadurch **keine** fachlichen Rechte. |
| **Schale** (Shell) | Der immer gleiche Rahmen: Kopfzeile, linke Navigation, Inhaltsbereich. |

---

## 1. Grundsätze

| Kennung | Anforderung | Stufe |
|---|---|---|
| TA-G01 | **Selbst gehostet:** Betrieb auf einem eigenen Linux-Server mit Docker Compose, ohne Pflichtverbindung zu Cloud-Diensten. | MUSS |
| TA-G02 | **Keine externen Laufzeitabhängigkeiten:** keine CDNs, Webfonts, Analyse-, CAPTCHA- oder KI-Dienste. Alle Dateien, Schriften und Bibliotheken werden mit der Anwendung ausgeliefert. | MUSS |
| TA-G03 | **Eigenständig:** Jede Anwendung wird in einem eigenen Repository entwickelt, eigenständig versioniert und betrieben und funktioniert ohne die anderen. Querverweise (Abschnitt 4.4) sind reine Links. So beeinflusst eine Änderung an einer Anwendung keine andere. | MUSS |
| TA-G04 | **Parallelbetrieb:** Mehrere VAMIREO-Anwendungen laufen auf demselben Server, ohne sich zu stören: eigener Compose-Projektname, eigene Netze und Volumes, frei wählbarer Port. | MUSS |
| TA-G05 | **Sprache:** Oberfläche, Fehlermeldungen und Dokumentation auf Deutsch. Bezeichner im Code auf Englisch. | MUSS |
| TA-G06 | **Zeit:** Zeitpunkte in UTC speichern; fachlich in `Europe/Berlin` rechnen und anzeigen. | MUSS |
| TA-G07 | **Datenschutz durch Technik:** Datensparsamkeit, Rechteprüfung auf dem Server, keine personenbezogenen Daten in technischen Logs, nur fiktive Daten in Code, Tests und Bildschirmfotos. | MUSS |
| TA-G08 | **Barrierefreiheit:** WCAG 2.2 Stufe AA für alle Seiten, im hellen und dunklen Modus. | MUSS |
| TA-G09 | **Keine Platzhalter als fertig:** Nicht umgesetzte Funktionen sind in der Oberfläche nicht sichtbar. | MUSS |
| TA-G10 | **Keine Geheimnisse** im Repository, in Logs oder API-Antworten. | MUSS |
| TA-G11 | **Lizenz:** GNU General Public License Version 3 (GPL-3.0-or-later) für alle Anwendungen; Lizenztext in `LICENSE`, Hinweis in Software-Info. Neue Abhängigkeiten müssen mit der GPL v3 vereinbar sein. | MUSS |

## 2. Technische Referenzarchitektur

### 2.1 Technologie-Stack

Der Stack ist für alle Anwendungen gleich und folgt dem **Muster von VAMIREO.recruiting**. Ein Abweichen braucht eine Architekturentscheidung (ADR).

| Schicht | Vorgabe |
|---|---|
| Backend | Python 3.12, FastAPI, Pydantic 2 |
| Datenbank | PostgreSQL (aktuelle Hauptversion, derzeit 17), SQLAlchemy 2, Alembic-Migrationen |
| Frontend | React 19 mit TypeScript, Vite, TanStack Query; eigene Komponenten ohne fremde UI-Bibliothek mit Webfonts |
| Hintergrundaufgaben | Celery mit Redis: Container `worker` (E-Mail-Versand, Aufgaben) und `beat` (Zeitpläne) |
| Virenprüfung | ClamAV-Container, sobald Dateien hochgeladen werden |
| Auslieferung | nginx-Container für das Frontend; davor der vorhandene Reverse Proxy mit TLS |
| Passwörter | Argon2id |
| Tests | pytest (Backend), Vitest (Frontend), Playwright mit axe (Browser und Barrierefreiheit) |
| CI | GitHub Actions: Backend, Frontend, Image-Scan (Trivy), Browser-Tests |

### 2.2 Container und Netze

```text
 Browser / installierte App (PWA)
        │ HTTPS
        ▼
 Reverse Proxy (vorhanden, TLS)
        │
 ┌──────▼──────────────── Docker Compose (Projekt „vamireo-<name>“) ─────────────┐
 │  proxy   nginx: Frontend, /api → backend, Sicherheits-Header, CSP              │
 │  backend FastAPI                                  ─┐                           │
 │  worker  Celery: E-Mail, Zeitpläne (mit redis)     ├─► db (PostgreSQL)  intern │
 │  clamav  Virenprüfung (falls Uploads)             ─┘   Volume „files“          │
 │  Netz „egress“ nur für backend/worker: LDAP, SMTP, ggf. IMAP                   │
 └────────────────────────────────────────────────────────────────────────────────┘
```

| Kennung | Anforderung | Stufe |
|---|---|---|
| TA-B01 | Die Datenbank hat **keinen** veröffentlichten Port. Nur `proxy` ist von außen erreichbar. | MUSS |
| TA-B02 | Dateien liegen in einem Volume außerhalb des Webverzeichnisses; Abruf nur über die API mit Rechteprüfung. | MUSS |
| TA-B03 | Konfiguration über eine `.env`-Datei mit Vorlage `.env.example`. Geheimnisse werden beim ersten Start erzeugt oder per Skript gesetzt, nie mit festen Vorgabewerten. | MUSS |
| TA-B04 | Gesundheitsprüfungen (`/api/health`) für alle Container; Start in der richtigen Reihenfolge. | MUSS |
| TA-B05 | Skripte für Installation, Update (mit Migration), Backup, Wiederherstellung und Deinstallation; dokumentiert in `docs/INSTALLATION.md`. | MUSS |
| TA-B06 | Backups sind verschlüsselt. Eine Wiederherstellung ist getestet, ihre Dauer gemessen. | MUSS |
| TA-B07 | Images bauen reproduzierbar mit festen Versionen und aktualisieren beim Bau die Systempakete. Der Image-Scan meldet keine kritischen Lücken. | MUSS |
| TA-B08 | Zugangsdaten zu Fremdsystemen (LDAP, SMTP, IMAP), die in der Oberfläche gepflegt werden, liegen **verschlüsselt** in der Datenbank. Der Schlüssel steht nur in der `.env`. | MUSS |

## 3. Versionierung und Auslieferung

| Kennung | Anforderung | Stufe |
|---|---|---|
| TA-V01 | Versionsnummer `0.<Phase>.<Korrektur>` bis zur Freigabe, danach `MAJOR.MINOR.PATCH` (SemVer). Eine Quelle: Datei `VERSION`. | MUSS |
| TA-V02 | `CHANGELOG.md` im Format „Keep a Changelog“ (Hinzugefügt / Geändert / Behoben / Sicherheit / Dokumentation). Jede Version hat einen Eintrag mit Datum. | MUSS |
| TA-V03 | Arbeit auf einem Arbeitszweig, Übernahme nach `main` per Pull Request, Tag `vX.Y.Z` auf dem Merge-Commit. | MUSS |
| TA-V04 | Eine Version wird erst zur Übernahme angeboten, wenn die CI vollständig grün ist. | MUSS |
| TA-V05 | Die Anwendung gilt erst nach erfüllter Definition of Done und Freigabe durch den Auftraggeber als produktionsbereit. | MUSS |

## 4. Aufbau der Oberfläche (Schale)

Die Schale ist in **allen** Anwendungen gleich. Unterschiede gibt es nur bei der Farbe der Navigation,
dem Anwendungsnamen und den fachlichen Menüpunkten.

```text
┌──────────────────────────────────────────────────────────────────────────────┐
│ [Logo der Organisation]  VAMIREO.xyz · Organisation     🔔³   ⚙   (Profilbild)│  ← Kopfzeile
├──────────────┬───────────────────────────────────────────────────────────────┤
│ [ xyz | sys ]│                                                               │
│              │                                                               │
│ ▸ Übersicht  │                  Inhaltsbereich                               │
│ ▾ Gruppe A   │                                                               │
│    Punkt 1   │                                                               │
│    Punkt 2   │                                                               │
│ ▸ Gruppe B   │                                                               │
│ ──────────── │                                                               │
│ ↗ VAMIREO.doku                                                               │
│ ↗ VAMIREO.erp│                                                               │
│ [«] einklappen                                                               │
└──────────────┴───────────────────────────────────────────────────────────────┘
```

### 4.1 Kopfzeile

| Kennung | Anforderung | Stufe |
|---|---|---|
| TA-K01 | **Links:** Logo der Organisation (aus Sys → Organisation, Abschnitt 6), also **austauschbar**. Ohne hochgeladenes Logo erscheint das VAMIREO-Logo. Ein Klick führt zur Startseite. Daneben der Anwendungsname (`VAMIREO.xyz`) und der Name der Organisation. | MUSS |
| TA-K02 | **Rechts, in dieser Reihenfolge:** Benachrichtigungen (Glocke mit Zähler), Benutzereinstellungen (Zahnrad), Profilbild. | MUSS |
| TA-K03 | **Glocke:** zeigt ungelesene Benachrichtigungen der Person; ein Klick öffnet eine Liste mit Sprung zum Vorgang und „alle als gelesen markieren“. Der Zähler aktualisiert sich regelmäßig (Richtwert alle 60 s) und bei jedem Seitenwechsel. | MUSS |
| TA-K04 | **Zahnrad:** öffnet „Benutzereinstellungen“: Profilbild, Darstellung (hell/dunkel/automatisch), Benachrichtigungen per E-Mail, eigene Zwei-Faktor-Anmeldung (lokale Konten), Passwort ändern (lokale Konten). | MUSS |
| TA-K05 | **Profilbild:** eigenes Bild, ohne Bild die Initialen. Ein Klick öffnet ein Menü mit Name, Anmeldeart (AD/lokal), Benutzereinstellungen und **Abmelden**. | MUSS |
| TA-K06 | Die Kopfzeile ist dunkel und neutral; sie trägt nicht die Farbe der Navigation. | SOLL |

### 4.2 Linke Navigation

| Kennung | Anforderung | Stufe |
|---|---|---|
| TA-N01 | Oben ein Umschalter mit zwei Reitern: **Anwendungsbereich** (Kurzname, z. B. „erp“) und **sys**. | MUSS |
| TA-N02 | Darunter die Menüpunkte des gewählten Bereichs, gegliedert in **aufklappbare Gruppen** mit Symbol. Die Gruppe der aktuellen Seite ist aufgeklappt; was die Person auf- oder zuklappt, merkt sich der Browser. | MUSS |
| TA-N03 | Es erscheinen nur Punkte, für die die Person ein Recht hat. Der Reiter **sys** erscheint nur, wenn sie mindestens einen Sys-Punkt öffnen darf. Hat sie nur Sys-Rechte, öffnet sich direkt sys. | MUSS |
| TA-N04 | Die Navigation lässt sich auf eine Symbolleiste einklappen. Auf dem Smartphone wird sie zu einer Schublade, die über ein Menü-Symbol in der Kopfzeile geöffnet wird. | MUSS |
| TA-N05 | Vollständig per Tastatur bedienbar; die aktuelle Seite ist mit `aria-current` ausgezeichnet. | MUSS |
| TA-N06 | Die Navigation wird aus **einer** Konfigurationsdatei erzeugt (Pfad, Bezeichnung, Symbol, benötigtes Recht). Ein Test prüft, dass jeder Punkt eine Seite hat und jede Seite eine Rechteprüfung. | SOLL |

### 4.3 Farbe der Navigation

| Kennung | Anforderung | Stufe |
|---|---|---|
| TA-F01 | Jede Anwendung hat eine **eigene Grundfarbe** für die linke Navigation. Sie wird beim Projektstart frei gewählt und bleibt dann fest, damit die Mitarbeitenden die Anwendungen auseinanderhalten können. | MUSS |
| TA-F02 | **Lesbarkeit:** Schrift auf der Navigationsfarbe mit mindestens 4,5 : 1 Kontrast, Symbole, Fokusrahmen und Markierung der aktiven Seite mit mindestens 3 : 1. Das gilt im hellen und dunklen Modus und wird automatisch getestet. | MUSS |
| TA-F03 | Alle Farben stehen als benannte CSS-Variablen an **einer** Stelle, je eine Palette für hell und dunkel. Komponenten verwenden keine festen Farbwerte. | MUSS |
| TA-F04 | Die gewählte Farbe und ihre Kontrastwerte werden in der Architektur-Dokumentation der Anwendung festgehalten. Bereits vergebene Farben: siehe Abschnitt 16.2. | SOLL |

### 4.4 Querverweise zu anderen VAMIREO-Anwendungen

| Kennung | Anforderung | Stufe |
|---|---|---|
| TA-Q01 | Unten in der Navigation stehen Links zu den anderen VAMIREO-Anwendungen, damit die Mitarbeitenden schnell wechseln können. | MUSS |
| TA-Q02 | Die Links werden unter **Sys → Einstellungen → VAMIREO-Anwendungen** gepflegt: als **Liste** mit Name (z. B. „VAMIREO.doku“), Adresse und Reihenfolge. Neue Anwendungen lassen sich ohne Programmänderung ergänzen. | MUSS |
| TA-Q03 | Ein Link erscheint nur, wenn eine Adresse eingetragen ist. Nur `https://`-Adressen (im Testbetrieb auch `http://localhost`). | MUSS |
| TA-Q04 | Links öffnen in einem neuen Tab, mit `rel="noopener"`. Es werden keine Anmeldedaten oder Kennungen übergeben. | MUSS |

### 4.5 Darstellung und Geräte

| Kennung | Anforderung | Stufe |
|---|---|---|
| TA-D01 | Hell, dunkel und „wie das Gerät“; die Wahl liegt in den Benutzereinstellungen und wird vor dem ersten Zeichnen gesetzt (kein Aufblitzen). | MUSS |
| TA-D02 | Voll nutzbar von 360 px Breite (Smartphone) bis zu großen Bildschirmen; Bedienelemente auf Touch-Geräten mindestens 44 × 44 px. | MUSS |
| TA-D03 | Schrift ausschließlich aus dem System bzw. mitgelieferten Dateien (TA-G02). | MUSS |

## 5. Der Sys-Bereich

### 5.1 Pflichtgliederung

Jede Anwendung hat im Sys-Bereich mindestens die folgenden Gruppen und Punkte, in dieser Reihenfolge
und mit diesen Bezeichnungen. Anwendungseigene Verwaltungsseiten kommen in eine zusätzliche Gruppe
(z. B. „Bewerbungseingang“) zwischen „Anbindungen“ und „System“.

| Gruppe | Punkt | Inhalt | Stufe |
|---|---|---|---|
| **Benutzer und Rechte** | Benutzer | Konten anlegen, aus dem AD übernehmen, sperren, Rollen zuweisen, Zwei-Faktor zurücksetzen | MUSS |
| | Rollen und Rechte | Rollen mit Rechten per Häkchen, Geltungsbereich | MUSS |
| **Organisation** | Organisation | Stammdaten, Logo, ggf. Gesellschaften/Einrichtungen (Abschnitt 6) | MUSS |
| **Anbindungen** | Verzeichnisdienst (LDAP) | Verbindung, Zugangsgruppe, Verbindung testen (Abschnitt 7.2) | MUSS |
| | E-Mail-Versand | SMTP, Absender, Testmail, Versandprotokoll (Abschnitt 8) | MUSS |
| **System** | Einstellungen | allgemeine Einstellungen, VAMIREO-Anwendungen (4.4), Update-Mitteilungen | MUSS |
| | Audit-Protokoll | Anzeige und Filter der protokollierten Aktionen | MUSS |
| **Info** | Software-Info | Name, Version, Stand (Abschnitt 9.1) | MUSS |
| | Changelog | Versionshistorie (Abschnitt 9.2) | MUSS |
| | Handbuch | Benutzer- und Administrationshandbuch (Abschnitt 9.3) | MUSS |

| Kennung | Anforderung | Stufe |
|---|---|---|
| TA-S01 | Die Gruppe **Info** ist für **alle angemeldeten Personen** sichtbar, auch ohne Sys-Rechte. Sie erreichen sie zusätzlich über das Profilmenü („Info und Handbuch“). | MUSS |
| TA-S02 | Jede Sys-Seite prüft ihr eigenes Recht auf dem Server. „Sehen“ und „Ändern“ sind getrennte Rechte. | MUSS |
| TA-S03 | Jede Änderung im Sys-Bereich wird im Audit-Protokoll festgehalten (wer, wann, was, vorher/nachher ohne Geheimnisse). | MUSS |

## 6. Organisation und Individualisierung

| Kennung | Anforderung | Stufe |
|---|---|---|
| TA-O01 | Unter **Sys → Organisation** werden Name, Kurzname, Anschrift, Telefon, E-Mail und Website der Organisation gepflegt. Sie erscheinen in Kopfzeile, E-Mails, PDF-Dokumenten und ggf. öffentlichen Seiten (Impressum). | MUSS |
| TA-O02 | Dort wird das **Logo hochgeladen**: PNG, JPEG oder WEBP, höchstens 1 MB, Vorschau vor dem Speichern, Zurücksetzen auf das VAMIREO-Logo. Prüfung von Dateityp (Inhalt, nicht Endung) und Größe auf dem Server. | MUSS |
| TA-O03 | Das Logo erscheint **oben links** in der Kopfzeile, auf der Anmeldeseite, in PDF-Dokumenten und auf Wunsch in E-Mails. Es wird ohne Anmeldung nur dort ausgeliefert, wo es öffentlich gebraucht wird (Anmeldeseite). | MUSS |
| TA-O04 | SVG wird nicht angenommen (eingebettete Skripte). | MUSS |
| TA-O05 | **VAMIREO als Branding:** Das VAMIREO-Produktlogo bleibt unverändert und ist außerhalb der Kopfzeile sichtbar: auf der Anmeldeseite, in Software-Info und Handbuch, als App-Symbol und als „VAMIREO.xyz“ neben dem Organisationslogo. | MUSS |
| TA-O06 | Mehrere Gesellschaften oder Einrichtungen mit eigener Anschrift sind möglich, wenn das Pflichtenheft es verlangt. | KANN |

## 7. Anmeldung, Konten und Rechte

### 7.1 Kontenarten

| Kennung | Anforderung | Stufe |
|---|---|---|
| TA-A01 | Es gibt **AD-Konten** (Anmeldung mit dem Windows-Konto) und **lokale Konten** (Passwort in der Anwendung). Beide sind gleichzeitig möglich. | MUSS |
| TA-A02 | Die Anmeldeseite hat **ein** Formular für AD- und lokale Konten; die Anwendung erkennt am Konto, ob gegen das AD oder lokal geprüft wird. Ist die gemeinsame Anmeldung eingerichtet, gilt TA-SSO02. | MUSS |
| TA-A03 | **Neue Konten haben keine Rechte.** Rollen werden ausschließlich in der Anwendung vergeben, nie aus AD-Gruppen abgeleitet. | MUSS |
| TA-A04 | **Systemadministration hat keine fachlichen Rechte** und kann sich selbst keine Rollen geben. Fachliche und Sys-Rechte sind getrennte Rollen. | MUSS |
| TA-A05 | Ein lokales Konto mit AD-Namen wird nie still übernommen, sondern ausdrücklich „auf AD umgestellt“. | MUSS |

### 7.2 Anbindung an das Active Directory (LDAP)

| Kennung | Anforderung | Stufe |
|---|---|---|
| TA-L01 | Jede Anwendung **muss** an das AD angebunden werden können; die Anbindung ist Teil der Abnahme. | MUSS |
| TA-L02 | **Nur verschlüsselt:** LDAPS (636) oder StartTLS (389). Zertifikat und Hostname werden immer geprüft; die Prüfung ist **nicht abschaltbar**. Eine eigene Zertifizierungsstelle kann hinterlegt werden. | MUSS |
| TA-L03 | Dienstkonto nur mit Leserechten. VAMIREO ändert nichts im AD und speichert keine AD-Passwörter. | MUSS |
| TA-L04 | **Genau eine Zugangsgruppe** je Anwendung (verschachtelte Gruppen werden aufgelöst). Wer nicht Mitglied ist, kann sich nicht anmelden. | MUSS |
| TA-L05 | Zuordnung über `objectGUID`, nicht über den Namen. | MUSS |
| TA-L06 | Die erste Anmeldung legt ein Konto **ohne Rechte** an; zusätzlich kann die Administration Konten aus der Gruppe übernehmen und Rollen „wie Benutzer X“ kopieren. | MUSS |
| TA-L07 | Laufende Sitzungen von AD-Konten werden regelmäßig nachgeprüft (Richtwert 15 Minuten). Ist die Person gesperrt oder nicht mehr in der Gruppe, endet die Sitzung. | MUSS |
| TA-L08 | Fällt das AD aus, bleiben lokale Konten nutzbar. | MUSS |
| TA-L09 | „Verbindung testen“ in Sys → Anbindungen zeigt verständliche Fehlermeldungen (Zertifikat, Hostname, Dienstkonto, Gruppe nicht gefunden). | MUSS |

### 7.3 Lokale Konten und Administration

| Kennung | Anforderung | Stufe |
|---|---|---|
| TA-P01 | **Die Anmeldung als Administration funktioniert immer ohne AD.** Deshalb erhalten nur **lokale Konten** Rollen mit Sys-Rechten. Der Server lehnt es ab, einem AD-Konto eine solche Rolle zuzuweisen, und ein Konto mit Sys-Rechten kann nicht auf AD umgestellt werden. | MUSS |
| TA-P01a | Wer fachlich arbeitet und zugleich administriert, hat zwei Konten: sein AD-Konto für die fachliche Arbeit und ein lokales Administrationskonto (z. B. `admin.mmustermann`). | MUSS |
| TA-P02 | Zwei-Faktor-Verfahren: zeitbasierte Einmalcodes (TOTP nach RFC 6238) mit einer Authenticator-App, dazu 10 Wiederherstellungscodes zur einmaligen Verwendung. Kein SMS-Versand. Ein Code ist nur einmal gültig. | MUSS |
| TA-P03 | Für administrative lokale Konten ist die Zwei-Faktor-Anmeldung **immer eingeschaltet**. Es gibt keine Einstellung, sie abzuschalten, weder für alle noch für einzelne Konten. Wer Sys-Rechte erhält, muss sie bei der nächsten Anmeldung einrichten, bevor er etwas anderes tun kann. | MUSS |
| TA-P04 | Bei der Installation wird ein lokales Erst-Administrationskonto per Skript angelegt (Passwort nur einmal angezeigt, Wechsel und Zwei-Faktor bei der ersten Anmeldung erzwungen). | MUSS |
| TA-P05 | Zwei-Faktor zurücksetzen kann nur eine andere Person mit dem entsprechenden Recht; das wird protokolliert. Notfallweg per Kommandozeile auf dem Server ist dokumentiert. | MUSS |
| TA-P06 | Passwortregeln für lokale Konten: mindestens 12 Zeichen, Prüfung gegen eine mitgelieferte Liste häufiger Passwörter, Argon2id. | MUSS |
| TA-P07 | Zwei-Faktor für lokale Konten **ohne** Sys-Rechte ist freiwillig einrichtbar. | KANN |

### 7.4 Sitzungen und Rechteprüfung

| Kennung | Anforderung | Stufe |
|---|---|---|
| TA-R01 | Sitzungs-Cookie `HttpOnly`, `Secure`, `SameSite=Strict`; Schutz gegen CSRF; Abmeldung nach Inaktivität (Richtwert 30 Minuten, einstellbar). | MUSS |
| TA-R02 | Begrenzung von Anmeldeversuchen je Konto und Adresse, mit verständlicher Meldung. | MUSS |
| TA-R03 | **Jede fachliche Aktion wird auf dem Server autorisiert** (Recht und Geltungsbereich, objektbezogen). Ein automatischer Test schlägt fehl, wenn ein Endpunkt ohne Rechteprüfung hinzukommt. | MUSS |
| TA-R04 | An- und Abmeldungen, fehlgeschlagene Anmeldungen und Rechteänderungen werden protokolliert. | MUSS |

### 7.5 Gemeinsame Anmeldung über alle Anwendungen (Single Sign-on)

Weil alle Anwendungen gegen dasselbe AD prüfen, sind Benutzername und Passwort überall gleich.
Ziel ist, dass man sich **einmal** anmeldet und dann zwischen allen VAMIREO-Anwendungen wechseln kann,
ohne sich erneut anzumelden. Geprüfte Wege:

| Weg | So funktioniert es | Vorteile | Nachteile |
|---|---|---|---|
| **A: Windows-Anmeldung** (Kerberos, „integrierte Windows-Authentifizierung“) | Der Browser meldet die Person mit ihrer Windows-Anmeldung an. | auf Domänen-PCs keine Eingabe | nur auf Windows-PCs in der Domäne und im internen Netz; nicht auf Smartphones, Tablets und der App |
| **B: Zentraler Anmeldedienst** (selbst gehostet, Standard OpenID Connect) | Ein eigener Dienst prüft gegen das AD. Wer dort angemeldet ist, ist in allen Anwendungen angemeldet; Abmelden wirkt überall. | alle Geräte und die App; Anmeldung und Regeln an einer Stelle | zusätzlicher Dienst, der betrieben, gesichert und aktualisiert werden muss |

**Festlegung:** Weg **B**. Der zentrale Anmeldedienst („VAMIREO-Anmeldedienst“) ist ein eigenes, eigenständig
betriebenes Projekt. Weg A kann der Anmeldedienst zusätzlich anbieten, damit Domänen-PCs ohne Eingabe
angemeldet werden (TA-SSO12).

**Anforderungen an jede Anwendung**

| Kennung | Anforderung | Stufe |
|---|---|---|
| TA-SSO01 | Jede Anwendung unterstützt die Anmeldung über den VAMIREO-Anmeldedienst mit **OpenID Connect** (Authorization Code Flow mit PKCE). Sie wird in Sys → Anbindungen → „Gemeinsame Anmeldung“ eingerichtet (Adresse des Anmeldedienstes, Client-Kennung; das Client-Geheimnis steht nur in der `.env`) und hat einen Verbindungstest. | MUSS |
| TA-SSO02 | Ist die gemeinsame Anmeldung eingerichtet, zeigt die Anmeldeseite „Mit VAMIREO-Konto anmelden“ als Hauptweg. Darunter bleibt die **lokale Anmeldung**, ausdrücklich für die Administration. | MUSS |
| TA-SSO03 | **Die Administration bleibt lokal:** Die lokale Anmeldung mit Zwei-Faktor funktioniert in jeder Anwendung immer, auch wenn der Anmeldedienst ausfällt (TA-P01). Über den Anmeldedienst angemeldete Konten erhalten keine Sys-Rechte. | MUSS |
| TA-SSO04 | Tokens verarbeitet nur das Backend. Der Browser erhält ausschließlich das Sitzungs-Cookie der Anwendung (TA-R01); keine Tokens im Browser-Speicher. | MUSS |
| TA-SSO05 | Das Backend prüft Signatur, Aussteller, Empfänger, Gültigkeit und `nonce` der Tokens. Die Verbindung zum Anmeldedienst ist verschlüsselt, das Zertifikat wird geprüft (eigene CA möglich); die Prüfung ist nicht abschaltbar. | MUSS |
| TA-SSO06 | Zuordnung des Kontos über die unveränderliche AD-Kennung (`objectGUID`), die der Anmeldedienst mitliefert. Ein Konto, das sich bisher direkt über LDAP angemeldet hat, wird automatisch dasselbe Konto (TA-L05). | MUSS |
| TA-SSO07 | **Zugang je Anwendung:** Die Anwendung prüft weiter **ihre eine Zugangsgruppe** (TA-L04), anhand der Gruppen, die der Anmeldedienst mitliefert. Wer angemeldet, aber nicht in der Gruppe ist, erhält eine verständliche Meldung. | MUSS |
| TA-SSO08 | **Rollen und Rechte bleiben in der Anwendung.** Der Anmeldedienst sagt nur, wer jemand ist, nicht was er darf (TA-A03). | MUSS |
| TA-SSO09 | **Gemeinsames Abmelden:** Abmelden in einer Anwendung meldet beim Anmeldedienst und damit in allen Anwendungen ab (Front-Channel- bzw. Back-Channel-Logout). Sperrt der Anmeldedienst eine Person, enden ihre Sitzungen spätestens nach der Nachprüffrist (TA-L07). | MUSS |
| TA-SSO10 | Die direkte LDAP-Anmeldung (Abschnitt 7.2) bleibt einbaubar. Sie ist ausgeschaltet, solange die gemeinsame Anmeldung aktiv ist, und lässt sich bei einem längeren Ausfall des Anmeldedienstes von der Administration wieder einschalten (protokolliert). | SOLL |
| TA-SSO11 | Ohne eingerichteten Anmeldedienst arbeitet die Anwendung wie bisher mit direkter LDAP-Anmeldung. | MUSS |

**Anforderungen an den VAMIREO-Anmeldedienst**

| Kennung | Anforderung | Stufe |
|---|---|---|
| TA-SSO12 | Selbst gehostet als eigener Docker-Compose-Stack; vorgeschlagene Software: **Keycloak** (Open Source, Apache-2.0, OpenID Connect, AD-Anbindung, optional Kerberos für Domänen-PCs). | MUSS |
| TA-SSO13 | Anbindung an das AD nur lesend und verschlüsselt (LDAPS/StartTLS mit Zertifikatsprüfung), keine Passwörter im Anmeldedienst gespeichert, keine Änderungen im AD. | MUSS |
| TA-SSO14 | Anmeldeseite im VAMIREO-Erscheinungsbild mit Organisationslogo, ohne externe Schriften oder Skripte (TA-G02), barrierefrei (TA-G08), auf Deutsch. | MUSS |
| TA-SSO15 | Jede Anwendung ist ein eigener Client mit eigenem Geheimnis und fest eingetragenen Rücksprungadressen. | MUSS |
| TA-SSO16 | Sitzungsdauer und Inaktivitätsgrenze zentral einstellbar (Richtwert: 30 Minuten Inaktivität, 10 Stunden höchstens); Begrenzung von Anmeldeversuchen. | MUSS |
| TA-SSO17 | Ereignisprotokoll (Anmeldungen, Fehlversuche, Abmeldungen) ohne Passwörter; Backup, Update und Wiederherstellung wie bei jeder VAMIREO-Anwendung (TA-B05, TA-B06). | MUSS |
| TA-SSO18 | Zwei-Faktor-Anmeldung für AD-Konten im Anmeldedienst ist möglich, aber nicht vorgegeben. | KANN |

### 7.5.1 Erste Stufe: Windows-Anmeldung direkt in der Anwendung

Auf den Windows-Terminalservern und Domänen-PCs ist der Benutzer bereits mit seinem AD-Konto
angemeldet. Bis der zentrale Anmeldedienst (Weg B) läuft, prüft **jede Anwendung das Kerberos-Ticket
selbst** (Weg A, ohne zusätzlichen Dienst). Damit entfällt dort die Eingabe von Benutzername und
Passwort in allen Anwendungen, die das umsetzen. Auf Smartphones, Tablets und Geräten außerhalb der
Domäne bleibt die Anmeldung mit Benutzername und Passwort. Umgesetzt erstmals in VAMIREO.recruiting
0.5.5 (Administrationshandbuch dort §5.1).

| Kennung | Anforderung | Stufe |
|---|---|---|
| TA-SSO19 | Die Anwendung nimmt die Windows-Anmeldung über **SPNEGO/Kerberos** an (HTTP-Header `Authorization: Negotiate`). Die Prüfung macht das Backend mit einer **Keytab** des Dienstkontos (SPN `HTTP/<Hostname der Anwendung>`); die Keytab liegt als Docker-Secret vor, nie im Repository oder in der Datenbank. | MUSS (für Anwendungen in der Terminalserver-Umgebung) |
| TA-SSO20 | **Nur Kerberos mit AES** (Verschlüsselungstypen 17/18 oder neuer). NTLM wird abgelehnt; RC4/DES-Einträge in der Keytab werden in Sys als Problem angezeigt. | MUSS |
| TA-SSO21 | Es gelten dieselben Regeln wie bei der LDAP-Anmeldung: Bereich (Realm) passt zur Einrichtung, Konto im AD aktiv, Mitglied der **einen Zugangsgruppe** (TA-L04), Kontoanlage ohne Rechte beim ersten Mal, Nachprüfung laufender Sitzungen (TA-L07). Das Ticket ersetzt nur die Passworteingabe. | MUSS |
| TA-SSO22 | Wiederverwendete Tickets werden erkannt und abgewiesen (Replay-Schutz in der Datenbank, zusätzlich zur Kerberos-Bibliothek). | MUSS |
| TA-SSO23 | Über die Windows-Anmeldung angemeldete Konten erhalten **keine Sys-Rechte** (TA-P01, TA-SSO03). Die lokale Anmeldung mit Zwei-Faktor bleibt auf der Anmeldeseite immer erreichbar. | MUSS |
| TA-SSO24 | Einrichtung in Sys bei der AD-Anbindung: ein/aus, Kerberos-Bereich, automatische Anmeldung ein/aus; Statusanzeige der Keytab (Dienstprinzipal, Schlüsselversion, Verschlüsselungstyp) **ohne Schlüssel**; verständliche Hinweise bei Problemen. Ohne Einrichtung ist die Funktion unsichtbar und der Endpunkt antwortet mit 404. | MUSS |
| TA-SSO25 | Die Anmeldeseite versucht die Windows-Anmeldung automatisch, wenn eingeschaltet; nach bewusstem Abmelden **nicht** sofort wieder. Die Schaltfläche „Mit Windows-Anmeldung anmelden“ steht zusätzlich zur Verfügung. Schlägt die Anmeldung fehl, erscheint ohne Wartezeit die normale Anmeldung. | MUSS |
| TA-SSO26 | Der Endpunkt ist gegen Anmeldung von fremden Seiten geschützt (eigener Kopf `X-VAMIREO-Login`, sonst 400) und unterliegt der Anmeldebremse. Jede Anmeldung wird mit der Anmeldeart im Audit-Protokoll festgehalten. | MUSS |
| TA-SSO27 | Die Browser-Einstellungen für die Terminalserver und Domänen-PCs werden per Gruppenrichtlinie verteilt (Edge/Chrome: `AuthServerAllowlist`, Intranetzone; Firefox: `network.negotiate-auth.trusted-uris`) und im Administrationshandbuch der Anwendung beschrieben. | MUSS |

Kommt der zentrale Anmeldedienst (Weg B), übernimmt er die Windows-Anmeldung (TA-SSO12); die
Anwendungen können ihre eigene Kerberos-Prüfung dann abschalten.

### 7.6 Profilbild

| Kennung | Anforderung | Stufe |
|---|---|---|
| TA-I01 | Jede Person lädt ihr Profilbild selbst hoch (PNG, JPEG, WEBP, höchstens 1 MB) oder löscht es. Kein Abgleich mit dem AD-Feld `thumbnailPhoto`. | MUSS |
| TA-I02 | Andere angemeldete Personen dürfen das Bild sehen, z. B. bei Zuständigkeiten. | MUSS |

## 8. E-Mail-Versand

Der E-Mail-Versand ist ein **zentraler Dienst** jeder Anwendung. Der Anwendungsbereich nutzt ihn, statt
selbst Mails zu verschicken.

| Kennung | Anforderung | Stufe |
|---|---|---|
| TA-M01 | **Sys → Anbindungen → E-Mail-Versand:** Server, Port, Verschlüsselung (STARTTLS oder SMTPS, Zertifikat geprüft, eigene CA möglich), Benutzer und Passwort (verschlüsselt gespeichert), Absenderadresse und -name, Antwortadresse, Schalter „Versand aktiv“. | MUSS |
| TA-M02 | „Testmail senden“ an eine frei eingegebene Adresse mit verständlicher Fehlermeldung. | MUSS |
| TA-M03 | **Ausgangswarteschlange:** Mails werden in der Datenbank abgelegt und vom Worker versendet; bei Fehlern automatische Wiederholung mit wachsendem Abstand, danach Status „fehlgeschlagen“ und Hinweis an die Administration. | MUSS |
| TA-M04 | **Schnittstelle für den Anwendungsbereich:** eine Dienstfunktion, z. B. `queue_mail(template_key, recipient, context, related_object)`. Der Anwendungsbereich ruft nur diese auf; er baut keine eigene SMTP-Verbindung. | MUSS |
| TA-M05 | **Vorlagen** mit Betreff und Text, Platzhaltern und Vorschau; pflegbar in Sys. Platzhalterwerte werden maskiert. | MUSS |
| TA-M06 | **Versandprotokoll** (Empfänger, Vorlage, Zeitpunkt, Status, Fehlermeldung) mit Filter; erneut senden möglich. Inhalte mit personenbezogenen Daten sind nur mit Recht sichtbar. | MUSS |
| TA-M07 | **Update-Mitteilung:** Nach dem Einspielen einer neuen Version erhalten alle aktiven Personen mit E-Mail-Adresse einmalig die Änderungen aus dem Changelog. Abschaltbar in Sys → Einstellungen. | MUSS |
| TA-M08 | Benachrichtigungen aus dem Anwendungsbereich (z. B. bei Zuweisung) können zusätzlich per E-Mail gehen; jede Person kann das in den Benutzereinstellungen je Art an- und abschalten. Links in Mails führen zur Anwendung (öffentliche Basisadresse in Sys → Einstellungen). | MUSS |
| TA-M09 | Tests nutzen einen Testmailserver (Mailpit); solche Tests sind im Testreport als Simulation gekennzeichnet. | MUSS |
| TA-M10 | Empfang aus einem Postfach (IMAP) gibt es nur, wenn das Pflichtenheft es verlangt; dann nur verschlüsselt (IMAPS oder STARTTLS) mit geprüftem Zertifikat. | KANN |

## 9. Software-Info, Changelog und Handbuch

### 9.1 Software-Info

| Kennung | Anforderung | Stufe |
|---|---|---|
| TA-SI01 | Zeigt: Anwendungsname mit Produktlogo, **Version (Release-Stand)** mit Datum, Status (z. B. „Entwicklungsstand – nicht produktionsbereit“), Hersteller und Helpdesk, Lizenz, Versionen der Komponenten (Backend, Frontend, Datenbank-Schema). | MUSS |
| TA-SI02 | Version und Stand kommen aus der laufenden Anwendung (Datei `VERSION` und Build-Information), nie aus festem Text. Frontend und Backend melden ihre Version; weichen sie ab, zeigt die Seite einen Hinweis. | MUSS |

### 9.2 Changelog

| Kennung | Anforderung | Stufe |
|---|---|---|
| TA-C01 | Die Seite **Changelog** zeigt `CHANGELOG.md` der laufenden Version, neueste Version oben, aufklappbar je Version. | MUSS |
| TA-C02 | `CHANGELOG.md` ist die **einzige Quelle**: Software-Info, Changelog-Seite und Update-Mitteilung (TA-M07) lesen daraus. | MUSS |
| TA-C03 | Changelog-Texte sind für Mitarbeitende verständlich. Technische Details stehen in einem eigenen Unterabschnitt „Technik“, der in der Update-Mitteilung entfällt. | SOLL |

### 9.3 Handbuch

| Kennung | Anforderung | Stufe |
|---|---|---|
| TA-H01 | Zwei Handbücher als Markdown im Repository: `docs/BENUTZERHANDBUCH.md` und `docs/ADMINISTRATION.md`. | MUSS |
| TA-H02 | **Passt sich automatisch an:** Die Handbücher werden beim Bauen in die Anwendung übernommen. Die Anwendung zeigt immer genau das Handbuch ihrer **laufenden** Version; Versionsnummer und Stand stehen im Kopf des Handbuchs. | MUSS |
| TA-H03 | **Pflicht zur Fortschreibung:** Jede Änderung an Bedienung oder Administration ändert im **selben** Commit das Handbuch. Die CI weist darauf hin, wenn Seiten oder Menüpunkte geändert wurden, das Handbuch aber nicht. | MUSS |
| TA-H04 | **Durchsuchbar:** Suchfeld über dem Handbuch mit Volltextsuche (ohne externe Dienste), Trefferliste mit Abschnitt, Hervorhebung der Treffer im Text, Sprung zum Treffer. | MUSS |
| TA-H05 | **Inhaltsverzeichnis** mit Sprungmarken; jeder Abschnitt hat eine feste Adresse, die man verlinken kann. | MUSS |
| TA-H06 | **Druckbar:** Schaltfläche „Drucken / als PDF speichern“. Ein Druck-Stylesheet blendet Kopfzeile und Navigation aus, druckt Inhaltsverzeichnis, Versionsnummer, Datum und Seitenzahlen und bricht Tabellen und Bilder sauber um. Wahlweise das ganze Handbuch oder ein Kapitel. | MUSS |
| TA-H07 | **Hilfe im Kontext:** Seiten können über ein „?“ direkt auf ihren Handbuchabschnitt verweisen. Ein Test prüft, dass alle Verweise auf existierende Abschnitte zeigen. | SOLL |
| TA-H08 | Bildschirmfotos im Handbuch zeigen nur fiktive Daten und werden per Skript (Playwright) erzeugt, damit sie bei Änderungen neu entstehen. | SOLL |
| TA-H09 | Das Administrationshandbuch ist nur mit Sys-Rechten sichtbar. | SOLL |

## 10. Web und App (PWA)

Jede Anwendung läuft im Browser und lässt sich auf Smartphone, Tablet und PC **als App installieren**
(Progressive Web App). Eine Veröffentlichung in App Stores ist nicht vorgesehen.

| Kennung | Anforderung | Stufe |
|---|---|---|
| TA-W01 | `manifest.webmanifest` mit Name, Kurzname, `display: standalone`, Start-Adresse, Themenfarbe (Navigationsfarbe), Symbolen 192 px, 512 px und „maskable“ sowie `apple-touch-icon`. | MUSS |
| TA-W02 | Service Worker: speichert nur die **Programmdateien** (HTML, JS, CSS, Symbole) zwischen, **keine** API-Antworten und keine personenbezogenen Daten. Ohne Verbindung erscheint eine Seite „Keine Verbindung“. | MUSS |
| TA-W03 | **Neue Version:** Erkennt die App eine neue Version, zeigt sie „Neue Version verfügbar – neu laden“. Programmdateien verschiedener Versionen werden nie gemischt. | MUSS |
| TA-W04 | Installation getestet auf Android (Chrome), iOS/iPadOS (Safari, „Zum Home-Bildschirm“) und Windows/macOS (Chrome/Edge). Eine kurze Anleitung steht im Benutzerhandbuch. | MUSS |
| TA-W05 | Die installierte App nutzt dieselbe Anmeldung und Sitzung wie die Webversion; die Zwei-Faktor-Anmeldung funktioniert in beiden. | MUSS |
| TA-W06 | Eingabe ohne Verbindung (Offline-Erfassung) gibt es nur, wenn das Pflichtenheft es verlangt; dann verschlüsselt auf dem Gerät (Vorbild: Schnelldokumentation in VAMIREO.doku, ADR 0007). | KANN |
| TA-W07 | Kamera-Zugriff (z. B. QR-Codes) nur auf ausdrückliche Aktion und ohne externe Bibliotheken aus dem Netz. | KANN |

## 11. Benachrichtigungen

| Kennung | Anforderung | Stufe |
|---|---|---|
| TA-BN01 | Benachrichtigungen werden auf dem Server gespeichert (Person, Art, Text, Verweis, gelesen am) und über die Glocke angezeigt. | MUSS |
| TA-BN02 | Der Text einer Benachrichtigung enthält nur so viele personenbezogene Daten wie nötig. Nach dem Öffnen gelten die normalen Rechte des Vorgangs. | MUSS |
| TA-BN03 | Gelesene Benachrichtigungen werden nach einer einstellbaren Frist gelöscht (Richtwert 90 Tage). | SOLL |
| TA-BN04 | Push-Benachrichtigungen aufs Gerät (Web Push) gibt es **nicht**; sie würden über die Server von Google, Apple oder Mozilla laufen (TA-G02). Benachrichtigungen außerhalb der Anwendung gehen klassisch per E-Mail (TA-M08). | MUSS |

## 12. Sicherheit und Datenschutz

| Kennung | Anforderung | Stufe |
|---|---|---|
| TA-X01 | Sicherheits-Header: Content-Security-Policy nur mit eigener Herkunft (`default-src 'self'`), HSTS, `X-Content-Type-Options`, `Referrer-Policy`, `Permissions-Policy`, kein Einbetten in fremde Seiten. | MUSS |
| TA-X02 | Uploads: Typprüfung nach Inhalt, Größenbegrenzung, Virenprüfung (ClamAV), Quarantäne bei Befund. | MUSS |
| TA-X03 | HTML aus Editoren wird auf dem Server bereinigt (Positivliste). | MUSS |
| TA-X04 | Audit-Protokoll unveränderlich (nur anfügen), Aufbewahrung einstellbar, ohne Geheimnisse. | MUSS |
| TA-X05 | Technische Logs ohne personenbezogene Daten, in JSON, mit Anfrage-Kennung. | MUSS |
| TA-X06 | Datenschutz-Dokumentation je Anwendung: Verarbeitungsverzeichnis-Beitrag, TOM, Löschkonzept; bei Bedarf DSFA. | MUSS |
| TA-X07 | Vor der Freigabe: automatischer Schwachstellenscan der laufenden Anwendung (OWASP ZAP) und Prüfung der Rechte für jeden Endpunkt. | MUSS |

## 13. Qualität und Dokumentation

### 13.1 Tests und CI

| Kennung | Anforderung | Stufe |
|---|---|---|
| TA-T01 | CI-Jobs: Backend (Lint, Typen, Tests mit echter PostgreSQL), Frontend (Lint, Typen, Tests, Build), Images (Bau und Trivy-Scan), Browser-Tests (Playwright mit axe, hell und dunkel). | MUSS |
| TA-T02 | Pflichttests der Grundausstattung: Rechteabdeckung aller Endpunkte, Admin ohne fachliche Rechte, neue Konten ohne Rechte, LDAP gegen ein Test-AD (Zertifikat ungültig, falscher Hostname, nicht in Gruppe), Zwei-Faktor-Pflicht und Einmaligkeit der Codes, E-Mail-Warteschlange mit Wiederholung, Logo-Upload, Handbuchsuche, PWA-Manifest und Service Worker. | MUSS |
| TA-T03 | Nicht ausgeführte Tests werden nie als bestanden ausgewiesen; Simulationen (Test-AD, Mailpit, Test-IMAP) werden gekennzeichnet. | MUSS |

### 13.2 Dokumente je Anwendung

| Dokument | Inhalt |
|---|---|
| `docs/PFLICHTENHEFT_<Anwendung>.md` | Fachliche Anforderungen |
| `docs/ARCHITEKTUR.md` | Aufbau, Abweichungen von diesem Dokument, Navigationsfarbe |
| `docs/DATENMODELL.md` | Tabellen und Beziehungen |
| `docs/ROLLEN_RECHTE.md` | Rollen, Rechte, Geltungsbereiche |
| `docs/ENTWICKLUNGSPLAN.md` | Phasen und aktueller Projektstatus |
| `docs/ANFORDERUNGSMATRIX.md` | Anforderung → Umsetzung → Test (auch alle `TA-…` aus diesem Dokument) |
| `docs/TESTPLAN.md`, `docs/TESTREPORT.md` | Testkonzept und Ergebnisse je Version |
| `docs/OFFENE_ENTSCHEIDUNGEN.md` | Entscheidungen des Auftraggebers, offen und getroffen |
| `docs/INSTALLATION.md`, `docs/ADMINISTRATION.md`, `docs/BENUTZERHANDBUCH.md` | Betrieb und Bedienung |
| `CHANGELOG.md`, `VERSION`, `README.md`, `CLAUDE.md` | Versionen und Arbeitsregeln |

## 14. Repository-Vorlage

```text
vamireo-<name>/
├── VERSION
├── CHANGELOG.md
├── README.md
├── CLAUDE.md                 Arbeitsregeln (übernimmt die MUSS-Regeln dieses Dokuments)
├── compose.yaml              Produktion
├── compose.test.yaml         Test-Stack (Test-AD, Mailpit)
├── .env.example
├── scripts/                  install, update, backup, restore, uninstall, create-admin
├── assets/branding/          VAMIREO-Produktlogo (unverändert)
├── backend/
│   ├── app/
│   │   ├── api/              Router (dünn)
│   │   ├── authz/            Rechte und Policies
│   │   ├── services/         Fachlogik, mail_outbox, ldap, settings, notifications
│   │   ├── models/
│   │   └── workers/          Versand, Zeitpläne
│   ├── migrations/
│   └── tests/
├── frontend/
│   ├── public/               manifest.webmanifest, sw.js, Symbole
│   └── src/
│       ├── components/shell/ Kopfzeile, Navigation, Theme
│       ├── pages/sys/        Pflichtseiten des Sys-Bereichs
│       └── pages/info/       Software-Info, Changelog, Handbuch
├── e2e/                      Playwright mit axe
└── docs/                     siehe 13.2
```

| Kennung | Anforderung | Stufe |
|---|---|---|
| TA-Z01 | Die Grundausstattung (Schale, Sys-Pflichtseiten, Anmeldung, E-Mail, Info, PWA) wird **nicht neu geschrieben**, sondern aus der jeweils aktuellen Vorlage übernommen. Verbesserungen fließen in die Vorlage zurück. | SOLL |

## 15. Checkliste Grundausstattung (Abnahme jeder neuen Anwendung)

- [ ] Kopfzeile: Organisationslogo links, Glocke, Zahnrad, Profilbild rechts (TA-K01–K05)
- [ ] Navigation: Reiter Anwendung | sys, aufklappbare Gruppen, Rechte, einklappbar, mobil als Schublade (TA-N01–N05)
- [ ] Navigationsfarbe festgelegt, Kontrast gemessen und dokumentiert (TA-F01–F04)
- [ ] Links zu anderen VAMIREO-Anwendungen pflegbar (TA-Q01–Q04)
- [ ] Sys-Pflichtgliederung vollständig (Abschnitt 5.1)
- [ ] Organisation mit Logo-Upload (TA-O01–O05)
- [ ] AD-Anbindung mit geprüftem Zertifikat, eine Zugangsgruppe, Verbindungstest (TA-L01–L09)
- [ ] Gemeinsame Anmeldung über den VAMIREO-Anmeldedienst einrichtbar, lokale Administration unabhängig davon (TA-SSO01–SSO11)
- [ ] Windows-Anmeldung (Kerberos) für Terminalserver und Domänen-PCs, nur AES, ohne Sys-Rechte (TA-SSO19–SSO27)
- [ ] Lokale Administration mit nicht abschaltbarer Zwei-Faktor-Anmeldung (TA-P01–P06)
- [ ] E-Mail-Versand mit Warteschlange, Vorlagen, Protokoll und Schnittstelle für den Anwendungsbereich (TA-M01–M09)
- [ ] Software-Info mit Release-Stand, Changelog, Handbuch durchsuchbar und druckbar (Abschnitt 9)
- [ ] Als App installierbar auf Android, iOS und PC (TA-W01–W05)
- [ ] Sicherheits-Header, Uploads, Audit-Protokoll (Abschnitt 12)
- [ ] CI grün, Pflichttests vorhanden, Testreport ehrlich (Abschnitt 13)

## 16. Abgleich mit den bestehenden Anwendungen

### 16.1 Stand der Grundausstattung (11.12.2026, recruiting mit 0.5.5 nachgeführt)

| Anforderung | VAMIREO.recruiting 0.5.5 | VAMIREO (doku, project, erp, sys) 0.37.5 |
|---|---|---|
| Kopfzeile mit Glocke, Zahnrad, Profilbild | vorhanden | vorhanden |
| Linke Navigation mit Reitern und Klappgruppen | vorhanden (recruiting \| sys) | vorhanden (Reiter je Modul, sys ist ein Modul) |
| Organisationslogo oben links, Upload in Sys → Organisation | vorhanden (seit 0.5.5 unter Organisation) | Upload unter Organisation, Nutzung für Berichte |
| Links zu anderen Anwendungen | drei feste Felder (doku, erp, project) | Module im selben System; kein Link zu recruiting |
| AD-Anbindung mit Zertifikatsprüfung | vorhanden, beim Auftraggeber bestätigt | vorhanden (ADR 0011), gegen das echte AD noch nicht erprobt |
| Lokale Administration mit Zwei-Faktor | vorhanden, nicht abschaltbar (seit 0.5.5) | **fehlt** (laut README vor 1.0.0 offen) |
| Gemeinsame Anmeldung (OpenID Connect) | fehlt | fehlt |
| Windows-Anmeldung (Kerberos, Abschnitt 7.5.1) | vorhanden (seit 0.5.5; geprüft gegen ein Test-AD, Test auf dem Terminalserver ausstehend) | fehlt |
| Lizenz GPL v3 | GPL v3 (OE-29 entschieden) | GPL v3 oder später |
| Sys-Rechte nur für lokale Konten | erzwungen (seit 0.5.5) | nicht erzwungen |
| Technik nach Muster recruiting | Muster | PostgreSQL 16, React 18, eigene Jobtabelle statt Celery |
| E-Mail-Versand für den Anwendungsbereich | vorhanden (Warteschlange, Vorlagen, Protokoll) | vorhanden (ADR 0008, Worker) |
| Software-Info mit Version und Changelog | vorhanden | vorhanden |
| Handbuch automatisch aktuell | ja (aus `docs/` beim Bau) | ja (aus `handbuch.md` beim Bau) |
| Handbuch durchsuchbar | ja (seit 0.5.5, über beide Handbücher) | nur über den PDF-Betrachter |
| Handbuch druckbar | ja (seit 0.5.5, Druckansicht, „Als PDF speichern“) | ja (PDF mit Inhaltsverzeichnis) |
| Als App installierbar (PWA) | ja (seit 0.5.5; Manifest, Service Worker, Offline-Hinweis; keine Offline-Erfassung) | ja (Manifest, Service Worker, Offline-Erfassung) |

**Folgerung:** VAMIREO.recruiting erfüllt die Grundausstattung mit 0.5.5 bis auf die gemeinsame
Anmeldung über den zentralen Anmeldedienst (TA-OE-11) und die Linkliste zu anderen Anwendungen in
freier Form (dort drei feste Felder). Für das VAMIREO-Gesamtsystem fehlt vor allem die
Zwei-Faktor-Anmeldung. Ein Umstieg des Gesamtsystems auf die Technik von recruiting ist nicht verlangt
(TA-OE-09 gilt für neue Anwendungen). Die Angleichung wird je Anwendung im Entwicklungsplan eingeplant.

### 16.2 Vergebene Navigationsfarben

| Anwendung | Farbe | Hinweis |
|---|---|---|
| VAMIREO.recruiting | Petrol | siehe `docs/ARCHITEKTUR.md` der Anwendung |
| VAMIREO (doku, project, erp, sys) | Lebenshilfe-Blau `#0069B4` als Grundfarbe, Farbschema je Modul | siehe `docs/architecture.md` |

## 17. Entscheidungen und offene Punkte

| Nr. | Frage | Stand |
|---|---|---|
| TA-OE-01 | Dürfen AD-Konten Sys-Rechte erhalten? | **Entschieden 11.12.2026:** Nein. Die Anmeldung als Administration muss immer ohne AD funktionieren (TA-P01). |
| TA-OE-02 | Ist die Zwei-Faktor-Pflicht für Administration abschaltbar? | **Entschieden 11.12.2026:** Nein, für administrative lokale Konten immer eingeschaltet (TA-P03). |
| TA-OE-03 | Organisationslogo oder VAMIREO-Logo oben links? | **Entschieden 11.12.2026:** Oben links austauschbar (Organisationslogo), VAMIREO sonst sichtbar als Branding (TA-K01, TA-O05). |
| TA-OE-04 | Gemeinsame Anmeldung (Single Sign-on) über alle Anwendungen? | **Entschieden 11.12.2026:** Ja, als Anforderung über einen zentralen Anmeldedienst mit OpenID Connect (Abschnitt 7.5). Die lokale Administration bleibt in jeder Anwendung. |
| TA-OE-05 | Eigenständige Anwendungen oder Module eines Gesamtsystems? | **Entschieden 11.12.2026:** Eigenständig, um Konflikte zwischen den Anwendungen zu vermeiden (TA-G03). |
| TA-OE-06 | Handbuch zusätzlich als fertige PDF-Datei? | Vorschlag: Drucken bzw. „als PDF speichern“ aus dem Browser reicht (TA-H06). So umgesetzt in recruiting 0.5.5. |
| TA-OE-07 | Navigationsfarbe nachträglich in Sys änderbar? | Vorschlag: nein, fest je Anwendung (TA-F01). |
| TA-OE-08 | Einheitliche Lizenz? | **Entschieden 11.12.2026:** GNU GPL v3 für alle Anwendungen (TA-G11); VAMIREO.sys von GPL v2 auf v3 umgestellt. |
| TA-OE-09 | Welcher Technologie-Stand für neue Anwendungen? | **Entschieden 11.12.2026:** Muster von VAMIREO.recruiting (Abschnitt 2.1). |
| TA-OE-10 | Push-Benachrichtigungen aufs Smartphone? | **Entschieden 11.12.2026:** Nein, klassisch per E-Mail (TA-BN04). |
| TA-OE-11 | Einzelheiten zum VAMIREO-Anmeldedienst: Software (Vorschlag Keycloak), eigenes Repository, Adresse (z. B. `anmeldung.<domäne>`), Zeitpunkt der Einführung und welche Anwendungen zuerst angebunden werden. | **Offen.** Vorschlag: eigenes Repository `VAMIREO.login`; Einführung, sobald zwei Anwendungen im Echtbetrieb sind; zuerst VAMIREO.recruiting. |
| TA-OE-12 | Windows-Anmeldung in der Terminalserver-Umgebung? | **Entschieden 11.12.2026:** Ja, als erste Stufe direkt in der Anwendung über Kerberos (Abschnitt 7.5.1), zuerst in VAMIREO.recruiting 0.5.5. Der zentrale Anmeldedienst bleibt das Ziel (TA-OE-11). |
