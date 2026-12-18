# Log

Append-only Protokoll. **Neueste unten.** Ein Eintrag pro Ingest, Kompilieren oder Lint.

Feste Präfixe, damit die Datei mit `grep` auswertbar bleibt:
`## [JJJJ-MM-TT] ingest | <Titel>` · `kompiliert` · `lint` · `setup`

## [2026-09-11] setup | Brain-Grundgerüst angelegt

Ordner, `.gitignore`, `CLAUDE.md`, `wissen/`-Startdateien und Templates angelegt.
Drei Entscheidungen dazu in `entscheidungen.md`.
Quelle: Anleitung „Ein Brain aufsetzen" vom 11.09.2026 (in die Session hochgeladen,
nicht im Repo) und Karpathys LLM-Wiki-Gist.

## [2026-09-11] kompiliert | Wie Altbestand ins Brain kommt

Regel nach `entscheidungen.md`: einsortieren statt importieren, Gedächtnis als Filter,
Skelett vor Inhalt, Chat-Archive und Repos indizieren statt einsortieren.
Operativer Ablauf als Projekt `20_Projects/brain-migration/` angelegt.
Quelle: Gespräch vom 11.09.2026 (nicht im Repo).

## [2026-09-11] setup | Firmen als eigene Area angelegt

`30_Areas/firmen/` mit sechs Steckbrief-Gerüsten (Coldewey Holding, helpingbrands,
lykkeandyou, CGT, Fastable, PaSa Ventures), Vorlage `templates/firma-steckbrief.md`.
`CLAUDE.md` aufgeräumt: Entwurfs-Marker raus, leerer Listenpunkt raus, Struktur ergänzt.
Quelle: Gespräch vom 11.09.2026 (nicht im Repo).

## [2026-09-14] setup | Schreibzugriff auf Google Sheets vorbereitet

Geprüft, warum Claude nicht in die CGT-Themenplanung schreiben kann: Der Drive-Connector kann
keine Zellen ändern, einen Sheets-Connector gibt es nicht, und die Sheets API verlangt auch
bei offener Link-Freigabe eine Identität. Skript `40_Resources/tools/gsheets.py` (lesen,
anhängen, überschreiben) und Anleitung `40_Resources/google-sheets-zugang.md` angelegt.
Offen: Service-Account-Key fehlt noch, ungetestet bis dahin.
Quelle: Gespräch vom 14.09.2026 (nicht im Repo).

## [2026-09-14] ingest | Pipedrive-Kontakte für CGT aufbereitet

224 Kontakte aus dem Pipedrive-Personenexport zu einer Tabelle gemacht (sortiert nach Firma,
Filter, Firmenübersicht, abgeleitetes Land) und an Sascha geliefert. Ziel ist die leere
Lasche „Kontakte" in „CGT – Themenplanung"; direkt hineinschreiben geht erst mit dem
Service-Account-Key. Skript `40_Resources/tools/pipedrive_kontakte.py`, Befunde in
`30_Areas/firmen/cgt/notizen.md`. Die Kontaktdaten selbst bleiben draußen.
Quelle: zwei hochgeladene Pipedrive-Exporte vom 14.09.2026 (nicht im Repo).

## [2026-09-14] setup | Sheets-Schreibzugriff auf Apps-Script-Brücke umgestellt

Der Dienstkonto-Weg ist tot: Google blockiert das Erzeugen von Dienstkontoschlüsseln per
Organisationsrichtlinie (`iam.disableServiceAccountKeyCreation`). Ersatz ist ein
eigenständiges Apps Script als Web-App unter Saschas Konto. `gsheets.py` kann beide Wege
und wählt den, der konfiguriert ist; neu sind `--from-csv` und ein `--dry-run`, der ohne
Zugangsdaten läuft. Brücken-Code in `40_Resources/tools/sheets_bruecke.gs`.
Quelle: Gespräch vom 14.09.2026 (nicht im Repo).

