# K20 – Technologiegrenzen und generische Agentenergebnisverträge

**Stand:** 06.12.2026 · Projektübergreifendes Architekturwissen, aus der Vertragsklärung in HaMi Agentic Engineering abgeleitet. Keine pauschale Pflicht zur Einführung eines Agentenframeworks, eines bestimmten Ergebnistyps oder zusätzlicher Infrastruktur. Verbindliche projektspezifische Entscheidungen und konkrete Verträge gehören in das verantwortliche Projekt.

## Problem und Ziel

Bei agentischer Softwareentwicklung können Ausführung, Modellkommunikation, Tool Calling, technische Ergebnisgewinnung und fachliche Interpretation unbemerkt zu einer Verantwortung verschmelzen. Dann erzwingt bereits ein neuer Agent, eine andere native Antwortstruktur oder ein Providerwechsel Änderungen am allgemeinen Anwendungskern. Ein erfolgreicher Frameworkaufruf kann zudem mit fachlicher Auftragserfüllung oder tatsächlich nachgewiesenen Wirkungen verwechselt werden. Ziel ist ein stabiles, fachlich begründetes Fundament: bestehende Technologien nativ nutzen, deren Semantik an einer expliziten Grenze integrieren und zentrale Verträge unter eigener Kontrolle halten. Architekturgrenzen früh klären, konkrete Fähigkeiten evolutionär ergänzen (K01, K02, K12, K14, K16).

## Begriffe und Verantwortlichkeiten

| Belang | Verantwortung | Nicht damit gleichsetzen |
| --- | --- | --- |
| Agentenlauf | Aufruf eines ausgewählten, für den konkreten Auftrag autorisierten Agenten; native Mechanismen des gewählten Frameworks | Routing, Autorisierung durch das Modell, fachliche Abnahme |
| Execution Outcome | Technischer Ausgang des Aufrufs bzw. der Überführung in den vereinbarten Ergebnisvertrag | Fachlich erfolgreich abgeschlossener Auftrag |
| Primary Output | Für den Aufrufer bestimmtes Ergebnis, einschließlich möglicher Rückfragen oder auftragsspezifischer strukturierter Daten | Vollständiges natives Transcript oder Beweis für behauptete Wirkungen |
| Execution Evidence | Nachweisrelevante Informationen über tatsächlich beobachtete Operationen, Argumente, Ergebnisse und deren Herkunft | Modellbehauptung, ungeprüfter Tool Call, beliebiges Log oder private Reasoning-Ausgabe |
| Fachliche Ergebnisinterpretation | Auswertung des bereitgestellten Ergebnisses gemäß dem konkreten Auftragsvertrag | Universelle fachliche Validierung im allgemeinen Adapter |
| Verifikation/Abnahme | Unabhängige Prüfung und gegebenenfalls menschliche Entscheidung anhand gültiger Kriterien und Evidenz | Technischer Erfolg oder bloß gültiges JSON |

Die Unterscheidung ist semantisch; sie verlangt weder drei Assemblies noch drei Services oder ein allgemeines Ereignissystem. Auswahl bleibt getrennt von Ausführungsautorisierung (K18, K11, K12). Native Tool-Orchestrierung kann mehrere Modellaufrufe innerhalb eines Agentenlaufs durchführen. Aufrufanzahl, Tool-Berechtigungen und Wirkungsgrenzen sind explizit nach dem konkreten Auftrag zu betrachten; keine universelle Anzahl aus einem Referenzfall ableiten.

## Etablierte Patterns und Anwendungsgrenzen

