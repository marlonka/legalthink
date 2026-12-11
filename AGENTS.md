# LegalThink

## Oberfläche

- Vor UI-Änderungen `design.md` lesen. Beide Themes nutzen gemeinsame semantische Tokens. Bedienabläufe und Barrierefreiheit auf Desktop und Mobilgeräten prüfen.
- Texte benennen Aktionen, Zustände oder Entscheidungsfolgen. Keine Slogans, Dreierformeln, dekorativen Überschriften, Profilattrappen, Wiederholungen oder unbelegten Qualitäts-, Sicherheits- und Rechtsversprechen. Einschränkungen am Entscheidungspunkt nennen, Details bei Bedarf aufklappen.
- Leere Zustände nennen den fehlenden Inhalt. Die nächste Aktion nur ergänzen, wenn sie noch nicht sichtbar ist.
- Bei Klick, Auswahl und Laden bleiben Position und Größe stabil. Breite für wechselnde Labels und Scrollbalken reservieren. Neue Interaktionen über mehrere Frames vermessen.
- Einzige Ausnahme ist die von rechts einfahrende Dokumentvorschau. Endbreite sofort reservieren. Bei Quellenwechsel bleiben Aufteilung und Rahmen fest. Mit Reduced Motion öffnet sie ohne Bewegung.

## Prüfungen und Git

- Echte OpenAI-Aufrufe in Entwicklung und Tests nur mit Marlons ausdrücklicher Freigabe. Dann ausschließlich `gpt-6-luna` mit `high` testen. Der App-Standard bleibt Luna mit `xhigh`.
- Tests auf Datenverlust, Zugriffsschutz, Quellenintegrität, kostenpflichtige Aufrufe und den bestehenden Build-Smoke-Test begrenzen. Bestehende Fälle bevorzugen. Keine Variantenmatrizen für kleine Änderungen oder Tests, die nur interne Details oder eigene Mocks bestätigen.
- Änderungen als Conventional Commit einchecken und pushen.
