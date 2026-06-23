---
name: aissist-prototyping
description: >
  Orchestriert AISSIST-Prototyping von Feature-Briefing und Produktkontext
  bis zu YAML Feature-Spec, Fit-Check, Renderer-Validierung und lokalem
  Klickdummy. Immer verwenden, wenn ein AISSIST-Prototyp oder Klickdummy
  konzipiert, eine YAML-Spec geschrieben oder geprüft, ein Feature gegen
  vorhandene Renderer-Komponenten und Layouts bewertet, Produktintention aus
  AISSIST-Dokumentation abgeleitet oder eine experimentelle Renderer-Erweiterung
  vorgeschlagen werden soll.
---

# AISSIST Prototyping Skill

Stand: `3.0.0`

Dieser Skill ist ein agentenagnostischer Orchestrator. Er steuert den Weg von
einer Feature-Idee zu einer nachvollziehbaren Spezifikation und, wenn sinnvoll,
zu einem lokal überprüfbaren AISSIST-Klickdummy. Technische Details liegen in
gezielt zu ladenden Referenzen.

## Ressourcen

| Ressource | Zweck | Lesen wenn ... |
|---|---|---|
| `references/PRODUCT-CONTEXT.md` | Produktintention, Zielgruppen, Workflows, UX-Prinzipien, Begriffe | immer zu Beginn einer Produkt-, UX- oder Feature-Aufgabe |
| `references/FIT-CHECK.md` | Komponenten-/Layout-Fit, konservativ vs. experimentell, Proposal-Regeln | vor jedem YAML oder UI-Vorschlag |
| `references/YAML-SPEC.md` | YAML-Vertrag, Props, Beispiel, Renderer-wahre Regeln | wenn YAML geschrieben, geprüft oder debuggt wird |
| `references/DESIGN-SYSTEM.md` | Tokens, Komponentenmodell, Vuetify-Mapping, Design-Governance | bei Detailfragen zu Komponenten, Varianten, Tokens |
| `references/LAYOUT-PRESETS.md` | Presets, Slots, Sidebar-Regel, lokale Layout-Verschachtelung | bei Layout-Entscheidungen oder Slot-Fragen |
| `references/PROTOTYPE-WORKFLOW.md` | Deployment, Validierung, Sync, Changelog | wenn ein Prototyp getestet, ausgeliefert oder der Skill aktualisiert wird |
| `assets/aissist-prototype-renderer.html` | Standalone Renderer | wenn Runtime-Verhalten oder Renderer-Code geprüft werden muss |
| `scripts/deploy-local.sh` | Lokaler HTTP-Server | wenn `?feature=<id>` oder Feature-Dateien getestet werden |

## Grundregeln

- Agentenagnostisch arbeiten: Keine Annahmen über ein bestimmtes Agentenprodukt,
  keine tool-spezifischen Formulierungen in Skill-Inhalten.
- Produktintention vor UI-Mechanik klären. Erst verstehen, welcher AISSIST-Job
  unterstützt wird, dann Komponenten wählen.
- Bestehende Renderer-Fähigkeiten bevorzugen. Experimentelle Typen, Varianten
  oder Layouts nur nach explizitem Fit-Check vorschlagen.
- Keine freien CSS-, HTML- oder Layout-Parameter in YAML erfinden.
- Unbekanntes sichtbar markieren: Annahmen in YAML mit `assumed: true`,
  offene Punkte in `openQuestions`.
- Die AISSIST-Shell respektieren: globale Sidebar, `+ Erstellen`, Sessions,
  ein zentrales Promptfeld und kontextuelle Optionen sind Produktanker.
- Für Bild-, Dokument-, Text- und Agenten-Flows jeweils den Produktkontext prüfen,
  bevor ein generischer Chat-Flow angenommen wird.

## Workflow

### 1. Feature und Absicht verstehen

Lies `references/PRODUCT-CONTEXT.md`.

Kläre, falls nicht aus dem Briefing erkennbar:
- Ist die Anfrage eine neue Anforderung, ein Konzept, eine Hypothese oder ein
  historischer Stand?
- Welche Produktintention soll erhalten bleiben?
- Für welchen AISSIST-Use-Case ist das Feature gedacht?
- Welche Nutzerrolle, Eingabe, Ausgabe und Erfolgssituation gibt es?
- Welche vorhandenen AISSIST-Muster müssen sichtbar bleiben?

