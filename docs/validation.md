# Verbleibende Tests

Stand: 25. November 2026. 54 Offline-Backendfälle, in der CI unter Linux, Windows und macOS, und zwei Browserfälle gegen den Produktionsbuild. Am 3. Oktober 2026 auf wesentliche Schutzmechanismen reduziert.

## Reduktion – 3. Oktober 2026

**44 Backendfälle statt 70; weiterhin ein Browser-Smoke-Test.** Testcode netto um 207 Zeilen reduziert. Produktcode, CI und Abhängigkeiten unverändert.

Vergleich auf demselben Prüfvenv: Baseline `2bec8b6` mit 70 bestandenen Fällen in 11,88 Sekunden; nach Bereinigung 44 bestandene Fälle in 8,03 Sekunden. Keine übersprungenen Tests und keine echten OpenAI-Anfragen. Einzelmessungen, kein Performance-Benchmark.

Abschluss: Browser-Smoke-Test, Produktionsbuild, Ruff, Prettier und `git diff --check` bestanden.

### Entfernt oder zusammengeführt

Pfade unter `backend/tests/`. Wiederholte Varianten wurden gestrichen; übernommene Prüfungen sind unten zugeordnet. Keine Fälle nur zum Senken des Zählers in Schleifen verschoben.

| Bisheriger Test / Varianten | Entscheidung und verbleibende Prüfung |
| --- | --- |
| `test_api.py::test_playbook_edits_preserve_identity_and_survive_restart`, `test_analysis_without_config_returns_explicit_error` | In `test_document_playbook_and_analysis_persistence` aufgenommen. Ein Server-Neustart prüft jetzt Dokumente, bearbeitete Playbooks und Berichte gemeinsam. |
| `test_api.py::test_bulk_document_deletion_requires_explicit_selection` | Leere Auswahl im vorhandenen Löschablauf geprüft. Zusätzliche Variante mit fehlendem JSON-Feld entfällt. |
| `test_api.py::test_pasted_source_persists_with_completed_result_and_preserves_version_ids` | Ein Vergleich mit Zusatzquelle reicht für diesen Speicherpfad. Doppelte Chronologie-Ausführung und künstlich langer Dateiname entfallen. Reine Texteingabe bleibt im Transaktions- und Analyse-Service-Test enthalten. |
| `test_api.py::test_mixed_document_and_pasted_text_limit_is_enforced_without_truncation` | Zwei Fälle für die gemeinsame Grenze von Dokumenten und Text behalten. Zweite Matrix nur mit Text entfernt. |
| `test_api.py::test_invalid_analysis_inputs_never_echo_document_text` | Eine repräsentative private, ungültige Eingabe in `test_validation_errors_never_echo_document_text`. Separate Prüfungen für Leertext, Dokumentzahl/-duplikate, Modell-/Effort-Paar und Subtask-Kombination entfallen. |
| `test_api.py::test_exports_preserve_revisions_labels_and_separate_timeline_quotes` | Word-Revisionen und Beispielkennzeichnung liegen in `test_export.py`. Eigenständige Chronologie-Altbestandsprüfung bleibt unter `test_legacy_timeline_quotes_survive_read_and_export_without_rewriting`. Keine feste Anzahl von Demo-Revisionen mehr. |
| `test_api.py::test_docx_table_and_paragraph_order` | Reihenfolge im bereits vorhandenen DOCX-Import geprüft; separater Direktaufruf entfällt. |
| `test_api.py::test_lifespan_closes_provider_after_application_error` | Interne SDK-Schließprüfung bei künstlicher App-Shutdown-Ausnahme entfernt. Analyseabbruch, Watcher-Cleanup, fehlgeschlagene Speicherung und vertrauliche Fehler bleiben separat geprüft. |
| `test_analysis.py::test_cached_prefix_excludes_changing_matter_and_workflow_data` | Zweiter SDK-Durchlauf zum Vergleich fester Cachewerte entfernt. Wire-Format, Cachemarkierung und Trennung privater Daten von Entwickleranweisungen im vorhandenen Serialisierungstest behalten. |
| `test_analysis.py::test_provider_errors_hide_raw_content`, `test_model_access_error_is_actionable_without_exposing_provider_details` | Sechs Varianten auf zwei Fälle in `test_provider_access_errors_are_actionable_without_retry_or_private_details` reduziert: Kontingent und Modellzugriff. Generische Fehler und Geheimhaltung prüft zusätzlich die API-Grenze. |
| `test_analysis.py::test_pdf_content_cannot_forge_page_attribution` | Zweite Marker-Variante entfernt. Echter PDF-Import mit gültiger Seite und gefälschtem Marker bleibt. |
| `test_security_review.py::test_word_export_bounds_metadata_without_truncating_visible_title` | Langer Titel im bestehenden Word-Vergleichsexport geprüft. |
| `test_security_review.py::test_document_worker_imports_when_server_started_outside_backend` | Standalone-Workerprüfung entfernt. Die echten API-Uploads starten weiterhin den Worker aus dem Repository-Verzeichnis. |
| `test_security_review.py::test_text_document_cannot_forge_pdf_page_provenance`, `test_cross_page_match_never_keeps_model_invented_location`, `test_timeline_checks_quote_and_replaces_model_claimed_source` | Gemeinsame Quellenfixtures in `test_analysis.py`; verifizierte und erfundene Chronologie-Zitate im selben realen Service-Durchlauf. Beim wiederholten PDF-Zitat Seitenzahl der Fixture korrigiert, damit tatsächlich Mehrdeutigkeit geprüft wird. |
| `test_security_review.py::test_browser_origin_blocks_reads_and_writes_without_touching_storage` | Gewöhnliche Fremddomain als doppelte Variante entfernt. Ähnlicher Hostname und `null` bleiben; Host-, Remote- und Token-Grenzen bleiben eigenständig. |
| `test_security_review.py::test_original_roundtrip_legacy_attachment_and_deletion` | PDF und DOCX mit ihren unterschiedlichen Parsern behalten. TXT-Originalbytes und Löschung im Persistenzablauf geprüft. Markdown verwendet denselben Textparser; dessen kompletter Dateiablauf wird nicht wiederholt. |