## [2026-09-14] setup | Slack-Zugang für CG TRADE vorbereitet

Der Claude-Connector kann nur einen Workspace; CG TRADE ist ein zweiter und damit außer
Reichweite. Ersatz ist eine eigene Slack-App mit Bot-Token. Lesewerkzeug
`40_Resources/tools/slack.py` (channels, read), Anleitung `40_Resources/slack-zugang.md`.
Offen: Token ins Environment, Takt und Ziel der Kontakt-Ablage.
Quelle: Gespräch vom 14.09.2026 (nicht im Repo).

## [2026-09-14] setup | Sheets-Brücke geprüft, Kontakte geschrieben, Slack blockiert

Beide Zugänge gegengeprüft. **Sheets:** `CGT_SHEETS_URL` und `CGT_SHEETS_SECRET` im
Environment, Brücke antwortet, Laschen der Themenplanung gelesen. Den Pipedrive-Personenexport
aufbereitet (224 Datensätze) und in die bis dahin leere Lasche „Kontakte" geschrieben,
Kopfzeile plus Daten ab Zeile 1. **Slack:** `SLACK_CGT_TOKEN` liegt im Environment, ist aus
einer Cloud-Session aber nicht nutzbar — der Egress-Proxy weist `slack.com:443` mit 403 ab
(Organisationsrichtlinie). Gegenprobe: der Claude-Connector erreicht CG TRADE weiterhin nicht
(`channel_not_found`). #kontakte konnte deshalb nicht gelesen werden. Behebungsweg in
`40_Resources/slack-zugang.md` festgehalten: Netzwerkzugriff des Environments von „Trusted"
auf „Custom" mit `slack.com` in den Allowed domains. Bis dahin läuft `slack.py` lokal.
Quelle: Session vom 14.09.2026, Exportdateien nicht im Repo.

## [2026-09-14] kompiliert | Pipedrive-CSV-Export verliert Datensätze

Neuer Eintrag `wissen/pipedrive-export.md`: Nur die erste Spalte des Exports ist unmaskiert,
daraus folgen drei Fehler — kaputte Umlaute, an Zeilenumbrüchen zerrissene Firmennamen und
ein unmaskiertes Komma, das eine Spalte zu viel erzeugt. Mit Reparaturregeln und der
Gegenprobe. Merksatz: wenn möglich den XLSX-Export nehmen.
Quelle: Aufbereitung des Personenexports am 14.09.2026.

## [2026-09-14] eingesortiert | Slack `#kontakte` gegen die Kontakte-Lasche

Sechs Kontaktposts aus dem CG-TRADE-Kanal gelesen, fünf waren Dubletten zum
Pipedrive-Export. Alexandra Ochsenkiel (Deichmann SE) nach Zeile 226 der Lasche
„Kontakte" geschrieben. Vier Abweichungen zwischen Signatur und Lasche notiert, nicht
verändert. Cloud-Sessions erreichen slack.com jetzt — `40_Resources/slack-zugang.md`
entsprechend korrigiert.
Quelle: `30_Areas/firmen/cgt/notizen.md`.

## [2026-09-14] gebaut | Kontakte-Routine Slack → Lasche

Der Abgleich von heute Vormittag läuft jetzt stündlich als Routine. `slack.py` um `scopes`,
`holen` (JSON plus Bilddownload) und typrichtiges Auspacken der Slack-Links erweitert,
`files:read` liegt vor. Anleitung in `40_Resources/kontakte-routine.md`. Zwei Entscheidungen
festgehalten: Abgleich statt Merkzettel, stündlich statt Echtzeit.
Quelle: `30_Areas/firmen/cgt/notizen.md`.


## [2026-09-14] lint | Lasche „Kontakte" gegen die Absprache geprüft