Erzeuge bei Bedarf eine kurze Arbeitsfassung:

```markdown
## Produktkontext
- Use Case:
- Nutzerziel:
- Eingaben:
- erwartete Ausgabe:
- betroffene AISSIST-Muster:
- offene Annahmen:
```

### 2. Prototyping-Ziel bestimmen

Wähle den leichtesten passenden Artefakttyp:

| Ziel | Artefakt |
|---|---|
| Idee strukturieren | Product Brief, User Story, Akzeptanzkriterien |
| UI-Fluss sichtbar machen | YAML Feature-Spec für den Renderer |
| Renderer-Grenze prüfen | Fit-Check + konservative Annäherung |
| neue UI-Fähigkeit bewerten | Experimental Proposal |
| lokal ausprobieren | Feature-Datei + lokales Deployment |

Wenn das Ziel unklar ist, mit einer kurzen Entscheidungsgrundlage antworten und
den nächsten konkreten Schritt empfehlen.

### 3. Renderer-Fit prüfen

Lies `references/FIT-CHECK.md`.

Prüfe in dieser Reihenfolge:
1. Direkter Fit mit bestehendem Typ, Variante und Layout.
2. Komposition aus bestehenden Komponenten.
3. Neue Variante eines bestehenden Typs.
4. Neue Kernkomponente.
5. Neues Layout-Preset.

Wenn Stufe 1 oder 2 reicht, konservativ fortfahren. Wenn Stufe 3-5 nötig ist,
den Nutzenden explizit entscheiden lassen:

```markdown
## Entscheidung
| Option | Beschreibung | Risiko | Empfehlung |
|---|---|---|---|
| Konservativ | Mit bestehenden Komponenten annähern | geringer, sofort renderbar | ... |
| Experimentell | Renderer/Designsystem erweitern | höher, Implementierung nötig | ... |
```

### 4. YAML schreiben oder prüfen

Lies `references/YAML-SPEC.md`.

Regeln:
- Mit `specVersion: 1` und vollständigem `feature`-Block beginnen.
- Screens nach Nutzerfluss sortieren und `navigation.start` setzen.
- Nur bekannte Typen/Varianten produktiv verwenden.
- Proposals als YAML-Kommentar direkt an der betroffenen Stelle dokumentieren.
- Verhalten, Annahmen und offene Fragen im YAML als Handoff-Contract ergänzen,
  auch wenn der Renderer diese Felder ignoriert.

### 5. Validieren und liefern

Wenn ein lokaler Klickdummy oder eine Feature-Datei gefragt ist, lies
`references/PROTOTYPE-WORKFLOW.md`.

Vor der Lieferung prüfen:
- YAML syntaktisch parsebar.
- Startscreen existiert.
- Keine unbeabsichtigte rote Fallback-Box.
- Zieltexte und Kernzustände sichtbar.
- Bei experimentellen Proposals klar kennzeichnen, was sofort renderbar ist
  und was erst nach Renderer-Erweiterung funktioniert.

### 6. Iterieren

Bei Feedback:
- Produktintention erneut gegen `PRODUCT-CONTEXT.md` prüfen.
- Fit-Check wiederholen, wenn neue UI-Anforderungen auftauchen.
- YAML klein und nachvollziehbar ändern.
- Wiederkehrende fehlende Muster als Signal für eine Renderer-Erweiterung
  sammeln, aber nicht still einführen.

## Ausgabeformate

Bevorzuge strukturierte Artefakte:

- Product Brief
- User Story + Akzeptanzkriterien
- Fit-Check-Tabelle
- Entscheidungsgrundlage konservativ vs. experimentell
- YAML Feature-Spec
- Proposal für Variante, Komponente oder Layout
- Validierungsnotizen

## Abschlusscheck

Vor einer finalen Antwort kurz prüfen:
- Wurde Produktkontext berücksichtigt?
- Ist klar, ob die Lösung konservativ oder experimentell ist?
- Sind Annahmen und offene Fragen sichtbar?
- Ist der nächste Schritt ausführbar?
- Wurden nur die Referenzen geladen, die für die Aufgabe nötig waren?
