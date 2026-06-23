# AISSIST Product Context

Diese Referenz beschreibt den Produktkontext, der vor AISSIST-Prototyping,
Feature-Spezifikation und UI-Entscheidungen berücksichtigt werden soll.

Quellenbasis: AISSIST-Dokumentation `v12.1` aus
`/Users/d506825/Downloads/v12_1/v12.1`.

## Produktintention

AISSIST ist eine KI-Plattform des BurdaVerlags für unterschiedliche
KI-Anwendungen und Use Cases im Redaktionsalltag. Sie soll Mitarbeitenden,
externen Partnern und Kunden Zugang zu KI-Funktionen geben und durch auf Marken
und Kundenanforderungen abgestimmte Use Cases das Prompten erleichtern.

Produktentscheidungen sollen daher nicht nur generische Chat-Muster abbilden,
sondern konkrete redaktionelle Arbeitsaufgaben, Quellen, Medien, Modelle und
Weiterverarbeitung berücksichtigen.

## Zielgruppen

| Nutzergruppe | Kontext |
|---|---|
| Redakteurinnen und Redakteure | Texte, Dokumente, Bilder, Audio und Recherche im Arbeitsalltag bearbeiten |
| Agent-/Template-Nutzende | Vorgefertigte Agenten und Templates für wiederkehrende Aufgaben starten |
| Agentmanager | Agenten, Modell-Lifecycle und Handlungsbedarf verwalten |
| Externe Partner und Kunden | Zugriff auf kuratierte KI-Anwendungen erhalten |
| K4/InCopy/InDesign-Nutzende | AISSIST-Funktionen direkt im Publishing-Workflow verwenden |

## Produktanker

- AISSIST ist use-case-orientiert: Neue Arbeit startet typischerweise über
  `+ Erstellen` und eine konkrete Funktion.
- Die Sidebar zeigt persönliche Chats/Sessions, ist global ein- und ausklappbar
  und unterstützt Suche, Umbenennen, Löschen und Gruppierung.
- Das Promptfeld ist der zentrale natürliche Eingabepunkt für Fragen,
  Aufgabenstellungen und Anweisungen.
- Dateien und Bilder können als Kontext hinzugefügt, aktiviert/deaktiviert,
  gefiltert und gelöscht werden.
- Modelle und Provider sind wählbar; ihre Verfügbarkeit kann sich ändern und
  muss sichtbar gemacht werden.
- Ergebnisse müssen weiterverwendbar sein: kopieren, herunterladen, korrigieren,
  bearbeiten, übersetzen, als Varianten weiterführen oder in andere Workflows
  übernehmen.

## Zentrale Use Cases

| Use Case | Kernziel | Typische UX-Muster |
|---|---|---|
| Freitext | Offene Chat-Aufgaben ohne vordefinierten Use Case | Modellwahl, Prompt, Medienkontext, Quellenaktivierung |
| Agenten/Templates | Vorgefertigte Workflows starten | Agent-Karten, Suche, Tags, Favoriten, direkter Chatstart |
| Text korrigieren | Text mit KI-Schreibprüfung prüfen | Eingabe unten, seitliche Prüfung, Markierungen, Korrekturvorschläge |
| Übersetzen | Texte oder Dokumente übersetzen | Ausgangs-/Zielsprache, automatische Erkennung, Dokumentupload |
| Bild generieren | Bilder aus Prompt erzeugen | Modellwahl, Seitenverhältnis, Bildkategorie, Tags, vier Ergebnisse |
| Bild editieren | Referenzbilder bearbeiten/kombinieren | bis zu 7 Referenzbilder, Bildnummern, Color-Picker, Seitenverhältnis |
| Document Chat | Mit Dokumenten interagieren | Upload-Seitenspalte, optionale Zusammenfassung, Status, Quellen |
| Zusammenfassen | Dokumentinhalt schnell zusammenfassen | Datei auswählen, Verarbeitungsstatus, Summary-Ausgabe |
| Transkribieren | Audio in Text umwandeln | Speaker-Erkennung, Audiosprache, Upload, editierbares Transkript |
| Playground | Prompt-Vorlagen testen | Split aus Einstellungen/Systemnachricht und Chat |
| InCopy/InDesign Plug-in | AISSIST in K4-Publishing integrieren | Authentifizierung, Textbox-Prüfung, Fehlernavigation |

## UX-Prinzipien

- Einen natürlichen Eingabepunkt bewahren. Sidebars und Panels liefern Kontext,
  Parameter oder Status, aber ersetzen nicht ohne Grund das zentrale Promptfeld.