Die zusammengeführten Prüfungen wurden zusätzlich mit vier einmaligen Fehlern im Prozess geprüft: verworfene Playbook-Änderung, abgeschnittener Word-Titel, fälschlich bestätigtes Chronologie-Zitat und vertauschte Word-Absatz-/Tabellenreihenfolge. Alle vier Fehler wurden erkannt. Keine Produktionsdatei dafür verändert; keine zusätzlichen dauerhaften Tests.

Feldkombinationen, jede Provider-Statusvariante und interne Shutdown-Details werden bewusst nicht mehr einzeln automatisiert geprüft. Die Tests beweisen keine juristische Modellqualität.

## Umfang

- `backend/tests/test_api.py`: Datenspeicherung, atomisches Speichern und Löschen, Abbruch, Eingabegrenzen einschließlich 1.000.000 Zeichen, vertrauliche Fehlermeldungen, Dokumentimport und Export bestehender Berichte.
- `backend/tests/test_analysis.py`: OpenAI-Anfrage mit Luna/Sehr hoch, getrennte Anweisungen und Quelldaten, Cacheparameter, Quellenprüfung, Vergleichsrollen, wesentliche Providerfehler und Abbruch. Providerantworten werden simuliert.
- `backend/tests/test_security_review.py`: Host-/Origin-/Token-Zugriff, PDF-Ressourcengrenzen, Dokumentherkunft sowie bekannte Import- und Exportfehler.
- `backend/tests/test_export.py`: Unbestätigte Zitate dürfen keine nachverfolgten Word-Änderungen erzeugen; Steuerzeichen im Bericht verhindern den Word-Export nicht.
- `tests/built.spec.ts`: Zwei Browserabläufe gegen den Produktionsbuild. Erstens Start mit Luna/Sehr hoch, lokales Beispiel, Quellenansicht, Markdown-Export, erneutes Öffnen und Löschen mit anschließendem Browser-Zurück; dabei auch lokale Assets und Content Security Policy. Zweitens ein Vergleich, der hochgeladene Versionen, Zusatzkontext, Prüfauftrag und abgeschaltete Webrecherche an die lokale API sendet, ohne externe Anfrage und ohne konfigurierten Schlüssel.

Entfernt: 43 Browserfälle für Layout, Motion, Themes, Bildschirmgrößen, Detailbedienung und große Texteingaben; doppelte Backendfälle, Demo-Matrizen und reine Formatierungsprüfungen. Die separate Vite-Testinstanz, zweite Playwright-Konfiguration und axe-Abhängigkeit entfallen. Keine automatischen Testwiederholungen.

## Frühere Bereinigung

- Backend: 58 statt 91 Fälle; lokal bestanden in 4,11 Sekunden.
- Browser: 1 statt 44 Fälle; bestanden in 0,62 Sekunden, einschließlich Start des Testservers 3,0 Sekunden.
- Ruff, Prettier und `git diff --check`: bestanden. Produktcode unverändert; Browserprüfung gegen den vorhandenen Produktionsbuild.

Beim ersten Lauf lief der alte 20-ms-Abbruchtest vor Initialisierung des SDK-Transports ab. Der Test ersetzt jetzt direkt die wartende Providerantwort und wartet vor dem manuellen Abbruch auf deren Start. Timeout und Abbruch werden weiterhin geprüft. Die separate SDK-Serialisierungsprüfung bleibt erhalten.

