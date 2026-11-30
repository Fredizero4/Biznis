# BüroPilot: MVP-Design

Stand: 2026-11-30. Gesammelt aus dem Startup-Konzept und dem Brainstorming.

Legende: **[Entschieden]** gilt verbindlich. **[Konzept]** stammt aus dem Startup-Konzept. **[Vorschlag]** ist ein Entwurf, der begründet hinterfragt werden darf. **[Offen]** ist noch nicht entschieden.

## 1. Zweck und Vorgehen

- [Entschieden] Der MVP validiert Geschäftsmodell und Idee und holt Feedback von möglichen Kunden. Er ist ein Test und keine erste Produktversion.
- [Entschieden] Stufenweise: Stufe 1 ist eine Demo mit Beispielrechnungen. Stufe 2 arbeitet mit echten Rechnungen, aber nur bei Betrieben, die zugesagt haben.
- [Entschieden] Der MVP wird selbst in VS Code gebaut.
- [Vorschlag] Beide Stufen laufen im selben Aufbau. Stufe 1 nutzt einen Demo-Mandanten mit Beispielrechnungen und abgeschaltetem Mail-Eingang. Stufe 2 schaltet echte Mandanten und den Mail-Eingang dazu.
- [Vorschlag] Erfolg heißt: verbindliche Zusagen und Zahlungsbereitschaft sowie Erkenntnisse zu Vertrauen und Alltagstauglichkeit, nicht Nutzerzahlen.
- [Vorschlag] Nicht-Ziele: Skalierung, Self-Service-Anmeldung, Abrechnung, viele Integrationen, mobile App, DATEV-Anbindung, Ausgangsrechnungen.
- [Vorschlag] Die Schutzlogik darf nicht dünn sein. Eine durchgerutschte falsche IBAN beendet den Test.

## 2. MVP-Umfang

- [Konzept] Eingangsrechnungen empfangen, prüfen, Zahlungsentwurf erstellen, zur Freigabe vorlegen, Status verfolgen, exportieren.
- [Konzept] Keine eigene Zahlungsauslösung. Die Bank autorisiert, im Online-Banking des Betriebs.
- [Konzept] Sicherheitsregel: KI erkennt und empfiehlt. Ein deterministischer Policy-Service prüft Beträge, Rollen, Bankverbindung und Zustände. Ein berechtigter Mensch genehmigt. Die Bank autorisiert und zahlt.

## 3. Systemarchitektur [Vorschlag]

Ein modularer Monolith mit Worker-Prozess, kein Multi-Agenten-System. Mail-Eingang und Extraktion verarbeiten Fremddokumente und gelten als nicht vertrauenswürdig. Alles dahinter ist deterministischer Code.

```mermaid
flowchart TD
    subgraph BP["BüroPilot (EU-Hosting)"]
        Mail["Mail-Eingang (Adresse pro Betrieb)"] --> Extraktion["Extraktion (Parser, KI-Aufruf)"]
        Extraktion <--> KI[("KI-Anbieter (extern, ohne Tools)")]
        Extraktion --> API["API mit Policy-Engine"]
        Web["Web-App (Inbox und Freigabe)"] <--> API
        API --> Export["Export (CSV, SEPA-Datei)"]
        API <--> DB[("Postgres und Dateispeicher")]
    end
    Lieferant["Lieferant"] -->|E-Mail| Mail
    Betrieb["Betrieb"] <--> Web
    Export --> Steuerberater["Steuerberater"]
```

Extraktion in drei Wegen:
- E-Rechnung (XRechnung, ZUGFeRD): deterministischer Parser, keine KI.
- PDF mit Textebene: Text plus LLM.
- Scan oder Foto: Vision-Modell.

Für jedes Feld werden Seite und Fundstelle gespeichert. Quellenprüfung: Jeder extrahierte Betrag, jede IBAN und jede Rechnungsnummer muss im Dokumenttext auffindbar sein, sonst gibt es ein Risiko-Flag. Ein zweiter unabhängiger Durchlauf schickt Abweichungen in die manuelle Prüfung.

Stack (Option A oder B): [Offen]
- A: Next.js/TypeScript, Supabase (Postgres, Auth, Storage, Row Level Security, EU-Region) und ein separater Worker.
- B: Python-Backend (z. B. FastAPI) mit React.

Jobs laufen über eine Postgres-Queue, keine zusätzliche Infrastruktur.

## 4. Entscheidungs-Dashboard [Vorschlag]

```mermaid
flowchart LR
    DB[("Postgres: Fälle, Risiko-Flags, Entwürfe, Fristen, Audit-Log")] --> Q["Dashboard-Abfrage (nach Risiko, dann Frist)"]
    subgraph D["Entscheidungs-Dashboard (Web-App)"]
        K["Kritisch"]
        F["Zur Freigabe"]
        M["Fehlt noch"]
        E["Erledigt (nur mit Beleg)"]
    end
    Q --> D
    D -->|"Aktion des Nutzers"| P["Policy-Prüfung: Rolle und Mandant, Entwurfs-Hash, offene Risiko-Flags, MFA bei Freigabe"]
    P -->|"Status und Audit"| DB
```

