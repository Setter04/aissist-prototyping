# AISSIST Prototype Renderer

Ein Werkzeug für das AISSIST-Produktteam, um Feature-Ideen als klickbare
UI-Prototypen zu visualisieren — ohne Build-Schritt, ohne Figma, ohne Code.

Eine YAML-Datei beschreibt das Feature. Der Renderer macht daraus eine klickbare
AISSIST-Oberfläche im Browser.

---

## Schnellstart

1. `assets/aissist-prototype-renderer.html` herunterladen oder öffnen
2. Per Doppelklick im Browser öffnen
3. YAML ins linke Panel einfügen → Prototyp erscheint rechts

Kein Server, kein npm, kein Setup.

---

## Repo-Inhalt

| Datei | Beschreibung |
|---|---|
| `SKILL.md` | Agentenagnostischer Orchestrator: Produktkontext, Fit-Check, YAML, Deployment |
| `assets/aissist-prototype-renderer.html` | Der Renderer — standalone, läuft direkt im Browser |
| `references/PRODUCT-CONTEXT.md` | AISSIST-Produktintention, Use Cases, UX-Prinzipien, Begriffe |
| `references/FIT-CHECK.md` | Komponenten-/Layout-Fit und konservativ-vs-experimentell-Entscheidung |
| `references/YAML-SPEC.md` | YAML-Schema, Props, Beispiel und Renderer-Regeln |
| `references/DESIGN-SYSTEM.md` | Designsystem: Tokens, Komponenten, Vuetify-Mapping, Governance |
| `references/LAYOUT-PRESETS.md` | Layout-Presets und Slot-Referenz |
| `references/PROTOTYPE-WORKFLOW.md` | Lokales Deployment, Validierung und Sync |
| `scripts/deploy-local.sh` | Lokaler HTTP-Server für reproduzierbare Feature-Dateien |
| `assets/features/` | Optionaler Ordner für YAML-Feature-Dateien (Methode B) |

---

## YAML-Grundstruktur

```yaml
specVersion: 1

feature:
  id: mein-feature
  name: "Feature-Name"
  goal: "Was soll die Nutzerin erreichen können?"

theme: aissist-dark

navigation:
  start: start-screen

screens:
  - id: start-screen
    title: "Titel"
    layout:
      preset: default       # default · editor · fullscreen · split
    components:
      - type: button
        variant: primary
        label: Weiter
        action: navigate:naechster-screen
```

Vollständiges Schema und alle Komponenten: → `DESIGN-SYSTEM.md`

---

## Komponenten

10 Kernkomponenten, rekursiv verschachtelbar:

`button` · `input` · `chip` · `card` · `list` · `tabs` · `panel` · `upload` · `message` · `page`

Jede Komponente hat Varianten statt Sonderfälle — z. B. `input` deckt `text`,
`textarea`, `select`, `search`, `slider`, `switch`, `colorpicker` und `prompt` ab.

---

## Layout-Presets

| Preset | Sidebar | Settings-Spalte | Use Case |
|---|---|---|---|
| `default` | global toggelbar | — | Chat, Listen, Galerien |
| `editor` | global toggelbar | ✅ (`slot: settings`) | Konfiguration + Vorschau |
| `fullscreen` | global toggelbar | — | Formulare, Onboarding |
| `split` | global toggelbar | — | Vergleich, A/B (`slot: left` / `slot: right`) |

---

## Feature-Datei per URL laden (optional)

Für reproduzierbare Features kann die YAML-Datei per URL-Parameter geladen werden.
Dafür ist ein lokaler HTTP-Server nötig:

```bash
scripts/deploy-local.sh
```

```
http://localhost:8080/assets/aissist-prototype-renderer.html?feature=mein-feature
```

Der Renderer sucht dann `features/mein-feature.yaml` relativ zur HTML-Datei,
also praktisch `assets/features/mein-feature.yaml`.

---

## Neue Komponenten vorschlagen

Das Komponentenmodell wächst kontrolliert:

1. **Komposition prüfen** — lässt sich der Bedarf aus vorhandenen Komponenten zusammensetzen?
2. **Neue Variante** — reicht eine zusätzliche Variante eines bestehenden Typs?
3. **Proposal** — erst wenn beides nicht reicht, als `COMPONENT-PROPOSAL` im YAML-Kommentar dokumentieren

Experimental-Komponenten werden in `DESIGN-SYSTEM.md` als `status: experimental` geführt
und erst nach Review als stable markiert. Neue Farben oder Radien außerhalb der
bestehenden Tokens sind nicht erlaubt.

---

## Agent Skill

Für das AISSIST-Team gibt es einen agentenagnostischen Skill
(`aissist-prototyping`), der diesen Workflow unterstützt:
Produktkontext → Fit-Check → YAML-Generierung → Validierung.

---

## Stack

Vue 3 · Vuetify 3 · js-yaml — alles via CDN, kein Build-Schritt.