Inhalt stimmt: 225 Kontakte, Ochsenkiel in Zeile 226, Autofilter gesetzt. Die Lasche trägt
aber die Pipedrive-Rohstruktur — vier durchgehend leere Spalten, nicht nach Firma sortiert,
ohne Firmen-Zähler, ohne Land, Kopfzeile nicht fixiert. Befund in
`30_Areas/firmen/cgt/notizen.md`, Entscheidung über eine Umstellung offen.
Quelle: Export der Tabelle über den Drive-Zugang, 14.09.2026.

## [2026-09-14] umgebaut | Lasche „Kontakte" auf die aufbereitete Struktur

17 Pipedrive-Rohspalten zu 15 gepflegten: vier durchgehend leere raus, Firmen-Zähler und
abgeleitetes Land rein, sortiert nach Firma. 225 Zeilen rein, 225 raus. Werkzeug
`40_Resources/tools/kontakte_umbau.py`, Länderlogik nach `laender.py` herausgezogen und mit
`pipedrive_kontakte.py` geteilt. Routine-Runbook auf die neuen Spalten umgestellt. Gelernt:
deutsche Locale braucht Semikolons in Formeln, wachsende Bereiche müssen offen sein.
Quelle: `30_Areas/firmen/cgt/notizen.md`.

## [2026-09-15] gebaut | Slack-Auslöser für die Kontakte-Routine

Dem API-Trigger nachgegangen: Routinen haben einen `/fire`-Endpunkt (401 statt 404 belegt,
dass er unsere Routine kennt). `40_Resources/tools/slack_ausloeser.gs` nimmt Slacks Event an
und startet die Routine; Filterlogik gegen vierzehn Ereignisformen geprüft. Nicht
bereitgestellt — Token und Event-Subscription gehen nur von Hand. Alibaba-Routine für
Saschas zwei Wochen Abwesenheit pausiert.
Quelle: `30_Areas/firmen/cgt/notizen.md`.


## [2026-10-04] gebaut | Themenbaum, To-do-App nach Skizze

To-do-Web-App nach Saschas Skizze (Themen → Unterthemen
mit Kästchen) als Mockup abgestimmt, dann als eigene App mit Zugangscode und privatem
Vercel-Blob-Speicher umgesetzt; lokal getestet (Login, Speichern, Konflikt, Druck nur offene).
Noch nicht deployt — Vercel-Team offen. Quelle: `20_Projects/themenbaum/uebersicht.md`.

## [2026-10-04] umgebaut | Themenbaum auf Hetzner statt Vercel

Auf Saschas Vorgabe Vercel verworfen: App läuft als eigener Node-Server ohne Abhängigkeiten,
Daten als JSON-Datei, Fehlversuchs-Sperre beim Login. Lokal getestet. Cloud-Session kommt
nicht an den Server (kein SSH, Host gesperrt) — Installation per Anleitung in lokaler Session.
Quelle: `20_Projects/themenbaum/ANLEITUNG-DEPLOY.md`.

## [2026-10-05] gebaut | Themenbaum: Import für Themen und Unterthemen

Mit Sascha 11 Themen und 40 Unterthemen in `app/seed.json` gesammelt. `app/import.mjs`
ergänzt sie in den laufenden Bestand auf dem Server (nur hinzufügen, Abgleich über den Namen,
Häkchen bleiben). Lokal getestet: leerer Bestand, Teilbestand mit Erledigtem, Doppellauf.
Ausführung in lokaler Session nach `20_Projects/themenbaum/ANLEITUNG-IMPORT.md`.

## [2026-10-08] ingest | Vier Kontakte nachgetragen, Routine repariert

Die Routine lief seit dem 16.09. ins Leere: Ihrer Session fehlte das Repository, sie fand
weder Runbook noch Werkzeuge. Auftrag um einen Schritt 0 ergänzt, der das Repo holt. Vier
liegengebliebene Kontakte (Lambers/Getränke Hoffmann, Grunwald/EDEKA, Tifo Agency,
Fleury/MBS) in die Zeilen 227–230 geschrieben. Dabei zwei eigene Fehler behoben: `gsheets.py`
wiederholte schreibende Aufrufe und erzeugte sie vierfach, und die Zählformel stand mit Komma
statt Semikolon. Beides korrigiert, Duplikate aus 323–338 entfernt.
Quelle: Slack `#kontakte`, Tabelle CGT – Themenplanung, 08.10.2026.

