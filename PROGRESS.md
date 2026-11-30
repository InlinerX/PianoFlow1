# Fortschritt
Alles bisher NICHT kompiliert/getestet (kein SDK/Netz in der Entwicklungsumgebung). Erst in Android Studio bauen.

## Phase 1 [~] Grundgerüst, Theme, Navigation, Startseite, Einstellungen (DataStore)
## Phase 3 [~] Bibliothek: Modell, Schwierigkeit, Suche, Sortierung, Filter
- [x] Favoriten und eigene Lieder dauerhaft (JSON-Datei `Library.kt`, statt Room – bewusst, weniger Build-Risiko; später austauschbar)
- [x] Eigene Lieder: bearbeiten, duplizieren, löschen, erscheinen in der Bibliothek, öffnen im Notenmodus
- [x] "Zuletzt gespielt"; Seed-Lieder jetzt 9 (neu: Hänschen klein, Twinkle Twinkle, Bruder Jakob, Mary Had a Little Lamb, Au clair de la lune); Bibliothek-Suche hat Online-Links (Browser) für Noten/MIDI/Liedtext
- [ ] mehr Lieder nur per Import
## Phase 4 [~] Notenblatt (Modus A) – siehe SheetView; erledigt (ungetestet): Pausen, Tonart-Vorzeichen, ♯/♭/♮ taktweise, Liedtext unter dem Violinsystem (Seed-Lieder + Editor-Feld + MusicXML Lesen/Schreiben); erledigt (ungetestet): Taktart-Zeichen, Tonart-Auswahl im Editor; offen: Schlüssel-Glyphen
## Phase 5 [~] Song-Editor (`ui/editor/EditorScreen.kt`)
- [x] Titel, Komponist, Tempo, Taktart; Noten per Tastatur (Cursor je Hand), Notenwerte ganz–16tel, Punktierung, Akkord-Modus, Pausen (nur Zeitvorschub), letzte Note löschen, Undo/Redo, Anhören, Speichern, Oktavwechsel
- [x] (ungetestet) Noten im Notenblatt antippen: löschen, Halbton/Oktave, Länge ändern; Takt einfügen/löschen/kopieren/einsetzen, Einzeltakt anhören, Lautstärke, Taktprüfung (Noten über Taktgrenze), Tonart-Auswahl
- [x] (ungetestet) Noten zeitlich verschieben (±¼ Schlag), Balken (Achtel/16tel), Haltebögen bei Noten über Taktgrenzen (geteilt)
- [ ] Wiederholungszeichen, Bindebögen zwischen verschiedenen Tönen
## Phase 6 [~] Tastatur + Ton (siehe vorher)
## Phase 11/4b [~] Datei-Austausch
- [x] MIDI-Export und -Import (`io/MidiIO.kt`, Format 1; Unit-Test `MidiIOTest` – noch nicht ausgeführt)
- [x] MusicXML-Export und -Import (`io/MusicXmlIO.kt`, unkomprimiert) inkl. Akkorde, Backup/Forward, Bindebögen, Tempo, Taktart
- [x] Import-Bildschirm (Dateiauswahl, speichert in eigene Bibliothek), Export-Buttons im Notenblatt
- [x] PDF-Export (`io/PdfExport.kt`, A4, mehrere Seiten, gleiches Notenblatt inkl. Liedtext), komprimierte .mxl-Import, Tonart beim MusicXML-Import (alles ungetestet)
- [ ] PDF-Anzeige/-Import (Noten aus PDF erkennen), Round-Trip-Tests für MusicXML
## Phase 7 [~] Mikrofon (`audio/MicEngine.kt`, `ui/mic/MicTestScreen.kt`)
- [x] RECORD_AUDIO nur zur Laufzeit, AudioRecord (UNPROCESSED, Fallback MIC), nur Ringpuffer im Speicher, Pegelanzeige, Kalibrierung (Grundrauschen), Empfindlichkeit, Rauschschwelle (Gate)
## Phase 8 [~] Tonerkennung (`audio/PitchDetector.kt`)
- [x] FFT + Spitzensuche + Oberton-Unterdrückung, Rohausgabe der Kandidaten im Testbildschirm; Unit-Tests `SpectrumAnalyzerTest` (Sinus-Synthese, noch nicht ausgeführt)
- [x] (ungetestet) Onset über Lautstärkesprung (erlaubt Tonwiederholung ohne Pause)
- [ ] Dauer-Erkennung, Abgleich mit erwarteten Noten, Tuning an echtem Keyboard (braucht Messungen vom Nutzer), Chroma/Template-Matching für Oktaven und Akkorde
## Phase 9 [~] Lernmodus (`learn/LearnSession.kt`, `ui/learn/LearnScreen.kt`)
- [x] Eigener Bildschirm (Modus B), Mikrofon nur nach "Üben starten"; Warte-Modus: Schritt (inkl. Akkorde, beide Hände) gilt erst nach stabiler Erkennung als richtig → blaue Markierung direkt an der Note; unsichere Erkennung markiert nie
- [x] Falsche Töne (erst nach 3 starken Frames), Nachklang- und Oberton-Filter, Wiederholung gleicher Töne braucht neuen Anschlag, Positionsbalken, Auto-Scroll (abschaltbar), Hand-Auswahl, Überspringen, Neu, Tastenhilfe, Tastatur-Ansicht synchron
- [x] Unit-Tests `LearnSessionTest` (nicht ausgeführt)
- [x] (ungetestet) Takt-Navigation + Takt wiederholen, Tempo-Prüfung zu früh/spät/pünktlich (nur mit Metronom), übersprungene Töne gezählt, schwere Takte rot hinterlegt (aus Statistik)
- [ ] Echte Takt-Prüfung gegen laufendes Tempo ohne Warten (Play-along-Modus)
## Phase 10 [~]
- [x] Fortschritt/Statistik (`data/Stats.kt`, `ui/stats`): Übungszeit, Durchgänge, beste Runde, schwierige Takte; "Weitermachen" + Sortierung "Zuletzt gespielt"
- [x] Metronom mit Tempo im Lernmodus (`audio/Metronome.kt`)
- [x] (ungetestet) Aufnahmen (`ui/recordings`, `audio/WavRecorder.kt`: WAV, nur auf Knopfdruck, lokal, abspielen/löschen); Genres entdecken (`ui/library/GenresScreen.kt`)
## Offen: Phasen 2, 12–13, PDF, Notenblatt-Lücken (Mikrofon, Erkennung, Lernmodus, Statistiken, Export, Tests, APK)

## Nächster Schritt
Erst bauen/testen (inkl. NotationTest), Fehler beheben. Dann Balken/Bindebögen, Editor-Funktionen, Lernmodus-Feinschliff am echten Keyboard.
Phase 10: Übungsfortschritt/Statistik speichern, Metronom, Takt-Wiederholung, Aufnahmen.
