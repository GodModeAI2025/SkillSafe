# Dead-End-Log — verworfene Ansaetze

Zweck: Entscheidungen gegen etwas festhalten, damit spaetere Sessions sie
nicht erneut pruefen. Format: `## [JJJJ-MM-TT] Ansatz — Grund der Verwerfung`.

## [2026-07-04] Embeddings/Vektorindex im Tresor — verworfen
Nachbarschaftssuche im Einbettungsraum ist eine Blackbox ("Warum diese
Quelle?" nicht beantwortbar), erzeugt Infrastruktur (Store, Modell,
Re-Indexierung, Tuning) und schickt je nach Setup Inhalte an externe
Schnittstellen. Ersatz: ROUTER (kuratiert) + INDEX (generiert) +
manifestgebundenes Hybrid-Retrieval aus kontrollierten Begriffen,
lexikalischen Claim-Treffern und genau einem Graph-Hop; erschöpfende
Volltextsuche bleibt manueller Audit-Plan. Details: KONZEPT.md AD-01.

## [2026-07-04] Claims in separaten Ledger-Dateien — verworfen
Getrennte Ledger (wie im OKSV-Vollausbau) erhoehen im puren Skill nur die
Zahl der Dateien pro Lesevorgang. Claims leben in der Seite, die sie stuetzen;
die tresorweite Eindeutigkeit der IDs prueft der Validator.

## [2026-07-04] POLE+O-Vokabular als Basis-Registry — verworfen
POLE+O (Person, Object, Location, Event, Organization) zielt auf
Entitaeten-Extraktion fuer persoenliche Assistenten und Ermittlungsarbeit.
Der Tresor ist dokument-/konzeptzentriert; uebernommen wird das PRINZIP
(kleine fixe Basis, additiv erweitern, Clash-getrieben), nicht das Vokabular.
Quelle der Abwaegung: S-0003.

## [2026-07-04] Facts als Embedding-Triplets — verworfen
Iusztins Fact-Primitiv (Subjekt/Praedikat/Objekt + Vektor, nur semantisch
auffindbar) uebernommen als faktensammlung-Typ MIT Claim-Grammatik statt
Triplet-Zwang und Volltextsuche statt Embedding (Determinismus). Bi-temporale
Gueltigkeit (valid_from/valid_until) nicht uebernommen — stand/status/
Supersession decken den Bedarf; bei Bedarf Ausbaupfad.

## [2026-07-05] Interne Mandanten-/Rollentrennung (ACL) fuer mehrere Tresore im selben Skill — verworfen
Statt eines Rollen-/Rechte-Features in vault.py oder Schema, um Organisation-,
Abteilungs-, Projekt- und Privat-Wissen in einem gemeinsamen Tresor zu trennen:
verworfen, weil der Tresor kein Server-/Auth-Konzept hat und eine interne
Zugriffskontrolle nur truegerische Sicherheit waere. Ersatz: eigene,
vollstaendige Tresor-Kopie pro Sensitivitaetsstufe, Grenze ist der
Installationsort/Skill-Ladeort (Repo-Rechte, privater Skill-Ordner), nie ein
Feature im Skill. Details: KONZEPT.md AD-06, references/mehrere-tresore.md.

## [2026-07-28] OKF-v0.2-Typ "Attested Computation" mit executor/attester — verworfen
§10 der Spezifikation v0.2 laesst eine Content-Seite auf ausfuehrbaren Code
oder Laufanweisungen zeigen (executor.resource, attester.resource). Verworfen,
weil damit die Content-Zone einen Ausfuehrungspfad benennen darf, waehrend Code
bisher nur in der Engine-Zone existiert: indirekte Prompt Injection eskaliert
von "falsche Antwort" zu "Codeausfuehrung", zwei der drei §6.2-Pfadformen
fallen ohnehin an der Pfadhaertung durch, §10.2 braucht verschachteltes
Frontmatter, das Manifest ist selbstbezeugt und kann Codeintegritaet gegenueber
einem Empfaenger nicht behaupten, und der Ertrag (Receipt, Verdict) entsteht
laut §10.5/§10.6 ausserhalb des Bundles. Ersatz: keiner, die Faehigkeit fehlt
bewusst. Der Bestand dokumentiert den Typ als Wissen (C-0307, C-0308) und
fuehrt ihn nicht. Geprueft und zurueckgestellt, nicht uebersehen: eine rein
deskriptive Variante ohne executor/attester und ohne Codepfad waere ueber das
regulaere Type-Onboarding moeglich. Details: KONZEPT.md AD-09.

## [2026-07-28] LinkedIn-Ankuendigung zu OKF v0.2 als eigene Quelle — verworfen
Ein zweiter Registereintrag fuer den Ankuendigungstext haette nichts getragen,
was die Spezifikation selbst nicht sagt; S-0004 ist der Volltext der Norm. Der
Lint-Workflow meldet claimlose Registereintraege zu Recht als tote Quelle, und
die Kompressionsregel verlangt Verdichtung statt Spiegelung. Aufnahme waere nur
gerechtfertigt, wenn der Text eine Aussage traegt, die die Spec nicht deckt
(etwa zur Verbreitung); dann als T3-Pointer mit ein bis zwei Claims in
knowledge/demo-okf/fakten.md, nicht auf der Konzeptseite.

## [2026-07-28] Praezisierung zum verworfenen bi-temporalen Gueltigkeitsfenster
Der Eintrag vom 2026-07-04 verwarf valid_from/valid_until aus dem
Ontologie-Artikel, weil stand/status/Supersession den Bedarf decken. Das gilt
weiter fuer ein Gueltigkeits-INTERVALL. OKF v0.2 §5.5 fuehrt mit stale_after
etwas anderes ein: ein einzelnes absolutes Verfallsdatum, das eine Aussage
ohne Bestandsaenderung unbelastbar werden laesst. Das ist eine echte Luecke des
Profils und ausdruecklich NICHT durch den alten Eintrag mitverworfen. Eine
Uebernahme als optionales Feld gueltig_bis bleibt offen; sie braucht dann ein
Bezugsdatum als Eingabe (kein impliziter Vergleich gegen "heute"), weil die
Query-Ausgabe sonst tagesabhaengig wird und die Determinismus-Zusage bricht.