## [2026-10-08] lint | Routine-Reparatur greift nicht, Neuanlage nötig

Testlauf nach der Prompt-Reparatur war nach 16 Sekunden ohne Ergebnis vorbei. Repositories
werden beim Sessionstart festgelegt; eine per MCP angelegte Routine hat keine Quelle, und
`add_repo` im Lauf reicht nicht. Die Routine muss über die Oberfläche mit ausgewähltem
Repository neu angelegt werden — Auftrag dafür steht in `40_Resources/kontakte-routine.md`.
Quelle: Testlauf `cse_017yAuzoab5Gn6cXWknLMmRT`, 08.10.2026.

## [2026-10-08] setup | Kontakte-Routine als Dauerläufer neu aufgesetzt

Session mit Repo-Quelle angelegt (`session_019d2GY4sPzwVj4J6SuX6R8M`) und die Routine
`trig_01Le1ggnBvKCwK7SYSfTBZyZ` daran gebunden, täglich 9:35. Damit hat jeder Lauf den
Checkout dabei. Alte Routine ohne Quelle deaktiviert. Preis der Lösung: Der Kontext der
Session wächst mit jedem Lauf — Bruchstelle und Gegenmittel in
`30_Areas/firmen/cgt/notizen.md`.
Quelle: Gespräch vom 08.10.2026 (nicht im Repo).

## [2026-10-09] ingest | Ein Kontakt aus #kontakte: Burmeister/Lagardère

Erster regulärer Lauf des Dauerläufers. Zehn Slack-Nachrichten gegen die Lasche abgeglichen,
einer war neu: Marco Burmeister, Lagardère Travel Retail Deutschland GmbH, Zeile 231. Fünf
Dubletten (Ochsenkiel, van Dijk, Lambers, Grunwald, Fleury), Tifo Agency stand schon drin.
Telefonnummer unter allgemeinem Telefon-Symbol in Spalte Telefon statt Mobil — vermerkt in
`30_Areas/firmen/cgt/notizen.md`.
Quelle: Slack `#kontakte`, Tabelle CGT – Themenplanung, 09.10.2026.

## [2026-10-10] ingest | Ein Kontakt aus #kontakte: Köller/REWE

Elf Slack-Nachrichten abgeglichen, eine war neu: Annika Köller, REWE Group Buying GmbH,
Zeile 232. Sechs Dubletten. Dabei ein Werkzeugfehler aufgefallen: `gsheets.py update` bricht
seit heute mit `KeyError: 'updated'` ab, obwohl der Schreibvorgang ankommt — die
Apps-Script-Brücke antwortet ohne diesen Schlüssel. Nicht repariert, Begründung und Risiko in
`30_Areas/firmen/cgt/notizen.md`.
Quelle: Slack `#kontakte`, Tabelle CGT – Themenplanung, 10.10.2026.

## [2026-10-16] ingest | Ein Kontakt aus #kontakte: Fischer/SAGAFLOR

Zwölf Slack-Nachrichten abgeglichen, eine war neu: Lea Caterina Fischer, SAGAFLOR AG - ZOO &
Co., Zeile 233. Acht Dubletten. Zwei unbeschriftete Rufnummern nach Reihenfolge und Vorwahl
auf Telefon und Mobil verteilt, vermerkt in `30_Areas/firmen/cgt/notizen.md`. Der
`KeyError`-Abbruch vom 10.10. trat nicht wieder auf.
Quelle: Slack `#kontakte`, Tabelle CGT – Themenplanung, 16.10.2026.

## [2026-10-17] ingest | Ein Kontakt aus #kontakte: Marschhausen/FITX

