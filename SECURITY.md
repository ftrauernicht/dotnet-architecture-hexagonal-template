# Sicherheit

## Eine Lücke melden

Bitte **nicht als öffentliches Issue.** Nutzen Sie bei GitHub die private
Meldung: *Security → Report a vulnerability*. Die Funktion ist für dieses
Repository eingeschaltet; was Sie dort schreiben, sieht nur ich.

Dies ist eine Vorlage zum Klonen, kein betriebener Dienst und kein Produkt mit
Bereitschaftsdienst. Eine Antwort kann ein paar Tage dauern. Ein Dankeschön
gibt es trotzdem.

## Welche Stände gepflegt werden

Nur `main` und das jeweils neueste Release.

## Angriffsfläche

Hier läuft nichts im Netz. Was diese Vorlage angreifbar macht, ist etwas
anderes: **wer sie klont, erbt ihre Entscheidungen.** Eine schwache
Voreinstellung hier wird zur schwachen Voreinstellung in jedem Projekt, das
daraus entsteht. Deshalb zählt für dieses Repository vor allem die Lieferkette:

- **Paketquellen und Versionen.** [`nuget.config`](nuget.config) legt die
  Quellen fest, [`Directory.Packages.props`](Directory.Packages.props) über
  zentrale Paketverwaltung jede Version an einer Stelle. Ein Projekt kann sich
  keine eigene, ältere Fassung ziehen.
- **Fremde Actions in der CI.** Die Workflows binden Actions auf einen
  Commit-Hash, nicht auf ein bewegliches Tag. Ein übernommenes
  Action-Repository kann die Pipeline damit nicht nachträglich umschreiben.
- **Was die Pipeline veröffentlicht.** `publish.yml` baut eine
  selbstenthaltende Einzeldatei. Wer die Vorlage übernimmt, veröffentlicht
  damit auch, was sie an Abhängigkeiten mitbringt.

Was **nicht** hierher gehört: Lücken in einer Anwendung, die aus dieser Vorlage
entstanden ist — die melden Sie bitte dort. Hierher gehört es nur, wenn die
Ursache eine Voreinstellung *dieser* Vorlage ist. Dann ist es eine Lücke mit
Reichweite, und ich will davon wissen.

## Was dafür getan ist

| Maßnahme | Wo |
|---|---|
| Geheimnis-Suche und Schwachstellen-Prüfung bei jedem Lauf | `.github/workflows/security.yml` |
| Fremde Actions auf Commit-Hash festgenagelt | `.github/workflows/` |
| Zentrale Paketverwaltung: jede Version an einer Stelle | `Directory.Packages.props` |
| Festgelegte Paketquellen | `nuget.config` |
| Architekturregeln als Tests, nicht als Absicht | `tests/` |
| Dependabot wöchentlich, Sicherheitswarnungen, private Meldung | `.github/dependabot.yml`, Repository-Einstellungen |