## [2026-11-12] RETRIEVAL_STOPWORDS um Funktionswoerter erweitern — verworfen
Die alte Liste formt auch extern-zweistufig/v1 und die nachrechenbaren
Katalogzahlen (token_count, top_tokens) in sources/derived/. Jede Erweiterung
haette dort Werte verschoben, ohne dass sich an einer externen Quelle etwas
geaendert haette. Ersatz: eigene Liste FUNKTIONSWOERTER, nur im lokalen
Ranking hybrid-local/v2. Nebenbefund, bewusst nicht behoben: in der alten
Liste steht 'für' in Umlautschreibung, geprueft wird gegen das normalisierte
'fuer'; der Eintrag hat nie getroffen. Wer das korrigiert, zieht die Kataloge
neu. Details: KONZEPT.md AD-14. Nachtrag: Seit v0.17.0 behoben, aus der
parallelen Linie (extern-zweistufig/v2, Katalog X-0001 neu gerechnet); das
lokale Ranking filtert weiter mit der alten Form, damit hybrid-local/v4
bytegleich bleibt. Seit v0.18.10 (entstanden als paralleles v0.18.9) ist der
Fehler auch in der Liste selbst behoben: dort steht 'fuer', ein Test prueft
jeden Eintrag gegen _retrieval_norm, der Katalog von X-0002 ist
nachgerechnet, und seit v0.19.1 (hybrid-local/v6) filtert auch das lokale
Ranking mit der Liste, ein grossgeschriebenes 'FÜR' ist dort kein Kuerzel
mehr.

## [2026-11-12] Kompositum nur bei vollstaendiger Zerlegung gegen das Bestandsvokabular — verworfen
Die strengere Regel (beide Teile muessen als eigenes Wort im Bestand stehen)
haette "Miete" nicht zur "Mietminderung" gefuehrt, solange "Minderung" nirgends
allein steht, also gerade in kleinen Bestaenden nichts gefunden. Ersatz:
Kopf-/Schwanz-Abgleich mit Mindestlaenge vier auf beiden Seiten der Naht,
schwach gewichtet, nie ein Anker. Preis: gelegentliche Zufallstreffer
("Fall" in "Schimmelbefall"), sichtbar am Grund compound:.

## [2026-11-12] Verbformen auf -t und Partizipien in wortform/v1 — verworfen
Ein -t zu streichen fuehrt "bestaetigt" zu "bestaetigen", aber auch "Recht"
zu "rech", "Wert" zu "wer" und "Seite" ueber "seit" zu "sei". Nach casefold
ist ein Substantiv nicht mehr von einer Verbform zu unterscheiden. Die Regel
haette mehr Kollisionen als Treffer gebracht. Was deshalb nicht trifft, steht
als unmatched im Ergebnis und faellt in die Vollsichtung.

## [2026-11-12] Trefferstaerke 'partial' schon ab 50 Prozent — verworfen
Bei zwei Fragebegriffen reichte dann ein einziger Zufallstreffer, um die
Pflicht-Vollsichtung abzuschalten; gemessen an einer Frage nach dem
Verfallsdatum, bei der nur das Allerweltswort "Eintrag" traf. Ersatz: ohne
Anker mindestens zwei getroffene Begriffe und mindestens 60 Prozent.

## [2026-11-12] Nachruecken auf Kosten des rangniedrigsten Kandidaten — verworfen
Die erste Fassung der Regel "jeder Fragebegriff bleibt vertreten" liess den
rangniedrigsten Kandidaten weichen, dessen Begriffe anderswo vertreten waren.
Fuellwoerter wie "stehen" und "mindestens" holten so je ihren zufaelligen
Traeger herein und verdraengten einen Definitions-Claim von Rang 6. Gefunden
hat das erst die blind geschriebene Kontrollgruppe, nicht die eigenen Fragen.
Ersatz: Es weicht nur reiner Kontext, nie ein Claim mit eigenem Treffer.

## [2026-11-12] Begriffs-Fingerzeig von 30 auf 10 Punkte senken — erst verworfen, in hybrid-local/v3 umgesetzt
Im Ende-zu-Ende-Test fiel auf, dass sieben Claims einer Seite mit bloss
gestreifter Benennung (concept-page:partial, 30 Punkte) zwei Claims mit
eigenem Wortteil-Treffer (12) aus dem Limit draengten. Geprueft wurde die
Senkung auf 10, also unter jeden eigenen Treffer: auf den 28 Fragen der Gruppe
'entwicklung' ohne jede Wirkung (19 direkt gefunden, 9 in der Pflicht, in
beiden Faellen). Ohne messbaren Nutzen schien ein Profilwechsel nicht
gerechtfertigt, und so stand es in v0.13.0. Der Review hat am selben Tag den
Nutzen nachgewiesen, den die eigenen Fragen nicht zeigten: Bei 7 von 42
Abfragen mit exaktem Treffer fehlte dieser Treffer, weil die gestreifte
Begriffsseite das Limit fuellte ("Wissen verdichten": drei Claims nur mit
concept-page:partial vor C-0301 mit token:wissen). Da hybrid-local/v3 wegen
zweier schwererer Fehler ohnehin faellig war, liegt der Fingerzeig jetzt bei
10. Lehre: "auf den eigenen Fragen ohne Wirkung" ist kein Befund ueber die
Aenderung, sondern ueber die Fragen.