Dreizehn Slack-Nachrichten abgeglichen, eine war neu: Dennis Marschhausen, FITX SE, Zeile 234.
Neun Dubletten. Signatur stand in Versalien, auf normale Schreibweise gebracht; unbeschriftete
Mobilnummer nach Regel H in Spalte Telefon. Beides vermerkt in
`30_Areas/firmen/cgt/notizen.md`.
Quelle: Slack `#kontakte`, Tabelle CGT – Themenplanung, 17.10.2026.

## [2026-10-30] ingest | Ein Kontakt aus #kontakte: Deville/GLOBUS

Fünfzehn Slack-Nachrichten abgeglichen, eine war neu: Michelle Deville, GLOBUS Markthallen
Holding GmbH & Co. KG, Zeile 235. Zwölf Dubletten. Schreibweise, Telefonformat und Adresse von
den bestehenden GLOBUS-Zeilen übernommen; Umlaute in Position wiederhergestellt. Ein
nicht aufgelöster `tel:`-Link in der Slack-Ausgabe vermerkt in
`30_Areas/firmen/cgt/notizen.md`.
Quelle: Slack `#kontakte`, Tabelle CGT – Themenplanung, 30.10.2026.

## [2026-10-31] ingest | Ein Kontakt aus #kontakte: Hilbrands/Bünting

Sechzehn Slack-Nachrichten abgeglichen, eine war neu: Mirko Hilbrands, Bünting Category
Management GmbH & Co. KG, Zeile 236. Dreizehn Dubletten. Als eigene Firma angelegt, nicht mit
der J. Bünting Beteiligungs AG (Zeile 93) zusammengeführt — Begründung in
`30_Areas/firmen/cgt/notizen.md`.
Quelle: Slack `#kontakte`, Tabelle CGT – Themenplanung, 31.10.2026.

## [2026-11-03] ingest | Ein Kontakt aus #kontakte: Koch/QVC

Siebzehn Slack-Nachrichten abgeglichen, eine war neu: Isabel Koch, QVC Handel S.à r.l. & Co.
KG, Zeile 237. Vierzehn Dubletten. Dritter Fall einer Mobilvorwahl in Spalte Telefon, weil die
Signatur sie als `t` führt — offene Regelfrage, vermerkt in `30_Areas/firmen/cgt/notizen.md`.
Quelle: Slack `#kontakte`, Tabelle CGT – Themenplanung, 03.11.2026.

## [2026-11-04] ingest | Ein Kontakt aus #kontakte: Listing/THE HAUS 360

Achtzehn Slack-Nachrichten abgeglichen, eine war neu: Georg Listing, THE HAUS 360 GmbH,
Zeile 238. Fünfzehn Dubletten. Die Signatur nennt weder Position noch Telefonnummer, die
Spalten bleiben leer.
Quelle: Slack `#kontakte`, Tabelle CGT – Themenplanung, 04.11.2026.

## [2026-11-07] ingest | Zwei Kontakte aus #kontakte: Ell/NORMA, Platzer/Telekom

Zwanzig Slack-Nachrichten abgeglichen, zwei waren neu: Katharina Ell (NORMA, Zeile 239) und
David Platzer (Telekom Deutschland, Zeile 240). Sechzehn Dubletten. Zwei Auffälligkeiten
vermerkt in `30_Areas/firmen/cgt/notizen.md`: NORMAs Adresse in der Signatur weicht von den
bestehenden Zeilen ab, und beide Websites kamen als Outlook-Safelinks — genommen wurde der
Anzeigetext.
Quelle: Slack `#kontakte`, Tabelle CGT – Themenplanung, 07.11.2026.

## [2026-11-10] ingest | Ein Kontakt aus #kontakte: Clemens/REWE