| Pattern | Nutzen | Grenze |
| --- | --- | --- |
| Ports and Adapters (Hexagonal Architecture) | Die Anwendung definiert den benötigten Vertrag; ein Adapter bindet die gewählte Technologie. | Keine Pflicht zu Microservices, vielen Interfaces oder mehreren Implementierungen. |
| Dependency Inversion | Technologische Adapter erfüllen stabile Anwendungsverträge; der Kern benötigt keine konkreten Frameworktypen. | Nicht jede interne Bibliotheksnutzung muss hinter einer eigenen Fassade liegen. |
| Anti-Corruption Layer | Übersetzung fremder Semantik verhindert, dass externe Modelle den Kern bestimmen. | Keine fachliche Orchestrierung oder Geschäftsregeln in der Übersetzung; Kosten und Informationsverlust beachten. |
| Message Translator / Canonical Data Model | Nur tatsächlich benötigte, gemeinsam interpretierbare Daten an der Grenze bereitstellen. | Keine vollständige Kopie des nativen Objektmodells, kein universeller Nachrichtenschema-Entwurf oder Message Bus auf Vorrat. |
| Result Pattern / Discriminated Unions | Endliche technische Ergebnisalternativen explizit und vollständig auswerten. | Technische Alternativen sind keine Liste aller Fachdomänen; optionale Informationen explizit behandeln, keine falschen Defaultwerte. |
| Composition Root | Konkrete Framework-/Providerkomposition und Lebensdauer kontrollieren. | Keine dynamische Registry, Factory-Hierarchie oder eigene DI-Infrastruktur ohne Bedarf. |
| Design by Contract | PRE, POST und INV machen erwartetes Verhalten, Autorität und Fehlergrenzen prüfbar. | Ein Vertrag oder modelliertes Ergebnis allein beweist weder tatsächliche Wirkung noch Qualität. |

## Referenzstruktur und Abhängigkeitsrichtung

Anwendungskern -> anwendungseigener Port; technologiespezifischer Adapter -> derselbe Port und native Framework-API. Zur Laufzeit verläuft der Aufruf vom Kern zum Adapter, das Ergebnis in Gegenrichtung. Die Abhängigkeitsrichtung des Quellcodes ist nicht identisch mit der Datenflussrichtung. Native Agenteninstanzen, native Response-Typen und frameworkinterne Sitzungen verbleiben in der Integration. Der Kern nutzt den von ihm definierten ResultSet-Vertrag. Fachliche Interpretation und unabhängige Verifikation folgen auf die Überführung. Das Ergebnis muss in den vereinbarten Formen aussagekräftig sein; eine bloß als object, dynamischer Typ oder beliebiges Framework-JSON getarnte native Abhängigkeit ist keine semantische Entkopplung.

Modellwechsel, Modellproviderwechsel und Frameworkwechsel sind verschiedene Szenarien: Ein vorhandener Modellclient-Port kann den Providerwechsel bereits abdecken. Ein Frameworkwechsel erfordert eine neue bzw. geänderte Adapterrealisierung; Kompatibilität der konkreten Fähigkeiten und Vertragssemantik muss erneut geprüft werden. Keine Zusage, beliebige Frameworks, Modelle oder Tool-Mechanismen seien ohne Anpassung austauschbar.

## Ergebnissemantik und Vertrauensgrenzen

Der technische Vertrag sollte zwischen einem zurückgegebenen Ergebnis, fehlender Ausführungsberechtigung, technischem Fehler und Abbruch unterscheiden, soweit der konkrete Aufruf diese Fälle benötigt. Auch eine native Antwort, die nicht vertragsgerecht überführbar ist, muss kontrolliert behandelt werden. Ob dafür eine eigene Variante oder eine begründete Unterkategorie erforderlich ist, entscheidet der konkrete Vertrag. Unbekannte Abschlussgründe, fehlende Daten, unvollständige oder ungeeignete Nutzdaten dürfen nicht als fachlicher Erfolg umgedeutet werden. Es ist möglich, dass ein technisch zurückgegebenes Ergebnis fachlich nicht erfüllt, eine Rückfrage enthält oder noch geprüft werden muss.