## Ausführen

```sh
npm run build
npm run format:check
uv run --project backend --extra dev ruff check backend
npm run test:api
npx playwright install chromium
npm run test:built
```

Die CI führt dieselben Prüfungen aus. Tests verwenden synthetische Daten, eigene temporäre Datenverzeichnisse und einen leeren API-Schlüssel. Direkte HTTPX- und HTTPX2-Netzwerkzugriffe sind in Python-Tests gesperrt; die OpenAI-Anbindung wird über MockTransport geprüft.

## Grenzen

Layoutstabilität, Themevarianten, Fokusabläufe und Barrierefreiheit werden nicht mehr flächendeckend automatisch geprüft. Bei Änderungen die betroffenen Bedienabläufe gezielt prüfen.

Es liegt kein erfolgreicher Live-Modelltest vor. Rechtliche Ausgabequalität, tatsächliche Recherche, Cachetreffer, Kosten und Latenz bleiben ungeprüft. Das [Evaluationspaket](../evals/README.md) enthält manuelle Kriterien und synthetische Unterlagen; es wird nicht automatisch ausgeführt.

Ältere Design- und Workflowberichte dokumentieren den damaligen Stand und beschreiben teilweise inzwischen entfernte Tests.

## Abhängigkeiten und Review – 3. Oktober 2026

Aktualisierte Laufzeit- und Werkzeugversionen:

| Paket | Vorher installiert | Jetzt |
| --- | --- | --- |
| Vite | 7.3.6 | 8.3.2 |
| Vite React Plugin | 5.2.0 | 6.1.1 |
| TypeScript | 5.9.3 | 7.0.2 |
| Motion | 12.43.0 | 14.0.0 |
| Lucide React | 0.545.0 | 1.51.0 |
| docx-preview | 0.3.7 | 0.4.1 |
| JSZip | 3.10.1 | 3.10.2 |
| OpenAI Python | 2.54.0 | 3.24.0 |
| WebSockets | 17.1 | 17.2 |
| uv in CI | 0.11.28 | 0.12.22 |

Die übrigen direkten Pakete waren bereits auf dem aktuellen stabilen Stand. Manifest und Lockdateien halten die geprüften Versionen fest. HTTPX wird nur für FastAPI-Tests benötigt; der OpenAI-SDK nutzt HTTPX2. Der bisherige `extra_body`-Umweg für `prompt_cache_options` entfällt.