Einundzwanzig Slack-Nachrichten abgeglichen, eine war neu: Tamara Clemens, REWE Group Buying
GmbH, Zeile 241. Achtzehn Dubletten. Die Signatur nennt weder Mail noch Telefon — die Zeile
steht ohne Kontaktweg; dazu eine zweite Büroanschrift, die von der bei Köller abweicht.
Beides vermerkt in `30_Areas/firmen/cgt/notizen.md`.
Quelle: Slack `#kontakte`, Tabelle CGT – Themenplanung, 10.11.2026.

## [2026-11-12] ingest | Zwei Kontakte aus #kontakte: Shaikh/Commerzbank, Cheung/ALDI Buying Asia

Dreiundzwanzig Slack-Nachrichten abgeglichen, zwei waren neu: Nasrin Shaikh (Commerzbank AG,
Zeile 242) und Nick Cheung (ALDI Buying Asia, Hongkong, Zeile 243). Neunzehn Dubletten.
Spalte Land bei Shaikh leer, weil `laender.py` eine deutsche Adresse ohne Landesnamen und ohne
Telefonnummer nicht erkennt — Begründung und Vorschlag in `30_Areas/firmen/cgt/notizen.md`.
Quelle: Slack `#kontakte`, Tabelle CGT – Themenplanung, 12.11.2026.

## [2026-11-14] ingest | Ein Kontakt aus #kontakte: Freitag/SAGASSER

Vierundzwanzig Slack-Nachrichten abgeglichen, eine war neu: Moritz Freitag, SAGASSER-Vertriebs
GmbH, Zeile 244. Einundzwanzig Dubletten. Spalte Land zum zweiten Mal in drei Tagen leer, weil
`laender.py` deutsche Adressen ohne Landesnamen und Nummern in nationaler Schreibweise nicht
erkennt — Vorschlag in `30_Areas/firmen/cgt/notizen.md`.
Quelle: Slack `#kontakte`, Tabelle CGT – Themenplanung, 14.11.2026.

## [2026-11-17] ingest | Elf Kontakte aus #kontakte, erster Lauf mit Bildern

Achtunddreißig Slack-Nachrichten abgeglichen, vierzehn neu: elf Kontakte in die Zeilen
245–255 geschrieben, drei Dubletten (Fleury, Traber, Pfeiffer). Darunter zwei
Signatur-Bilder von Platinum Films — die Bilderkennung ist damit erstmals an echten Bildern
gelaufen und hat beide gelesen; die Dateien blieben im Scratchpad. Entscheidungen zu einer
aus der Mailadresse erschlossenen Firma (Lidl) und einer bewusst leeren Adresse (Authentic)
in `30_Areas/firmen/cgt/notizen.md`.
Quelle: Slack `#kontakte`, Tabelle CGT – Themenplanung, 17.11.2026.

## [2026-11-21] ingest | Ein Kontakt aus #kontakte: Jörg Frank (Dehner)

Neununddreißig Slack-Nachrichten abgeglichen, eine neu: Jörg Frank (Dehner Gartencenter GmbH &
Co. KG) in Zeile 256 der Lasche Kontakte. Alles andere war Dublette. Safelinks-Link in der
Web-Zeile wieder über den Anzeigetext aufgelöst; Land über die Vorwahl abgeleitet.
Quelle: Slack `#kontakte`, Tabelle CGT – Themenplanung, 21.11.2026.

## [2026-11-27] ingest | Ein Kontakt aus #kontakte: Sven Biernat (Woolworth)

Vierzig Slack-Nachrichten abgeglichen, eine neu: Sven Biernat (Woolworth GmbH) in Zeile 257 der
Lasche Kontakte. Alles andere Dublette. Schreibweise und Adresse von den bestehenden
Woolworth-Zeilen übernommen, Anrede bewusst leer gelassen.
Quelle: Slack `#kontakte`, Tabelle CGT – Themenplanung, 27.11.2026.

## [2026-12-02] ingest | Ein Kontakt aus #kontakte: Martina Bock (AUDI AG)