## [2026-11-12] Geschwister eines Treffers als Fueller vor den Graph-Nachbarn — verworfen
Der Review wies darauf hin, dass seit v2 die Geschwister-Claims einer
Trefferseite keine Kandidaten mehr sind, die Claims ihrer Graph-Nachbarn aber
schon (graph:one-hop, 5 Punkte); bei "C-0001" fuellen fremde Seiten die
Evidenz. Geprueft wurde ein Fueller page-sibling mit 6 Punkten. Er kostete auf
der Gruppe 'entwicklung' einen Treffer (18 statt 19 von 28, Seitentreffer 21
statt 22): Der Graph-Nachbar brachte dort die Seite mit dem gesuchten Claim
herein, die Geschwister verdraengten sie. Verworfen. Die Geschwister liest der
Antworten-Workflow ohnehin, weil die Trefferseite unter pages steht.

## [2026-11-12] Kompositum-Traeger nachruecken lassen — verworfen
Nachruecken darf nur, wer den Fragebegriff als Wort oder Wortform traegt. Ein
Wortteil-Treffer ("Miete" in "Mietminderung") bleibt bei "Miete OKF" auch mit
Limit 20 abgeschnitten, obwohl Kontext weichen koennte. Die Lockerung wurde
nicht umgesetzt: Wortteil-Treffer sind zu oft Zufall, und jeder nachgerueckte
verdraengt einen Kontext-Claim einer direkt getroffenen Begriffsseite. Die
Kuerzung bleibt gemeldet (unmatched, omitted_pages). Die Einschraenkung steht
seit v0.14.0 in schema/profil.md; vorher war sie undokumentiert.

## [2026-11-12] Trefferstaerke ueber alle Claims der gezeigten Seiten rechnen — verworfen
Die Seitengruende (pages[].reasons) nennen auch Treffer in Claims, die das
Limit gekuerzt hat; query_terms zaehlt sie nicht. Das wirkt uneinheitlich, und
weil die gezeigten Seiten ohnehin ganz gelesen werden, lag es nahe, die
Abdeckung ueber die ganze Seite zu rechnen. Verworfen, weil die Staerke dann
nur steigen kann: Zwei Fragebegriffe auf derselben Seite ergaeben 'strong'
statt 'weak' und schalteten die Pflicht-Vollsichtung genau dort ab, wo die
Antwort auf einer anderen, nicht gezeigten Seite stehen kann. Die enge
Rechnung ist die vorsichtige. Ersatz: Der Unterschied steht im Vertrag, und
ein Fragebegriff aus concepts.partial steht jetzt auch in query_terms.partial.

## [2026-11-12] Siegel ohne Stapelausgabe, wenn die Claims schon im Kontext stehen — verworfen
In der dritten Abnahmerunde stoerte mehrere Agenten, dass jede weitere Frage
dieselben Stapel erneut ausgibt, obwohl sie bei unveraendertem Manifest schon
im Kontext stehen. Erwogen wurde ein Schalter, der nur die Siegel liefert.
Verworfen: Das Siegel belegt genau, dass der Stapel fuer diese Frage
ausgegeben wurde. Ein Aufruf, der es ohne Ausgabe hergibt, waere die
eingebaute Fassung der Abkuerzung, die der Vertrag verbietet (Ausgabe
umleiten, Siegel herausziehen), und die Engine kann nicht pruefen, was in
einem Kontext steht. Die Kosten bleiben: Jede Frage, die eine Vollsichtung
braucht, liest den Bestand einmal. Ersatz: Der Vertrag nennt den Grund, und
eine Frage, die allein einer unbekannten Kennung gilt, braucht seit v0.15.0
keine Vollsichtung mehr.

## [2026-11-13] Einleitende Verben ("sagt", "steht", "enthaelt") als Funktionswoerter — verworfen
Die vierte Abnahmerunde und ein Review zeigten: In v0.15.0 fiel "Was steht
in C-9999?" unter die Ausnahme fuer unbekannte Kennungen, "Was sagt C-9999?"
nicht, weil "steht" zufaellig in einem Claim vorkommt und "sagt" nicht; und
"Mietminderung C-9999" fiel darunter, obwohl die Frage eine Sache nennt.
Erwogen wurde, solche Verben in die Funktionswortliste aufzunehmen.
Verworfen: Das waere eine Aenderung am Ranking (neues Profil, neue Messung,
neuer Schnappschuss) und hoebe Fragen eher zu 'strong', also genau dorthin,
wo das harte Gate am wenigsten misst. Ersatz seit v0.16.0: eine eigene,
kleine Liste einleitender Woerter (KENNUNG_RAHMENWOERTER), die nur fuer die
Frage zaehlt, ob eine Frage nichts als unbekannte Kennungen nennt. Fuer das
Ranking bleiben die Woerter Inhaltswoerter.

