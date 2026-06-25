# AISSIST Fit Check

Diese Referenz steuert die Entscheidung, ob ein Feature mit dem vorhandenen
Renderer abbildbar ist oder ob eine experimentelle Erweiterung nötig ist.

## Ziel

Vor dem Schreiben von YAML prüfen, ob Produktintention, AISSIST-Workflow und UI
mit bestehenden Layouts, Komponenten und Props darstellbar sind. Der Agent soll
keine neuen Typen, Varianten, Slots oder Layoutparameter erfinden.

## Entscheidungsfolge

| Stufe | Frage | Ergebnis |
|---|---|---|
| 1 Direkter Fit | Gibt es passenden Typ, Variante, Preset und Slot? | direkt verwenden |
| 2 Komposition | Lässt sich das Ziel aus bestehenden Elementen zusammensetzen? | konservativ bauen |
| 3 Neue Variante | Fehlt nur eine Variante eines bestehenden Typs? | `VARIANT-PROPOSAL` |
| 4 Neue Kernkomponente | Reicht Komposition/Variante nicht? | `COMPONENT-PROPOSAL` |
| 5 Neues Layout | Reicht kein Preset und keine lokale Komposition? | `LAYOUT-PROPOSAL` |

## Konservative Kompositionsmuster

| Gewünschtes Element | Komposition |
|---|---|
| Filterpanel mit Mehrfachauswahl | `panel` -> `chip` aktiv/neutral |
| Wizard | mehrere Screens oder `tabs` |
| Bestätigungsdialog | `panel` `overlay` + `button` |
| KPI-/Status-Kacheln | `card` `compact` |
| Fortschrittsanzeige | `panel` mit `props.progress` |
| Upload mit Status | `upload` + `panel`/`message` |
| Quellen-/Dateiliste | `list` im `settings`-Slot |
| A/B-Vergleich | `layout.preset: split` mit `left`/`right` |
| Bildparameter | `editor`-Layout mit Inputs im `settings`-Slot |

## Direkte Fits durch Renderer-Varianten

| Gewünschtes Element | Direkter Fit |
|---|---|
| Prompt-nahes Datei-Management mit Aktivierung, Filter und Suche | `panel` `variant: file-manager` als Child von `input.prompt` |
| Agent-/Objekt-Galerie mit Kategorieauswahl und Suche | `panel` `variant: filter-row` |
| Sortierauswahl für Listen oder Galerien | `panel` `variant: sort-bar` |
| Bildkategorie mit visuellen Detailoptionen | `panel` `variant: image-category-picker` im `settings`-Slot |
| Screen soll mit geöffneter oder geschlossener Sidebar starten | `layout.sidebar: true|false` |

Wenn Komposition reicht, sie im YAML nutzen und optional kurz begründen.

## Explizite Entscheidung

Wenn Stufe 3-5 erreicht wird, nicht still experimentell weiterarbeiten. Den
Nutzenden eine Entscheidung geben:

```markdown
## Fit-Check

| Bedarf | Fit | Entscheidung |
|---|---|---|
| ... | direkter Fit / Komposition / fehlt | ... |

## Optionen

| Option | Beschreibung | Vorteil | Risiko |
|---|---|---|---|
| Konservativ | Annäherung mit bestehenden Komponenten | sofort renderbar | ggf. weniger präzise |
| Experimentell | Renderer/Designsystem erweitern | produktnäher | Implementierung und Test nötig |
```

## Variant Proposal

```yaml
# VARIANT-PROPOSAL: card / status-badge
# Problem: Status muss dauerhaft oben rechts sichtbar sein
# Begründung: Wiederkehrendes Muster in mehreren Screens
# Status: experimental
- type: card
  variant: status-badge
  props:
    status: warning
    assumed: true
```

Umsetzung erfordert:
- Variante in `assets/aissist-prototype-renderer.html`
- Dokumentation in `references/DESIGN-SYSTEM.md`
- Beispiel in `assets/features/<feature-id>.yaml`
- Browserprüfung ohne Fallback-Box

## Component Proposal

```markdown
## COMPONENT-PROPOSAL: <typ-name>

**Problem:** Warum reicht Komposition nicht?
**Vorgeschlagener Typ:** `<kebab-case>`
**Varianten:** `default` · `<variante>`
**Props:** `label`, `<prop>`
**Verwendung:** Screen-ID + Begründung
**Häufigkeit:** einmalig / wiederkehrend / systemisch
**Status:** `experimental`
**Nächster Schritt:** Renderer, Designsystem und Beispiel erweitern
```

Experimentelle Kernkomponenten brauchen mindestens:
- Eintrag in `references/DESIGN-SYSTEM.md`
- Render-Zweig in `assets/aissist-prototype-renderer.html`
- Fallback-freies Beispiel unter `assets/features/<feature-id>.yaml`
- Prüfung der vorhandenen Default-Spec

## Spezialfall Section

Für lokale Layout-Verschachtelung keine freien `layout`-Felder auf Komponenten
einführen. Wenn innerhalb der Content-Fläche eine eigene Struktur nötig ist,
`section` als experimentelle Kernkomponente vorschlagen:

```yaml
# COMPONENT-PROPOSAL: section
# Beschreibung: Lokaler Strukturcontainer innerhalb der Content-Fläche
# Varianten: stack · split · grid
# Begründung: Screen-Preset bleibt Shell; section strukturiert lokalen Inhalt
# Status: experimental
- type: section
  variant: split
  children:
    - type: card
      slot: left
      label: Variante A
    - type: card
      slot: right
      label: Variante B
```

## Layout Proposal

```markdown
## LAYOUT-PROPOSAL: <preset-name>

**Problem:** Warum reichen bestehende Presets/Slots nicht?
**Preset:** `<kebab-case>`
**Slots:** `<slot-a>` · `<slot-b>`
**Struktur:** Makrostruktur, z. B. Canvas + Inspector
**Verwendung:** Screen-ID + Begründung
**Status:** `experimental`
**Nächster Schritt:** Layout-Doku, Renderer und Beispiel erweitern
```

Experimentelle Layouts brauchen:
- Eintrag in `references/LAYOUT-PRESETS.md`
- Eintrag im Renderer-`PRESETS`-Objekt
- Render-Zweig im Renderer
- Beispielscreen unter `assets/features/<feature-id>.yaml`
- Prüfung bei Desktop und schmalem Viewport

## Governance

- Tokens sind tabu: keine neuen Farben oder Radien.
- `experimental` wird nicht automatisch zu `stable`.
- YAML darf experimentelle Typen/Varianten/Presets erst produktiv verwenden,
  wenn der Renderer sie ohne Fallback-Box rendert.
- Neue UI-Fähigkeiten immer zusammen in Renderer, Design-/Layout-Doku und
  Beispiel aktualisieren.