Einundvierzig Slack-Nachrichten abgeglichen, eine neu: Martina Bock (AUDI AG) in Zeile 258 der
Lasche Kontakte. Alles andere Dublette. Abteilungszeilen in Spalte F, nur Ort ohne PLZ in der
Adresse, zwei Webadressen in Spalte M.
Quelle: Slack `#kontakte`, Tabelle CGT – Themenplanung, 02.12.2026.

## [2026-12-03] ingest | Ein Kontakt aus #kontakte: Brigitta Bruns (Škoda)

Zweiundvierzig Slack-Nachrichten abgeglichen, eine neu: Brigitta Bruns (Škoda Auto Deutschland
GmbH) in Zeile 259 der Lasche Kontakte. Alles andere Dublette. Firmenname mit Hatschek wie in
der Signatur, beide Webadressen in Spalte M.
Quelle: Slack `#kontakte`, Tabelle CGT – Themenplanung, 03.12.2026.

## [2026-12-04] ingest | Ein Kontakt aus #kontakte: Katharina Löhr (MULTIFIT)

Dreiundvierzig Slack-Nachrichten abgeglichen, eine neu: Katharina Löhr (MULTIFIT Tiernahrungs
GmbH) in Zeile 260 der Lasche Kontakte. Alles andere Dublette. Nur Mobilnummer in der Signatur,
Webzeile als Slack-Artefakt `www.http://fressnapf.com` bereinigt.
Quelle: Slack `#kontakte`, Tabelle CGT – Themenplanung, 04.12.2026.

## [2026-12-05] ingest | Ein Kontakt aus #kontakte: Jörg Bröskamp (Takko)

Vierundvierzig Slack-Nachrichten abgeglichen, eine neu: Jörg Bröskamp (Takko Holding GmbH) in
Zeile 261 der Lasche Kontakte. Alles andere Dublette. Erste Zeile ohne E-Mail-Adresse — die
Dublettenprüfung lief über Name und Firma; Fax hat keine Spalte, Straßen-Tippfehler der Quelle
übernommen und notiert.
Quelle: Slack `#kontakte`, Tabelle CGT – Themenplanung, 05.12.2026.

## [2026-12-12] ingest | Drei Kontakte aus #kontakte: Nicklas, Mbye, Schmidt (ALDI)

Achtundvierzig Slack-Nachrichten abgeglichen, vier neu, davon eine Dublette (Niklas Martin,
Zeile 245). Drei Kontakte in die Zeilen 262–264 der Lasche Kontakte geschrieben: Gil-Philipp
Nicklas (ALDI Einkauf), Saffie Mbye und Ina Schmidt (ALDI International Services). Mbye ohne
E-Mail, Schmidt ohne Telefon.
Quelle: Slack `#kontakte`, Tabelle CGT – Themenplanung, 12.12.2026.

## [2026-12-15] ingest | Ein Kontakt aus #kontakte: Sandra See (DAS FUTTERHAUS)

Fünfundvierzig Slack-Nachrichten abgeglichen, eine neu: Sandra See (DAS FUTTERHAUS – Franchise
GmbH & Co. KG) in Zeile 265 der Lasche Kontakte. Alles andere Dublette. Spalte J bleibt leer,
weil die Adresse kein Land nennt und die Nummer national geschrieben ist — dritter Fall dieser
Art, der Erweiterungsvorschlag für `laender.py` steht weiter offen.
Quelle: Slack `#kontakte`, Tabelle CGT – Themenplanung, 15.12.2026.

## [2026-12-18] ingest | Ein Kontakt aus #kontakte: Luisa Manzo (Kaufland)

Fünfundvierzig Slack-Nachrichten abgeglichen, eine neu: Luisa Manzo (Kaufland Stiftung & Co. KG)
in Zeile 266 der Lasche Kontakte. Der TJX-Post vom 16.12. war Dublette zu Zeile 204. Adresse nur
als Postfach vorhanden, Spalte M leer (einziger Link ist ein Datenschutzhinweis).
Quelle: Slack `#kontakte`, Tabelle CGT – Themenplanung, 18.12.2026.
