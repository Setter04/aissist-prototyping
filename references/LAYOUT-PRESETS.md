# AISSIST Layout Presets

Das Layout-System des Renderers ist **parametrisch über benannte Presets**, nicht
über freie Parameter. Jedes Preset ist ein bewusst gebauter, benannter Renderer-Zweig.
Damit bleibt das Layout-System explizit, reviewbar und für Agents wählbar — ohne
freies CSS.

`specVersion: 1` · Stand: Renderer MVP (Phase 2)

---

## Grundprinzip

Eine Feature-Spec beschreibt **was** auf einem Screen liegt, nicht **wie** globale
Shell-Funktionen funktionieren. Die Sidebar gehört zur AISSIST-Shell und ist in
jedem Preset über den Button neben dem AISSIST-Logo ein- und ausklappbar.

Die Content-Struktur eines Screens wird über ein einziges Feld gesteuert:

```yaml
screens:
  - id: mein-screen
    title: Titel
    layout:
      preset: default      # default · editor · fullscreen · split
    components:
      - ...
```

Fehlt `preset`, greift Rückwärtskompatibilität: alte `settingsColumn:`-Flags werden
weiterhin interpretiert und auf ein Preset abgebildet. Alte `sidebar:`-Flags
sollen nicht mehr verwendet werden; die Sidebar ist globaler UI-State.

---

## Die vier Presets

| Preset | Sidebar | Settings-Spalte | Struktur | Use Case |
| --- | --- | --- | --- | --- |
| `default` | global toggelbar | — | Content-Pane | Chat, Galerien, Listen |
| `editor` | global toggelbar | ✅ (330px links) | Settings-Spalte + Content | Bildgenerierung, Konfiguration mit Live-Vorschau |
| `fullscreen` | global toggelbar | — | Fokussierte Content-Fläche | Formulare, fokussierte Eingabe (Agent erstellen) |
| `split` | global toggelbar | — | Zwei gleichwertige Hälften | Versionsvergleich, A/B-Bewertung |

### `default`

Die Standard-Content-Struktur. Bei geöffneter globaler Sidebar liegt rechts die
abgerundete Content-Pane. Erkennt automatisch Chat-Layout (wenn eine
`input`-Komponente mit `variant: prompt` vorhanden ist) vs. Standard-Scroll-Layout.

```yaml
layout:
  preset: default
```

### `editor`

Wie `default`, zusätzlich eine 330px breite Settings-Spalte links der Content-Pane.
Komponenten landen über `slot: settings` in dieser Spalte.

```yaml
layout:
  preset: editor
components:
  - type: input
    variant: select
    label: Modellauswahl
    slot: settings          # → linke Settings-Spalte
  - type: input
    variant: prompt         # → Content-Bereich
    action: send
```

### `fullscreen`

Fokussierte Content-Fläche ohne Settings- oder Split-Struktur. Die globale Sidebar
kann trotzdem geöffnet werden; der Preset-Name meint die Screen-Content-Intention,
nicht das Abschalten der Shell.

```yaml
layout:
  preset: fullscreen
```

### `split`

Zwei gleichwertige, gerahmte Hälften nebeneinander. Komponenten werden über
`slot: left` und `slot: right` zugewiesen. Auf schmalen Viewports (< 900px) stapeln
sich die Hälften.

```yaml
layout:
  preset: split
components:
  - type: card
    slot: left
    label: Variante A
  - type: card
    slot: right
    label: Variante B
```

---

## Slot-Referenz

| Slot | Wirksam in Preset | Wirkung |
| --- | --- | --- |
| _(kein Slot)_ | alle | Content-Bereich (Hauptfläche) |
| `settings` | `editor` | Linke 330px-Settings-Spalte |
| `left` | `split` | Linke Hälfte |
| `right` | `split` | Rechte Hälfte |

Slots, die im aktiven Preset keine Bedeutung haben, werden ignoriert (die Komponente
landet im Content-Bereich bzw. wird nicht angezeigt, je nach Preset).

---

## Fehlerverhalten

Ein **unbekanntes Preset** wird nicht still interpretiert. Der Renderer zeigt eine
Warnung und fällt auf `default` zurück:

> ⚠️ Unbekanntes Layout-Preset „xyz" — Fallback auf **default**.
> Erlaubt: default · editor · fullscreen · split.

Das entspricht der Governance-Logik: Layout-Erweiterungen sind ein bewusster Schritt,
keine implizite Folge einer frei interpretierten YAML-Property.

---

## Governance: neue Layouts

Analog zur Komponenten-Eskalationsleiter (siehe `DESIGN-SYSTEM.md`, Abschnitt 4):

1. **Komposition** — Deckt ein bestehendes Preset den Use Case ab, ggf. mit Slots?
2. **Layout-Proposal** — Erst wenn kein Preset passt, wird ein neues Preset
   vorgeschlagen. Mit Begründung und bewusst gebautem Renderer-Zweig.

**Lokale Layout-Verschachtelung:** Presets dürfen nicht beliebig ineinander
verschachtelt werden. Wenn innerhalb der Content-Fläche eine lokale Struktur nötig
ist, zuerst mit bestehenden Komponenten komponieren. Reicht das nicht, `section`
als experimentelle Kernkomponente vorschlagen:

```yaml
- type: section
  variant: split      # stack · split · grid
  children:
    - type: card
      slot: left
      label: Variante A
    - type: card
      slot: right
      label: Variante B
```

`layout.preset` bleibt damit Screen-Shell bzw. Screen-Content-Struktur; `section`
strukturiert nur einen lokalen Bereich.

**Grenze des Systems:** Use Cases mit echter zweidimensionaler freier Komposition
(Canvas, Drag-and-Drop-Board, visueller Workflow-Editor) sind **kein** Preset-Fall.
Sie werden besser als native Vue-Prototypen gebaut.

---

## Erweiterbarkeit (Phase 4)

Das Preset-Feld ist so geschnitten, dass spätere Presets ohne Schema-Bruch andocken.
Ein neues Preset bedeutet: ein Eintrag in der Preset-Tabelle des Renderers plus ein
Render-Zweig — bestehende Specs bleiben unberührt.
