# Unser Engineering-Workflow

**Human-led · Issue-driven · Knowledge-centered · Test-driven · Evolutionary**

Wir entwickeln durch die Bearbeitung konkreter Aufträge, nicht durch vorsorglichen Ausbau einer vollständigen Plattform. Die Methodik verbindet etablierte Ansätze; sie ist kein zusätzliches Prozessframework.

**YAGNI (You Aren't Gonna Need It)** begrenzt den Umfang über alle Schritte hinweg: Code, Abstraktionen, Infrastruktur, Tests, ADRs und Studien benötigen einen nachvollziehbaren Bezug zum aktuellen Bedarf oder zu einer verbindlichen Anforderung. Notwendige Sicherheit, Qualität, Wartbarkeit und begründetes Refactoring bleiben erhalten.

## 1. Issue als Auftragsgrundgerüst

Der Mensch beschreibt Problem, Nutzen, Scope und überprüfbares Ergebnis. Das GitHub Issue hält die vereinbarten Anforderungen, Akzeptanzkriterien und relevanten Entscheidungen dauerhaft fest. Bei Bedarf werden Preconditions, Postconditions und Invarianten explizit formuliert ([Knowledge Base K02](../knowledge/README.md#k02-design-by-contract)). Die Roadmap priorisiert die Ziele; das aktive Issue steuert die Arbeit. Projektwissen gehört dem Projekt, nicht dem Agenten oder Chat.

### Feature und Teilauftrag

Feature, Entwicklungsauftrag, technische Integration und fachliche Abnahme können unterschiedliche Granularitäten haben. Ein Feature beschreibt einen vollständig abnehmbaren Nutzen; ein Teilauftrag liefert einen abgegrenzten, überprüfbaren Beitrag dazu. Kleine Arbeitspakete (Small Batches) und INVEST dienen als Orientierung: möglichst unabhängig, verhandelbar, wertbeitragend, abschätzbar, klein und testbar. Technische Aufträge müssen keinen eigenständigen Endanwendernutzen liefern, aber ihren Beitrag zum übergeordneten Ziel belegen.

Ein Feature kann durch mehrere Sub-Issues realisiert werden. Parent-Issue und Teilaufträge halten ihre jeweiligen Akzeptanzkriterien fest; echte Abhängigkeiten werden explizit verknüpft. Arbeitsbranches und Pull Requests entsprechen dem vereinbarten Scope, nicht willkürlichen Zeit- oder Dateigrenzen. Neu erkannter, unabhängiger Bedarf wird separat beauftragt. Geschlossene Sub-Issues allein beweisen nicht die Erfüllung des Feature-Vertrags.

### Erprobung: Vertragsgebundene Issue-Bearbeitung

Die folgenden gemeinsam abgestimmten Regeln konkretisieren die logischen Verantwortlichkeiten des bestehenden Issue-driven-Ansatzes. Ihre praktische Ausgestaltung wird zunächst mit vorhandenen Werkzeugen an einem kleinen realen Auftrag überprüft ([K19](../knowledge/README.md#k19-programmier-idempotenz-und-reproduzierbare-entwicklungsaufträge), [Methodik-Issue #39](https://github.com/Snahdul/HaMi-AI-Engineering/issues/39)). Keine neue Prozessengine, keine zwingend vier physischen Issues, keine zusätzliche Agentenarchitektur auf Vorrat.

| Verantwortung | Precondition | Postcondition / persistentes Ergebnis |
| --- | --- | --- |
| Feature | Bedarf erkannt; gemeinsame Auswahl und Abstimmung autorisiert | Abgestimmtes Ziel, Nutzen, Scope und Nichtziele |
| Requirements | Gültiges Feature-Ziel | Gemeinsam erarbeitete, konsistente, überprüfbare und freigegebene Spezifikation mit stabilen Anforderungsreferenzen |
| Test | Freigegebene Requirements und relevante bestehende Verträge/Invarianten | Rückverfolgbare, unabhängige Prüfspezifikation und erforderliche ausführbare Akzeptanztests; Nachweis ihrer Aussagekraft am Ausgangsstand |
| Development | Gültige Requirements und Prüfspezifikation, festgelegter Ausgangsstand, ausdrückliche Beauftragung | Auftragskonforme Implementierung, bestandene erforderliche Prüfungen und revisionsgebundene Nachweise; unabhängiges Review und menschliche Abnahme nach Abschnitt 6 |

**Übergreifende Precondition: validierter Arbeitskontext.** Vor der jeweiligen beauftragten Bearbeitung sind die relevanten Artefakte hinsichtlich Vollständigkeit, Konsistenz, Gültigkeit, Provenance, Relevanz und Autorisierung zu prüfen. Die maßgeblichen Fassungen von Methodik, Manifest, ADRs, Vorgängerergebnissen, Ausgangsquellen und Prüfnachweisen referenzieren, nicht kopieren. Der Umfang der Kontextprüfung richtet sich nach der Verantwortung; sie darf nicht die noch zu erarbeitenden Ergebnisse des aktuellen Issues voraussetzen. Bei wesentlichem Widerspruch oder fehlender Voraussetzung gezielt an die zuständige Verantwortung zurückgeben. Eine formal erfüllte Precondition erteilt keine Ausführungsberechtigung.

**Human-led und Scope:** Bedarfserkennung, gemeinsame Auswahl und fachliche Abstimmung gehen der Anlage eines dedizierten Entwicklungsissues bzw. der Beauftragung voraus. Allgemeine Zustimmung zu einer Vorgehensweise ist keine Freigabe für eine selbst ausgewählte Aufgabe. Bearbeitungsreife, Ausführungsberechtigung, Publikationsfreigabe und Mergefreigabe bleiben unterscheidbar. Keine nachgelagerte Bearbeitung verändert eigenmächtig die autoritative Spezifikation. Neue wesentliche Architekturentscheidungen gemeinsam treffen und als ADR wiederverwendbar dokumentieren.

**Traceability und Test-first:** Jede überprüfbare Anforderung besitzt einen geeigneten Nachweis; jeder Testanspruch referenziert die autoritative Anforderung, den bestehenden Vertrag oder die Invariante, die er überprüft. Keine neuen fachlichen Anforderungen durch Tests. Ein Test darf mehrere Anforderungen prüfen und eine Anforderung mehrere Tests benötigen. Fehlende Anforderungen zur gemeinsamen Klärung an Requirements zurückgeben. Bereits erfüllte Anforderungen bleiben GREEN; noch fehlendes Verhalten wird vor der Implementierung durch gezieltes RED nachgewiesen, sofern technisch sinnvoll, mit erwarteter Fehlerursache. Nicht ausführbare Kriterien benötigen einen geeigneten anderen Abnahmenachweis. Akzeptanztests werden vor dem Development-Auftrag als gültige Prüfbasis festgelegt. Innere Unit-/Komponententestzyklen bleiben Teil des Development-Auftrags (Outside-in TDD). Der Developer darf die vorgegebenen Akzeptanztests nicht zur Anpassung an seine Lösung ändern.

**Persistenz und Änderung:** Jedes Ergebnis hat eine eindeutig verantwortliche Quelle. Issues halten Abstimmungen, Zuständigkeit, Referenzen und Abnahme fest; ausführbare Tests, Quellcode und revisionsgebundene Spezifikationen verbleiben im Git-Repository. Abhängige Aufträge referenzieren die maßgebliche Ergebnisfassung. Bei einer geänderten Anforderung werden die betroffenen Tests und nachgelagerten Aufträge neu bewertet; bei einem unzutreffenden Test erfolgt die Korrektur in der Test-Verantwortung, bei einer fehlerhaften Implementierung in der Development-Verantwortung. Gültige nicht betroffene Ergebnisse und Nachweise bleiben erhalten. Keine erneute Bearbeitung allein aufgrund eines neuen Chats.

**Minimaler praktischer Nachweis:** [HaMi Agentic Engineering #43](https://github.com/Snahdul/HaMi-Agentic-Engineering/issues/43) ist der gemeinsam gewählte Referenzauftrag: minimale direkt aufrufbare .NET-Wetterfunktion, vier abgestimmte fachliche Fälle, keine HTTP-API oder Dialogfortsetzung. Die vorhandene Spezifikation wird wiederverwendet; Test- und Development-Verantwortlichkeit sowie deren Freigaben werden gemeinsam konkretisiert. Unabhängige Entwicklungsversuche vergleichen Vertragstreue, Architekturtreue, relevante Abweichungen, Nacharbeit und Aufwand unter festgelegten Bedingungen. Bei bereits erfülltem Auftrag No-op bezüglich der vereinbarten Softwarewirkung prüfen. Keine Aussage über die Wirksamkeit ohne Versuchsergebnis; Versuchszahl, konkrete Ausführung und Ressourcenrahmen separat abstimmen.

## 2. Akzeptanz vor Implementierung (ATDD)

Klären, woran die Erfüllung des Auftrags erkannt wird, bevor neue Funktionalität implementiert wird. Acceptance Test-Driven Development (ATDD) verbindet die Perspektiven von Auftraggeber, Entwicklung und Prüfung. Die Akzeptanz kann je nach Aufgabe durch ausführbare Tests, nachvollziehbare fachliche Szenarien oder menschliches Review erfolgen; nicht jedes Issue erfordert Code.

Bestehende Fähigkeiten und gültige Nachweise zuerst prüfen und nutzen. Ist das Ziel bereits erfüllt, wird keine künstliche Implementierung oder ein erzwungener RED-Schritt erzeugt. Fachliche Anforderungen erteilen keine technischen Ausführungsrechte.

## 3. Konkreten Blocker lösen

Fehlt eine Fähigkeit, den tatsächlichen Blocker und seinen Bezug zum Akzeptanzkriterium festhalten. Zuerst vorhandene Werkzeuge und Integrationen prüfen (Make–Buy–Integrate–Defer). Bei wesentlicher Unsicherheit einen begrenzten Spike mit Frage, Aufwand und Ergebnis nutzen. Entscheidungen bei tatsächlichem Bedarf treffen (Just-in-Time Design); weitreichende Entscheidungen als ADR festhalten.

Nur wenn nötig ein abhängiges Issue anlegen; GitHub-Dependencies (blocked by/blocking) können echte Voraussetzungen sichtbar machen. Ein geschlossenes Issue allein beweist weder erfüllte Postconditions noch gültige Autorisierung. Nach Beseitigung des Blockers zum ursprünglichen Auftrag zurückkehren.

## 4. Inkrementell entwickeln (TDD und Evolutionary Architecture)

Einen kleinen durchgängigen Systempfad früh nutzbar machen (Walking Skeleton); Erweiterungen als fachliche Vertical Slices statt isolierter technischer Schichten realisieren. Bei Entwicklung des eigenen Werkzeugs vorhandene Fähigkeiten selbst einsetzen (Dogfooding). Architektur und Fähigkeiten entwickeln sich gemeinsam mit tatsächlichen Anwendungsfällen; Übertragbarkeit früh anhand eines anderen Auftrags prüfen, statt universelle Generalität vorwegzunehmen.

Bei geeigneten Softwareänderungen klassisches TDD nutzen: RED – gezielte Prüfung zeigt das konkrete fehlende Verhalten; GREEN – kleinste geeignete Lösung implementieren oder integrieren; REFACTOR – Struktur verbessern, ohne nachgewiesene Eigenschaften zu verlieren. Der äußere ATDD-Zyklus bestimmt das fachliche Ziel, innere TDD-Zyklen treiben die Implementierung (Outside-in). Änderungen in abgegrenzten Branches und Pull Requests vorlegen. Keine Tests absichtlich schwächen, um einen Kandidaten zu akzeptieren.

### Branching und Integration

Kurzlebige Arbeitsbranches, kleine Änderungen und häufige Integration halten Feedbackschleifen kurz. Direkte Integration in die Mainline ist geeignet, wenn der Auftrag einen abnehmbaren, gesunden Stand ergibt und keine unfertige Funktionalität unzulässig veröffentlicht. Wenn ein Feature erst nach mehreren Teilaufträgen übernommen werden soll, kann ein gemeinsamer Integrationspuffer (Team Integration Branch) oder ein featurebezogener Integrationsbranch eingesetzt werden.

Ein mögliches Referenzmodell ist `issue/* → developer → main`: Teilaufträge werden nach Prüfung in den Integrationspuffer übernommen; erst das vollständige Feature wird nach Gesamtprüfung und menschlicher Freigabe in die Mainline integriert. Das ist keine Pflicht zur Einführung von Gitflow oder zusätzlicher Branch-Typen. Branch-Namen, Lebensdauer, Synchronisation mit der Mainline und Integrationsautorität bestimmt das Projekt. Der Puffer bleibt build- und testfähig; temporäre Arbeitsbranches werden nach bestätigter Integration entsprechend der Projektregeln bereinigt. Der Puffer darf bei seiner Übernahme keine fachlich nicht freigegebenen Änderungen mittransportieren. Bei gleichzeitig begonnenen Features sind getrennte Integrationszweige oder andere ausdrücklich geregelte Isolationsmechanismen zu wählen; ohne solche Regelung nur einen Feature-Scope im gemeinsamen Puffer bearbeiten. Feature Toggles können eine Alternative sein, wenn die Veröffentlichung inaktiven Codes zulässig ist.

## 5. Unabhängig und risikogerecht prüfen

Deterministische Kontrollen (z. B. Rechte, Budgets, Zustandsübergänge) und variable KI-Lösungsfindung unterscheiden. Verträge und Invarianten durch geeignete Unit-, Contract-, Integrations-, Property-/Model-based- oder Akzeptanztests prüfen. Stochastische Operationen anhand relevanter Ergebniseigenschaften bewerten; bei Bedarf reproduzierbare Evaluationsbedingungen, geeignete Stichproben und menschliche Beurteilung vorsehen. Keine allgemeine Qualitätsgarantie aus einem einzelnen erfolgreichen Modelllauf ableiten.

Architecture Fitness Functions schützen wesentliche Architektureigenschaften kontinuierlich, soweit diese im konkreten System relevant sind. Gültige Nachweise nicht ohne Grund wiederholen; tatsächliche Abhängigkeiten, geänderte Revisionen, Plattformrisiken und Sicherheitsanforderungen berücksichtigen. Keine pauschale Vollregression für jede Änderung. Automatisierte Tests ersetzen keine fachliche Validierung.

## 6. Review und Freigabe

Der Mensch prüft Ergebnis, Nachweise, verbleibende Grenzen und entscheidet über die Integration. KI-Ausgaben gelten nicht ohne Prüfung als freigegeben. Sicherheits-, Datenschutz-, Publikations- und Autorisierungsgrenzen bleiben verbindlich; ein zusätzlicher Branch erteilt keine zusätzlichen Rechte.

**Teilauftrag – Definition of Done:** vereinbarter Scope und Akzeptanzkriterien erfüllt, relevante Prüfungen und Review dokumentiert, bei versionsverwalteten Änderungen autorisierte Integration in den vorgesehenen Zielbranch und dessen gesunder Zustand nachgewiesen. Bei Aufträgen ohne solche Änderungen genügt die vereinbarte Ergebnisabnahme. Erst danach Abschluss des Issues; bei Nicht-Default-Branches den Abschluss explizit dokumentieren (GitHub-Closing-Keywords im PR wirken nur bei Ziel Default-Branch).

**Feature – Definition of Done:** erforderliche Teilaufträge abgeschlossen, übergeordneter Akzeptanzvertrag am tatsächlichen Integrationskandidaten erfüllt, relevante Integrations- und Regressionstests bestanden, keine unfreigegebenen Änderungen enthalten, menschliche Abnahme und autorisierte Integration in die Mainline erfolgt. Bei direkter Integration können beide Abschlüsse zusammenfallen. Abweichung oder Abbruch ausdrücklich dokumentieren und nicht als Erfolg umdeuten.

Prüfnachweise an Revision, relevante Abhängigkeiten, Umgebung und Prüfbedingungen binden (K10); bei verändertem Integrationsstand deren Gültigkeit erneut bewerten. Bestehende verpflichtende Gates einhalten, keine pauschale doppelte Vollregression auf mehreren Branch-Ebenen.

## 7. Wissen sichern und weiterarbeiten

Ergebnisse, relevante Entscheidungen, Problemursachen und offene Punkte im Projekt festhalten; übertragbare Erkenntnisse in der [Engineering Knowledge Base](../knowledge/README.md) ergänzen. Keine doppelte Dokumentation. Der nächste konkrete Auftrag bestimmt den weiteren Entwicklungsbedarf.

**Leitlinie:** Nicht die Architektur erzeugt die Arbeitsaufträge, sondern die Arbeitsaufträge treiben die Evolution der Architektur. Nachweisbarer fachlicher Nutzen bestimmt den Fortschritt.

Vertiefung: [K17 – Feature Decomposition, Branching und Integration](../knowledge/README.md#k17-feature-decomposition-branching-und-integration), [K16 – Test-driven Engineering](../knowledge/README.md#k16-test-driven-engineering), [Agile Alliance: ATDD](https://agilealliance.org/glossary/atdd/), [TDD](https://agilealliance.org/glossary/tdd/), [Martin Fowler: YAGNI](https://martinfowler.com/bliki/Yagni.html), [GitHub: Issue Dependencies](https://docs.github.com/en/issues/tracking-your-work-with-issues/using-issues/creating-issue-dependencies). Walking Skeleton (Alistair Cockburn), Outside-in TDD (Steve Freeman / Nat Pryce, *Growing Object-Oriented Software, Guided by Tests*) und Evolutionary Architecture (Neal Ford / Rebecca Parsons u. a., *Building Evolutionary Architectures*) sind ergänzende Referenzen.

## Öffentliches Workflow-Beispiel: Dokumentations-PR #9

Die ausführliche [Fallstudie zur Entstehung von HaMi AI Engineering](../case-studies/hami-ai-engineering.md) verbindet diesen PR mit den nachfolgenden Issues, Sicherheitsprüfungen und dokumentierten Korrekturen.

Der bereits gemergte [Pull Request #9](https://github.com/Snahdul/HaMi-AI-Engineering/pull/9) zeigt einen realen, öffentlich überprüfbaren Ausschnitt unserer Zusammenarbeit:

1. **Auftrag und Anforderungen:** Die bestehenden [Issues #1](https://github.com/Snahdul/HaMi-AI-Engineering/issues/1), [#2](https://github.com/Snahdul/HaMi-AI-Engineering/issues/2), [#3](https://github.com/Snahdul/HaMi-AI-Engineering/issues/3), [#5](https://github.com/Snahdul/HaMi-AI-Engineering/issues/5) und [#7](https://github.com/Snahdul/HaMi-AI-Engineering/issues/7) beschreiben die jeweiligen Ziele und Folgearbeiten.
2. **Änderung im Feature-Branch:** `docs/initial-project-foundation` enthielt Methodik, Verantwortlichkeiten, Kurzfassungen von Fallstudien, ADR und Projektvorlagen. Insgesamt betraf der PR 14 Dateien.
3. **KI-gestützte Vorprüfung:** Der PR dokumentiert eine Prüfung durch ChatGPT-Assistenz und eine automatisierte Codex-Review-Zusammenfassung. Sie ersetzen keine menschliche Freigabe.
4. **Menschliche Entscheidung:** Der Repositoryinhaber integrierte den PR am 15.11.2026 in `main`; [Merge-Commit `38cb9ffd`](https://github.com/Snahdul/HaMi-AI-Engineering/commit/38cb9ffdf2ebc39dd1ad41d126c206e63e01ea27).
5. **Offene Folgearbeiten:** Die Veröffentlichung der beschlossenen Lizenzaufteilung über [Draft-PR #13](https://github.com/Snahdul/HaMi-AI-Engineering/pull/13) ([#1](https://github.com/Snahdul/HaMi-AI-Engineering/issues/1)), nachprüfbare HaMiPulse-Belege ([#3](https://github.com/Snahdul/HaMi-AI-Engineering/issues/3)) und ausführbarer Demo-Code ([#7](https://github.com/Snahdul/HaMi-AI-Engineering/issues/7)) bleiben ausdrücklich offen.

**Nachweisgrenze:** Es handelt sich um einen Dokumentations-PR. Anwendungstests wurden dafür nicht ausgeführt; ein erfolgreicher automatisierter CI-Lauf ist nicht belegt. Die zugrunde liegenden privaten Softwareprojekte werden damit weder offengelegt noch vollständig unabhängig verifizierbar.

