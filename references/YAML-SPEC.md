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
- `layout.sidebar: true|false` kann den initialen Sidebar-Zustand eines
  Screens setzen. Ohne Angabe greifen die Preset-Defaults.
- `assumed: true` kann zur Markierung unsicherer Annahmen verwendet werden.
- Unbekannte `type`-Werte rendern als rote Fallback-Box.
- `message.user` rendert `props.text`; Datei-Tiles über `props.files`.
- `message.assistant` rendert bevorzugt `props.html`, sonst `props.text`.
- `message.props.content` wird nicht angezeigt.
- `upload` zeigt `props.formats` und `props.maxSize`.
- `panel`-Fortschritt nutzt `props.progress` und optional
  `props.progressLabel`.
- `input.prompt` kann `props.counters`, `props.hint`, `props.rows` und
  `children` aus `panel` oder `chip` nutzen. Für eingebettetes Datei-Management
  `panel.variant: file-manager` verwenden.
- Prompt-Children aus `panel` sind standardmäßig verborgen und werden über den
  Plus-Button im Prompt geöffnet. Wird eine Nachricht ohne geöffneten
  `file-manager` gesendet, hängt der Renderer keine Dateien an. Ist der
  `file-manager` geöffnet, werden aktive Dateien als Datei-Tiles an die
  Nutzerinnen-Nachricht gehängt.

## Komponenten

| `type` | Varianten | Wichtige Props |
|---|---|---|
| `button` | `primary`, `outlined`, `icon`, `text` | `label`, `icon`, `action` |
| `input` | `text`, `textarea`, `select`, `search`, `slider`, `switch`, `colorpicker`, `prompt` | `placeholder`, `items`, `value`, `hint`, `multiple` |
| `chip` | `active`, `neutral`, `removable`, `counter` | `label`, `icon`, `action` |
| `card` | `default`, `create`, `compact` | `label`, `description`, `icon`, `favorite`, `active`, `action` |
| `list` | - | `items: [{label, icon, meta, action}]` |
| `tabs` | `segmented`, `underline` | `items`, `active` |
| `panel` | `collapsible`, `accordion`, `overlay`, `file-manager`, `filter-row`, `sort-bar`, `image-category-picker` | `label`, `collapsed`, `progress`, `children`, variant-spezifische Props |
| `upload` | - | `label`, `formats`, `maxSize` |
| `message` | `user`, `assistant` | `text`, `html`, `files` |
| `page` | - | Meta-Wrapper, normalerweise nicht direkt verwenden |

Für Detailmapping, Tokens und experimentelle Erweiterungen
`references/DESIGN-SYSTEM.md` lesen.

## Layouts und Slots

| Preset | Zweck | Slots |
|---|---|---|
| `default` | Chat, Listen, Galerien | Content-Bereich |
| `editor` | Konfiguration + Chat/Vorschau | `settings` + Chat-artiger Content |
| `fullscreen` | fokussierte Formulare/Onboarding | Content-Bereich |
| `split` | Vergleich, A/B, zwei Hälften | `left`, `right` |

Die Sidebar ist globale Shell-Funktion. Presets setzen nur den initialen Zustand:
`default` und `editor` starten mit Sidebar, `fullscreen` und `split` ohne
Sidebar. `layout.sidebar: true|false` überschreibt diesen Initialwert pro Screen.
Das Menü-Icon bleibt statisch und toggelt die Sidebar danach manuell.
Für Layoutdetails `references/LAYOUT-PRESETS.md` lesen.

## Panel-Varianten

| Variante | Zweck | Wichtige Props |
|---|---|---|
| `collapsible` | einklappbarer Container | `collapsed`, `progress`, `progressLabel`, `children` |
| `accordion` | gestapelte Sektionen | `children` aus `panel` mit eigenen `children` |
| `overlay` | Dialog-Panel | `label`, `children` |
| `file-manager` | Dateien im Prompt aktivieren, filtern, suchen | `files: [{name, ext, active, image}]`, `progress`, `progressLabel`, `collapsed` |
| `filter-row` | Select + Suche in einer Zeile | `selectPlaceholder`, `selectItems`, `searchPlaceholder` |
| `sort-bar` | Sortiermenü | `label`, `items` |
| `image-category-picker` | Bildkategorie plus visuelle Detailauswahl | `categories`, `sectionsLabel`, `sections: [{key, label, options}]` |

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
