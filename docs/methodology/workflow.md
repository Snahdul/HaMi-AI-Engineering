# Unser Engineering-Workflow

**Human-led · Issue-driven · Knowledge-centered · Test-driven · Evolutionary**

Wir entwickeln durch die Bearbeitung konkreter Aufträge, nicht durch vorsorglichen Ausbau einer vollständigen Plattform. Die Methodik verbindet etablierte Ansätze; sie ist kein zusätzliches Prozessframework.

**YAGNI (You Aren't Gonna Need It)** begrenzt den Umfang über alle Schritte hinweg: Code, Abstraktionen, Infrastruktur, Tests, ADRs und Studien benötigen einen nachvollziehbaren Bezug zum aktuellen Bedarf oder zu einer verbindlichen Anforderung. Notwendige Sicherheit, Qualität, Wartbarkeit und begründetes Refactoring bleiben erhalten.

## 1. Issue als Auftragsgrundgerüst

Der Mensch beschreibt Problem, Nutzen, Scope und überprüfbares Ergebnis. Das GitHub Issue hält die vereinbarten Anforderungen, Akzeptanzkriterien und relevanten Entscheidungen dauerhaft fest. Bei Bedarf werden Preconditions, Postconditions und Invarianten explizit formuliert ([Knowledge Base K02](../knowledge/README.md#k02-design-by-contract)). Die Roadmap priorisiert die Ziele; das aktive Issue steuert die Arbeit. Projektwissen gehört dem Projekt, nicht dem Agenten oder Chat.

## 2. Akzeptanz vor Implementierung (ATDD)

Klären, woran die Erfüllung des Auftrags erkannt wird, bevor neue Funktionalität implementiert wird. Acceptance Test-Driven Development (ATDD) verbindet die Perspektiven von Auftraggeber, Entwicklung und Prüfung. Die Akzeptanz kann je nach Aufgabe durch ausführbare Tests, nachvollziehbare fachliche Szenarien oder menschliches Review erfolgen; nicht jedes Issue erfordert Code.

Bestehende Fähigkeiten und gültige Nachweise zuerst prüfen und nutzen. Ist das Ziel bereits erfüllt, wird keine künstliche Implementierung oder ein erzwungener RED-Schritt erzeugt. Fachliche Anforderungen erteilen keine technischen Ausführungsrechte.

## 3. Konkreten Blocker lösen

Fehlt eine Fähigkeit, den tatsächlichen Blocker und seinen Bezug zum Akzeptanzkriterium festhalten. Zuerst vorhandene Werkzeuge und Integrationen prüfen (Make–Buy–Integrate–Defer). Bei wesentlicher Unsicherheit einen begrenzten Spike mit Frage, Aufwand und Ergebnis nutzen. Entscheidungen bei tatsächlichem Bedarf treffen (Just-in-Time Design); weitreichende Entscheidungen als ADR festhalten.

Nur wenn nötig ein abhängiges Issue anlegen; GitHub-Dependencies (blocked by/blocking) können echte Voraussetzungen sichtbar machen. Ein geschlossenes Issue allein beweist weder erfüllte Postconditions noch gültige Autorisierung. Nach Beseitigung des Blockers zum ursprünglichen Auftrag zurückkehren.

## 4. Inkrementell entwickeln (TDD und Evolutionary Architecture)

Einen kleinen durchgängigen Systempfad früh nutzbar machen (Walking Skeleton); Erweiterungen als fachliche Vertical Slices statt isolierter technischer Schichten realisieren. Bei Entwicklung des eigenen Werkzeugs vorhandene Fähigkeiten selbst einsetzen (Dogfooding). Architektur und Fähigkeiten entwickeln sich gemeinsam mit tatsächlichen Anwendungsfällen; Übertragbarkeit früh anhand eines anderen Auftrags prüfen, statt universelle Generalität vorwegzunehmen.

Bei geeigneten Softwareänderungen klassisches TDD nutzen: RED – gezielte Prüfung zeigt das konkrete fehlende Verhalten; GREEN – kleinste geeignete Lösung implementieren oder integrieren; REFACTOR – Struktur verbessern, ohne nachgewiesene Eigenschaften zu verlieren. Der äußere ATDD-Zyklus bestimmt das fachliche Ziel, innere TDD-Zyklen treiben die Implementierung (Outside-in). Änderungen in abgegrenzten Branches und Pull Requests vorlegen. Keine Tests absichtlich schwächen, um einen Kandidaten zu akzeptieren.

## 5. Unabhängig und risikogerecht prüfen

Deterministische Kontrollen (z. B. Rechte, Budgets, Zustandsübergänge) und variable KI-Lösungsfindung unterscheiden. Verträge und Invarianten durch geeignete Unit-, Contract-, Integrations-, Property-/Model-based- oder Akzeptanztests prüfen. Stochastische Operationen anhand relevanter Ergebniseigenschaften bewerten; bei Bedarf reproduzierbare Evaluationsbedingungen, geeignete Stichproben und menschliche Beurteilung vorsehen. Keine allgemeine Qualitätsgarantie aus einem einzelnen erfolgreichen Modelllauf ableiten.

Architecture Fitness Functions schützen wesentliche Architektureigenschaften kontinuierlich, soweit diese im konkreten System relevant sind. Gültige Nachweise nicht ohne Grund wiederholen; tatsächliche Abhängigkeiten, geänderte Revisionen, Plattformrisiken und Sicherheitsanforderungen berücksichtigen. Keine pauschale Vollregression für jede Änderung. Automatisierte Tests ersetzen keine fachliche Validierung.

## 6. Review und Freigabe

Der Mensch prüft Ergebnis, Nachweise, verbleibende Grenzen und entscheidet über die Integration. KI-Ausgaben gelten nicht ohne Prüfung als freigegeben. Ein Issue wird bei Erfüllung der Akzeptanzkriterien abgeschlossen; Abweichung oder Abbruch ausdrücklich dokumentieren und nicht als Erfolg umdeuten. Sicherheits-, Datenschutz-, Publikations- und Autorisierungsgrenzen bleiben verbindlich.

## 7. Wissen sichern und weiterarbeiten

Ergebnisse, relevante Entscheidungen, Problemursachen und offene Punkte im Projekt festhalten; übertragbare Erkenntnisse in der [Engineering Knowledge Base](../knowledge/README.md) ergänzen. Keine doppelte Dokumentation. Der nächste konkrete Auftrag bestimmt den weiteren Entwicklungsbedarf.

**Leitlinie:** Nicht die Architektur erzeugt die Arbeitsaufträge, sondern die Arbeitsaufträge treiben die Evolution der Architektur. Nachweisbarer fachlicher Nutzen bestimmt den Fortschritt.

Vertiefung: [K16 – Test-driven Engineering](../knowledge/README.md#k16-test-driven-engineering), [Agile Alliance: ATDD](https://agilealliance.org/glossary/atdd/), [TDD](https://agilealliance.org/glossary/tdd/), [Martin Fowler: YAGNI](https://martinfowler.com/bliki/Yagni.html), [GitHub: Issue Dependencies](https://docs.github.com/en/issues/tracking-your-work-with-issues/using-issues/creating-issue-dependencies). Walking Skeleton (Alistair Cockburn), Outside-in TDD (Steve Freeman / Nat Pryce, *Growing Object-Oriented Software, Guided by Tests*) und Evolutionary Architecture (Neal Ford / Rebecca Parsons u. a., *Building Evolutionary Architectures*) sind ergänzende Referenzen.

## Öffentliches Workflow-Beispiel: Dokumentations-PR #9

Die ausführliche [Fallstudie zur Entstehung von HaMi AI Engineering](../case-studies/hami-ai-engineering.md) verbindet diesen PR mit den nachfolgenden Issues, Sicherheitsprüfungen und dokumentierten Korrekturen.

Der bereits gemergte [Pull Request #9](https://github.com/Snahdul/HaMi-AI-Engineering/pull/9) zeigt einen realen, öffentlich überprüfbaren Ausschnitt unserer Zusammenarbeit:

1. **Auftrag und Anforderungen:** Die bestehenden [Issues #1](https://github.com/Snahdul/HaMi-AI-Engineering/issues/1), [#2](https://github.com/Snahdul/HaMi-AI-Engineering/issues/2), [#3](https://github.com/Snahdul/HaMi-AI-Engineering/issues/3), [#5](https://github.com/Snahdul/HaMi-AI-Engineering/issues/5) und [#7](https://github.com/Snahdul/HaMi-AI-Engineering/issues/7) beschreiben die jeweiligen Ziele und Folgearbeiten.
2. **Änderung im Feature-Branch:** `docs/initial-project-foundation` enthielt Methodik, Verantwortlichkeiten, Kurzfassungen von Fallstudien, ADR und Projektvorlagen. Insgesamt betraf der PR 14 Dateien.
3. **KI-gestützte Vorprüfung:** Der PR dokumentiert eine Prüfung durch ChatGPT-Assistenz und eine automatisierte Codex-Review-Zusammenfassung. Sie ersetzen keine menschliche Freigabe.
4. **Menschliche Entscheidung:** Der Repositoryinhaber integrierte den PR am 15.11.2026 in `main`; [Merge-Commit `38cb9ffd`](https://github.com/Snahdul/HaMi-AI-Engineering/commit/38cb9ffdf2ebc39dd1ad41d126c206e63e01ea27).
5. **Offene Folgearbeiten:** Die Veröffentlichung der beschlossenen Lizenzaufteilung über [Draft-PR #13](https://github.com/Snahdul/HaMi-AI-Engineering/pull/13) ([#1](https://github.com/Snahdul/HaMi-AI-Engineering/issues/1)), nachprüfbare HaMiPulse-Belege ([#3](https://github.com/Snahdul/HaMi-AI-Engineering/issues/3)) und ausführbarer Demo-Code ([#7](https://github.com/Snahdul/HaMi-AI-Engineering/issues/7)) bleiben ausdrücklich offen.

**Nachweisgrenze:** Es handelt sich um einen Dokumentations-PR. Anwendungstests wurden dafür nicht ausgeführt; ein erfolgreicher automatisierter CI-Lauf ist nicht belegt. Die zugrunde liegenden privaten Softwareprojekte werden damit weder offengelegt noch vollständig unabhängig verifizierbar.