Ein generischer Ergebnisvertrag ist zunächst **aufgabenunabhängig**. Ein C#-Typparameter T, eine konkrete Union für Nutzdaten oder andere Repräsentationen sind technische Optionen, keine automatische Folge dieses Prinzips. Bei Structured Outputs native Schemagewinnung und Deserialisierung nutzen, sofern Agent, Provider und Version kompatibel sind. Strukturvalidierung ersetzt weder fachliche Validierung noch Autorisierung. Der Adapter überführt Informationen, die der Vertrag wirklich benötigt; er darf wesentliche Informationen nicht stillschweigend verwerfen, aber muss nicht jedes Frameworkdetail exportieren.

Ein vom Modell behaupteter Tool-Aufruf ist kein Beweis einer tatsächlichen Wirkung. Beobachtung an der ausführenden Grenze und unabhängige Prüfnachweise sind bei relevanten Wirkungen erforderlich (K05, K06, K09, K10, K15). Nachträgliche Ergebniskontrolle ersetzt nicht präventive Berechtigungs- und Ressourcenbegrenzung. Abbruch bedeutet nicht Rücknahme bereits eingetretener Wirkungen. Evidence kann getrennt vom allgemeinen Ergebnisobjekt bereitgestellt werden; erforderlicher Bezug zum Auftrag/Lauf und Herkunft müssen für den konkreten Prüfbedarf nachvollziehbar sein. Keine private Reasoning-Ausgabe, Secrets oder unnötige interne Payloads im öffentlichen Ergebnisvertrag.

## Make – Buy – Integrate – Defer

**Make:** auftragsbezogene Verträge, geschlossene Ergebnisalternativen, fachliche Interpretationen, unabhängige Nachweise und die tatsächlich erforderliche Übersetzung.

**Integrate:** vorhandene native Agentenlaufzeit, Tool Calling, Modellclient-Abstraktion, kompatible strukturierte Ergebnisse und DI. Technologieintern native Typen und Mechanismen verwenden, nicht eigene Spiegeltypen oder Runtime-Verhalten nachbauen.

**Defer:** alternative Frameworkadapter, allgemeine Transcripts, Tool-/Session-/Workflow-Objektmodelle, dauerhafte Ergebnisablage, Streaming-/Langläuferprotokolle, verteilte Integration und generische Orchestrierung ohne konkreten Bedarf. Bewusste strategische Vertragsgrenzen sind nicht mit vorsorglicher Implementierung gleichzusetzen.

## Alternativen und Trade-offs

- Direkte native Typen im Anwendungskern: geringer unmittelbarer Mappingaufwand, jedoch stärkere technologische Kopplung und Risiko, fremde Antwortsemantik in fachliche Verträge zu übernehmen.
- Vollständige neutrale Kopie der Framework-API: theoretisch umfangreiche Abdeckung, praktisch hoher Pflegeaufwand und Gefahr eines zweiten Frameworks; nur konkrete, nachgewiesene Semantik übertragen.
- Schlanker bedarfsbezogener Port mit Adapter: zusätzliche Übersetzung und gezielte Contract Tests erforderlich, dafür kontrollierte Grenze und eigenständige Evolution. Unbekannte oder nicht abbildbare Semantik ausdrücklich behandeln; tatsächliche Austauschbarkeit erst durch Nachweis.
- Protokollstandard wie A2A: interessante Status-/Artefaktunterscheidung, aber kein Grund, für In-Process-Integration einen Netzwerktransport einzuführen.

## Überprüfung und evolutionäre Anwendung

Vor der Umsetzung die konkrete Auftragsgrenze, erwarteten Nutzdaten und Fehlersemantik gemeinsam festlegen. Contract Tests prüfen technische Alternativen, korrekte und vollständige Ergebnisüberführung, Autorisierung, Abbruch und ausbleibende unzulässige Wirkungen. Fachliche Akzeptanztests prüfen die tatsächliche Intention und Ergebnisse. Relevante Architecture Fitness Functions können prüfen, dass zentrale Verträge keine konkreten Frameworktypen referenzieren, keine Provider-/Domänenverzweigungen im generischen Kern entstehen und Änderungen an fachlichen Ergebnissen nicht die generische Laufmechanik erfordern. Die Prüfmethode folgt dem tatsächlichen Risiko; keine pauschale neue CI- oder Testinfrastruktur. Bestehende Nachweise bei Änderungen des Vertrags auf Gültigkeit prüfen, unveränderte Eigenschaften erhalten. Architekturkonformität und fachliche Erfüllung unabhängig bewerten (K02, K10, K15, K16).