- Use-Case-spezifische Optionen sichtbar machen, ohne die freie Prompt-Eingabe
  zu blockieren.
- Kontextquellen explizit steuerbar machen. Nur aktivierte Quellen stehen dem
  Modell in Folgeanfragen zur Verfügung.
- Statuszustände sichtbar machen: in Bearbeitung, bereit, abgelaufen,
  abgeschaltet, Aktion erforderlich, Moderation abgelehnt.
- Ergebnisse als Arbeitsmaterial behandeln, nicht nur als Chatnachricht.
- Kosten- und Speicherfolgen bei Medien-Workflows berücksichtigen.
- Prototypen sollen die echte Arbeitslogik zeigen, auch wenn API-Aufrufe
  simuliert werden.

## Daten, Zustände und Grenzen

| Thema | Produktregel |
|---|---|
| Dokumente/Vektordatenbanken | Document Chat und Document Flow halten Dokumente und Vektordatenbanken 14 Tage vor |
| Übersetzte Dokumente | hochgeladene Dokumente werden 14 Tage vorgehalten |
| Transkription | Audiodatei wird nach Verarbeitung gelöscht; Text bleibt erhalten |
| Bilder | generierte Bilder, bearbeitete Bilder und Referenzbilder werden 14 Tage vorgehalten |
| Bildgenerierung | Standardausgabe sind vier Bilder; ältere Bilder verschwinden nach zwei Wochen, Prompts bleiben |
| Bildreferenzen | Bild editieren unterstützt bis zu 7 Referenzbilder, adressierbar als `Bild1` bis `Bild7` |
| Audio | unterstützte Formate: m4a, mp3, mp4, wav; maximale Größe 350 MB |
| Sprechererkennung | maximal sechs Sprecher |
| Reasoning-Modelle | Parameter können im Playground nicht eingestellt werden |
| Modell-Lifecycle | Modelle können bald abgeschaltet oder bereits nicht mehr verfügbar sein |

## Begriffe

| Begriff | Bedeutung |
|---|---|
| Use Case | Startbare AISSIST-Funktion wie Freitext, Bild generieren oder Document Chat |
| Chat/Session | persönlicher Arbeitskontext in der Sidebar |
| Agent/Template | vorkonfigurierter Workflow mit Systemprompt, als Karte auswählbar |
| Quelle | aktivierbare Datei oder Bild, auf die ein Modell zugreifen darf |
| Referenzbild | Bild im Bild-editieren-Workflow, über Positionsnummer im Prompt adressierbar |
| Prompt-Ergänzung | vordefinierte Zusatzanweisung aus UI-Optionen, z. B. Stil oder Licht |
| Viererkonstellation | Ergebnisgruppe aus vier generierten Bildern |
| Aktion erforderlich | Agentmanager-Hinweis bei betroffenen Modellen/Agenten |

## Prototyping-Implikationen

- Vor jedem Prototyp klären, ob er einen bestehenden AISSIST-Use-Case erweitert
  oder einen neuen Use Case einführt.
- Die Startfläche sollte häufig `+ Erstellen`, Agent-/Use-Case-Auswahl oder
  einen klaren bestehenden Arbeitskontext zeigen.
- Medien- und Quellenzustände nicht als unsichtbare Backend-Details behandeln;
  sie sind Teil des UX-Kerns.
- Bild-Workflows brauchen Parameterflächen, Tags, Ergebnisgruppen und ggf.
  Referenzbereiche.
- Dokument-Workflows brauchen Upload, Verarbeitungsstatus, Quellenanzeige und
  eine klare Frage-/Antwort-Interaktion.
- Text-Workflows können stärker editor-/split-artig sein, wenn Eingabe und
  Ergebnis gleichzeitig sichtbar sein müssen.
- Agenten-Workflows brauchen Karten, Tags, Favoriten und einen direkten Übergang
  in eine Konversation.

## Offene Produktfragen

Diese Punkte sind in der Dokumentation nicht abschließend geklärt und sollten bei
relevanten Features erfragt oder als Annahme markiert werden:

- Welche Nutzerrollen und Berechtigungen gelten pro Use Case?
- Welche Marken-/Kundenkontexte müssen im Prototyp sichtbar sein?
- Welche Dateiformate sind in jedem Dokument-Workflow vollständig unterstützt?
- Welche konkreten Modelle/Provider sind aktuell produktiv verfügbar?
- Welche Kosteninformationen sollen Nutzende direkt im UI sehen?
- Welche Ergebnisse sind kurzlebige Chat-Artefakte und welche sollen als
  persistente Arbeitsflächen behandelt werden?
