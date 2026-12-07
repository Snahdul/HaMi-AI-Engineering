# Unser Engineering-Workflow

**Human-led · Issue-driven · Knowledge-centered · Test-driven · Evolutionary**

Wir entwickeln durch die Bearbeitung konkreter Aufträge, nicht durch vorsorglichen Ausbau einer vollständigen Plattform. Die Methodik verbindet etablierte Ansätze; sie ist kein zusätzliches Prozessframework.

**YAGNI (You Aren't Gonna Need It)** begrenzt den Umfang über alle Schritte hinweg: Code, Abstraktionen, Infrastruktur, Tests, ADRs und Studien benötigen einen nachvollziehbaren Bezug zum aktuellen Bedarf oder zu einer verbindlichen Anforderung. Notwendige Sicherheit, Qualität, Wartbarkeit und begründetes Refactoring bleiben erhalten.

## 1. Issue als Auftragsgrundgerüst

Der Mensch beschreibt Problem, Nutzen, Scope und überprüfbares Ergebnis. Das GitHub Issue hält die vereinbarten Anforderungen, Akzeptanzkriterien und relevanten Entscheidungen dauerhaft fest. Bei Bedarf werden Preconditions, Postconditions und Invarianten explizit formuliert ([Knowledge Base K02](../knowledge/README.md#k02-design-by-contract)). Die Roadmap priorisiert die Ziele; das aktive Issue steuert die Arbeit. Projektwissen gehört dem Projekt, nicht dem Agenten oder Chat.

### Feature und Teilauftrag

Feature, Entwicklungsauftrag, technische Integration und fachliche Abnahme können unterschiedliche Granularitäten haben. Ein Feature beschreibt einen vollständig abnehmbaren Nutzen; ein Teilauftrag liefert einen abgegrenzten, überprüfbaren Beitrag dazu. Kleine Arbeitspakete (Small Batches) und INVEST dienen als Orientierung: möglichst unabhängig, verhandelbar, wertbeitragend, abschätzbar, klein und testbar. Technische Aufträge müssen keinen eigenständigen Endanwendernutzen liefern, aber ihren Beitrag zum übergeordneten Ziel belegen.

Ein Feature kann durch mehrere Sub-Issues realisiert werden. Parent-Issue und Teilaufträge halten ihre jeweiligen Akzeptanzkriterien fest; echte Abhängigkeiten werden explizit verknüpft. Arbeitsbranches und Pull Requests entsprechen dem vereinbarten Scope, nicht willkürlichen Zeit- oder Dateigrenzen. Neu erkannter, unabhängiger Bedarf wird separat beauftragt. Geschlossene Sub-Issues allein beweisen nicht die Erfüllung des Feature-Vertrags.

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

## .NET-Build- und Paketstandard

Für HaMi-.NET-Solutions verwenden wir die nativen MSBuild- und NuGet-Mechanismen. Die gemeinsame Konfiguration liegt im passenden Repository-/Solution-Teilbaum, nicht in einem externen, impliziten Build-Service. Projektbezogene Abweichungen müssen nachvollziehbar bleiben.

| Datei | Verantwortung |
| --- | --- |
| `global.json` | Gewähltes .NET SDK und dessen Roll-forward-Verhalten |
| `Directory.Build.props` | Gemeinsame Build-Eigenschaften und Qualitätsvorgaben, z. B. TargetFramework, Nullable, ImplicitUsings, TreatWarningsAsErrors, soweit identisch |
| `Directory.Packages.props` | NuGet Central Package Management (CPM), eine geprüfte Version je Paket und zentralem Geltungsbereich |
| `*.csproj` | Projektspezifischer OutputType, tatsächliche PackageReference ohne lokale Version, ProjectReference, Ressourcen und begründete projektspezifische Eigenschaften |
| `.editorconfig` | Formatierungs- und Analyseregeln |
| `Directory.Build.targets` | Gemeinsame Build-Targets nur bei konkretem Bedarf; keine Infrastruktur auf Vorrat |

CPM wird mit `ManagePackageVersionsCentrally=true` und `PackageVersion` aktiviert. Die zentrale Versionstabelle ist keine Liste globaler Paketabhängigkeiten. Jedes Projekt referenziert nur die benötigten Pakete. Transitive Pinning oder VersionOverride nicht pauschal aktivieren; begründete native Sicherheits-Pins und andere Versionseinschränkungen einschließlich exakter Versionsbereiche erhalten. Bei mehreren Target Frameworks bzw. getrennten Build-Kontexten sind begründete Bedingungen und Ausnahmen zulässig.

Bei einer Migration bestehender Solutions zunächst die tatsächlichen Projekte, Imports, direkten und aufgelösten transitiven Abhängigkeiten sowie die SDK-/Build-Einstellungen erfassen. Reines Zentralisierungs-Refactoring versionserhaltend durchführen; Paketupdates, zusätzliche Referenzen, geänderte Qualitätsgates oder SDK-Wechsel sind eigene Entscheidungen. Vorher/nachher Restore-Graph, relevante Builds und Tests vergleichen. MSBuild und NuGet suchen ihre jeweiligen Props-Dateien vom Projektverzeichnis aufwärts; näher gelegene Dateien können die zentrale Konfiguration begrenzen. Isolierte Sandbox-/Replay-Samples oder historische Referenzprojekte behalten die selbstständige Buildfähigkeit; notwendige Props müssen Teil des geprüften Build-Kontexts sein oder die benötigten Eigenschaften und Versionen bleiben ausdrücklich lokal. Keine stillschweigende Abhängigkeit von Dateien außerhalb des kopierten Kontexts.

Einführung im jeweiligen Projekt erfolgt als nachvollziehbarer Issue-/PR-Auftrag; keine pauschale Migration aller bestehenden Repositories. Erste Referenz: [HaMi AI Engineering Agent, Issue #70](https://github.com/Snahdul/HaMi-AI-Engineering-Agent/issues/70), [Commit 451a6f51](https://github.com/Snahdul/HaMi-AI-Engineering-Agent/commit/451a6f51d063a938e0b5d1ec547df0f3e21e4df6) im Draft-PR #71; technische Abnahme noch ausstehend. Die Standardentscheidung ist vom Projektinhaber am 25.11.2026 bestätigt, ihre Veröffentlichung bleibt der PR-Freigabe vorbehalten.

Referenzen: [MSBuild: Customize the build by folder](https://learn.microsoft.com/en-us/visualstudio/msbuild/customize-by-directory), [NuGet: Central Package Management](https://learn.microsoft.com/nuget/consume-packages/Central-Package-Management).

## Öffentliches Workflow-Beispiel: Dokumentations-PR #9

Die ausführliche [Fallstudie zur Entstehung von HaMi AI Engineering](../case-studies/hami-ai-engineering.md) verbindet diesen PR mit den nachfolgenden Issues, Sicherheitsprüfungen und dokumentierten Korrekturen.

Der bereits gemergte [Pull Request #9](https://github.com/Snahdul/HaMi-AI-Engineering/pull/9) zeigt einen realen, öffentlich überprüfbaren Ausschnitt unserer Zusammenarbeit:

1. **Auftrag und Anforderungen:** Die bestehenden [Issues #1](https://github.com/Snahdul/HaMi-AI-Engineering/issues/1), [#2](https://github.com/Snahdul/HaMi-AI-Engineering/issues/2), [#3](https://github.com/Snahdul/HaMi-AI-Engineering/issues/3), [#5](https://github.com/Snahdul/HaMi-AI-Engineering/issues/5) und [#7](https://github.com/Snahdul/HaMi-AI-Engineering/issues/7) beschreiben die jeweiligen Ziele und Folgearbeiten.
2. **Änderung im Feature-Branch:** `docs/initial-project-foundation` enthielt Methodik, Verantwortlichkeiten, Kurzfassungen von Fallstudien, ADR und Projektvorlagen. Insgesamt betraf der PR 14 Dateien.
3. **KI-gestützte Vorprüfung:** Der PR dokumentiert eine Prüfung durch ChatGPT-Assistenz und eine automatisierte Codex-Review-Zusammenfassung. Sie ersetzen keine menschliche Freigabe.
4. **Menschliche Entscheidung:** Der Repositoryinhaber integrierte den PR am 15.11.2026 in `main`; [Merge-Commit `38cb9ffd`](https://github.com/Snahdul/HaMi-AI-Engineering/commit/38cb9ffdf2ebc39dd1ad41d126c206e63e01ea27).
5. **Offene Folgearbeiten:** Die Veröffentlichung der beschlossenen Lizenzaufteilung über [Draft-PR #13](https://github.com/Snahdul/HaMi-AI-Engineering/pull/13) ([#1](https://github.com/Snahdul/HaMi-AI-Engineering/issues/1)), nachprüfbare HaMiPulse-Belege ([#3](https://github.com/Snahdul/HaMi-AI-Engineering/issues/3)) und ausführbarer Demo-Code ([#7](https://github.com/Snahdul/HaMi-AI-Engineering/issues/7)) bleiben ausdrücklich offen.

**Nachweisgrenze:** Es handelt sich um einen Dokumentations-PR. Anwendungstests wurden dafür nicht ausgeführt; ein erfolgreicher automatisierter CI-Lauf ist nicht belegt. Die zugrunde liegenden privaten Softwareprojekte werden damit weder offengelegt noch vollständig unabhängig verifizierbar.