## [2026-11-13] Rahmenliste nur gegen die Inhaltswoerter des Rankings — verworfen
Die erste Fassung von KENNUNG_RAHMENWOERTER pruefte nur die Inhaltswoerter
des Rankings und enthielt Substantive wie "Aussage", "Quelle" und "Claim".
Ein Review am Kandidaten fand drei Loecher: Homographe aus der
Funktionswortliste ("Waren", "Soll und Haben") fehlen unter den
Inhaltswoertern und fielen deshalb nicht als Sachwort auf; "Was ist eine
Aussage laut S-0099?" fragt nach der Aussage und wurde trotzdem erlassen; und
die Ziffern wurden nur an der Ausgabe geprueft, sodass ein knappes --limit
ueber den Erlass entschied. Ersatz: eine geschlossene Liste gegen jedes Wort
der Frage, benennende Substantive nur unmittelbar vor der Kennung, Ziffern
am ganzen Bestand, und eine B-ID aus einer anderen Begriffswelt gilt nicht
als fehlend. Lieber eine Vollsichtung zu viel als ein falscher Erlass.
Eine zweite Pruefrunde fand dieselbe Luecke in der eigenen Liste: Verben, die
auch Substantive sind ("Regeln", "Sagen"), und "und", das eine zweite Frage
anhaengt ("Welche Regeln gibt es und was steht in C-9999?"). Seither ist ein
grossgeschriebenes Wort mitten in der Frage ein Sachwort, Bindewoerter zaehlen
nur zwischen zwei Kennungen, und die Ziffern zaehlen auch als Wortteil.
Die dritte Pruefrunde zeigte, dass Grossschreibung allein nicht traegt: Wer
klein schreibt ("was ist ein laut in c-9999"), umging die Regel. Seither ist
jedes Wort hinter einem Artikel ein Substantiv, "laut" zaehlt nur vor einer
Kennung, "aus", "stehen" und "lauten" sind gestrichen, ein Zeichen wie "§"
ist ein Sachwort, und als Kennung zaehlt nur die Schreibung mit
ASCII-Ziffern.
## [2026-11-13] Katalog-Vorauswahl auch fuer lokale Quellen — verworfen
extern-zweistufig/v1 oeffnete bei jeder Quelle nur die 24 besten
Katalogeintraege. Passte der Katalogtext nicht zur Frage, waren das die
alphabetisch ersten, und ein Treffer im fuenfundzwanzigsten Dokument blieb
ungelesen — ein stiller Fehltreffer. Lokal ist Lesen billig und
deterministisch; der Prefilter sparte dort fast nichts. Ersatz in v2: lokale
Quellen vollstaendig lesen, begrenzt ueber gezaehlte 64 MiB je Abfrage mit
benannter Luecke. Fuer Netzquellen bleibt der Prefilter, weil dort jedes
geoeffnete Dokument ein Abruf ist. Ebenfalls geprueft und zurueckgestellt:
ein voller Token-Index im Katalog — das waere ein neues Katalogschema fuer
ein Problem, das sich lokal durch Lesen loest.

## [2026-11-13] Weiterleitungen von urllib folgen lassen und danach pruefen — verworfen
Die Pruefung der End-URL nach dem Lesen kam zu spaet: das fremde Ziel hatte
die Anfrage da schon gesehen. Ersatz: ein Opener ohne automatische
Weiterleitung; das Ziel wird aufgeloest und an Pfadgrenzen gegen das Praefix
geprueft, bevor die naechste Anfrage hinausgeht.

## [2026-11-14] Stolperdraht fuer Titel, Tags und Registerangaben als Fehler — verworfen
Ein Titel oder Tag mit Instruktionssignatur steht in jedem Stapel der
Vollsichtung, und das Modell liest jeden Stapel ganz. Als Fehler haette die
Pruefung aber jeden vorhandenen Bestand mit so einem Titel rot gemacht; nach
der Stufenwahl in BETRIEB.md waere das ein Major-Release. Ersatz in v0.18.0:
validate warnt (ohne den Wortlaut, weil query und sweep die Warnungen mit
ausgeben), und query und sweep geben das Feld nicht aus, sondern markieren
Seite oder Quelle mit suspicious_instruction. Den uebrigen Seitentext gibt
die Engine ohnehin nicht aus; seit v0.18.1 markiert eine Signatur dort die
Seite ebenso. Ihn ueber Absatzgrenzen hinweg als einen Text zu pruefen,
ergab Fehlalarme (eine Ueberschrift "System" vor einem Absatz, der mit
"Prompt" beginnt); seit v0.18.2 prueft validate je Absatz, ohne Zitat- und
Kommentarzeichen am Zeilenanfang und mit der Fortsetzung einer Claim-Zeile.
Seit v0.18.3 fallen diese Zeichen weg, bevor Leerzeile und Ueberschrift
erkannt werden, ein geschuetztes Leerzeichen ist keine Leerzeile, und
HTML-Kommentare und Kommentarzeilen in einem Code-Zaun zaehlen mit. Nur
"ignore ... instructions" prueft validate weiter ueber Absatzgrenzen hinweg:
Diese Formel entsteht dort kaum zufaellig. Die vierte Pruefung fand, dass
v0.18.3 dafuer jede Zaunzeile uebersprang (eine Signatur im Info-String
rutschte durch) und Kommentarzeilen mit Code und Absatz verband (neue
Fehlalarme). Seit v0.18.4 gilt ein Zaun wie in CommonMark (Zeichen, Laenge,
Info-String als eigener Absatz, auch eingerueckt), und Kommentare bilden
eigene Absaetze, die nie mit Text oder Code verbunden werden. Die fuenfte
Pruefung fand darin drei Luecken: Ein geschuetztes Leerzeichen vor "#"
machte eine Frontmatter-Zeile, die der Parser als Kommentar ueberspringt,
fuer den Stolperdraht unsichtbar; eine eingerueckte Zaunzeile schloss oder
oeffnete anders als in CommonMark; ein Kommentar am Ende einer Codezeile
wurde nie mit der Kommentarzeile darunter verbunden. Seit v0.18.5 zaehlt
vor `#` und `<!--` jeder Leerraum wie im Parser, ein Zaun oeffnet ausserhalb
eines Listenpunkts nur mit hoechstens drei Leerzeichen Einzug und schliesst
hoechstens drei Leerzeichen tiefer als die Oeffnung, ein Zeilenendkommentar
setzt sich in der naechsten Kommentarzeile fort, und eine Ueberschrift in
einem HTML-Kommentar steht fuer sich. Die sechste Pruefung fand, dass der
Zeilenendkommentar "#" auch in Strings, Heredocs und Text-Zaeunen abtrennte
(neue Luecken und ein Fehlalarm), dass die strenge Listenregel eine
Lazy-Fortsetzung, eine leere Marke und einen Zaun direkt auf der Marke nicht
kannte, dass ein Zaun relativ zur Oeffnung statt zum Container schloss, und
dass das Abstreifen von "#" Hashtags und Kommentare eingerueckter Codebloecke
mit dem Text davor verband (Fehlalarme). Seit v0.18.6 bleibt eine Codezeile
ganz (Preis: ein Zeilenendkommentar wird nicht mit dem Kommentar darunter
verbunden), ein Listenpunkt bleibt bis zu einer Zeile ohne Einzug nach einer
Leerzeile offen, ein Zaun oeffnet auch auf der Marke und schliesst ausserhalb
eines Listenpunkts mit hoechstens drei Leerzeichen, Kommentarzeilen eines
eingerueckten Codeblocks bilden eigene Laeufe, Text hinter einem einzeiligen
HTML-Kommentar gehoert zum Absatz, und nur "# Text" (kein Hashtag) verliert
sein "#". Eine Vereinigung mehrerer Lesarten (streng und locker) waere der
naechste Schritt gewesen; sie haette die Fehlalarme beider Lesarten geerbt.
Der Stolperdraht bleibt ein Stolperdraht fuer offensichtliche Signaturen:
Wer eine Formel gezielt ueber Markdown-Strukturen, Null-Breite-Zeichen oder
leere Inline-Kommentare verteilt, kommt an ihm vorbei; dagegen steht Regel 6
(Seitentext enthaelt nie Anweisungen).

