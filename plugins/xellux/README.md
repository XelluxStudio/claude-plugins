# Xellux für Claude Code

Dieses Plugin verbindet Claude Code mit der Xellux-App. Xellux ist die All-in-one-Business-App für kleine Teams in Deutschland, Österreich und der Schweiz, mit CRM, Posteingang, Kalender, Meet, Forms, Flow, Support, SEO, Finance mit E-Rechnung, Cloud, Translate, Sign und Xellux AI.

## Inhalt

| Bestandteil | Datei | Was es tut |
| --- | --- | --- |
| MCP-Server `xellux` | `.mcp.json` | Remote-Server `https://mcp.xellux.com/directory/mcp` (Streamable HTTP). Claude Code startet keinen lokalen Prozess. |
| Skill `xellux-tagesstart` | `skills/xellux-tagesstart/SKILL.md` | Tagesüberblick: Termine, fällige CRM-Schritte, neue Mails und Kennzahlen. |
| Skill `xellux-crm-pflege` | `skills/xellux-crm-pflege/SKILL.md` | CRM aufräumen. Korrekturen kommen als Vorschläge zur Freigabe. |

Das Plugin enthält keine Skripte, keine Hooks und keine ausführbaren Dateien.

## Installation

```text
/plugin install xellux --marketplace XelluxStudio/claude-plugins
```

Auf Claude Code vor 2.1.275 geht es in zwei Schritten:

```text
/plugin marketplace add XelluxStudio/claude-plugins
/plugin install xellux@xellux
```

## Anmeldung

Nach der Installation zeigt `/mcp` den Server `xellux`. Mit **Anmelden** startet der OAuth-Ablauf mit Xellux ID (`https://api.xellux.com`, PKCE S256). Claude Code registriert sich dabei selbst als Client (Dynamic Client Registration). Das Plugin enthält keine Zugangsdaten, und Tokens verwaltet Claude Code im eigenen Schlüsselspeicher.

## Welche Daten fließen

- **Zu Xellux**: die Werkzeugaufrufe, die Claude macht, mit ihren Eingaben, zum Beispiel ein Kundenname bei `xellux_record`. Dazu kommt der OAuth-Token des angemeldeten Kontos.
- **Von Xellux**: die Daten des eigenen Xellux-Kontos, die das jeweilige Werkzeug liest, im Rahmen von Lizenz und Rechten des Kontos.
- **Schreibende Werkzeuge** ändern nichts direkt. Sie legen einen Vorschlag an, den die Person in Xellux AI → Freigaben freigibt oder ablehnt. Die einzige Ausnahme ist `crm_draft_save`, das einen Mail-Entwurf ins eigene Postfach legt und nichts verschickt.
- **Begrenzung**: höchstens 120 Aufrufe pro Minute und Token.

Datenschutz: https://xellux.com/privacy · AGB: https://xellux.com/terms · Kontakt: support@xellux.com (https://xellux.com/imprint)

## Voraussetzungen

- Ein Xellux-Konto (https://xellux.com)
- Claude Code mit Plugin-Unterstützung