**Konkreter Erkenntnisstand:** In [HaMi Agentic Engineering #38](https://github.com/Snahdul/HaMi-Agentic-Engineering/issues/38) wurde mit nativer MAF/MEAI-Komposition und skriptgesteuertem Client ein FunctionCall/FunctionResult/Text-Roundtrip nachgewiesen. [#44](https://github.com/Snahdul/HaMi-Agentic-Engineering/issues/44#issuecomment-7457075748) dokumentiert einen durchreichenden nativen Test-Decorator zur Beobachtung tatsächlicher Funktionsaufrufe. Das ist begrenzte Machbarkeitsevidenz, kein vollständiger Anwendungsnachweis, keine echte Modellabnahme und kein Beweis genereller Sicherheit oder Austauschbarkeit. Die [Requirements-Recherche](https://github.com/Snahdul/HaMi-Agentic-Engineering/issues/43#issuecomment-7457828606) und [Owner-Entscheidung](https://github.com/Snahdul/HaMi-Agentic-Engineering/issues/43#issuecomment-7457871679) begründen die Übertragung in den Prototyp. Die dort eingebundenen Versionen MAF 1.28.0/MEAI 10.11.0 müssen bei neuen API-Annahmen gesondert geprüft werden; aktuelle Online-Dokumentation ist kein versionsgebundener Laufzeitnachweis.

## Primärquellen und Vertiefung

- Alistair Cockburn (2005): [Hexagonal Architecture](https://alistair.cockburn.us/hexagonal-architecture).
- Eric Evans, Domain-Driven Design; [Microsoft Azure Architecture Center: Anti-Corruption Layer](https://learn.microsoft.com/en-us/azure/architecture/patterns/anti-corruption-layer).
- Gregor Hohpe / Bobby Woolf: [Canonical Data Model](https://www.enterpriseintegrationpatterns.com/patterns/messaging/CanonicalDataModel.html), [Message Translator](https://www.enterpriseintegrationpatterns.com/patterns/messaging/MessageTranslator.html).
- [Microsoft .NET: F# Results](https://learn.microsoft.com/en-us/dotnet/fsharp/language-reference/results) als Beispiel einer diskriminierten Ergebnisunion.
- Microsoft Agent Framework: [ADR 0001 – Agent Run Responses Design, 10.07.2025](https://github.com/microsoft/agent-framework/blob/main/docs/decisions/0001-agent-run-response.md). Historische Entscheidung unterscheidet primäre und sekundäre Ergebnisse und entscheidet sich für eigenständig evolvierbare Agentenantworttypen. Nicht jede historische API-Option entspricht der heutigen API.
- [MAF Structured Outputs](https://learn.microsoft.com/en-us/agent-framework/agents/structured-outputs), [MEAI IChatClient](https://learn.microsoft.com/en-us/dotnet/ai/ichatclient).
- [OpenAI Agents SDK Results](https://openai.github.io/openai-agents-python/results/), [Agent2Agent Specification](https://a2a-protocol.org/latest/specification/) als vergleichbare Ergebnis-/Verlaufs-/Statusmodelle, nicht als neue Technologieentscheidung.

**Entwurfsfrage:** Was muss der Anwendungskern tatsächlich über einen Agentenlauf wissen, um den technischen Ausgang vollständig auszuwerten und die fachliche Interpretation sowie unabhängige Verifikation zu ermöglichen, ohne die konkrete Laufzeit nachzubauen oder ihre Semantik in den Kern zu übernehmen?
