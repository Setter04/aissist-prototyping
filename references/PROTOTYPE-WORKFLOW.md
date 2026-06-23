# AISSIST Prototype Workflow

Diese Referenz beschreibt Deployment, Validierung, Iteration und Skill-Sync für
den AISSIST Prototype Renderer.

## Renderer

`assets/aissist-prototype-renderer.html` ist eine standalone HTML-Datei ohne
Build-Schritt. Sie rendert YAML Feature-Specs im Browser.

Wichtige Grenzen:
- keine echten API-Calls
- simulierte Aktionen
- `?feature=<id>` benötigt HTTP, nicht `file://`
- unbekannte Komponenten rendern als rote Fallback-Box
- keine Bildassets im Renderer; nur Text, MDI-Icons und Vuetify-Elemente

## Methode A: YAML direkt einfügen

Für schnelle Iteration:

1. `assets/aissist-prototype-renderer.html` im Browser öffnen.
2. YAML vollständig in das linke Panel einfügen.
3. "Anwenden" klicken oder Live-Update abwarten.

Kein HTTP-Server nötig.

## Methode B: Feature-Datei per URL

Für überprüfbare Feature-Dateien:

1. YAML als `assets/features/<feature-id>.yaml` ablegen.
2. Lokalen Server starten:

```bash
scripts/deploy-local.sh
```

oder:

```bash
python3 -m http.server 8080
```

3. Öffnen:

```text
http://localhost:8080/assets/aissist-prototype-renderer.html?feature=<feature-id>
```

Der Renderer lädt `features/<id>.yaml` relativ zur Renderer-HTML. Bei der
aktuellen Struktur liegt die Datei daher unter `assets/features/<id>.yaml`.

Regeln:
- `<id>` muss kebab-case sein.
- Der Renderer ergänzt selbst `features/` und `.yaml`.
- Bei 404 bleibt die Default-Spec sichtbar und der Status zeigt einen Fehler.
- Cache-Buster für Iteration: `?feature=<id>&v=2`.

## Validierung

Vor Lieferung eines Klickdummys prüfen:

| Prüfung | Erwartung |
|---|---|
| YAML parsebar | keine Syntaxfehler |
| `navigation.start` | verweist auf existierenden Screen |
| Screens | Kernfluss vollständig klickbar |
| Komponenten | keine unbeabsichtigte rote Fallback-Box |
| Text | Zieltexte und Zustände sichtbar |
| Slots | `settings`, `left`, `right` wirken im passenden Preset |
| Proposals | klar als nicht sofort renderbar markiert |

Beispiel für YAML-Parsing:

```bash
python3 -c "import yaml; yaml.safe_load(open('assets/features/<id>.yaml'))"
```

Falls kein YAML-Modul verfügbar ist, eine andere YAML-fähige Laufzeit nutzen.

## Häufige Fehler

| Fehler | Ursache | Fix |
|---|---|---|
| weißer Screen oder Statusfehler | YAML-Parse-Fehler | Einrückung, Tabs, Quotes prüfen |
| rote Fallback-Box | unbekannter `type` oder nicht implementiertes Proposal | Typ prüfen oder Proposal bewusst kennzeichnen |
| Settings leer | `slot: settings` ohne `preset: editor` | `layout.preset: editor` setzen |
| `left/right` ignoriert | Screen ist nicht `split` | `layout.preset: split` setzen |
| Navigation ohne Wirkung | falsche Screen-ID | `navigate:<id>` gegen `screens[].id` prüfen |
| Feature per URL lädt nicht | kein HTTP-Server oder falscher Pfad | Methode B nutzen, Pfad `assets/features/` prüfen |
| alte Feature-Version sichtbar | Browsercache | Cache-Buster anhängen |
| Message leer | falscher Prop-Name | `props.text` oder `props.html`, nicht `content` |

## Sync bei Renderer-Updates

Bei Änderungen am Renderer oder Designsystem:

- `references/PRODUCT-CONTEXT.md` nur ändern, wenn Produktdoku oder Produktlogik
  betroffen ist.
- `references/YAML-SPEC.md` mit tatsächlichen Renderer-Props abgleichen.
- `references/FIT-CHECK.md` aktualisieren, wenn neue Typen, Varianten oder
  Proposal-Regeln entstehen.
- `references/DESIGN-SYSTEM.md` bei Tokens, Komponenten oder Varianten ändern.
- `references/LAYOUT-PRESETS.md` bei Presets, Slots oder Shell-Regeln ändern.
- `assets/aissist-prototype-renderer.html` mit Beispiel-YAML testen.
- `SKILL.md` nur anpassen, wenn sich der Orchestrierungsworkflow ändert.

## Changelog

| Version | Datum | Änderung |
|---|---|---|
| 2.0.0 | 2026-06 | Skill-Bundle mit Renderer, Referenzen und Deploy-Script |
| 2.1.0 | 2026-06 | Sidebar als globale Shell-Funktion; `section` als kontrollierter Proposal-Pfad; Feature-Pfade vereinheitlicht |
| 3.0.0 | 2026-06 | Hauptskill zu agentenagnostischem Orchestrator umgebaut; Produktkontext, YAML-Spec, Fit-Check und Prototyping-Workflow in Referenzen ausgelagert |
