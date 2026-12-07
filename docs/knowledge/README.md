# HaMi Engineering Knowledge Base

Projektübergreifendes Nachschlagewerk für Software Engineering und Agentic Engineering.

**Stand:** 04.12.2026 · Grundlagenplanung von HaMi Agentic Engineering (F02/F03), ergänzt um Feature Decomposition und Integration.

## Zweck und Verwendung

Diese Sammlung beschreibt etablierte Konzepte, typische Entwurfsfragen, ihre Wechselwirkungen und übertragbare Erfahrungen. Sie ist weder ein verbindlicher Architekturentwurf noch eine Sammlung pauschaler Implementierungspflichten. Fachliche Verträge, verbindliche Entscheidungen (ADRs), konkrete Anforderungen und revisionsgebundene Nachweise verbleiben im jeweils verantwortlichen Projekt. Historische Beobachtungen werden von Interpretationen und Empfehlungen unterschieden.

Die Themen bilden verschiedene Betrachtungsperspektiven desselben Systems. Bei Bedarf werden einzelne Abschnitte vertieft und in eigene Wissensseiten ausgelagert; zunächst genügt diese Seite. Neue Inhalte sollen bestehendes Wissen ergänzen oder korrigieren, nicht duplizieren.

## Themenübersicht

| Thema | Zentrale Frage |
| --- | --- |
| [Verantwortlichkeiten und Interdependenzen](#k01-verantwortlichkeiten-und-interdependenzen) | Wer ist wofür verantwortlich, und was hängt wovon ab? |
| [Design by Contract](#k02-design-by-contract) | Was wird vorausgesetzt, garantiert und erhalten? |
| [Zustandsmodelle und Automatentheorie](#k03-zustandsmodelle-und-automatentheorie) | Welche Zustände und Übergänge sind zulässig? |
| [Determinismus und KI](#k04-determinismus-und-ki) | Wo brauchen wir Eindeutigkeit, wo Lösungsvariabilität? |
| [Idempotenz und Wirkungssemantik](#k05-idempotenz-und-wirkungssemantik) | Was geschieht bei Wiederholung und unbekannter Wirkung? |
| [Fehler, Recovery und Kompensation](#k06-fehler-recovery-und-kompensation) | Wie bleibt die Bearbeitung nach Fehlern kontrollierbar? |
| [Safety, Liveness und Termination](#k07-safety-liveness-und-termination) | Bleibt das System sicher und macht es Fortschritt? |
| [Nebenläufigkeit und Konsistenz](#k08-nebenläufigkeit-und-konsistenz) | Wie bleiben gemeinsam genutzte Zustände konsistent? |
| [Wissen, Unsicherheit und Provenance](#k09-wissen-unsicherheit-und-provenance) | Was wissen wir tatsächlich, und woher? |
| [Versionierung und Nachweisgültigkeit](#k10-versionierung-und-nachweisgültigkeit) | Wann gelten Wissen, Freigaben und Nachweise weiter? |
| [Menschliche Kontrolle](#k11-menschliche-kontrolle) | Wann und wie kann oder muss der Mensch eingreifen? |
| [Vertrauensgrenzen und Evolution](#k12-vertrauensgrenzen-und-evolution) | Wie bleibt die Kontrolle unabhängig vom Kandidaten? |
| [Formale Analyse](#k13-formale-analyse) | Welche Eigenschaften lassen sich auf Modellebene prüfen? |
| [Zielkonflikte und Technologiewahl](#k14-zielkonflikte-und-technologiewahl) | Welche Lösung erfüllt die Anforderungen wirtschaftlich? |
| [K20 – Technologiegrenzen und generische Agentenergebnisverträge](K20-agent-execution-result-contracts.md) | Wie entkoppeln wir den Agentenlauf von zentralen Aufruf- und Ergebnisverträgen? |
| [Verifikation, Validierung und Nutzen](#k15-verifikation-validierung-und-nutzen) | Erfüllen wir Anforderungen und erreichen wir das tatsächliche Ziel? |
| [Test-driven Engineering](#k16-test-driven-engineering) | Wie treiben Akzeptanzkriterien und Tests die evolutionäre Entwicklung? |
| [Feature Decomposition, Branching und Integration](#k17-feature-decomposition-branching-und-integration) | Wie stimmen wir Auftragsumfang, Integration und Feature-Abnahme aufeinander ab? |
| [Semantisches Agent Routing und technische Auswahlprüfung](#k18-semantisches-agent-routing-und-technische-auswahlprüfung) | Wie trennen wir semantischen Vorschlag, technische Validierung und Ausführung? |
| [Programmier-Idempotenz und reproduzierbare Entwicklungsaufträge](#k19-programmier-idempotenz-und-reproduzierbare-entwicklungsaufträge) | Wie erhalten wir bei wiederholter Beauftragung vergleichbare Ergebnisse ohne unnötige Änderungen? |

## K01 Verantwortlichkeiten und Interdependenzen

**Separation of Concerns, Interdependency Analysis, Design Structure Matrix (DSM).**

Die Trennung von Verantwortlichkeiten bedeutet nicht deren Unabhängigkeit. Fachliche Verantwortlichkeiten umfassen etwa Intention und Anforderungen, Governance, Projektwissen, Auftragsmanagement, Planung und Orchestrierung, Capability Management, Ausführung, Verifikation und Ergebnistransfer. Übergreifende Belange sind unter anderem Security, Persistenz, Recovery, Ressourcen, Observability, Portabilität, Wartbarkeit und Datenschutz. Diese Aufteilung ist ein Analysemodell, keine Komponenten- oder Schichtenarchitektur.

Abhängigkeiten können informationell, semantisch, zeitlich, zustandsbezogen, autoritätsbezogen, ressourcenbezogen oder qualitätsbezogen sein. Sie können gerichtet, wechselseitig, transitiv oder zunächst verborgen sein. Eine DSM kann sie sichtbar machen; Szenarien und Verträge erklären ihre tatsächliche Bedeutung. Entscheidungsgruppen sollten nach tatsächlicher Kopplung statt nach isolierten Themen gebildet werden. Auch die Gruppen können voneinander abhängen.

**Beispiel:** Autonome Fehlerkorrektur erfordert unabhängige Diagnostik, Kenntnis möglicher Wirkungen, eine zulässige Korrekturstrategie, Autorisierung, Ressourcen und erneute Verifikation. Keine dieser Perspektiven darf unabhängig vom Gesamtvorgang entworfen werden.

**Entwurfsfrage:** Was muss gemeinsam entschieden werden, was kann modular realisiert oder bewusst zurückgestellt werden?

## K02 Design by Contract

**Design by Contract (DbC), Contract Composition, Assume–Guarantee Reasoning.**

- Preconditions (PRE): Bedingungen, die vor einer Operation erfüllt sein müssen.
- Postconditions (POST): Garantien bei erfolgreicher Operation unter den vereinbarten Voraussetzungen.
- Invariants (INV): Eigenschaften, die in ihrem definierten Geltungsbereich erhalten bleiben müssen.
- Exceptional Postconditions: Verpflichtungen und mögliche Zustände bei nicht erfolgreicher Ausführung.

Postconditions einer Operation können Voraussetzungen nachfolgender Operationen erfüllen. Ein Vertrag muss auch Wirkung, Fehler, Wiederholung, Geltungsbereich und Prüfbarkeit berücksichtigen. Invarianten können systemweit, auftragsbezogen, domänenspezifisch oder operationsbezogen sein; ihr Geltungszeitpunkt (kontinuierlich oder an definierten Grenzen) ist ausdrücklich zu bestimmen.

Conditions eignen sich zugleich als Dokumentation, Grundlage der Verifikation und als bewertete Zustandsinformation. Definition, Erfüllungsbewertung, Evidenz, Gültigkeit und daraus abgeleiteter Status sind getrennte Konzepte. Eine Condition kann beispielsweise als erfüllt, verletzt oder unbekannt bewertet werden; veraltete oder widersprüchliche Evidenz ist gesondert kenntlich zu machen. Ein abgeleiteter Status READY kann aus den Preconditions folgen, ersetzt aber weder tatsächliche Lifecycle-Ereignisse noch die aktuelle Prüfung vor Dispatch.

**Beispiel:** PRE Auftrag gültig, Operation autorisiert, Ressourcen verbindlich reserviert; POST Ergebnis und Wirkungsnachweis vorhanden; INV keine eigenmächtige Rechte- oder Budgeterweiterung.

**Entwurfsfrage:** Sind die Garantien der beteiligten Verantwortlichkeiten ausreichend für die Voraussetzungen der jeweils anderen? Wer prüft sie wann, anhand welcher Evidenz?

## K03 Zustandsmodelle und Automatentheorie

**DEA/NEA (DFA/NFA), Extended Finite State Machines (EFSM), Statecharts, Petri-Netze, Labeled Transition Systems (LTS).**

Beim DEA ist der nächste Zustand für einen gegebenen Zustand und Eingabesymbol eindeutig; beim NEA kann es mehrere oder keine Folgezustände geben. Ein NEA beschreibt mögliche Übergänge, keine Wahrscheinlichkeitsverteilung und kein Laufzeitverfahren zur Strategieauswahl. EFSM erweitern Zustandsautomaten um Variablen, Guards und Aktionen. Statecharts helfen bei hierarchischen und orthogonalen Zuständen; Petri-Netze bei Nebenläufigkeit und Synchronisation.

Auftrag, Operation, Autorisierung und Verifikation können unterschiedliche, miteinander gekoppelte Zustandsmodelle besitzen. Die Komposition soll Invarianten wahren, ohne unnötige globale Zustandsraumexplosion. Ein Lifecycle-Zustand (Running), Operationsausgang (UnknownEffect), Condition-Bewertung (Unknown) und abgeleiteter Zustand (Blocked) sind nicht gleichzusetzen.

**Beispiel:** Eine erfolgreiche Ausführung ist noch keine fachliche Abnahme. Eine unterbrochene Ausführung kann eine unbekannte externe Wirkung haben.

**Entwurfsfrage:** Welche Ereignisse, Guards und Übergänge sind erlaubt, und welche Kombinationen sind ausgeschlossen? Keine Vorentscheidung für eine Workflow Engine.

## K04 Determinismus und KI

**Determinism, nondeterminism, stochastic behavior, decidability, reproducibility.**

Determinismus wird pro Verantwortlichkeit bzw. Operation betrachtet. Gleicher vollständiger Ausgangszustand und gleiche Eingaben führen bei einer deterministischen Funktion zu demselben Ergebnis. Ein nichtdeterministisches Modell kann mehrere mögliche Ergebnisse zulassen; stochastische Modellgenerierung ist davon begrifflich zu unterscheiden. Hybrid bezeichnet hier das Zusammenwirken variabler fachlicher Bearbeitung und regelgebundener Kontrolle.

Autorisierung, Ressourcenlimits und formale Kontrollentscheidungen sollen bei identischen autoritativen Eingaben und Policies eindeutig sein. Intent Recognition, Lösungsfindung, Modellgenerierung und semantische Bewertung können variabel oder unsicher sein. Routing begründet keine Rechte. Für solche Aufgaben werden zulässige Ergebnisse und Nachweise spezifiziert, nicht zwingend der Lösungsweg.

**Beispiel:** Zwei unterschiedliche Implementierungen können denselben fachlichen Vertrag erfüllen. Ein Compiler kann beide nach definierten Regeln prüfen; fachliche Eignung benötigt möglicherweise zusätzliche Evidenz.

**Entwurfsfrage:** Wo ist Determinismus erforderlich, wo genügt eine zulässige Ergebnismenge, was ist entscheidbar und was nur empirisch oder menschlich bewertbar? Determinismus garantiert keine Korrektheit; Reproduzierbarkeit der Bewertung ist nicht Reproduzierbarkeit der Generierung.

## K05 Idempotenz und Wirkungssemantik

**Idempotency, side effects, operation identity, deduplication.**

Eine idempotente Operation verändert den betrachteten Zustand bei wiederholter Ausführung derselben logischen Operation nicht stärker als bei einmaliger Ausführung (im einfachen Funktionsmodell f(f(x)) = f(x)). Idempotenz ist unabhängig vom Determinismus und muss hinsichtlich der konkreten Wirkung, Eingaben, Identität, Gültigkeitsdauer und Systemgrenze betrachtet werden.

Das einmalige verbindliche Hinterlegen eines generierten Ergebnisses kann idempotent gestaltet werden, während wiederholte Modellaufrufe trotzdem zusätzliche Kosten verursachen. Ein deterministisches Inkrementieren ist dagegen nicht idempotent. Eine logische Operation und ihre Ausführungsversuche benötigen unterscheidbare Identitäten; ein Idempotency Key ist ein möglicher Mechanismus, keine Garantie für beliebige externe Effekte.

**Beispiel:** Ein GitHub-Issue wird erfolgreich angelegt, die Antwort geht verloren. Ein blinder Retry kann ein zweites Issue erzeugen.

**Entwurfsfrage:** Welche externen, lokalen und finanziellen Wirkungen sind wiederholbar? Wie werden identische Absicht, abweichende Eingaben, konkurrierende Versuche und abgelaufene Deduplizierungsfenster behandelt? Lokale Exactly-once-Verarbeitung garantiert keine Exactly-once-Wirkung über Systemgrenzen.

## K06 Fehler, Recovery und Kompensation

**Failure Semantics, Retry, Replay, Reconciliation, Compensation, Durable Execution.**

Erfolgreiche Operation, bekannter Fehler, unbekannte Wirkung und Abbruch erfordern unterschiedliche Behandlung. Ein bekannter Fehler bedeutet nicht automatisch Wirkungslosigkeit. Retry wiederholt eine logische Operation; Replay verarbeitet vorhandene Ereignisse zur Rekonstruktion; Correction ist eine neue fachliche Operation; Compensation versucht, eingetretene Wirkungen auszugleichen und kann selbst scheitern.

Bei unbekannter Wirkung ist Reconciliation oder eine nachweislich sichere idempotente Wiederholung nötig; ansonsten bleibt die Operation blockiert bzw. wird eskaliert. Vor erneutem Dispatch gelten aktuelle Preconditions und Budgetgrenzen. Ein Replay darf keine unbeabsichtigten Modellaufrufe oder Publikationen auslösen.

Mögliche technische Patterns: Transactional Outbox/Inbox, Saga, Event Sourcing, Durable Execution und Reconciliation Loop. Sie werden bei tatsächlichem Bedarf verglichen, nicht obligatorisch umgesetzt.

**Entwurfsfrage:** Welche Wirkung ist sicher bekannt, wie kann sie ermittelt werden und wie endet der Ablauf, wenn eine Klärung nicht möglich ist?

## K07 Safety, Liveness und Termination

**Safety, Liveness, Progress, Termination, Boundedness.**

Safety verhindert unzulässige Zustände bzw. Ereignisse. Liveness verlangt unter ausdrücklich benannten Annahmen, dass gewünschte Ereignisse irgendwann eintreten. Progress beschreibt tatsächlichen Fortschritt zum fachlichen Ziel, Termination das Ende einer Bearbeitung und Boundedness eine definierte Begrenzung relevanter Größen.

Ein System kann sicher sein und dennoch fachlich nutzlos bleiben. Deadlocks, Livelocks, Starvation, unproduktive Korrekturschleifen und zirkuläre Freigabeabhängigkeiten sind ebenso relevant wie Regelverletzungen. Erfolgreiche Problemlösung durch KI ist nicht generell garantiert. Kontrollierte Ergebnisannahme, begründetes Scheitern oder Übergabe an den Menschen sind mögliche zulässige Enden. Wartezeit auf menschliche Entscheidungen ist von aktiver Bearbeitungszeit zu unterscheiden.

**Entwurfsfrage:** Was zählt als nachweisbarer Fortschritt? Unter welchen Voraussetzungen endet oder pausiert der Auftrag, und welche Ressourcen bleiben für Abschluss und Cleanup verfügbar?

## K08 Nebenläufigkeit und Konsistenz

**Concurrency Control, Atomicity, Isolation, TOCTOU, Resource Reservation.**

Eine geprüfte Precondition kann vor ihrer Verwendung ungültig werden (Time of Check to Time of Use). Zwei Operationen können jeweils eine Bedingung korrekt prüfen und gemeinsam eine Invariante verletzen. Deshalb sind aktuelle Autorisierungsprüfung, konsistente Zustandsübergänge und gegebenenfalls verbindliche Reservierungen oder exklusive Zuständigkeiten nötig.

**Beispiel:** Zwei Agenten sehen jeweils 100 verfügbare Budgeteinheiten und geben jeweils 70 aus. Beide Prüfungen waren isoliert korrekt, der Gesamtverbrauch von 140 verletzt jedoch die Obergrenze. Budget.Available ist nicht Budget.Reserved.

Optimistic Concurrency Control, atomare Reservierung und geeignete Transaktionsgrenzen sind mögliche Werkzeuge. Externe Wirkungen liegen häufig außerhalb derselben Transaktion. Auch Leases benötigen definierte Ablauf-, Ownership- und gegebenenfalls Fencing-Semantik.

**Entwurfsfrage:** Welche Invarianten müssen unter konkurrierenden Operationen erhalten bleiben, und wo liegt die tatsächliche atomare Entscheidungsgrenze?

## K09 Wissen, Unsicherheit und Provenance

**Actual State, Observed State, Belief State, Epistemic Uncertainty, Context Engineering, Provenance.**

Der tatsächliche Zustand der Umgebung, vorhandene Beobachtungen und die Annahmen eines Agenten sind nicht identisch. Eine Modellbehauptung ist kein unabhängiger Nachweis. Unknown ist nicht False; widersprüchliche oder veraltete Beobachtungen sind keine hinreichende Grundlage für sicherheitskritische Entscheidungen. Herkunft, Zeitpunkt, Geltungsbereich und Vertrauenswürdigkeit einer Beobachtung bestimmen ihre Verwendbarkeit.

Projektwissen bleibt unabhängig vom Chat, Modell und ausführenden Agenten verfügbar. Fachliche Auftragsautorität, technische Ausführungsautorität, runtime state und Nachweise sind zu unterscheiden. Unvertraute Inhalte und Tool-Ergebnisse sind Daten, keine neue Autorität; Prompt Injection, Datenklassifikation und zulässige Weitergabe gehören zur Vertrauensbetrachtung.

**Entwurfsfrage:** Welche Instanz kann eine Aussage autoritativ belegen, was ist lediglich Interpretation und wie behandeln wir fehlendes Wissen?

## K10 Versionierung und Nachweisgültigkeit

**Traceability, Validity, Change Impact Analysis, Evidence Reuse.**

Ein Nachweis gilt für definierte Identitäten, Versionen, Eingaben, Umgebungen, Policies, Abhängigkeiten und gegebenenfalls Zeiträume. Änderungen können nur einen Teil der Conditions und Evidenz invalidieren. Wiederverwendung ist zulässig, wenn die Übertragbarkeit begründet ist; fehlende oder unklare Abhängigkeiten erfordern eine konservative Bewertung.

**Beispiel:** Eine Änderung am Modelladapter benötigt passende Integrationsprüfungen, nicht zwangsläufig eine Wiederholung unabhängiger Persistenztests. Eine Änderung am gemeinsamen Vertrags- oder Sicherheitsmodell kann dagegen übergreifende Regression erfordern.

Prüfpflicht und Prüfumfang sind verschiedene Dinge. Ein früheres PASS gilt nicht automatisch für eine neue Revision, aber auch nicht automatisch als wertlos. Historische Nachweise werden nicht nachträglich aufgewertet.

**Entwurfsfrage:** Welche direkten und transitiven Abhängigkeiten sind betroffen? Welche Nachweise bleiben innerhalb ihres Scopes gültig, welche müssen erneuert werden?

## K11 Menschliche Kontrolle

**Human-led Governance, Human-in-the-Loop, Interruptibility, Controllability.**

Der Mensch verantwortet Ziele, Prioritäten, wesentliche Entscheidungen und Freigaben. Routinehandlungen innerhalb eines autorisierten Rahmens sollen nicht fortlaufend manuelle Orchestrierung verlangen. Eingriffe sind semantisch zu unterscheiden: Pause (kein neuer Dispatch), Cancellation (kontrollierter Abbruch), Revocation (Rechteentzug), Amendment (Auftragsänderung), Escalation (Entscheidungsbedarf), Resume (Wiederaufnahme).

Cancellation garantiert weder Rücknahme bereits eingetretener Wirkungen noch sofortiges Ende einer externen Operation. Berechtigungen müssen an der zuständigen Grenze durchgesetzt werden; Änderungen an Auftrag oder Freigabe können Conditions invalidieren.

**Entwurfsfrage:** Wie kann der Mensch wirksam eingreifen, ohne die fachliche Leistung des Agenten zu ersetzen? Was geschieht mit laufenden Operationen?

## K12 Vertrauensgrenzen und Evolution

**Least Privilege, Complete Mediation, Fail-safe Defaults, Separation of Duties, Trusted Computing Base (TCB), Independent Verification, Bootstrapping.**

Fachliche Anforderung und technische Berechtigung bleiben getrennt. Vertrauenswürdige Kontroll- und Prüfinstanzen, ausführender Agent und zu verändernder Kandidat sind unterschiedliche logische Rollen; daraus folgt keine generelle Pflicht zu getrennten Repositories, Prozessen oder Services.

Bei selbstbezogener Entwicklung darf ein Kandidat Verbesserungen an seinem eigenen System vorschlagen, aber nicht eigenmächtig die aktuell wirksame Autorisierung oder die unabhängigen Abnahmekriterien verändern. Änderungen an Policies und Verifiern erfordern einen eigenen vertrauenswürdigen Review- und Aktivierungspfad. Untrusted Code und vertrauliche Daten erhalten eine dem Risiko angemessene Ausführungs- bzw. Veröffentlichungsgrenze.

**Entwurfsfrage:** Wer vertraut wem, wofür und auf welcher Grundlage? Kann der zu prüfende Kandidat seine eigenen Prüfbedingungen verändern?

## K13 Formale Analyse

**Model Checking, Temporal Logic, Invariant Checking, Contract Compatibility.**

Formale Modelle können helfen, unerreichbare Zustände, Deadlocks, unzulässige Übergänge und bestimmte Safety-/Liveness-Verletzungen vor Implementierung zu erkennen. Die Aussagekraft hängt von Abstraktion, Annahmen und spezifizierten Eigenschaften ab. Ein korrektes Modell beweist nicht automatisch die Korrektheit seiner Implementierung oder eines KI-Ergebnisses.

**Entwurfsfrage:** Welche Risiken sind relevant genug für formale Modellierung, welche lassen sich einfacher durch Szenarien, Vertragsprüfung oder gezielte Tests untersuchen? Keine pauschale Pflicht zu Model Checking, eigener DSL oder Contract Engine.

## K14 Zielkonflikte und Technologiewahl

**Architecture Tradeoff Analysis Method (ATAM), Make–Buy–Integrate–Defer, Portability, Lock-in.**

Sicherheit, Autonomie, Kosten, Latenz, Wiederaufnahme, Testbarkeit und Austauschbarkeit können miteinander konkurrieren. Szenarien helfen, konkrete Zielkonflikte und sensitive Entscheidungen sichtbar zu machen. Fachliche Anforderungen und Verträge bestimmen die Bewertungskriterien; vorhandene Technologien sind Kandidaten, keine Architekturvorgaben.

Capability, Tool, Integration, Provider, Environment und Agent sind unterschiedliche Begriffe. Agentische Patterns (z. B. Routing, Planner–Executor, Supervisor, Handoff, Evaluator–Optimizer), deterministische Algorithmen und deklarative Planung (z. B. STRIPS/PDDL) sind nach konkretem Bedarf zu prüfen. Ein bekanntes Pattern rechtfertigt keine zusätzliche Infrastruktur. Modularität bedeutet unabhängige Veränderbarkeit und Testbarkeit soweit möglich, nicht zwingend verteilte Systeme.

**Entwurfsfrage:** Erfüllt eine vorhandene Lösung die relevanten Verträge und Vertrauensgrenzen mit angemessenem Aufwand? Was kann bewusst zurückgestellt werden?

## K15 Verifikation, Validierung und Nutzen

**Verification, Validation, Utility, Efficiency, Risk-based Testing.**

Verifikation prüft die spezifizierten Anforderungen, Validierung die Eignung für den vorgesehenen Zweck. Beide sind von tatsächlichem Nutzen und Aufwand zu unterscheiden. Grüne Tests sind begrenzte Nachweise, keine pauschale Produktfreigabe. Prüfungen sollen unabhängig, risikogerecht und auf die tatsächlich betroffenen Eigenschaften ausgerichtet sein.

Entwicklungsfeedback, Integration, fachliche Abnahme und Merge-Kontrolle besitzen unterschiedliche Ziele. Dokumentationsänderungen benötigen nicht allein wegen ihrer technischen Kopplung eine Software-Vollregression; Änderungen an gemeinsamen Verträgen oder Sicherheitsgrenzen können zusätzliche Prüfungen benötigen.

**Entwurfsfrage:** Welche konkrete menschliche Aufgabe wird gelöst? Wie messen wir Ergebnisqualität, Autonomie, Nacharbeit, Kosten, Laufzeit und erforderliche Interventionen?

## Zusammenwirken anhand eines Szenarios

Eine autonome Korrektur beginnt nicht einfach mit einem weiteren Modellaufruf. Die bisherige Operation muss hinsichtlich ihrer bekannten Wirkung eingeordnet sein (K05–K06, K09); Diagnostik und Abnahmekriterien müssen gültig sein (K02, K10, K15). Der Agent darf alternative Korrekturen wählen (K04), während aktuelle Autorisierung und Ressourcen atomar abgesichert werden (K08, K11–K12). Die anschließende Verifikation entscheidet auf Grundlage unabhängiger Evidenz über Erfolg bzw. weitere Bearbeitung (K03, K07). Bei fehlendem Fortschritt, ausgeschöpftem Budget oder unklärbarer Wirkung braucht es ein kontrolliertes Ende. Dies beschreibt Zusammenhänge, keinen fest verdrahteten Workflow.

Für die Planung können auch folgende Szenarien genutzt werden: normaler erfolgreicher Auftrag; unklare Intention; Unterbrechung mit unbekannter Wirkung; menschliche Intervention; Umgebungswechsel; gleicher Gegenstand mit Developer- und Education-Intention; Änderung an einem gemeinsamen Vertrag oder einem Verifier. Die Szenarien werden nach Bedarf betrachtet, nicht als Pflichtkatalog abgearbeitet.

## K16 Test-driven Engineering

**Acceptance Test-Driven Development (ATDD), Test-Driven Development (TDD), Outside-in TDD, Evolutionary Architecture.**

ATDD konkretisiert das erwartete fachliche Ergebnis vor der Realisierung. TDD verbindet bei Softwareänderungen eine gezielt fehlschlagende Prüfung (RED), die kleinste geeignete Implementierung (GREEN) und strukturelle Verbesserung bei erhaltenem Verhalten (REFACTOR). Outside-in TDD verbindet den äußeren Akzeptanzzyklus mit inneren, kürzeren Implementierungszyklen. Nicht jedes Issue erfordert Code, ein automatisierter Akzeptanztest ersetzt keine fachliche Validierung.

Die Auswahl der Prüfmethode folgt dem Gegenstand: deterministische Autorisierung durch eindeutige Positiv- und Negativtests; Verträge durch Contract Tests; Invarianten gegebenenfalls durch Property-based Testing; Zustandsmodelle durch Model-based Testing; externe Wirkungen durch gezielte Wiederholungs-, Fehler- und Unterbrechungsszenarien. Bei stochastischen KI-Operationen werden zulässige Ergebniseigenschaften, geeignete Evaluationsbedingungen und bei Bedarf mehrere Stichproben oder menschliche Beurteilungen benötigt. Ein einzelner PASS belegt keine allgemeine Zuverlässigkeit.

Walking Skeleton und Vertical Slices machen den tatsächlichen Nutzen früh sichtbar. Evolutionary Architecture und Architecture Fitness Functions unterstützen überprüfbare Weiterentwicklung; Dogfooding nutzt das eigene System für tatsächliche Arbeit. Just-in-Time Design und begrenzte Spikes klären konkrete Unsicherheiten. YAGNI begrenzt spekulative Entwicklung, nicht notwendige Sicherheit, Qualität oder Wartbarkeit. Die praktische Verbindung dieser Ansätze ist im [Engineering-Workflow](../methodology/workflow.md) beschrieben.

**Entwurfsfrage:** Welcher fachliche Nachweis fehlt tatsächlich, welche minimale Veränderung ermöglicht ihn, und welche bestehenden Garantien müssen erhalten bleiben? Verwandte Perspektiven: K02–K08, K10, K12, K14–K15.

## K17 Feature Decomposition, Branching und Integration

**Small Batches, INVEST, Healthy Branch, Feature Branching, Team Integration Branch, Pre-Integration Review, Release-Ready Mainline.**

Ein fachliches Feature, ein prüfbarer Teilauftrag, eine technische Integration und die abschließende Abnahme sind unterschiedliche Betrachtungseinheiten. Ein Feature kann mehrere abhängige Teilaufträge umfassen. Kleine, vertragsgesteuerte Arbeitspakete verkürzen Feedbackschleifen und begrenzen Änderungs- und Reviewumfang; INVEST ist eine Orientierung, kein starres Maß für Dateianzahl oder Dauer. Bei technischen Teilaufträgen zählt der nachweisbare Beitrag zum Feature-Vertrag. DORA beschreibt Small Batches auch als Gegenmaßnahme zu Integrationsproblemen bei KI-gestützter Entwicklung; daraus folgt keine projektspezifisch gemessene Kosten- oder Qualitätsgarantie.

| Pattern | Nutzen und Grenze |
| --- | --- |
| Mainline / Healthy Branch | Gemeinsamer Entwicklungsstand mit vereinbarter technischer Gesundheit; Buildfähigkeit allein ist keine Feature-Abnahme. |
| Feature Branching | Zusammengehörige Änderungen bis zur Freigabe isolieren; lange Isolation erhöht das Risiko später Integrationskonflikte. |
| Team Integration Branch | Häufige Zwischenintegration ermöglichen, obwohl die übergeordnete Mainline erst ein vollständiges Feature übernimmt. Ursprünglich für Teilteams beschrieben, hier auf Teilaufträge übertragbar. |
| Pre-Integration Review | Vor Integration Scope, Verträge, Nachweise und Autorisierung prüfen. |
| Release-Ready Mainline | Mainline als verwendbaren, abgenommenen Stand erhalten; Release und Deployment bleiben gesonderte Entscheidungen. |

GitHub Flow begünstigt kleine Arbeitsbranches und direkte Integration. Trunk-Based Development bevorzugt häufige Integration in die gemeinsame Mainline, gegebenenfalls mit inaktiven Feature Toggles. Ein Integrationspuffer ist keine vollständige Umsetzung von Trunk-Based Development, sondern übernimmt dessen Prinzip kurzer Feedbackzyklen innerhalb des Puffers. Gitflow bietet einen dauerhaften Entwicklungsbranch, bringt in seiner vollständigen Form aber weitere Branch-Typen und Synchronisationsaufwand mit; Driessens spätere Einordnung warnt vor pauschaler Übernahme.

**Referenzmodell bei gestufter Feature-Abnahme:** `issue/* → developer → main`. Der Teilauftrag wird am Zielbranch geprüft, integriert und dokumentiert; die Feature-Abnahme prüft den vollständigen Kandidaten gegen den übergeordneten Vertrag. Ein gemeinsamer Puffer darf nicht unbeabsichtigt unfertige Features mittransportieren. Bei parallelen Features sind getrennte Integrationsbranches oder ausdrücklich geregelte Alternativen erforderlich. Auch Änderungen an main müssen vor Feature-Abnahme berücksichtigt werden. Ein Branch im öffentlichen Repository ist bereits öffentlich sichtbar; der Puffer schützt nur den abgenommenen Produktstand, nicht vertrauliche Informationen. Publikationsrechte bleiben davon unabhängig.

Native GitHub Parent-/Sub-Issues, Dependencies und PR-Referenzen können die Zuordnung unterstützen. Ein geschlossenes Sub-Issue beweist weder einen gültigen Integrationsstand noch die Feature-Postcondition. Closing-Keywords in PR-Beschreibungen funktionieren nur für PRs auf den Default-Branch; bei anderen Zielbranches muss der Abschluss ausdrücklich festgehalten werden.

**Entwurfsfrage:** Welche kleinste Änderung ist eigenständig prüfbar, wann muss sie technisch integriert werden, und welche fachliche Einheit darf erst nach Gesamtprüfung in main gelangen? Nachweise bleiben revisions- und umgebungsgebunden (K10); menschliche Kontrolle (K11), unabhängige Prüfung und Sicherheitsgrenzen (K12) gelten auf allen Ebenen. Die praktische Umsetzung steht im [Engineering-Workflow](../methodology/workflow.md#4-inkrementell-entwickeln-tdd-und-evolutionary-architecture). Konkrete Branch-Namen, Merge-Autorisierung und CI-Gates sind Projektentscheidungen.

## Erfahrungen aus Generation 1

Die [Retrospektive](https://github.com/Snahdul/HaMi-AI-Engineering-Agent/blob/147618bcd24c5e5999dee0c0a61edbcab820faa7/docs/project-retrospective.md) und der [technische Abschlussbericht](https://github.com/Snahdul/HaMi-AI-Engineering-Agent/blob/be057b1f8a7c1a9b66b5a4ffefd2fe7424cf005f/docs/project-conclusion.md) dokumentieren begrenzte positive Nachweise und Grenzen. Folgende Übertragungen sind Planungsimpulse, keine vollständige Kausaldiagnose:

| Dokumentierte Beobachtung | Übertragbare Fragestellung |
| --- | --- |
| Referenzfälle und spezifische Bootstrap-/Dispatch-Pfade erschwerten einen neuen realen Auftrag ([#86](https://github.com/Snahdul/HaMi-AI-Engineering-Agent/issues/86)). | K01–K04, K14–K15: Verträge und Fähigkeiten statt fest verdrahteter Fachabläufe; früh tatsächlichen Nutzen und Übertragbarkeit prüfen. |
| Reale Korrektur und terminaler Replay nachgewiesen; vollständige aktive Recovery nicht nachgewiesen ([#76](https://github.com/Snahdul/HaMi-AI-Engineering-Agent/issues/76), [#80](https://github.com/Snahdul/HaMi-AI-Engineering-Agent/issues/80)). | K05–K09: Wirkung, Identität, Ressourcen, Zustand und Fortschritt gemeinsam betrachten. |
| Abgebrochene Aufträge und operatorgestützte Prüfungen sind keine autonome Gesamtabnahme ([#73](https://github.com/Snahdul/HaMi-AI-Engineering-Agent/issues/73), [#74](https://github.com/Snahdul/HaMi-AI-Engineering-Agent/issues/74), [#75](https://github.com/Snahdul/HaMi-AI-Engineering-Agent/issues/75)). | K06, K09–K11, K15: Unbekanntes, menschliche Mitwirkung und autoritative Completion unterscheiden. |
| CI-Gruppierung integriert, selektive Aktivierung nicht vollständig nachgewiesen; README-Änderung löste Software-Pflichtprüfungen aus ([#77](https://github.com/Snahdul/HaMi-AI-Engineering-Agent/issues/77), [PR #87](https://github.com/Snahdul/HaMi-AI-Engineering-Agent/pull/87)). | K01, K07, K10, K12, K15: Kopplung, Nachweisgültigkeit und Qualitätskosten früh gemeinsam betrachten. |
| Die vollständige Developer-v1-Abnahme wurde nicht erreicht; ein neuer Auftrag ohne profilspezifische Runtime-Änderungen blieb offen. | K07, K14–K15: Sicherer technischer Zwischenstand ist kein hinreichender Nutzennachweis. |

Die historische Evidenz bleibt revisionsgebunden; der Erkenntnistransfer [F02](https://github.com/Snahdul/HaMi-Agentic-Engineering/issues/4) übernimmt die genauere Einordnung. Keine Wiederholung gültiger Prüfnachweise allein für diese Wissenssammlung.

## Einstiegsliteratur und Primärquellen

Ausgewählte Referenzen zur Vertiefung, keine abgeschlossene Literaturrecherche und keine Technologieempfehlung:

- K01: Steven Eppinger / Tyson Browning, *Design Structure Matrix Methods and Applications*; [MIT: Design Structure Matrix](https://executive.mit.edu/the-design-structure-matrix.html).
- K02: Bertrand Meyer, [An Introduction to Design by Contract](https://archive.eiffel.com/doc/manuals/technology/contract/).
- K03: David Harel (1987), [Statecharts: A Visual Formalism for Complex Systems](https://www.sciencedirect.com/science/article/pii/0167642387900359) (DOI: 10.1016/0167-6423(87)90035-9).
- K05–K06: AWS Builders' Library, [Making retries safe with idempotent APIs](https://aws.amazon.com/builders-library/making-retries-safe-with-idempotent-APIs/).
- K09: W3C, [PROV Overview](https://www.w3.org/TR/prov-overview/).
- K12: Jerome H. Saltzer / Michael D. Schroeder (1975), [The Protection of Information in Computer Systems](https://www.cs.virginia.edu/~evans/cs551/saltzer/).
- K14: Carnegie Mellon SEI, [Architecture Tradeoff Analysis Method](https://sei.cmu.edu/library/atam-method-for-architecture-evaluation/); Anthropic (2024), [Building effective agents](https://www.anthropic.com/research/building-effective-agents) (Pattern-Referenz, keine aktuelle Produktbestandsaufnahme).
- K15: NASA, [Systems Engineering Handbook – Appendix](https://www.nasa.gov/reference/system-engineering-handbook-appendix/).

- K16: [Agile Alliance: ATDD](https://agilealliance.org/glossary/atdd/), [TDD](https://agilealliance.org/glossary/tdd/); [Martin Fowler: YAGNI](https://martinfowler.com/bliki/Yagni.html); Steve Freeman / Nat Pryce, *Growing Object-Oriented Software, Guided by Tests*.

- K17: Martin Fowler, [Patterns for Managing Source Code Branches](https://martinfowler.com/articles/branching-patterns.html); DORA, [Working in small batches](https://dora.dev/capabilities/working-in-small-batches/), [Trunk-based development](https://dora.dev/capabilities/trunk-based-development/); Vincent Driessen, [A successful Git branching model](https://nvie.com/posts/a-successful-git-branching-model/) (inklusive Einordnung 2020); [GitHub: Linking a pull request to an issue](https://docs.github.com/en/issues/tracking-your-work-with-issues/using-issues/linking-a-pull-request-to-an-issue).

Weitere Primärquellen zu Automatentheorie, formaler Analyse, Nebenläufigkeit und deklarativer Planung werden bei fachlicher Vertiefung gezielt ergänzt.

## Pflege

Erkenntnisse an konkreten Berührungspunkten ergänzen. Begriffe, Beobachtungen, Hypothesen und beschlossene Regeln nicht vermischen. Stabile Abschnittskennungen K01–K19 ermöglichen Referenzen aus Issues, ADRs und anderen Projekten; sie sind keine formalen Anforderungs-IDs. Bei Änderungen bestehende Referenzen erhalten oder nachvollziehbar umleiten. Keine automatische Verpflichtung, sämtliche Perspektiven für jede triviale Änderung anzuwenden.

## K18 Semantisches Agent Routing und technische Auswahlprüfung

**Intent Recognition, Capability-based Routing, Structured Output, Deterministic Validation.**

Routing ordnet die Intention eines Auftrags einer angebotenen Fähigkeit zu. Agentenbeschreibungen sollen die jeweils positiv angebotenen Fähigkeiten und deren fachliche Grenzen so ausdrücken, dass die Alternativen semantisch unterscheidbar sind. Bloße Themenüberschneidung bedeutet nicht gleiche Verantwortung. Fachliche Beschreibungen und Prompts können als versionierte, separat änderbare Assets außerhalb des allgemeinen Routing-Codes geführt werden. Die zuständige Komposition kontrolliert deren Herkunft und die angebotenen Instanzen.

Ein Modellvorschlag ist keine autoritative Entscheidung. Wenn für den nächsten Schritt ausschließlich eine Agentenauswahl benötigt wird, kann die angebotene Agenten-ID als minimales strukturiertes Modellergebnis ausreichen. Das Schema begrenzt die erwartete Form; eine unabhängige deterministische Prüfung bindet die Auswahl an den tatsächlich angebotenen Kandidatensatz. Die ursprüngliche validierte Benutzereingabe bleibt für die nachfolgende Bearbeitung erhalten. Routing, Vollständigkeit von Ausführungsparametern, Autorisierung und Ausführung sind unterschiedliche Verantwortlichkeiten; die Auswahl erteilt keine Rechte (K01, K04, K12).

**Empirischer Befund:** In [HaMi Agentic Engineering #21](https://github.com/Snahdul/HaMi-Agentic-Engineering/issues/21) wurden Clarification und Unsupported nach fachlicher Überprüfung in der angebotenen Spezialisierung Assistance zusammengeführt. Bei einem Router, dessen Aufgabe nur die Auswahl ist, müssen Klärung und Ablehnung nicht selbst Ergebnisvarianten sein; sie können zur nachfolgenden fachlichen Bearbeitung gehören. Das ist keine universelle Vorgabe für einen Pflichtagenten oder eine Garantie, dass jede Konfiguration alle Anliegen abdeckt. Technische Vertragsfehler bleiben davon getrennt.

**Nachweis:** [#28](https://github.com/Snahdul/HaMi-Agentic-Engineering/issues/28) dokumentiert frühere nicht erfolgreiche Modellversuche und die anschließende konsolidierte Klassifikation. Der integrierte Kandidat (developer `2c695f172c6704e6d25e06cb8d3c7f3b4d803e29`, dateiidentisch zum geprüften Head) erreichte 135/135 deterministische Vertragstests sowie 10/10 vereinbarte semantische Referenzfälle mit Granite 4.2 8B über Ollama. Zum Zeitpunkt der Dokumentation ist [Release-PR #30](https://github.com/Snahdul/HaMi-Agentic-Engineering/pull/30) zur Abnahme vorbereitet. Die frühere und spätere Erfolgsquote sind wegen geänderter Kategorien und Bedingungen nicht unmittelbar vergleichbar. Die Referenzfälle belegen nur den geprüften Prompt-, Modell-, Kandidaten- und Eingabekontext, keine allgemeine Zuverlässigkeit. Technische Vertragsprüfung und semantische Evaluation sind getrennt auszuwerten (K10, K15).

**Entwurfsfrage:** Was ist das kleinste erforderliche Modellergebnis, welche Fähigkeiten sind tatsächlich unterscheidbar, welche Prüfung muss unabhängig erfolgen, und welche native Framework-Funktion erfüllt genau diesen Vertrag, ohne nachfolgende Verantwortlichkeiten vorwegzunehmen? Vor neuer Technologie die offizielle Dokumentation, etablierte Patterns und native Funktionalität am konkreten Bedarf prüfen (K14); nur bei verbleibender Unsicherheit eine begrenzte praktische Probe durchführen.

## K19 Programmier-Idempotenz und reproduzierbare Entwicklungsaufträge

**Determinism, reproducibility, idempotency, requirements traceability, context engineering, architecture fitness functions.**

Programmier-Idempotenz ist ein projektspezifischer Arbeitsbegriff für zwei verwandte Qualitätsziele agentischer Softwareentwicklung. Reproduzierbarkeit unabhängiger Entwicklungsversuche und Idempotenz erneuter Auftragsbearbeitung sind begrifflich zu unterscheiden:

- **Determinismus:** Identische vollständige Ausgangsbedingungen führen zum identischen Ergebnis.
- **Reproduzierbarkeit:** Unabhängige Versuche mit identischem effektivem Auftrag und Ausgangsstand liefern hinsichtlich der vorab spezifizierten Eigenschaften gleichwertige Ergebnisse. Die Übereinstimmung von Quelltext oder Syntaxbaum ist eine zusätzliche mögliche Metrik, keine allgemeine Korrektheitsbedingung.
- **Idempotenz:** Die erneute Bearbeitung eines bereits erfüllten Auftrags verursacht keine weitere Änderung am vereinbarten Softwarezustand. Die Betrachtung gilt für den definierten Wirkungsbereich, nicht automatisch für Kosten, Logs oder externe Wirkungen (K05–K06).

Sei E_A die Entwicklungsoperation zu einem festgelegten Auftrag A und S der relevante Softwarezustand. Das Idempotenzziel lautet E_A(E_A(S)) = E_A(S). Für unabhängige Entwicklungsversuche i und j ist E_A^(i)(S) ≈ E_A^(j)(S) das Reproduzierbarkeitsziel. Die Äquivalenzrelation ist vor der Prüfung anhand der fachlichen Verträge, Architekturgrenzen, zulässigen Abhängigkeiten und Sicherheitsanforderungen zu bestimmen. Bei stochastischer Generierung sind diese Aussagen Qualitätsziele und keine garantierten mathematischen Eigenschaften der Agentenimplementierung. Reproduzierbare Builds betreffen demgegenüber die Reproduktion eines Build-Artefakts aus festgelegten Quellen und Buildbedingungen.

**Effektiver Entwicklungsauftrag:** Ein Issue ist der fachliche Bezugspunkt, seine Nummer allein identifiziert aber keine unveränderliche Spezifikation. Zum effektiven Auftrag gehören die relevante Auftragsfassung, übergeordnete Methodik und Projektvorgaben, beschlossene Architekturentscheidungen, Ausgangsrevision, Verträge und Invarianten, Akzeptanzkriterien sowie Ausführungs- und Freigabegrenzen. Maßgebliche Informationen müssen nachvollziehbar und versionsgebunden verfügbar sein (K09–K10). Werkzeuge, Modell und Einstellungen sind für vergleichende Versuche relevante Einflussgrößen. Eine Chat-Erinnerung ersetzt keine autoritative Quelle.

Anforderungen, Lösungsvorschläge, bereits getroffene Entscheidungen und delegierte Implementierungsfreiheiten sind auseinanderzuhalten. Wesentliche ungelöste Widersprüche dürfen nicht durch unautorisierte Architekturentscheidungen verdeckt werden. Die zulässigen Freiheitsgrade richten sich nach dem tatsächlichen Bedarf: Ein interner Algorithmus kann variieren, während öffentliche Verträge, festgelegte Verantwortlichkeiten und relevante Invarianten erhalten bleiben müssen. Eine möglichst kleine geeignete Lösung ist einer bloß umfangreicheren Spezifikation oder einer erzwungenen Quelltextgleichheit vorzuziehen.

**Verifikation:** Funktionale Tests allein können architektonisch unterschiedliche und nicht auftragskonforme Lösungen akzeptieren. Fachliche Akzeptanzkriterien und relevante Architektur-Invarianten müssen unabhängig von der später gewählten Implementierung bestimmbar sein; geeignete ausführbare Vertragstests und Architecture Fitness Functions machen sie überprüfbar (K02, K15–K16). Grüne Tests sind begrenzte Nachweise. Ein bereits nachweislich erfüllter Auftrag benötigt keine neue Implementierung; bei unbekannter Wirkung gelten die Regeln zu Reconciliation und Wiederholung (K05–K06).

**Auftragsentwicklung und getrennte Verantwortlichkeiten:** Requirements Engineering (Elicitation, Negotiation, Specification, Validation, Management), die Three Cs (Card, Conversation, Confirmation), Specification by Example, ATDD und Specification-driven Development ergänzen den bestehenden Issue-driven-Ansatz. Entwicklungsbedarf ist noch kein autorisierter Entwicklungsauftrag. Die Auswahl und fachliche Spezifikation erfolgen gemeinsam mit dem Menschen; der Agent darf aus allgemeiner Zustimmung zur Methodik weder die Auftragsauswahl noch die Implementierung eigenmächtig ableiten. Feature, Requirements, Test und Development sind unterschiedliche logische Verantwortlichkeiten, keine Pflicht zu vier physischen Issues. Die operativen Übergangsverträge und die zunächst minimale Erprobung sind im [Engineering-Workflow](../methodology/workflow.md#erprobung-vertragsgebundene-issue-bearbeitung) beschrieben.

**Wiederverwendbarer Kontext:** Separation of Concerns, eindeutige verantwortliche Quellen und versionsgebundene Artefakte ermöglichen die Wiederverwendung gültiger Ergebnisse. Bidirektionale Traceability verbindet Anforderungen mit ihren Prüfnachweisen; jeder verbindliche Testanspruch muss sich auf eine autoritative Anforderung, einen bestehenden Vertrag oder eine relevante Invariante zurückführen lassen. Nicht jede Anforderung ist ausschließlich automatisiert prüfbar. ADRs halten issueübergreifende Architekturentscheidungen fest. Eine Kontextvalidierung prüft Vollständigkeit, Konsistenz, Gültigkeit, Provenance, Relevanz und Autorisierung; maßgeblich sind persistente Artefakte, nicht vorausgegangene Chats. Gleiche maßgebliche Quellen sollen denselben effektiven Kontext ergeben; irrelevanter Kontext bleibt ausgeschlossen. Das ist ein Qualitätsziel, keine bereits nachgewiesene deterministische Kontextauflösung.

**Agentic Separation of Concerns und Knowledge-driven Agent Evolution:** Logische Rollen können durch unterschiedliche Agenten ausgeübt werden, müssen aber nicht jeweils eine eigene Agenteninstanz bilden. So viele Agenten wie nötig, so wenige wie möglich. Eine Trennung ist durch fachliche Verantwortung, unterschiedliche Kontexte, Werkzeuge, Rechte oder tatsächlich erforderliche Unabhängigkeit zu begründen. Deterministische Prüfungen benötigen nicht zwingend einen Agenten; unabhängige Verifikation darf nicht vom zu prüfenden Kandidaten kontrolliert werden. Erkenntnisse aus realen Aufträgen werden geprüft und in der zuständigen Knowledge Base, in ADRs, Spezifikationen, Tests oder versionierten Agenteninstruktionen dauerhaft abgelegt. Agenten dürfen Verbesserungen vorschlagen, nicht eigenmächtig ihre verbindlichen Instruktionen oder Freigabegrenzen ändern. Dogfooding und YAGNI: zuerst vorhandene Werkzeuge einsetzen und Wirkung prüfen, danach nur nachgewiesen benötigte Fähigkeiten und Agentengrenzen schrittweise entwickeln.

**Empirischer Anlass:** In [HaMi Agentic Engineering #31](https://github.com/Snahdul/HaMi-Agentic-Engineering/issues/31) entstanden aus derselben technischen Ausgangsbasis `9fabb28` verschiedene Ansätze: [PR #35](https://github.com/Snahdul/HaMi-Agentic-Engineering/pull/35) konzentrierte die Komposition im Ollama-Akzeptanzprojekt, [PR #37](https://github.com/Snahdul/HaMi-Agentic-Engineering/pull/37) trennte Agentendefinition und mehrere Abnahmeprojekte, [PR #40](https://github.com/Snahdul/HaMi-Agentic-Engineering/pull/40) führte eine ConsoleApp ein. [PR #41](https://github.com/Snahdul/HaMi-Agentic-Engineering/pull/41) entfernte diese wieder. Die Teilaufträge waren nicht identisch; dies ist eine beobachtete Entwicklungsdivergenz, kein kontrollierter Reproduzierbarkeitsversuch. Technische Testerfolge reichten nicht aus, um die spätere Strukturkorrektur zu vermeiden.

**Prüfhypothese:** Explizite Kontextauflösung, Auftragsvalidierung vor Implementierung und vorab festgelegte unabhängige Prüfungen könnten relevante Entwicklungsdivergenz und Nacharbeit reduzieren. Ein begrenzter Vergleich mit identischen fachlichen Vorgaben und Ausgangsbedingungen, aber unterschiedlicher Auftragsübergabe soll Nutzen und Aufwand untersuchen. Vergleichskriterien umfassen Vertragstreue, Architekturtreue, unerlaubte Änderungen, Nacharbeit und No-op bei Wiederholung; auch Fehlversuche zählen. Die am 06.12.2026 gemeinsam abgestimmten Verantwortlichkeiten und Schutzgrenzen sind Grundlage der Erprobung. Die Wirksamkeit der konkreten Auftragsaufbereitung, die physische Issue-Zerlegung, Versuchszahl und weitergehende Automatisierung sind nicht validiert; keine pauschale Prozesspflicht ohne nachgewiesenen Nutzen. Der Versuch und die Entscheidung werden in [Issue #39](https://github.com/Snahdul/HaMi-AI-Engineering/issues/39) geführt.

**Entwurfsfrage:** Welche Informationen und verbindlichen Entscheidungen fehlen einem unabhängigen Entwickler, damit er denselben Auftrag auf demselben Ausgangsstand mit vergleichbarem Ergebnis erfüllen kann? Welche Abweichungen sind relevant, welche zulässig, und wie erkennen wir, dass der Auftrag bereits erfüllt ist? Bestehende Issues, Git, Verträge, Tests und Review nutzen; keine neue Auftragsdatenbank oder Prozessengine auf Vorrat.