- Das Dashboard liest nur aus einer Abfrage (im MVP ein SQL-View, kein eigener Dienst).
- Es schreibt nie direkt. Jede Aktion läuft durch die Policy-Prüfung, die Status und Audit-Eintrag in einer Transaktion schreibt.
- Vier Bereiche, sortiert nach Risiko, dann Frist. Fristen sind ein Sortierkriterium und kein eigener Bereich.
- Erledigt nur mit Beleg. Das Konzept trennt vier Zustände: intern freigegeben, an Bank übergeben, von Bank angenommen, bezahlt. Ohne Bankanbindung heißt "erledigt" im MVP "exportiert". "Bezahlt" gilt erst mit Beleg, z. B. Kontoauszug-Abgleich.
- Screens: Heute-Inbox (nach Risiko sortiert), Rechnungsdetail (Original links, Felder rechts, Klick markiert die Fundstelle), Freigabe (eingefrorener Entwurf, erneute Authentifizierung), Lieferanten, Verlauf und Export.

## 5. Sicherheitsregeln

- [Konzept] Neue oder geänderte IBAN: harte Sperre. Verifikation über unabhängig bekannte Kontaktdaten.
- [Konzept] Mögliche Dublette: Entwurf sperren bis zur Klärung.
- [Konzept] KI unsicher oder Daten widersprüchlich: Originalausschnitt zeigen, Felder manuell bestätigen lassen.
- [Konzept] Betrag nach Freigabe geändert: Freigabe verwerfen, neue Version komplett prüfen.
- [Konzept] Unbekannter Lieferant: Erstprüfung des Empfängers.
- [Konzept] Prompt Injection: Text ist Daten. Links nicht ungeprüft folgen.
- [Konzept] Idempotenzschlüssel und transaktionale Statuswechsel.
- [Konzept] Mandantentrennung, serverseitige Rollenprüfung, MFA oder Step-up bei kritischen Entscheidungen.
- [Vorschlag] LLM-Aufruf ohne Tools und ohne Netzzugriff. Output gegen ein Schema validiert. Mail-Text geht nicht ans Modell.
- [Vorschlag] Die Freigabe bindet an den Hash der Entwurfsversion. Jede Änderung macht sie ungültig.
- [Vorschlag] Mandanten-ID in jeder mandantenbezogenen Tabelle, Row Level Security, automatisierte Cross-Tenant-Tests.
- [Vorschlag] Dateien: privater Speicher, kurzlebige signierte URLs, MIME-Whitelist, Größenlimit, Virenscan, Original unveränderlich mit Hash.
- [Vorschlag] Mail: Absender-Allowlist, SPF/DKIM/DMARC-Prüfung, Rate-Limit.
- [Vorschlag] Audit-Log ist append-only (DB-Rolle darf nur einfügen).
- [Vorschlag] Betrieb: Secrets-Management, Verschlüsselung, Backups mit Restore-Test, keine Rechnungsinhalte oder Bankdaten in Logs, Kosten- und Missbrauchslimits für die KI pro Mandant.
- [Offen] AVV, Subprozessoren, Löschkonzept gegen Aufbewahrungspflichten klären. Vor dem ersten Pilot mit Echtdaten kurz anwaltlich prüfen.

## 6. Statusautomat

- [Konzept] NEU → EXTRAHIERT → PRÜFUNG_OFFEN → GEPRÜFT → ENTWURF → FREIGABE_OFFEN → INTERN_FREIGEGEBEN → BANKÜBERGABE → BANKBESTÄTIGT oder FEHLGESCHLAGEN → ABGEGLICHEN. Sonderfälle: ABGELEHNT, BLOCKIERT, ZURÜCKGEZOGEN, KORREKTUR_ERFORDERLICH, STATUS_UNKLAR.
- [Vorschlag] MVP-Variante: NEU → EXTRAHIERT → PRÜFUNG_OFFEN oder BLOCKIERT → ENTWURF → FREIGABE_OFFEN → FREIGEGEBEN → EXPORTIERT → ABGEGLICHEN (nur mit Beleg). Dazu ABGELEHNT und KORREKTUR_ERFORDERLICH.
- [Vorschlag] Statuswechsel nur über eine zentrale Funktion, in einer Transaktion mit Audit-Eintrag.

## 7. Minimales Datenmodell

- [Konzept] Organisation, Nutzer und Rollen, Dokument (Original plus Hash), Rechnung (strukturierte Felder plus Herkunft), Lieferant mit geprüften Bankdaten, Risikoflag, Zahlungsentwurf (versioniert), Freigabe (Akteur plus Zeitpunkt), externer Zahlungsstatus, Audit-Ereignisse (append-only).

## 8. Offene Entscheidungen

- [Offen] Wer sieht das Dashboard und gibt frei: der Chef allein oder Büro plus Chef? Davon hängt ab, ob Rollen schon im MVP nötig sind.
- [Offen] Erste Betriebe, Gewerk und typische Rechnungen. Das bestimmt die Beispielrechnungen der Demo und die ersten Formate der Extraktion.
- [Offen] Eingangskanal: Mail-Weiterleitung (Vorschlag) oder Postfachanbindung per OAuth.
- [Offen] Stack (Option A oder B).
- [Offen] Exportformat (CSV, SEPA-Datei) und was der Steuerberater braucht.
- [Offen] Übrige Entscheidungen aus Kapitel 12 des Konzepts: Pilotsegment, Zahlungsübergabe, Umfang bei E-Rechnungen, Buchhaltungssoftware, Freigabelimits, Rollen und Dokumentenretention.