Migrationen anhand der Primärquellen geprüft: [Vite 8](https://vite.dev/guide/migration), [TypeScript 7](https://devblogs.microsoft.com/typescript/announcing-typescript-7-0/), [Motion 13/14](https://motion.dev/docs/react-upgrade-guide), [Lucide 1](https://lucide.dev/guide/version-1), [docx-preview](https://github.com/VolodymyrBaydalka/docxjs/releases), [OpenAI HTTPX2](https://github.com/openai/openai-python/blob/main/httpx2.md).

- Unbenutzte Theme-Tokens, Modellbeschreibungen, eine unerreichbare Singular-Zuordnung und einen lokalen Typ-Export entfernt. Dynamische Vorschauimporte und Kompatibilitätspfade bleiben erhalten.
- Playbook-Import behält einen Namen, den der Nutzer während des Imports eingegeben hat.
- DOCX-Import weist offene Einfügungen, Löschungen und Verschiebungen mit einer konkreten Meldung ab, statt geänderte Passagen still auszulassen. Normale DOCX-Dateien bleiben importierbar.
- PDF-Seitenangaben werden nur aus einer vollständigen, eindeutigen Folge der vom Import erzeugten Seitenmarker abgeleitet. Dokumenttext wie `[Seite 999]` ergibt keine erfundene Seitenzahl. Der belegte Wortlaut bleibt als Textfundstelle verfügbar.
- Beide Quellenfehler wurden vor der Korrektur reproduziert. Drei zusätzliche Fälle in den bestehenden Testdateien schützen diese Datenintegrität; keine neue Testsuite.
- npm meldet für Root und Frontend keine veralteten direkten Pakete und keine bekannten Schwachstellen. `pip-audit` prüfte alle 42 festgeschriebenen Python-Drittanbieterpakete einschließlich plattformspezifischer Einträge: keine bekannten Schwachstellen, nichts übersprungen.
- Vorschau mit synthetischen Daten geprüft: Word-Paginierung über 11 Seiten, Zoom und Zitatmarkierung; PDF-Originalfarben und Zitatmarkierung; Menüfokus und unveränderte Positionen unter Motion 14; kein horizontaler Seitenüberlauf bei 390 px. Keine Konsolenfehler in diesen Abläufen.
- Abschließend: 69 Offline-Backendfälle und der einzelne Build-Smoke-Test bestanden. Produktionsbuild mit TypeScript 7/Vite 8, Ruff, Prettier und `git diff --check` bestanden. Keine echten OpenAI-Anfragen.

## Weiteres Code-Review – 3. Oktober 2026

Drei unabhängige Reviews: Frontend-Zustand, Backend-Lifecycle und Dokumentvorschau/Quellenverarbeitung.

- Gelöschte Analysen werden aus dem Frontend-Cache entfernt. Browser-Zurück zeigt den Fehlerzustand; ein Bericht einer anderen Route wird nicht vorübergehend eingeblendet.
- Routenwechsel brechen laufende Detailabrufe ab. Datenänderungen lösen keinen Scroll-Reset mehr aus. Redundanter Dokumentabruf und ungenutzter Playbook-Fehler-Prop entfernt.
- Unerwartete Analysefehler beenden auch den Disconnect-Watcher. Ein fehlerhaftes Lifespan-Ende schließt den OpenAI-Client.
- Ungültige Provider-Quellenlinks werden verworfen, statt einen fertigen Bericht abzubrechen. Annotationen und Suchquellen verwenden dieselbe Prüfung.
- Die beiden Backend-Lifecycle-Fehler und der Fehler bei kaputten URLs wurden vor der Korrektur reproduziert. Bestehende Tests erweitert, einen Lifecycle-Fall ergänzt; weiterhin nur ein Browser-Smoke-Test.
- 70 Offline-Backendfälle, Browser-Smoke-Test, Produktionsbuild, Ruff, Prettier und `git diff --check` bestanden. Keine echten OpenAI-Anfragen.

## Eingabegrenzen, Partikel und Veröffentlichungshinweise – 3. Oktober 2026

- Prüfauftrag auf 10.000 Unicode-Codepoints begrenzt: Formular, Vorlagenübernahme, Startprüfung und API-Schema. Überlange Eingaben bleiben erhalten; nach Korrektur verschwindet die Fehlermeldung. Bestehende Fälle für exakt 10.000 und 10.001 Zeichen angepasst, keine neuen Testfälle.
- Partikel kontrastreicher und größer; schneller Fluss in Hell und Dunkel sichtbar. Zwei Aufnahmen derselben Spur zeigen 2.746 veränderte Pixel von 4.120. Controls und Popover blieben auf Desktop und bei 390 px über jeweils acht Abfragen größen- und positionsstabil (0 px Abweichung). Kein horizontaler Überlauf auf Mobilgeräten.
- Synthetische PDF: drei Originalseiten gerendert, Seitenwechsel und 50-%-Zoom nach Callback-Bereinigung geprüft. Keine Browserfehler in den geprüften Abläufen.
- Sichtbarer Produktname auf LegalThink geändert; vorhandene Speicher- und Schnittstellennamen bleiben erhalten. Nutzungshinweise, MIT-Lizenz und quellenbasierte rechtliche Bestandsaufnahme ergänzt.
- Lizenzartefakte per HTTP geprüft: beide 200, Root-Lizenz bytegleich; Hinweise für 95 ausgelieferte Bibliotheken/Fonts einschließlich PDF-Ressourcen. Fehlende Lizenztexte lassen den Build scheitern. Ungenutzte QuickJS-Assets werden nicht ausgeliefert.
- Aktueller reduzierter Bestand: **50 Offline-Backendfälle und ein Build-Smoke-Test bestanden**. Produktionsbuild, TypeScript, Ruff, Prettier und Diffprüfung bestanden. Keine echten OpenAI-Anfragen.

## Eigene Modelle, Ladeleistung und Repositoryname – 3. Oktober 2026

- Vorlage links, Prüfauftragszähler rechts; Übertragungshinweis neben „Erweiterte Einstellungen“, auf schmalen Displays darunter. Hell/Dunkel sowie 320 und 390 px geprüft, kein horizontaler Überlauf. Fußzeile und Zähler beim Aufklappen über acht Desktop- und sechs Mobilabfragen unverändert (0 px Abweichung).
- Synthetisches Modellprofil im isolierten Browser hinzugefügt, explizit ausgewählt und neu geladen: ID und Modellstandard erhalten, konfigurierte Denkstufe angeboten. Hinzufügen ändert die Auswahl nicht. Fehlende Websuche-Freigabe stoppt den Start vor einem API-Aufruf. Nach Wechsel zu Luna ließ sich das Testprofil entfernen. Keine Browserwarnungen oder -fehler in diesen Abläufen.
- [Lighthouse](performance.md): Performance 97 mobil / 100 Desktop, Best Practices 100, CLS 0. Der lokale Ladeaudit ist kein Nachweis für einen späteren öffentlich gehosteten Betrieb.
- Repository und Paketnamen auf `legalthink` umgestellt; vorhandene Browserpräferenzen bleiben erhalten.
- Bestehende API- und Downloadschutzfälle erweitert, keine neuen Testfälle. **50 Offline-Backendfälle und ein Build-Smoke-Test bestanden**, außerdem Produktionsbuild, TypeScript, Ruff, Prettier und Diffprüfung. Keine echten OpenAI-Anfragen.

## Abhängigkeiten und Laufzeiten – 22. Oktober 2026

- Direkte npm- und Python-Abhängigkeiten auf die aktuell veröffentlichten stabilen Versionen aktualisiert, einschließlich transitiver Updates in beiden npm-Lockdateien und `backend/uv.lock`. Keine Vorabversionen oder erzwungenen Peer-Overrides. Für die direkten Bibliotheken war kein weiterer Major-Sprung verfügbar.
- Frontend: React/React DOM 19.3.1, Motion 14.6.0, Lucide React 1.61.0, PDF.js 6.4.299, Vite 8.3.5, React-Plugin 6.1.2 und Node-Typen 26.6.5. Workspace: Playwright 1.64.1 und Prettier 3.9.10.
- Backend: FastAPI 0.161.0, OpenAI Python 3.37.0, Pydantic 2.14.1, pypdf 6.21.2, HTTPX2 2.16.0 und Ruff 0.17.2. Die unteren Versionsgrenzen wurden entsprechend angehoben.
- CI: Node 22 → 26, Python 3.12 → 3.15 und uv 0.12.22 → 0.13.5. `setup-node` 7.1.0 und `setup-uv` 10.3.2 bleiben mit verifizierten Commit-SHAs fixiert. README nennt die neuen empfohlenen Laufzeiten; die Mindestversionen bleiben erhalten.
- Produktionsbuild mit Node 26.11.0, TypeScript, Prettier, Ruff, Lockdateikonsistenz und `git diff --check` bestanden. **50 Backendfälle und ein Build-Smoke-Test mit Python 3.15.1 bestanden.** Netzwerkzugriffe des Providers bleiben in den Tests gesperrt; keine echten OpenAI-Anfragen.
- Zusätzliche lokale Prüfung mit synthetischen Dateien: PDF-Canvas und Textebene sowie Word-Absätze und Tabelle auf Desktop (1600 px, Hell) und Mobil (390 px, Dunkel) gerendert. Keine Browserfehler, externen Browseranfragen oder horizontalen Seitenüberläufe. Vorschau geöffnet und geschlossen; Schließen-Button über acht Frames positions- und größenstabil (höchstens 0,5 px Abweichung). Keine zusätzlichen dauerhaften Testfälle.
- npm meldet für Workspace und Frontend keine veralteten direkten Pakete und keine bekannten Schwachstellen. `pip-audit` prüfte alle 42 festgeschriebenen Python-Drittanbieterpakete einschließlich plattformspezifischer Einträge: keine bekannten Schwachstellen.

## Code-Review, Bereinigung und Abhängigkeiten – 17. November 2026

Reviews aus Sicherheits-, Plattform-, Daten- und Bediensicht. Jeder Befund wurde vor der Korrektur reproduziert; erweiterte Testfälle schlagen ohne die jeweilige Korrektur fehl.

- Zugriffsgrenze: Mit `--root-path` hinter einem Präfix-Proxy prüfte sie den ungekürzten Pfad, Token-, Loopback- und Herkunftsprüfungen entfielen. Sie verwendet jetzt den Routingpfad. Unter Windows konnten Pfade wie `///host/share/x.png` zu UNC-Pfaden werden; ausgeliefert werden nur beim Start gelistete Builddateien, Pfade mit `\`, `:` oder NUL werden abgewiesen.
- Windows: Im Reload-Modus von `npm run dev` scheiterte jeder Upload mit 500, weil die dortige Eventloop keine asyncio-Subprozesse starten kann. Die Extraktion läuft über einen Worker-Thread; Zeitlimit und Abbruch beenden den Prozess weiterhin. Die CI führt die Backendtests zusätzlich unter Windows und macOS aus.
- DOCX-Import liest Inhaltssteuerelemente, Felder, verschachtelte Tabellen und Textfelder des Haupttexts; vorher fehlten sie der Analyse, obwohl die Vorschau sie zeigte. Ohne solche Strukturen bleibt der Text unverändert (200 generierte Dokumente verglichen). Kopf- und Fußzeilen, Fuß- und Endnoten sowie Kommentare werden nicht gelesen; das README nennt diese Grenze.
- Nicht bestätigte Chronologie-Ereignisse aus eingefügtem Text erhielten den Quellennamen und wirkten belegt. Nur bestätigte Ereignisse erhalten ihn jetzt.
- Word-Export scheiterte an Steuerzeichen wie Seitenvorschüben mit 500; der Export ersetzt sie durch Leerzeichen. Validierungsfehler nennen die verletzte Regel statt „Ungültige Eingabe: body.“
- Zitatprüfung normalisiert jede Quelle einmal je Prüfung und läuft außerhalb der Eventloop: 1.000.000 Zeichen mit 130 Zitaten 3,9 s → 79 ms, Quellenzuordnung älterer Berichte bis 5,2 s → 128 ms, gleiche Ergebnisse.
- Oberfläche: Neu laden verwirft keine währenddessen hinzugefügten Uploads, Analysen oder Playbooks. Die Vorschau schließt mit ihrer Seite; Fokus bleibt bei Größenwechsel, Analysestart und Export erhalten. Fehler erscheinen als Fehlermeldung mit `role="alert"`. PDF-Seiten außerhalb des Sichtbereichs geben ihre Ressourcen frei. „Erneut laden“ und „Playbook speichern“ behalten beim Laden ihre Größe (0 px über acht Frames). Wieder aktivierte Buttons behielten Motions Inline-Opazität und wirkten deaktiviert; Klickfeedback kommt jetzt aus CSS.
- Entfernt: 117 Zeilen CSS ohne Wirkung, nicht referenzierte Klassennamen, ein ungenutzter `Modal`-Parameter und ein nicht eingebundenes SVG. Berechnete Styles und Boxen aller Elemente vor und nach der CSS-Bereinigung in 190 Zuständen verglichen (1440, 820 und 390 px; Hell und Dunkel; mit und ohne reduzierte Bewegung; leere und gefüllte Seiten, Menüs, Dialoge, Drag-and-drop, Hinweis, Vorschau, mobile Navigation). Keine Abweichung in Position oder Größe. Verbleibende Unterschiede ohne Darstellungswirkung: Flex-Eigenschaften an Grid-Containern, Übergänge ohne Dauer und die Identitätstransformation der geöffneten mobilen Navigation.
- Abhängigkeiten nur ab drei Tagen Veröffentlichungsalter: pypdf 7.1.0, FastAPI 0.162.7, OpenAI Python 3.51.0, pytest-asyncio 1.5.0, Ruff 0.17.5, Motion 14.14.0, Playwright 1.65.1 und Prettier 3.10.1. pypdf 7 enthält Sicherheitskorrekturen für die Verarbeitung nicht vertrauenswürdiger PDFs, die für 6.x nicht erschienen sind; die genutzten APIs und Grenzwerte sind unverändert. Zurückgestellt: FastAPI 0.163.1, OpenAI Python 3.52.0, python-multipart 0.0.34, HTTPX2 2.16.2 und Lucide React 1.73.0. npm meldet für Workspace und Frontend keine bekannten Schwachstellen.
- Lokal bestanden: 54 Offline-Backendfälle, beide Browserfälle, Produktionsbuild mit TypeScript, Ruff, Prettier und `git diff --check`. 57 Screenshots nach den Updates ohne Browserfehler und bis auf bekanntes Kantenglättungsrauschen unverändert. Keine echten OpenAI-Anfragen.

## Code-Review – 25. November 2026

Aufbauend auf dem Review vom 17. November. Drei unabhängige Reviews aus Backend-/Sicherheits-, Frontend-/Barrierefreiheits- und Aufräumsicht sowie ein Gegenreview der neuen Änderungen. Jeder Befund wurde vor der Korrektur reproduziert; erweiterte Testfälle schlagen ohne die jeweilige Korrektur fehl.

- Reasoning-Antworten: Jede Antwort eines Reasoning-Modells scheiterte nach der abgerechneten Antwort mit 500. Reasoning-Items haben im SDK `content=None`; die Ablehnungsprüfung iterierte darüber. Die simulierte Providerantwort enthält jetzt ein Reasoning-Item wie eine echte; ohne Korrektur scheitern neun Fälle.
- Bezahlte Ergebnisse: Seit die Zitatprüfung im Worker-Thread läuft, verwarf ein Verbindungsabbruch in diesem Moment das abgerechnete Ergebnis. Ab der Antwort von OpenAI wird jetzt geprüft und gespeichert. Ein Vergleichsbefund mit Zitat auf der laut Kategorie leeren Seite verwarf den ganzen Bericht; er wird mit Prüfergebnis gezeigt.
- Recherchequellen: Bei mehr als 30 konsultierten Seiten fielen zitierte Quellen aus Bericht und Befund; Zitate stehen jetzt vorn. URLs mit Leer- oder Steuerzeichen, Anführungszeichen oder spitzen Klammern werden verworfen.
- Markdown-Export: `>` in einer Quell-URL beendete den Autolink, der Rest renderte etwa als entferntes Bild. Ein einzelnes `\r` erzeugte Überschriften, `~~` Durchstreichungen. Mit micromark und GFM geprüft.
- Gespeicherte Daten: Eine beschädigte Quellzeile machte einen Bericht unlesbar und nicht exportierbar, ein beschädigter Beispielbericht verhinderte den Serverstart. Originale älterer Importe, die sich nur im Leerraum vom gespeicherten Text unterscheiden, werden angenommen.
- Zugriff: Neue Datenverzeichnisse und Datenbanken sind nur für das eigene Konto lesbar: 0700 und 0600, WAL-Dateien ebenfalls 0600; vorher 0755 und 0644. Bestehende behalten ihre Rechte. Erlaubte Origins anderer Sites erreichen die API; Cross-Site-Anfragen ohne Origin bleiben gesperrt.
- Ladeleistung: Die Dokumentliste enthält keine Volltexte mehr. 40 Dokumente mit je 150.000 Zeichen: 6,1 MB → 6,0 kB, Serverzeit 48 → 10 ms. Die Textvorschau lädt den Text bei Bedarf.
- Oberfläche: Eine fertige Analyse wechselt nur von „Neue Analyse“ zum Bericht; anderswo bleibt die Seite mit ihren Eingaben, auch ein gerade gelesener Bericht mit seinen Prüfmarkierungen, und ein Hinweis bietet „Öffnen“. Die Vorschau öffnete sich nach der Rückkehr zu einem Bericht ungefragt erneut. Tief verschachteltes Markdown brachte die ganze Anwendung mitsamt Entwürfen zum Absturz; jetzt ersetzt eine Meldung nur die Vorschau. Außerhalb des Composers abgelegte Dateien ersetzten die Anwendung im Tab; sie werden abgewiesen, und das Verlassen einer laufenden Analyse fragt nach. Ein veralteter Schlüsselstatus blockierte den Start nach einem Server-Neustart. Hinweise werden über dauerhafte Live-Regionen außerhalb des App-Roots angesagt und stehen mobil in voller Breite. PDF-Canvas auf Touch-Geräten auf 5,24 MP begrenzt und sofort freigegeben.
- Entfernt: 78 Zeilen CSS ohne Wirkung, eine wirkungslose zweite Vergleichsprüfung, der Reset-Effekt der Ergebnisansicht, eine doppelte Breakpoint-Überwachung, zwei Fokusfallen zugunsten einer gemeinsamen, tote Fallbacks immer gesetzter Props, eine doppelte Modellprofil-Definition, nie gelesene Modellbeschreibungen, eine ungenutzte Ref und die ungenutzte FastAPI-Versionsangabe. Für das CSS wurden vor und nach der Bereinigung die Boxen und 40 berechnete Eigenschaften aller Elemente in 22 Zuständen verglichen (neue Analyse, Vergleich, Analysen, Playbooks, Einstellungen, Bericht, Vorschau, mobile Navigation; 1440, 820 und 390 px): keine Box änderte sich. Die mobile Menütaste erhielt dabei die in design.md verlangten 44 px; eine gleich spezifische `.icon-button`-Regel hatte sie auf 38 px gesetzt. Symbol und Seitenname bleiben an ihrer Position. Begriffe vereinheitlicht: „Versionsvergleich“ statt „Synopse“, „Denkaufwand“ statt „Denktiefe“, auch in den Exporten.
- Das Gegenreview fand im Backend keinen weiteren Fehler; im Frontend ersetzte eine fertige Analyse einen gerade gelesenen anderen Bericht, und der Export kodierte internationale Domainnamen unnötig. Beides ist behoben.
- Lokal bestanden: 54 Offline-Backendfälle mit Python 3.13, beide Browserfälle gegen den Produktionsbuild, Produktionsbuild mit TypeScript, Ruff, Prettier und `git diff --check`; jeder Frontend-Commit einzeln typgeprüft. Dazu 21 gezielte Browserprüfungen (Vorschau nach Navigation, Fehlergrenze, Analyseende auf anderer Seite, Drag-and-drop, Fokusfallen, Live-Regionen) und Aufnahmen bei 1280 und 390 px in Hell und Dunkel. Keine echten OpenAI-Anfragen.
- Grenzen: Die lokal verfügbare Chromium-Revision benennt Blob-Downloads „download“; die Dateinamenprüfung des Browserfalls lief lokal gelockert, in der CI unverändert. Der Reasoning-Fix ist gegen die SDK-Typen und simulierte Antworten geprüft, nicht gegen eine Live-Antwort. Ältere Word-Importe mit verbundenen Zellen, Textfeldern oder Inhaltssteuerelementen weichen vom heutigen Extraktionstext ab; ihr Original wird weiterhin abgelehnt. Ein Neuladen, das vor einer Löschung oder Bearbeitung begann und danach endet, kann den alten Stand wieder anzeigen. „Warten abbrechen“ nach der Antwort von OpenAI speichert den Bericht; er erscheint erst nach dem Neuladen. Bemerkt der Server den Abbruch, bevor die Antwort vollständig übertragen ist, wird sie nicht gespeichert; das ließe sich nur mit Streaming oder Hintergrundmodus schließen. Ein nachgereichtes Original darf sich auch darin unterscheiden, wo Leerzeichen stehen („Ziffer 1 2“ gleich „Ziffer 12“).

## Abhängigkeiten – 10. Dezember 2026

- Direkte und transitive npm- und Python-Abhängigkeiten aktualisiert, weiterhin nur Versionen ab drei Tagen Veröffentlichungsalter. Major: Motion 14.14.0 → 15.0.1. Minor: Lucide React 1.72.0 → 1.88.0, Vite 8.3.8 → 8.4.1, FastAPI 0.162.7 → 0.165.2, OpenAI Python 3.51.0 → 3.65.0, pypdf 7.1.0 → 7.3.0, Uvicorn 0.54.0 → 0.55.0, HTTPX 0.28.1 → 0.29.0 und HTTPX2 2.16.0 → 2.18.0. Patch: Playwright 1.65.2, Prettier 3.10.2, Inter 5.3.1, React-Plugin 6.3.1, Node-Typen 26.6.11, React-Typen 19.3.3, Pydantic 2.14.4, python-multipart 0.0.34 und Ruff 0.17.6. CI: `setup-uv` 10.3.2 → 10.4.0, weiterhin per Commit-SHA fixiert. Die Versionsgrenzen in `backend/pyproject.toml` bleiben; für die übrigen direkten Pakete gibt es keine neuere stabile Version.
- Zurückgestellt, weil jünger als drei Tage: Motion 15.0.2, Lucide React 1.89.0, Vite 8.4.2, FastAPI 0.166.0, Uvicorn 0.56.0, OpenAI Python 3.66.0, pypdf 7.3.1 und HTTPX2 2.18.1.
- [Motion 15](https://motion.dev/docs/react-upgrade-guide): SVG-Werte als Styles, der neue `pathSpacing`-Standard und der nachgeladene Layout- und Drag-Code betreffen die Anwendung nicht; sie verwendet keine SVG-Motion-Komponenten, kein `layout` und kein `drag`. `AnimatePresence` setzt `inert` beim Ausblenden jetzt selbst. Die eigenen `inert`- und `aria-hidden`-Angaben bleiben, weil Motion `aria-hidden` nicht setzt. Haupt-Bundle 430,6 → 396,3 kB (gzip 137,5 → 129,2 kB); die drei neuen Layout- und Drag-Chunks (zusammen 54 kB) wurden in den geprüften Abläufen nicht angefordert.
- FastAPI 0.164 und 0.165 führen Grenzen für Anfragegröße und Formularfelder ein, die ohne Konfiguration nichts begrenzen. Die eigenen Grenzen für Uploads und Anfragen gelten unverändert; ihre 413-Fälle bestehen.
- Vergleich mit `main` (`bddb775`) auf demselben Rechner: 60 Screenshots je Build pixelgleich, bei 1440 und 390 px in Hell und Dunkel (neue Analyse, Vorlagendialog, Modellmenü, Bericht, Vorschau, Exportmenü, mobile Navigation, Analysen, Löschdialog, Playbooks, Einstellungen). Keine Browserfehler oder -warnungen.
- Bewegung je Frame in beiden Builds gemessen. Die Vorschau fährt gleich ein: 719 px Versatz beim Einhängen, nach rund 100 ms 248 bzw. 254 px, nach rund 200 ms 50 bzw. 52 px, danach keine Transformation; Position und Breite des Dialogs ändern sich dabei nicht (0 px). Exportmenü, sein Auslöser, der Schließen-Button der Vorschau und die mobile Navigation bleiben über 30 Frames positions- und größenstabil (0 px). Das ausblendende Exportmenü ist in jedem Frame `inert` und `aria-hidden` und nach 130 ms entfernt; der Fokus liegt danach auf „Exportieren“. Bei reduzierter Bewegung erscheinen Vorschau und Menü ohne Übergang.
- Lokal bestanden: 54 Offline-Backendfälle, beide Browserfälle, Produktionsbuild mit TypeScript, Ruff, Prettier, Lockdateiprüfung und `git diff --check`. npm meldet für Workspace und Frontend keine bekannten Schwachstellen, `pip-audit` für die 42 festgeschriebenen Python-Drittanbieterpakete ebenfalls keine. Keine echten OpenAI-Anfragen.
