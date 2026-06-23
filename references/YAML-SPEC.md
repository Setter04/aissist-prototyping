# AISSIST YAML Spec

Diese Referenz beschreibt den YAML-Vertrag des AISSIST Prototype Renderers.
Vor dem Schreiben oder Debuggen einer Feature-Spec diese Datei lesen.

## Grundschema

```yaml
specVersion: 1

feature:
  id: kebab-case-id
  name: "Feature-Name"
  goal: "Was soll die Nutzerin erreichen?"
  description: "Optional"

theme: aissist-dark

navigation:
  start: screen-id

openQuestions:
  - "Welche Annahme muss fachlich geklärt werden?"

behavior:
  - trigger: "Nutzerin klickt X"
    result: "Y passiert"
    assumed: true

screens:
  - id: screen-id
    title: "Screen-Titel"
    subtitle: "Optionaler Untertitel"
    layout:
      preset: default
    components:
      - type: button
        variant: primary
        label: Weiter
        props: {}
        children: []
        action: "navigate:next-screen"
        assumed: true
```

## Pflichtfelder

| Feld | Regel |
|---|---|
| `specVersion` | immer `1` |
| `feature.id` | eindeutig, kebab-case |
| `feature.name` | menschenlesbarer Feature-Name |
| `feature.goal` | Nutzerziel in 1-2 Sätzen |
| `navigation.start` | muss einer `screens[].id` entsprechen |
| `screens[].id` | eindeutig, kebab-case |
| `screens[].layout.preset` | `default`, `editor`, `fullscreen` oder `split` |
| `components[].type` | bekannter Renderer-Typ oder bewusstes Proposal |

## Renderer-wahre Regeln

- `id`-Werte immer in kebab-case schreiben.
- `children` werden rekursiv gerendert.
- `slot: settings` wirkt nur bei `layout.preset: editor`.
- `slot: left` und `slot: right` wirken nur bei `layout.preset: split`.
- Falsche Slots werden ignoriert oder landen im Content-Bereich.
- `assumed: true` kann zur Markierung unsicherer Annahmen verwendet werden.
- Unbekannte `type`-Werte rendern als rote Fallback-Box.
- `message.user` rendert `props.text`; Datei-Tiles über `props.files`.
- `message.assistant` rendert bevorzugt `props.html`, sonst `props.text`.
- `message.props.content` wird nicht angezeigt.
- `upload` zeigt `props.formats` und `props.maxSize`.
- `panel`-Fortschritt nutzt `props.progress` und optional
  `props.progressLabel`.
- `input.prompt` kann `props.counters`, `props.hint`, `props.rows` und
  `children` aus `panel` oder `chip` nutzen.

## Komponenten

| `type` | Varianten | Wichtige Props |
|---|---|---|
| `button` | `primary`, `outlined`, `icon`, `text` | `label`, `icon`, `action` |
| `input` | `text`, `textarea`, `select`, `search`, `slider`, `switch`, `colorpicker`, `prompt` | `placeholder`, `items`, `value`, `hint`, `multiple` |
| `chip` | `active`, `neutral`, `removable`, `counter` | `label`, `icon`, `action` |
| `card` | `default`, `create`, `compact` | `label`, `description`, `icon`, `favorite`, `active`, `action` |
| `list` | - | `items: [{label, icon, meta, action}]` |
| `tabs` | `segmented`, `underline` | `items`, `active` |
| `panel` | `collapsible`, `accordion`, `overlay` | `label`, `collapsed`, `progress`, `children` |
| `upload` | - | `label`, `formats`, `maxSize` |
| `message` | `user`, `assistant` | `text`, `html`, `files` |
| `page` | - | Meta-Wrapper, normalerweise nicht direkt verwenden |

Für Detailmapping, Tokens und experimentelle Erweiterungen
`references/DESIGN-SYSTEM.md` lesen.

## Layouts und Slots

| Preset | Zweck | Slots |
|---|---|---|
| `default` | Chat, Listen, Galerien | Content-Bereich |
| `editor` | Konfiguration + Vorschau | `settings` + Content |
| `fullscreen` | fokussierte Formulare/Onboarding | Content-Bereich |
| `split` | Vergleich, A/B, zwei Hälften | `left`, `right` |

Die Sidebar ist globale Shell-Funktion und kein Preset-Schalter.
Für Layoutdetails `references/LAYOUT-PRESETS.md` lesen.

## Verschachtelungsmuster

- `panel` -> `children` -> `input`, `chip`, `button`, weitere `panel`
- `card` -> `children` -> `list`, `button`
- `tabs` -> `children` nach Tab-Auswahl

Keine freien `layout`-Felder auf beliebigen Komponenten verwenden. Lokale
Layout-Verschachtelung nur über ein bewusstes `section`-Proposal aus
`references/FIT-CHECK.md` vorschlagen.

## Beispiel

```yaml
specVersion: 1

feature:
  id: dokument-chat
  name: Dokument-Chat
  goal: >
    Die Nutzerin soll Dokumente hochladen und anschließend gezielt Fragen dazu
    stellen können, mit optionalen Quellenangaben.

theme: aissist-dark

navigation:
  start: upload

openQuestions:
  - "Welche Dateiformate sind für diesen Use Case freigegeben?"

screens:
  - id: upload
    title: Dokumente hochladen
    subtitle: Lade deine Dateien hoch, um den Chat zu starten
    layout:
      preset: default
    components:
      - type: upload
        label: Dateien auswählen oder hierher ziehen
        props:
          formats: "pdf, docx, txt"
          maxSize: 15 MB
          assumed: true
      - type: button
        variant: primary
        label: Chat starten
        action: navigate:chat

  - id: chat
    title: Dokument-Chat
    layout:
      preset: editor
    components:
      - type: list
        slot: settings
        props:
          items:
            - label: Q3-Report.pdf
              icon: mdi-file-pdf-box
              meta: "2,4 MB"
      - type: button
        variant: outlined
        label: Weiteres Dokument
        slot: settings
        action: navigate:upload
      - type: message
        variant: assistant
        props:
          text: Ich habe dein Dokument geladen. Was möchtest du wissen?
      - type: input
        variant: prompt
        action: send
        props:
          placeholder: Stelle eine Frage zu deinem Dokument ...
          hint: Antworten basieren auf aktivierten Quellen

behavior:
  - trigger: "Nutzerin sendet Frage"
    result: "Antwort erscheint mit optionaler Quellenangabe"
    assumed: true
```

## Validierung

- YAML parsen.
- `navigation.start` gegen `screens[].id` prüfen.
- Keine unbeabsichtigten unbekannten `type`-Werte verwenden.
- Bei Proposals im YAML kommentieren, ob der aktuelle Renderer eine Fallback-Box
  zeigt.