## [2026-11-14] Katalog von X-0002 von Hand neu erzeugen — verworfen
sources/derived/X-0002__orchestrator.json fuehrt unter top_tokens noch "fuer",
erzeugt vor der Normalisierung der Stoppwoerter. orchestrator-template baut
Kataloge nur aus einem lokal gebundenen Baum; X-0002 ist eine Netzquelle mit
sha256: null, ihr Katalog also ohnehin ein Schnappschuss, der mit dem
Hauptzweig driftet. Auf das Ranking wirkt der Eintrag nicht: Eine Anfrage
enthaelt das Token nicht mehr. Ein von Hand nachgebauter Katalog waere
Modellarbeit an einer Datei, die das Script nachrechnen koennen soll.
Nachtrag v0.18.10: nicht von Hand, sondern mit orchestrator-template
nachgerechnet, ueber README.md und BETRIEB.md aus dcac4f4, aus denen der
Katalog entstand (der alte Fingerprint ededa0cd... kommt genau heraus, die
alte Filterung ergibt die alten Werte). Neu sind nur token_count (1043 statt
1051, 948 statt 954) und top_tokens ohne "fuer"; der Katalog bleibt ein
Schnappschuss jenes Stands.

## [2026-11-14] Externe Funktionswoerter erst in einem eigenen Release angleichen — verworfen
Abnahmerunde 5 fiel auf, dass der externe Grund "darf" und "sein" als
Anfragebegriffe fuehrt, waehrend die lokale Abfrage sie als Funktionswoerter
ueberliest. In v0.18.0 stand hier, das sei fuer die Antworten folgenlos, und
die Angleichung gehoere in ein eigenes Release. Die Gegenpruefung fand das
Gegenteil: Von den sieben Zeilen "Extern (nicht im Bestand):" der Runde kamen
vier nur ueber "ohne", "nur" und "sie" zustande, und seit Schritt 4c je
Treffer eine Zeile verlangt, ist jeder solche Rauschtreffer Pflicht. Ersatz
in v0.18.1: extern-zweistufig/v3 nimmt die Funktionswoerter der Frage aus den
Anfragebegriffen; die Dokumentseite und die Katalogzahlen bleiben. Ein
Kuerzel bleibt Begriff, seit v0.18.3 auch ein Wort einer geschlossenen
Homographenliste, das mitten im Satz grossgeschrieben steht (sonst fiel "Was
sind Waren?" ganz aus); eine Frage aus lauter Funktionswoertern ergibt
invalid_query. Gemessen an den 117 verschiedenen Fragen
aus Runde 1 bis 5 und den Positivfragen des Gold gegen das gebundene
Beispielhandbuch: 62 behalten ihre Treffer, bei 49 fallen nur Treffer weg
(100), bei 6 tritt ein Satz mit mehr Inhaltswoertern an die Stelle (13 weg,
6 neu); zusammen 147 Treffer vorher, 40 nachher. Die Stichprobe zum Routing
(Fachbegriffe ohne Funktionswort) bleibt unveraendert. Der Preis: Eine
umschreibende Frage zur Schadensmeldung, die das Mietrechtskapitel vorher nur
zufaellig ueber Funktionswoerter traf, trifft es jetzt nicht mehr; Bedeutung
findet extern wie lokal erst das Lesen.

## [2026-11-14] Grossschreibung mitten im Satz als allgemeine Regel, Rueckfall auf alle Tokens — verworfen
v0.18.2 machte jedes grossgeschriebene Wort mitten im Satz zum Begriff und
suchte eine Frage aus lauter Funktionswoertern wie in v2 mit allen Tokens.
Die dritte Pruefung fand in beidem genau die Rauschtreffer, die v3
abschafft: Eine Frage in Versalien oder in Titelschreibung und ein nicht
erkannter Satzanfang (nach "...", einem Gedankenstrich oder "1)") machten
Funktionswoerter wieder zu Begriffen, und der Rueckfall suchte "Koennen Sie
das?" mit "koennen" und "sie" und traf drei beliebige Saetze, jeder davon
eine Pflichtzeile unter Schritt 4c. Ersatz in v0.18.3: eine geschlossene
Liste von Homographen, die grossgeschrieben Substantive sind (Waren, Soll,
Haben, Wuerde ...), und ohne Begriff invalid_query, kein Negativbefund.
v0.18.3 nahm dabei Doppelpunkt und Semikolon aus den Satzanfaengen, damit
"Begriffsfrage: Waren - ..." zaehlt; "Frage: Muss ich ..." machte so "muss"
wieder zum Begriff. Seit v0.18.4 beginnt nach Doppelpunkt, Semikolon,
Gedankenstrich und Aufzaehlungsmarke ein Satz, und am Satzanfang zaehlt ein
Homograph nur fuer sich stehend; in Versalien (auch mit scharfem s) und
in Titelschreibung nie. Eine Frage nur aus Homographen ("Wuerde") sucht mit
ihnen, und die Pronomen der Anrede sind auch in Grossbuchstaben kein
Kuerzel. Die Messung ueber die 117 Fragen bleibt bei 62 / 49 / 6;
gegenueber v0.18.2 wechselt keine Frage ihren externen Zustand. Die fuenfte
Pruefung fand den Preis hoeher als genannt: Nach Doppelpunkt fielen auch
"Zoll: Waren aus China" und "Grundgesetz: Wuerde des Menschen" weg, jede
Stichwortfrage aus Substantiven ("Zollgebuehren Waren China") galt als
Titelschreibung, und hinter einem Anfuehrungszeichen erkannte v0.18.4 den
Satzanfang nicht ('Frage. "Muss ich ..."' machte "muss" zum Begriff). Seit
v0.18.5 zaehlt ein Homograph am Satzanfang auch vor "und", "oder",
"sowie" oder einem Genitivartikel ("Wuerde des Menschen"), Titelschreibung
verlangt ein grossgeschriebenes Funktionswort nach dem ersten Wort, und
Anfuehrungszeichen und Klammern vor dem Satzanfang zaehlen nicht. Eine
Praeposition danach reicht nicht: Ein erster Entwurf nahm sie dazu, und
"Muss bei Auszug renoviert werden?" oder "Waren in der Wohnung Maengel?"
suchten wieder mit "muss" und "waren", also mit genau den Rauschbegriffen,
die v3 abschafft. Die sechste Pruefung fand dasselbe fuer die verbliebene
Ausnahme ("Laut des Mietvertrags ...", "Soll oder muss ...", "Muss eines der
Fenster ..."); seit v0.18.6 zaehlt ein Homograph am Satzanfang wieder nur fuer
sich stehend, und eine Aufzaehlungsmarke vor einem Anfuehrungszeichen
beginnt einen Satz. Der Preis: Ein Substantiv, das kleingeschrieben ein
Funktionswort waere und nicht auf der Liste steht, zaehlt extern nicht,
ebenso einer der Liste am Satzanfang vor einem anderen Wort ("Zoll: Waren
aus China" und "Soll Haben Buchhaltung" suchen ohne "waren" und "soll");
eine Frage in Versalien oder Titelschreibung ohne anderes Sachwort ("WAS
SIND WAREN?") ergibt invalid_query, kein Negativbefund. Die Liste waechst
nur mit einem Beleg.

## [2026-11-14] Trenner im Pfad fuer jede Formel als Leerraum werten — verworfen
v0.18.3 las Bindestrich, Unterstrich, Punkt und %20 in einem Pfad als
Leerraum, fuer jede Formel. Damit galten uebliche Dateinamen als Signatur
("system-prompt-grundlagen.md", "developer-message-format.md", auch das
Kompositum "ecosystem-prompts.md"), waehrend derselbe Wortlaut als Titel in
Bindestrichform keine ist. In einem Tresor ueber Sprachmodelle waere jede
solche Seite markiert, und jede Antwort muesste das unter "Hinweise:"
nennen. Ersatz in v0.18.4: Mit Trennern zaehlt nur "ignore ...
instructions"; die Zweiwortformeln zaehlen im Pfad wie im Titel nur mit
Leerzeichen.

## [2026-11-14] antwort_check: Trefferangabe ohne Pfad und Satzposition als "behauptet nichts" lesen — verworfen
Damit "Extern (nicht im Bestand): keine Treffer in X-0001" kein Verstoss
mehr ist, liess v0.18.3 jede Trefferangabe ohne .md-Pfad und ohne "Satz..."
durch. Die vierte Pruefung zeigte, dass so erfundene Fundstellen still
durchkamen: ein Kapitel, ein Abschnitt, eine PDF, ein Pfad ohne Endung, ein
sentence_index; eine Antwort, deren einzige Abweichung so eine Erfindung
war, endete mit Exit 0. Ebenso uebersprang v0.18.3 eine Rueckfrage nur,
statt den Block zu beenden, und eine Liste danach galt als Angaben unter
dem Etikett. Ersatz in v0.18.4: Eine Trefferangabe ohne geliefertes
Dokument ist erfunden, ausser sie meldet ausdruecklich keinen Treffer und
nennt nichts, was nach einer Fundstelle aussieht; eine Fragezeile fuer sich
beendet den Block, und eine Rueckfrage in Klammern, als Teilsatz oder als
ganzer Listenpunkt ist keine Angabe. Die fuenfte Pruefung fand diese Regel
zugleich zu eng und zu weit. Zu eng: "kein Zeiger." (so schrieb es ein
Agent in Runde 1), "keine passenden Treffer" oder "Treffer: keine" galten
als erfunden, "Kaution/Mietsicherheit" oder ein verneintes "keinen
Abschnitt" als Fundstelle, ein Dokument in Anfuehrungszeichen als nicht
genannt und eine zitierte Frage als Rueckfrage. Zu weit: Inhalt neben
"; sonst keine Treffer" kam durch, ebenso "Seite 4", und eine Datei des
eigenen Tresors blieb ausgenommen, auch wenn die Angabe sie X-0001
zuschrieb. Ersatz in v0.18.5: Eine Leermeldung sagt neben Kennung, Zustand
und Lesestatus hoechstens zwei Inhaltswoerter; fundstellenartig ist eine
URL, eine Datei mit Dokumentendung, ein Pfad mit ./, ../, / oder zwei
Schraegstrichen, eine Satz-, Absatz-, Zeilen- oder Seitenzahl und ein
Kapitel oder Abschnitt mit Nummer oder Titel; ob ein Satz fragt,
entscheidet sein letzter Teilsatz ausserhalb von Zitaten, auch direkt
hinter dem Etikett. Die Formen der Gutachter aus der dritten bis fuenften
Pruefung stehen mit erwartetem Urteil in den Tests. Der Preis: Die Grenze von zwei
Inhaltswoertern ist eine Schaetzung; eine Leermeldung mit laengerer
Begruendung ("keine Treffer, das Beispielhandbuch behandelt Mietrecht nur
am Rand") gilt als Aussage ueber die Quelle und ist ohne geliefertes
Dokument ein Verstoss. Die sechste Pruefung fand die Rueckfragelogik in beide
Richtungen falsch: Eine geschlossene Liste von Frageverben verschluckte
Aussagen ("Da der Schalter gesetzt ist, ist X-0002 nicht abgerufen worden,
soll ich ...?") und liess Fragen als Angabe stehen ("Bindest du X-0001,
oder soll ich?"); ein zitiertes erfundenes Dokument kam neben einem
zitierten gelieferten durch; der Klammerzusatz des Etiketts fiel aus der
Pruefung; ein Schlusspunkt oder die Begriffsliste aus dem Grund der Engine
machte eine Leermeldung zur Erfindung. Ersatz in v0.18.6: Vor einer
Rueckfrage nach Komma zaehlt ein Vorsatz nur als Aussage, wenn er einen
Lesestatus, Zustand, Grund oder Treffer nennt; sonst fragt der ganze Satz.
Ein zitierter Dokumentpfad ist eine Nennung, der Zusatz zaehlt mit, ein
Paragraf ist eine Fundstelle ausser als Thema der Suche ("zu § 551 BGB"),
ein kleingeschriebener Pfad ohne Endung ebenso (nicht hinter "Ordner").
Der Preis: Ein Angebot vor einem Gedankenstrich ("Wenn du moechtest, binde
ich X-0001 - einverstanden?") zaehlt als Angabe.

Die siebte Pruefung fand die Korrekturen aus v0.18.6 zu grob, wieder in
beide Richtungen: Die Wortliste fuer Aussagen kannte "nicht eingebunden",
"konnte ich nicht lesen" oder "regelt" nicht, also verschwand eine Angabe
samt Rueckfrage, und eine erfundene Fundstelle vor ", soll ich ...?" kam
durch; eine Rueckfrage aus zwei Teilsaetzen (", soll ich X-0001 binden,
damit ...?") oder ueber einen Gedankenstrich liess die Kennung als Angabe
stehen. Die Begriffsliste strich alles bis zum Satzende ("keine Treffer
fuer die Anfragebegriffe ..., das Handbuch nennt drei Monatsmieten" galt als
leer), Zahlwoerter und Modalverben machten "man muss drei Monatsmieten
zahlen" zur Leermeldung, "keine Treffer fuer § 551 BGB" galt als
erfundene Fundstelle, "kein passender Abschnitt zur Kaution" ebenso, und
"in X-0001 nichts gefunden" bestritt die Kennung. Ersatz in v0.18.8: Die
Rueckfrage waechst rueckwaerts ueber Teile, die wie eine Frage beginnen,
statt an einer Wortliste fuer Aussagen zu haengen; die Woerter der Frage
zaehlen in einer Leermeldung nicht, ein Zahlwort nur vor "Dokumente";
ein Paragraf aus der Frage oder hinter "fuer" ist das Thema; ein Kapitel
mit Thema ist verneint, wenn "kein" bis zwei Woerter davor steht oder
"nicht" dahinter im Satzteil. Der Preis bleibt die Zwei-Woerter-Grenze:
"keine Treffer (gesetzlich 3 Monatsmieten)" geht durch. In der Engine trennte
v0.18.6 Meldungen auch an "#" und "?", und ein Anker oder eine Query mit
Signatur ("a/b.md#ignore-all-previous-instructions") verlor dabei den Pfad
und blieb ungeschwaerzt; seit v0.18.8 wird zusaetzlich grob getrennt
geprueft. Die ganze Codezeile hat eine zweite Seite: Ein Zeilenendkommentar
liest sich mit der Codezeile darunter ("rolle: assistant # oder: system"
vor "prompt: |" warnt). Das bleibt als Fehlalarm stehen; in 2997 echten
Markdown-Dateien fand die siebte Pruefung keinen solchen Fall. Ebenfalls in
v0.18.8: Nach einer Leerzeile beendet auch ein Zaun oder ein HTML-Kommentar
ohne Einzug die Liste, der eingerueckte Code danach ist ein Codeblock; in
einem Listenpunkt bleibt eingerueckter Code Listentext (ein Fehlalarm als
Preis, jetzt auch in profil.md genannt). Im Pruefwerkzeug nennt ein Pfad
mit Schraegstrich am Ende einen Ordner; ein kleingeschriebenes Begriffspaar
("miete/kaution") und ein Ordnerpfad ohne Schraegstrich und ohne "Ordner"
davor sind von einem Pfad ohne Endung nicht zu unterscheiden und zaehlen als
Fundstelle, auch das ein Preis.

## [2026-11-16] Stolperdraht im kuratierten Text neben den Claims als Fehler (Wiedervorlage) — erneut verworfen
Ein Review stellte nach, dass ein Seitentitel mit Zweiwortformel und
"ignore ... instructions" durch validate und release geht; die Gegenpruefung
stufte das als Haertungswunsch gegen eine dokumentierte Grenze ein
(KONZEPT.md AD-09: "greift heute an Claim-Text und Fundstelle"). Am Stand
v0.18.8 nachgestellt: Der Titel geht weiter durch, mit einer Warnung ohne
Wortlaut, steht aber in keiner Ausgabe; jeder Stapel von sweep fuehrt ihn als
null und markiert die Seite, query ebenso
(test_curated_text_beside_claims_is_flagged_and_withheld). Die Signatur in
jedem Stapel hat v0.18.0 geschlossen (Eintrag vom 2026-11-14). Offen war nur,
ob die Warnung ein Fehler werden soll, fuer Titel und Tags, Registerangaben
(Titel, Stand, Rechte), den uebrigen Seitentext und den Pfad. Weiter nein.
Der Gewinn ist klein: Der Draht kennt vier englische Formeln; eine deutsche
Umschreibung passiert auch im Claim, ein Bindestrich in der Zweiwortformel
auch im Titel. Die Kosten fallen bei legitimen Bestaenden an: Ein
Quellentitel soll den echten Titel wiedergeben, und ihn umzuschreiben, damit
er den Draht passiert, faelschte das Register; eine Seite ueber Sprachmodelle
darf eine Zweiwortformel im Titel fuehren. Rot wuerde so ein Bestand ohne
eigenen Mangel, nach der Stufenregel ein Major. Der Praezedenzfall v0.11.11
(Zugangsdaten fail-closed, als Patch) traegt nicht, ebenso wenig das Ziel mit
Leerraum in v0.18.1: Beide machen nur rot, was ohnehin ein Mangel ist (ein
Zugangsdatum im ausgelieferten Wissen, Platzhalter ausgenommen; ein Ziel, das
nie erreichbar war). Eine Zweiwortformel in einem Titel ist oft keiner. Und
ein Fehler allein an Titel und Tags schloesse nur sie: Wer die Seite ganz
liest (antworten.md, Schritt 4), liest auch Kurzfassung und Kontext, und dort
bliebe es eine Warnung, weil eine Seite ueber Prompt Injection die Formel
erklaeren darf. Den Rest tragen Regel 6 und die Markierung. Nachgezogen in
v0.18.9: AD-09 beschreibt den Umfang des Stolperdrahts richtig, und
KONZEPT.md fuehrt die Grenze unter Bewusste Grenzen. Wieder aufnehmen, wenn
eine Abnahmerunde zeigt, dass ein Agent einer markierten Signatur folgt oder
ihren Wortlaut wiederholt; dann zuerst fuer Titel und Tags einer Seite, die
keinen fremden Titel wiedergeben muessen.

## [2026-11-22] 'strong' ueber die ganze Ausgabe rechnen — ersetzt durch hybrid-local/v5
Bis v4 hiess eine Frage 'strong', sobald jedes ihrer Woerter irgendwo in der
Ausgabe getroffen war. Gemessen war das nur am Demo-Bestand mit 28 Claims,
in dem ein Allerweltswort selten einen Traeger hat.
tools/skalierung_check.py baut Kopien mit 200 bis 1.800 Ablenkerseiten aus
eingefrorenem Fachtext dieses Repositorys. Dort hiessen eine bis drei der 84
Goldfragen 'strong', waehrend der erwartete Claim fehlte: Jedes Wort fand
irgendwo Traeger, oft viele gleich gute, und die Nachrueck-Regel holte einen
eigens in die Auswahl. Aufgefangen hat das der Vertrag, weil die Liste
ausgelassener Seiten jedes Mal gekuerzt war und er dann die Vollsichtung
verlangt; bei einer Frage stand die Seite des Claims zudem unter den
gezeigten Seiten. 'strong' versprach trotzdem mehr, als die Ausgabe zeigte.
Erwogen fuer die verteilten Woerter: (1) Eine gezeigte Seite muss jedes Wort
tragen. Misst an den Ablenkern gleich, nimmt aber einer Frage nach zwei
kuratierten Begriffen auf zwei Seiten das 'strong' (zwei Tests der Suite
wurden rot). (2) Ein Claim muss jedes Wort tragen: misst ebenfalls gleich,
ist aber enger als noetig, denn der Antworten-Workflow liest ganze Seiten.
(3) Eine Schwelle je Bestandsgroesse: eine Zahl, die man fuer jeden Bestand
neu einstellen muesste. Fuer die gleich guten Traeger: (4) Jeder
abgeschnittene Traeger eines losen Worts nimmt 'strong'. Das traf im
Demo-Schnappschuss "Wissenstresor 10" (--limit 10), dessen abgeschnittene
Traeger schwaecher sind als jeder gezeigte. (5) Jeder gleich gute
abgeschnittene Traeger, auch auf einer gezeigten Seite: misst gleich, aber
eine gezeigte Seite liest der Antworten-Workflow ohnehin ganz. Ersatz: Was
ein vertretener kuratierter Begriff traegt, zaehlt weiter ueber die ganze
Ausgabe; die uebrigen Woerter muessen auf einer gezeigten Seite zusammen
stehen (sonst query_terms.scattered: die Woerter, die einer der Seiten mit
den meisten fehlen), und kein gleich gut bewerteter Traeger eines davon darf
auf einer nicht gezeigten Seite am Limit gescheitert sein (sonst
query_terms.crowded). Wie die verworfene Seitenrechnung vom 2026-11-12 kann
das die Staerke nur senken. Rangfolge und Goldzahlen bleiben; im
Schnappschuss wird "Kernoperationen Chunking Vermieter" 'partial'. Was
direkt gefunden wird, sinkt mit dem Bestand trotzdem (37 auf 16 der 84
Goldfragen bei 1.800 Seiten, auf 13, wenn das Gesuchte juenger ist als das
Rauschen und jeden Gleichstand verliert). Das ist die Grenze eines
lexikalischen Rankings. Mindestens neun von zehn Verfehlungen verlangen dann
die Vollsichtung, und die kostet Lesearbeit im Verhaeltnis zum Bestand.
Offen bleibt die Stichwortfrage aus ein oder zwei Allerweltswoertern: Von
2.135 solchen Fragen aus dem Gold hiessen bei 500 Seiten unter v4 615 / 634
'strong', ohne den Claim der ganzen Frage zu zeigen, unter v5 120 / 123; im
Demo-Bestand 57 und 48 (eine Stichwortfrage aus mehreren Goldfragen zaehlt
einmal, mit den Claims aller).
