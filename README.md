import { useState, useMemo, useEffect, useRef } from "react";

/* ============================================================
   30-Tage Deutsch — A2 → B1 Revision
   Single-file React artifact. All progress in-memory (no storage).
   Data curated from Netzwerk neu A1/A2 glossaries (Klett 2020).
   Day 30 diagnostic mirrors Goethe-Zertifikat A2 skills.
   ============================================================ */

const WORD_BANK = {
  // ===== DAYS 1-10 : foundational high-frequency (A1 core) =====
  1: { theme: "Daily life", words: [
    { de: "die Wohnung, -en", en: "flat / apartment", ex: "Meine Wohnung ist klein, aber hell.", ph: "[VOH-noong]" },
    { de: "der Kühlschrank, ¨-e", en: "refrigerator", ex: "Der Kühlschrank ist leer.", ph: "[KÜHL-shrank]" },
    { de: "das Schlafzimmer, -", en: "bedroom", ex: "Mein Schlafzimmer ist oben.", ph: "[SHLAHF-tsim-mer]" },
    { de: "der Schrank, ¨-e", en: "wardrobe / cupboard", ex: "Die Kleidung ist im Schrank.", ph: "[shrank]" },
    { de: "der Teppich, -e", en: "carpet", ex: "Der Teppich ist blau.", ph: "[TEP-pikh]" },
    { de: "die Treppe, -n", en: "stairs", ex: "Die Treppe ist aus Holz.", ph: "[TREP-puh]" },
    { de: "der Balkon, -e", en: "balcony", ex: "Ich frühstücke gern auf dem Balkon.", ph: "[bal-KOHN]" },
    { de: "die Miete, -n", en: "rent", ex: "Die Miete ist nicht teuer.", ph: "[MEE-tuh]" },
    { de: "der Vermieter, -", en: "landlord", ex: "Der Vermieter wohnt nebenan.", ph: "[fer-MEE-ter]" },
    { de: "umziehen", en: "to move (house)", ex: "Wir ziehen nächste Woche um.", ph: "[OOM-tsee-en]" },
  ]},
  2: { theme: "Daily life", words: [
    { de: "das Frühstück, -e", en: "breakfast", ex: "Das Frühstück ist um acht Uhr.", ph: "[FRÜH-shtück]" },
    { de: "das Mittagessen, -", en: "lunch", ex: "Wir essen Mittagessen in der Kantine.", ph: "[MIT-tahk-es-sen]" },
    { de: "das Abendessen, -", en: "dinner", ex: "Zum Abendessen gibt es Suppe.", ph: "[AH-bent-es-sen]" },
    { de: "das Gemüse, -", en: "vegetable", ex: "Ich kaufe frisches Gemüse.", ph: "[guh-MÜ-zuh]" },
    { de: "das Obst (Sg.)", en: "fruit", ex: "Obst ist gesund.", ph: "[OHPST]" },
    { de: "der Käse (Sg.)", en: "cheese", ex: "Der Käse kommt aus der Schweiz.", ph: "[KÄ-zuh]" },
    { de: "das Fleisch (Sg.)", en: "meat", ex: "Ich esse kein Fleisch.", ph: "[FLEYESH]" },
    { de: "der Zucker (Sg.)", en: "sugar", ex: "Nimmst du Zucker im Kaffee?", ph: "[TSOO-ker]" },
    { de: "die Lebensmittel (Pl.)", en: "groceries", ex: "Die Lebensmittel sind im Supermarkt.", ph: "[LAY-bens-mit-tel]" },
    { de: "einkaufen", en: "to shop", ex: "Ich gehe heute einkaufen.", ph: "[EYEN-kow-fen]" },
  ]},
  3: { theme: "Daily life", words: [
    { de: "die Familie, -n", en: "family", ex: "Meine Familie ist groß.", ph: "[fa-MEE-lee-uh]" },
    { de: "die Eltern (Pl.)", en: "parents", ex: "Meine Eltern wohnen in Berlin.", ph: "[EL-tern]" },
    { de: "die Geschwister (Pl.)", en: "siblings", ex: "Hast du Geschwister?", ph: "[guh-SHVIS-ter]" },
    { de: "der Sohn, ¨-e", en: "son", ex: "Ihr Sohn ist fünf Jahre alt.", ph: "[ZOHN]" },
    { de: "die Tochter, ¨-", en: "daughter", ex: "Die Tochter spielt Geige.", ph: "[TOKH-ter]" },
    { de: "verheiratet", en: "married", ex: "Sie ist seit zehn Jahren verheiratet.", ph: "[fer-HEY-rah-tet]" },
    { de: "ledig", en: "single", ex: "Mein Bruder ist noch ledig.", ph: "[LAY-dikh]" },
    { de: "der Verwandte, -n", en: "relative", ex: "Wir besuchen unsere Verwandten.", ph: "[fer-VAND-tuh]" },
    { de: "der Geburtstag, -e", en: "birthday", ex: "Wann hast du Geburtstag?", ph: "[guh-BOORTS-tahk]" },
    { de: "feiern", en: "to celebrate", ex: "Wir feiern heute eine Party.", ph: "[FEY-ern]" },
  ]},
  4: { theme: "Mix", words: [
    { de: "der Termin, -e", en: "appointment", ex: "Ich habe einen Termin beim Arzt.", ph: "[ter-MEEN]" },
    { de: "die Uhrzeit, -en", en: "time of day", ex: "Wie ist die Uhrzeit jetzt?", ph: "[OOR-tseyet]" },
    { de: "pünktlich", en: "on time / punctual", ex: "Der Bus ist immer pünktlich.", ph: "[PÜNKT-likh]" },
    { de: "die Verspätung, -en", en: "delay", ex: "Der Zug hat zehn Minuten Verspätung.", ph: "[fer-SHPÄ-toong]" },
    { de: "warten", en: "to wait", ex: "Ich warte auf dich.", ph: "[VAR-ten]" },
    { de: "der Tag, -e", en: "day", ex: "Jeden Tag lerne ich Deutsch.", ph: "[TAHK]" },
    { de: "die Woche, -n", en: "week", ex: "Diese Woche habe ich viel Zeit.", ph: "[VOKH-uh]" },
    { de: "der Monat, -e", en: "month", ex: "Im Monat Mai ist es schön.", ph: "[MOH-naht]" },
    { de: "gestern", en: "yesterday", ex: "Gestern war ich im Kino.", ph: "[GES-tern]" },
    { de: "morgen", en: "tomorrow", ex: "Morgen fahre ich nach Hamburg.", ph: "[MOR-gen]" },
  ]},
  5: { theme: "Mix", words: [
    { de: "fahren", en: "to drive / go", ex: "Ich fahre mit dem Bus.", ph: "[FAH-ren]" },
    { de: "der Bahnhof, ¨-e", en: "train station", ex: "Der Bahnhof ist in der Mitte.", ph: "[BAHN-hohf]" },
    { de: "der Zug, ¨-e", en: "train", ex: "Der Zug fährt nach Warschau.", ph: "[TSOOK]" },
    { de: "das Flugzeug, -e", en: "airplane", ex: "Das Flugzeug landet um drei.", ph: "[FLOOK-tsoyk]" },
    { de: "die Haltestelle, -n", en: "stop / station", ex: "Die Haltestelle ist gleich da.", ph: "[HAL-tuh-shtel-luh]" },
    { de: "einsteigen", en: "to board", ex: "Bitte einsteigen!", ph: "[EYEN-shtey-gen]" },
    { de: "umsteigen", en: "to change (transport)", ex: "In Köln müssen wir umsteigen.", ph: "[OOM-shtey-gen]" },
    { de: "aussteigen", en: "to get off", ex: "Wir steigen hier aus.", ph: "[OWS-shtey-gen]" },
    { de: "die Fahrkarte, -n", en: "ticket", ex: "Ich kaufe eine Fahrkarte.", ph: "[FAHR-kar-tuh]" },
    { de: "abfahren", en: "to depart", ex: "Der Zug fährt um neun ab.", ph: "[AP-fah-ren]" },
  ]},
  6: { theme: "Professional life", words: [
    { de: "der Beruf, -e", en: "occupation", ex: "Was sind Sie von Beruf?", ph: "[buh-ROOF]" },
    { de: "arbeiten", en: "to work", ex: "Ich arbeite bei einer Firma.", ph: "[AR-bey-ten]" },
    { de: "die Firma, Firmen", en: "company", ex: "Die Firma ist in München.", ph: "[FIR-ma]" },
    { de: "der Kollege, -n", en: "colleague (m)", ex: "Mein Kollege ist sehr nett.", ph: "[ko-LAY-guh]" },
    { de: "der Chef, -s", en: "boss (m)", ex: "Der Chef kommt um neun.", ph: "[SHEF]" },
    { de: "verdienen", en: "to earn", ex: "Sie verdient gut.", ph: "[fer-DEE-nen]" },
    { de: "der Arbeitsplatz, ¨-e", en: "workplace", ex: "Mein Arbeitsplatz ist im Büro.", ph: "[AR-beyts-plats]" },
    { de: "das Büro, -s", en: "office", ex: "Das Büro ist im dritten Stock.", ph: "[bü-ROH]" },
    { de: "der Termin, -e", en: "meeting / appt.", ex: "Wir haben einen Termin um zwei.", ph: "[ter-MEEN]" },
    { de: "die Besprechung, -en", en: "meeting", ex: "Die Besprechung dauert lang.", ph: "[buh-SHPRE-khoong]" },
  ]},
  7: { theme: "Professional life", words: [
    { de: "die Ausbildung, -en", en: "training", ex: "Sie macht eine Ausbildung.", ph: "[OWS-bil-doong]" },
    { de: "die Bewerbung, -en", en: "application", ex: "Ich schreibe eine Bewerbung.", ph: "[buh-VER-boong]" },
    { de: "die Stelle, -n", en: "position", ex: "Ich suche eine neue Stelle.", ph: "[SHTEL-luh]" },
    { de: "der Arbeitgeber, -", en: "employer", ex: "Mein Arbeitgeber ist fair.", ph: "[AR-beyt-gay-ber]" },
    { de: "der Vertrag, ¨-e", en: "contract", ex: "Ich unterschreibe den Vertrag.", ph: "[fer-TRAHK]" },
    { de: "das Gehalt, ¨-er", en: "salary", ex: "Das Gehalt ist gut.", ph: "[guh-HALT]" },
    { de: "selbstständig", en: "self-employed", ex: "Er ist seit 2020 selbstständig.", ph: "[ZELPST-shten-dikh]" },
    { de: "die Erfahrung, -en", en: "experience", ex: "Sie hat viel Erfahrung.", ph: "[er-FAH-roong]" },
    { de: "erfolgreich", en: "successful", ex: "Die Firma ist sehr erfolgreich.", ph: "[er-FOLK-reykh]" },
    { de: "die Vollzeit (Sg.)", en: "full-time", ex: "Ich arbeite in Vollzeit.", ph: "[FOL-tseyet]" },
  ]},
  8: { theme: "Mix", words: [
    { de: "der Körper, -", en: "body", ex: "Der Körper braucht Bewegung.", ph: "[KÖR-per]" },
    { de: "der Kopf, ¨-e", en: "head", ex: "Mein Kopf tut weh.", ph: "[KOPF]" },
    { de: "die Hand, ¨-e", en: "hand", ex: "Gib mir deine Hand.", ph: "[HANT]" },
    { de: "das Bein, -e", en: "leg", ex: "Mein Bein ist verletzt.", ph: "[BEYEN]" },
    { de: "gesund", en: "healthy", ex: "Sport hält dich gesund.", ph: "[guh-ZOONT]" },
    { de: "krank", en: "sick", ex: "Ich bin heute krank.", ph: "[KRANK]" },
    { de: "die Apotheke, -n", en: "pharmacy", ex: "Die Apotheke ist um die Ecke.", ph: "[a-po-TAY-kuh]" },
    { de: "das Rezept, -e", en: "prescription", ex: "Der Arzt gibt mir ein Rezept.", ph: "[ray-TSEPT]" },
    { de: "der Schmerz, -en", en: "pain", ex: "Ich habe Schmerzen im Rücken.", ph: "[SHMERTS]" },
    { de: "sich verletzen", en: "to injure oneself", ex: "Er hat sich am Fuß verletzt.", ph: "[fer-LET-sen]" },
  ]},
  9: { theme: "Daily life", words: [
    { de: "die Kleidung (Sg.)", en: "clothes", ex: "Ich brauche neue Kleidung.", ph: "[KLEY-doong]" },
    { de: "die Hose, -n", en: "trousers", ex: "Die Hose ist zu eng.", ph: "[HOH-zuh]" },
    { de: "das Hemd, -en", en: "shirt", ex: "Das Hemd ist weiß.", ph: "[HEMT]" },
    { de: "der Mantel, ¨-", en: "coat", ex: "Im Winter trage ich einen Mantel.", ph: "[MAN-tel]" },
    { de: "die Schuhe (Pl.)", en: "shoes", ex: "Die Schuhe sind neu.", ph: "[SHOO-uh]" },
    { de: "tragen", en: "to wear", ex: "Sie trägt ein rotes Kleid.", ph: "[TRAH-gen]" },
    { de: "anprobieren", en: "to try on", ex: "Kann ich die Jacke anprobieren?", ph: "[AN-pro-bee-ren]" },
    { de: "passen", en: "to fit", ex: "Die Hose passt mir gut.", ph: "[PAS-sen]" },
    { de: "umtauschen", en: "to exchange", ex: "Ich möchte das umtauschen.", ph: "[OOM-tow-shen]" },
    { de: "anziehen", en: "to get dressed", ex: "Ich ziehe mich schnell an.", ph: "[AN-tsee-en]" },
  ]},
  10: { theme: "Mix", words: [
    { de: "das Wetter, -", en: "weather", ex: "Das Wetter ist heute schön.", ph: "[VET-ter]" },
    { de: "der Regen, -", en: "rain", ex: "Der Regen hört nicht auf.", ph: "[RAY-gen]" },
    { de: "der Schnee (Sg.)", en: "snow", ex: "Im Winter gibt es viel Schnee.", ph: "[SHNAY]" },
    { de: "sonnig", en: "sunny", ex: "Morgen wird es sonnig.", ph: "[ZON-nikh]" },
    { de: "bewölkt", en: "cloudy", ex: "Heute ist es bewölkt.", ph: "[buh-VÖLKT]" },
    { de: "der Wind, -e", en: "wind", ex: "Der Wind ist stark.", ph: "[VINT]" },
    { de: "der Grad, -e", en: "degree", ex: "Es sind zwanzig Grad.", ph: "[GRAHT]" },
    { de: "schneien", en: "to snow", ex: "Es schneit den ganzen Tag.", ph: "[SHNEY-en]" },
    { de: "die Hitze (Sg.)", en: "heat", ex: "Die Hitze ist unangenehm.", ph: "[HIT-suh]" },
    { de: "der Himmel, -", en: "sky", ex: "Der Himmel ist blau.", ph: "[HIM-mel]" },
  ]},

  // ===== DAYS 11-15 : A2 connective + abstract =====
  11: { theme: "Mix", words: [
    { de: "wahrscheinlich", en: "probably", ex: "Wahrscheinlich komme ich später.", ph: "[vahr-SHEYEN-likh]" },
    { de: "deshalb", en: "therefore", ex: "Es regnet, deshalb bleibe ich zu Hause.", ph: "[DES-halp]" },
    { de: "trotzdem", en: "nevertheless", ex: "Es regnet, trotzdem gehe ich raus.", ph: "[TROTS-daym]" },
    { de: "außerdem", en: "besides", ex: "Außerdem habe ich keine Zeit.", ph: "[OW-ser-daym]" },
    { de: "obwohl", en: "although", ex: "Obwohl es spät ist, arbeite ich noch.", ph: "[op-VOHL]" },
    { de: "weil", en: "because", ex: "Ich lerne, weil ich die Prüfung schaffen will.", ph: "[VEYEL]" },
    { de: "damit", en: "so that", ex: "Ich übe viel, damit ich besser werde.", ph: "[da-MIT]" },
    { de: "während", en: "while / during", ex: "Während ich koche, höre ich Musik.", ph: "[VÄH-rent]" },
    { de: "inzwischen", en: "meanwhile", ex: "Inzwischen ist es dunkel geworden.", ph: "[in-TSVI-shen]" },
    { de: "sogar", en: "even", ex: "Er spricht sogar Japanisch.", ph: "[zoh-GAHR]" },
  ]},
  12: { theme: "Mix", words: [
    { de: "die Meinung, -en", en: "opinion", ex: "Sag deine Meinung!", ph: "[MEY-noong]" },
    { de: "meinen", en: "to think / mean", ex: "Ich meine, dass das falsch ist.", ph: "[MEY-nen]" },
    { de: "zustimmen", en: "to agree", ex: "Ich stimme dir zu.", ph: "[TSOO-shtim-men]" },
    { de: "ablehnen", en: "to refuse / reject", ex: "Sie lehnt den Vorschlag ab.", ph: "[AP-lay-nen]" },
    { de: "begründen", en: "to justify", ex: "Kannst du das begründen?", ph: "[buh-GRÜN-den]" },
    { de: "diskutieren", en: "to discuss", ex: "Wir diskutieren über Politik.", ph: "[dis-koo-TEE-ren]" },
    { de: "der Vorschlag, ¨-e", en: "suggestion", ex: "Das ist ein guter Vorschlag.", ph: "[FOR-shlahk]" },
    { de: "vorschlagen", en: "to suggest", ex: "Ich schlage ein Treffen vor.", ph: "[FOR-shlah-gen]" },
    { de: "einverstanden sein", en: "to agree", ex: "Bist du einverstanden?", ph: "[EYEN-fer-shtan-den]" },
    { de: "der Unterschied, -e", en: "difference", ex: "Der Unterschied ist klein.", ph: "[OON-ter-sheet]" },
  ]},
  13: { theme: "Daily life", words: [
    { de: "das Gefühl, -e", en: "feeling", ex: "Ich habe ein gutes Gefühl.", ph: "[guh-FÜHL]" },
    { de: "fröhlich", en: "happy / cheerful", ex: "Sie ist heute fröhlich.", ph: "[FRÖH-likh]" },
    { de: "traurig", en: "sad", ex: "Der Film macht mich traurig.", ph: "[TROW-rikh]" },
    { de: "nervös", en: "nervous", ex: "Vor der Prüfung bin ich nervös.", ph: "[ner-VÖHS]" },
    { de: "aufgeregt", en: "excited", ex: "Ich bin aufgeregt wegen der Reise.", ph: "[OWF-guh-raykt]" },
    { de: "sich ärgern", en: "to be annoyed", ex: "Ich ärgere mich über den Lärm.", ph: "[ÄR-gern]" },
    { de: "sich freuen", en: "to be glad", ex: "Ich freue mich auf das Wochenende.", ph: "[FROY-en]" },
    { de: "hoffen", en: "to hope", ex: "Ich hoffe, du kommst.", ph: "[HOF-fen]" },
    { de: "die Sorge, -n", en: "worry", ex: "Mach dir keine Sorgen.", ph: "[ZOR-guh]" },
    { de: "sich entscheiden", en: "to decide", ex: "Ich kann mich nicht entscheiden.", ph: "[ent-SHEY-den]" },
  ]},
  14: { theme: "Professional life", words: [
    { de: "die Behörde, -n", en: "government agency", ex: "Ich gehe zur Behörde.", ph: "[buh-HÖR-duh]" },
    { de: "das Amt, ¨-er", en: "department / office", ex: "Das Amt ist heute geschlossen.", ph: "[AMT]" },
    { de: "das Dokument, -e", en: "document", ex: "Bringen Sie alle Dokumente mit.", ph: "[do-koo-MENT]" },
    { de: "der Antrag, ¨-e", en: "application (form)", ex: "Ich stelle einen Antrag.", ph: "[AN-trahk]" },
    { de: "ausfüllen", en: "to fill in", ex: "Bitte füllen Sie das Formular aus.", ph: "[OWS-fül-len]" },
    { de: "der Ausweis, -e", en: "ID card", ex: "Zeigen Sie bitte Ihren Ausweis.", ph: "[OWS-veyes]" },
    { de: "verlängern", en: "to extend / renew", ex: "Ich muss den Pass verlängern.", ph: "[fer-LÄN-gern]" },
    { de: "die Unterlagen (Pl.)", en: "documents", ex: "Die Unterlagen sind komplett.", ph: "[OON-ter-lah-gen]" },
    { de: "beantragen", en: "to apply for", ex: "Sie beantragt ein Visum.", ph: "[buh-AN-trah-gen]" },
    { de: "genehmigen", en: "to approve", ex: "Der Chef genehmigt den Urlaub.", ph: "[guh-NAY-mi-gen]" },
  ]},
  15: { theme: "Mix", words: [
    { de: "die Zukunft (Sg.)", en: "future", ex: "In der Zukunft will ich reisen.", ph: "[TSOO-koonft]" },
    { de: "die Vergangenheit (Sg.)", en: "past", ex: "Das ist Vergangenheit.", ph: "[fer-GAN-gen-heyet]" },
    { de: "das Ziel, -e", en: "goal", ex: "Mein Ziel ist das Niveau B1.", ph: "[TSEEL]" },
    { de: "der Plan, ¨-e", en: "plan", ex: "Hast du einen Plan?", ph: "[PLAHN]" },
    { de: "planen", en: "to plan", ex: "Wir planen eine Reise.", ph: "[PLAH-nen]" },
    { de: "erreichen", en: "to reach / achieve", ex: "Ich möchte mein Ziel erreichen.", ph: "[er-REY-khen]" },
    { de: "schaffen", en: "to manage / make it", ex: "Ich schaffe die Prüfung!", ph: "[SHAF-fen]" },
    { de: "verändern", en: "to change", ex: "Die Arbeit hat sich verändert.", ph: "[fer-ÄN-dern]" },
    { de: "möglich", en: "possible", ex: "Das ist möglich.", ph: "[MÖHK-likh]" },
    { de: "die Möglichkeit, -en", en: "possibility", ex: "Es gibt viele Möglichkeiten.", ph: "[MÖHK-likh-keyet]" },
  ]},

  // ===== DAYS 16-30 : B1-preview + thematic depth =====
  16: { theme: "Professional life", words: [
    { de: "die Digitalisierung (Sg.)", en: "digitisation", ex: "Die Digitalisierung verändert die Arbeit.", ph: "[di-gi-ta-li-ZEE-roong]" },
    { de: "die Maschine, -n", en: "machine", ex: "Die Maschine läuft den ganzen Tag.", ph: "[ma-SHEE-nuh]" },
    { de: "der Roboter, -", en: "robot", ex: "Roboter helfen in der Fabrik.", ph: "[RO-bo-ter]" },
    { de: "erreichbar", en: "reachable", ex: "Ich bin immer erreichbar.", ph: "[er-REYKH-bar]" },
    { de: "die Videokonferenz, -en", en: "video conference", ex: "Wir haben eine Videokonferenz um zehn.", ph: "[VI-de-o-kon-fe-rents]" },
    { de: "virtuell", en: "virtual", ex: "Das Treffen ist virtuell.", ph: "[vir-too-EL]" },
    { de: "die Zusammenarbeit (Sg.)", en: "cooperation", ex: "Die Zusammenarbeit ist gut.", ph: "[tsoo-ZAM-men-ar-beyt]" },
    { de: "zunehmen", en: "to increase", ex: "Die Arbeit nimmt zu.", ph: "[TSOO-nay-men]" },
    { de: "das Wissen (Sg.)", en: "knowledge", ex: "Wissen ist wichtig.", ph: "[VIS-sen]" },
    { de: "die Kompetenz, -en", en: "expertise", ex: "Sie hat viel Kompetenz.", ph: "[kom-pe-TENTS]" },
  ]},
  17: { theme: "Daily life", words: [
    { de: "das Haustier, -e", en: "pet", ex: "Hast du ein Haustier?", ph: "[HOWS-teer]" },
    { de: "der Hund, -e", en: "dog", ex: "Der Hund ist sehr süß.", ph: "[HOONT]" },
    { de: "die Katze, -n", en: "cat", ex: "Die Katze schläft den ganzen Tag.", ph: "[KAT-suh]" },
    { de: "der Vogel, ¨-", en: "bird", ex: "Der Vogel singt am Morgen.", ph: "[FOH-gel]" },
    { de: "der Tierarzt, ¨-e", en: "vet (m)", ex: "Wir gehen zum Tierarzt.", ph: "[TEER-artst]" },
    { de: "füttern", en: "to feed", ex: "Ich füttere den Hund.", ph: "[FÜT-tern]" },
    { de: "das Futter (Sg.)", en: "feed / food", ex: "Das Futter ist leer.", ph: "[FOOT-ter]" },
    { de: "der Garten, ¨-", en: "garden", ex: "Der Hund spielt im Garten.", ph: "[GAR-ten]" },
    { de: "bellen", en: "to bark", ex: "Der Hund bellt laut.", ph: "[BEL-len]" },
    { de: "der Besitzer, -", en: "owner (m)", ex: "Der Besitzer ist nett.", ph: "[buh-ZIT-ser]" },
  ]},
  18: { theme: "Mix", words: [
    { de: "der Sport (Sg.)", en: "sport", ex: "Ich treibe gern Sport.", ph: "[SHPORT]" },
    { de: "die Mannschaft, -en", en: "team", ex: "Die Mannschaft hat gewonnen.", ph: "[MAN-shaft]" },
    { de: "der Wettbewerb, -e", en: "competition", ex: "Der Wettbewerb ist morgen.", ph: "[VET-buh-verp]" },
    { de: "gewinnen", en: "to win", ex: "Wir wollen gewinnen.", ph: "[guh-VIN-nen]" },
    { de: "verlieren", en: "to lose", ex: "Der Verein hat verloren.", ph: "[fer-LEE-ren]" },
    { de: "der Erfolg, -e", en: "success", ex: "Der Erfolg ist verdient.", ph: "[er-FOLK]" },
    { de: "trainieren", en: "to train", ex: "Ich trainiere dreimal die Woche.", ph: "[trey-NEE-ren]" },
    { de: "wandern", en: "to hike", ex: "Am Wochenende wandern wir.", ph: "[VAN-dern]" },
    { de: "klettern", en: "to climb", ex: "Er klettert gern in den Bergen.", ph: "[KLET-tern]" },
    { de: "sich entspannen", en: "to relax", ex: "Ich entspanne mich beim Lesen.", ph: "[ent-SHPAN-nen]" },
  ]},
  19: { theme: "Mix", words: [
    { de: "die Erinnerung, -en", en: "memory", ex: "Das ist eine schöne Erinnerung.", ph: "[er-IN-ne-roong]" },
    { de: "sich erinnern", en: "to remember", ex: "Ich erinnere mich gut daran.", ph: "[er-IN-nern]" },
    { de: "vergessen", en: "to forget", ex: "Ich habe den Termin vergessen.", ph: "[fer-GES-sen]" },
    { de: "damals", en: "back then", ex: "Damals war alles anders.", ph: "[DA-mahls]" },
    { de: "früher", en: "formerly / earlier", ex: "Früher habe ich in Berlin gewohnt.", ph: "[FRÜ-her]" },
    { de: "die Kindheit (Sg.)", en: "childhood", ex: "Meine Kindheit war glücklich.", ph: "[KINT-heyet]" },
    { de: "erzählen", en: "to tell", ex: "Erzähl mir von deiner Reise.", ph: "[er-TSÄH-len]" },
    { de: "passieren", en: "to happen", ex: "Was ist passiert?", ph: "[pas-SEE-ren]" },
    { de: "plötzlich", en: "suddenly", ex: "Plötzlich klingelte das Telefon.", ph: "[PLÖTS-likh]" },
    { de: "neulich", en: "recently", ex: "Neulich habe ich ihn getroffen.", ph: "[NOY-likh]" },
  ]},
  20: { theme: "Professional life", words: [
    { de: "das Praktikum, Praktika", en: "internship", ex: "Ich mache ein Praktikum.", ph: "[PRAK-ti-koom]" },
    { de: "der Kunde, -n", en: "customer (m)", ex: "Der Kunde wartet draußen.", ph: "[KOON-duh]" },
    { de: "der Kundenbesuch, -e", en: "customer visit", ex: "Heute habe ich einen Kundenbesuch.", ph: "[KOON-den-buh-zookh]" },
    { de: "der Bericht, -e", en: "report", ex: "Ich schreibe einen Bericht.", ph: "[buh-RIKHT]" },
    { de: "korrigieren", en: "to correct", ex: "Bitte korrigieren Sie den Text.", ph: "[ko-ri-GEE-ren]" },
    { de: "der Fehler, -", en: "mistake", ex: "Das war mein Fehler.", ph: "[FAY-ler]" },
    { de: "erklären", en: "to explain", ex: "Kannst du das erklären?", ph: "[er-KLÄ-ren]" },
    { de: "die Pause, -n", en: "break", ex: "Wir machen jetzt eine Pause.", ph: "[POW-zuh]" },
    { de: "der Urlaub, -e", en: "holiday / leave", ex: "Im Juli habe ich Urlaub.", ph: "[OOR-lowp]" },
    { de: "die Mitarbeiterin, -nen", en: "colleague (f)", ex: "Die Mitarbeiterin hilft mir.", ph: "[MIT-ar-bey-te-rin]" },
  ]},
  21: { theme: "Daily life", words: [
    { de: "das Möbel, -", en: "furniture (piece)", ex: "Wir kaufen neue Möbel.", ph: "[MÖ-bel]" },
    { de: "das Sofa, -s", en: "sofa", ex: "Das Sofa ist bequem.", ph: "[ZOH-fa]" },
    { de: "der Schreibtisch, -e", en: "desk", ex: "Mein Schreibtisch ist voll.", ph: "[SHREYEP-tish]" },
    { de: "das Regal, -e", en: "shelf", ex: "Die Bücher sind im Regal.", ph: "[ray-GAHL]" },
    { de: "die Lampe, -n", en: "lamp", ex: "Die Lampe ist kaputt.", ph: "[LAM-puh]" },
    { de: "gemütlich", en: "cosy / comfortable", ex: "Das Zimmer ist gemütlich.", ph: "[guh-MÜT-likh]" },
    { de: "hässlich", en: "ugly", ex: "Die Farbe ist hässlich.", ph: "[HÄSS-likh]" },
    { de: "bequem", en: "comfortable", ex: "Der Stuhl ist bequem.", ph: "[buh-KVAYM]" },
    { de: "das Geschirr (Sg.)", en: "dishes", ex: "Das Geschirr ist schmutzig.", ph: "[guh-SHIR]" },
    { de: "aufräumen", en: "to tidy up", ex: "Ich räume mein Zimmer auf.", ph: "[OWF-roy-men]" },
  ]},
  22: { theme: "Mix", words: [
    { de: "die Umwelt (Sg.)", en: "environment", ex: "Wir müssen die Umwelt schützen.", ph: "[OOM-velt]" },
    { de: "umweltfreundlich", en: "eco-friendly", ex: "Das Auto ist umweltfreundlich.", ph: "[OOM-velt-froynt-likh]" },
    { de: "reduzieren", en: "to reduce", ex: "Wir reduzieren den Müll.", ph: "[ray-doo-TSEE-ren]" },
    { de: "der Müll (Sg.)", en: "rubbish", ex: "Der Müll ist voll.", ph: "[MÜL]" },
    { de: "die Natur (Sg.)", en: "nature", ex: "Ich liebe die Natur.", ph: "[na-TOOR]" },
    { de: "die Landschaft, -en", en: "landscape", ex: "Die Landschaft ist schön.", ph: "[LANT-shaft]" },
    { de: "die Luft (Sg.)", en: "air", ex: "Die Luft ist hier sauber.", ph: "[LOOFT]" },
    { de: "sauber", en: "clean", ex: "Das Wasser ist sauber.", ph: "[ZOW-ber]" },
    { de: "schmutzig", en: "dirty", ex: "Die Straße ist schmutzig.", ph: "[SHMOOT-sikh]" },
    { de: "das Prozent, -e", en: "percent", ex: "Achtzig Prozent sind dafür.", ph: "[pro-TSENT]" },
  ]},
  23: { theme: "Mix", words: [
    { de: "die Reise, -n", en: "trip", ex: "Die Reise war wunderbar.", ph: "[REY-zuh]" },
    { de: "verreisen", en: "to go on a journey", ex: "Im Sommer verreisen wir.", ph: "[fer-REY-zen]" },
    { de: "übernachten", en: "to stay overnight", ex: "Wir übernachten im Hotel.", ph: "[ü-ber-NAKH-ten]" },
    { de: "die Unterkunft, ¨-e", en: "accommodation", ex: "Die Unterkunft ist günstig.", ph: "[OON-ter-koonft]" },
    { de: "die Sehenswürdigkeit, -en", en: "tourist attraction", ex: "Die Stadt hat viele Sehenswürdigkeiten.", ph: "[ZAY-ens-vür-dikh-keyet]" },
    { de: "reservieren", en: "to book", ex: "Ich reserviere ein Zimmer.", ph: "[ray-zer-VEE-ren]" },
    { de: "buchen", en: "to book", ex: "Wir buchen den Flug online.", ph: "[BOO-khen]" },
    { de: "das Gepäck (Sg.)", en: "luggage", ex: "Mein Gepäck ist schwer.", ph: "[guh-PÄK]" },
    { de: "packen", en: "to pack", ex: "Ich packe den Koffer.", ph: "[PAK-ken]" },
    { de: "der Ausflug, ¨-e", en: "excursion", ex: "Wir machen einen Ausflug.", ph: "[OWS-flook]" },
  ]},
  24: { theme: "Professional life", words: [
    { de: "die Tätigkeit, -en", en: "activity / job task", ex: "Meine Tätigkeit ist interessant.", ph: "[TÄ-tikh-keyet]" },
    { de: "beraten", en: "to advise", ex: "Sie berät die Kunden.", ph: "[buh-RAH-ten]" },
    { de: "der Auftrag, ¨-e", en: "order / assignment", ex: "Wir haben einen großen Auftrag.", ph: "[OWF-trahk]" },
    { de: "anstellen", en: "to hire", ex: "Die Firma stellt mich an.", ph: "[AN-shtel-len]" },
    { de: "befristet", en: "temporary", ex: "Der Vertrag ist befristet.", ph: "[buh-FRIS-tet]" },
    { de: "der Betrieb, -e", en: "firm / business", ex: "Der Betrieb ist klein.", ph: "[buh-TREEP]" },
    { de: "die Konferenz, -en", en: "conference", ex: "Die Konferenz ist in Wien.", ph: "[kon-fe-RENTS]" },
    { de: "der Termin, -e", en: "deadline / appt.", ex: "Der Termin ist am Freitag.", ph: "[ter-MEEN]" },
    { de: "übersetzen", en: "to translate", ex: "Sie übersetzt den Brief.", ph: "[ü-ber-ZET-sen]" },
    { de: "die Umfrage, -n", en: "survey", ex: "Wir machen eine Umfrage.", ph: "[OOM-frah-guh]" },
  ]},
  25: { theme: "Daily life", words: [
    { de: "das Handy, -s", en: "mobile phone", ex: "Mein Handy ist kaputt.", ph: "[HEN-di]" },
    { de: "der Laptop, -s", en: "laptop", ex: "Der Laptop ist neu.", ph: "[LEP-top]" },
    { de: "herunterladen", en: "to download", ex: "Ich lade die App herunter.", ph: "[he-ROON-ter-lah-den]" },
    { de: "speichern", en: "to save", ex: "Bitte speichern Sie die Datei.", ph: "[SHPEY-khern]" },
    { de: "löschen", en: "to delete", ex: "Ich lösche die alten Fotos.", ph: "[LÖ-shen]" },
    { de: "die Webseite, -n", en: "website", ex: "Die Webseite ist gut.", ph: "[VEP-zey-tuh]" },
    { de: "anklicken", en: "to click", ex: "Klicken Sie hier an.", ph: "[AN-klik-ken]" },
    { de: "das Passwort, ¨-er", en: "password", ex: "Ich habe das Passwort vergessen.", ph: "[PAS-vort]" },
    { de: "der Bildschirm, -e", en: "screen", ex: "Der Bildschirm ist groß.", ph: "[BILT-shirm]" },
    { de: "die Tastatur, -en", en: "keyboard", ex: "Die Tastatur ist neben der Maus.", ph: "[tas-ta-TOOR]" },
  ]},
  26: { theme: "Mix", words: [
    { de: "die Gesellschaft, -en", en: "society", ex: "Die Gesellschaft verändert sich.", ph: "[guh-ZEL-shaft]" },
    { de: "die Politik (Sg.)", en: "politics", ex: "Über Politik rede ich nicht gern.", ph: "[po-li-TEEK]" },
    { de: "die Religion, -en", en: "religion", ex: "Religion ist ein privates Thema.", ph: "[re-li-GYOHN]" },
    { de: "die Kultur (Sg.)", en: "culture", ex: "Die Stadt hat viel Kultur.", ph: "[kool-TOOR]" },
    { de: "das Gesetz, -e", en: "law", ex: "Das ist gegen das Gesetz.", ph: "[guh-ZETS]" },
    { de: "die Regel, -n", en: "rule", ex: "Das ist eine wichtige Regel.", ph: "[RAY-gel]" },
    { de: "erlaubt", en: "allowed", ex: "Rauchen ist hier nicht erlaubt.", ph: "[er-LOWPT]" },
    { de: "verboten", en: "forbidden", ex: "Parken ist verboten.", ph: "[fer-BOH-ten]" },
    { de: "die Erlaubnis, -se", en: "permission", ex: "Ich brauche eine Erlaubnis.", ph: "[er-LOWP-nis]" },
    { de: "die Konsequenz, -en", en: "consequence", ex: "Das hat Konsequenzen.", ph: "[kon-ze-KVENTS]" },
  ]},
  27: { theme: "Daily life", words: [
    { de: "kochen", en: "to cook", ex: "Ich koche heute Abend.", ph: "[KO-khen]" },
    { de: "das Rezept, -e", en: "recipe", ex: "Das Rezept ist einfach.", ph: "[ray-TSEPT]" },
    { de: "schneiden", en: "to cut", ex: "Er schneidet das Gemüse.", ph: "[SHNEY-den]" },
    { de: "die Zutat, -en", en: "ingredient", ex: "Wir brauchen noch eine Zutat.", ph: "[TSOO-taht]" },
    { de: "schmecken", en: "to taste", ex: "Das Essen schmeckt gut.", ph: "[SHME-ken]" },
    { de: "lecker", en: "tasty", ex: "Der Kuchen ist lecker.", ph: "[LE-ker]" },
    { de: "zubereiten", en: "to prepare", ex: "Ich bereite das Essen zu.", ph: "[TSOO-buh-rey-ten]" },
    { de: "probieren", en: "to try / taste", ex: "Probier mal die Suppe!", ph: "[pro-BEE-ren]" },
    { de: "die Mahlzeit, -en", en: "meal", ex: "Guten Appetit, Mahlzeit!", ph: "[MAHL-tseyet]" },
    { de: "satt", en: "full (satiated)", ex: "Ich bin schon satt.", ph: "[ZAT]" },
  ]},
  28: { theme: "Mix", words: [
    { de: "die Bildung (Sg.)", en: "education", ex: "Bildung ist wichtig.", ph: "[BIL-doong]" },
    { de: "die Prüfung, -en", en: "exam", ex: "Die Prüfung ist nächste Woche.", ph: "[PRÜ-foong]" },
    { de: "bestehen", en: "to pass", ex: "Ich will die Prüfung bestehen.", ph: "[buh-SHTAY-en]" },
    { de: "das Zeugnis, -se", en: "report card", ex: "Mein Zeugnis ist gut.", ph: "[TSOYK-nis]" },
    { de: "der Stoff, -e", en: "material (subject)", ex: "Der Stoff ist schwierig.", ph: "[SHTOF]" },
    { de: "wiederholen", en: "to repeat / revise", ex: "Ich wiederhole die Grammatik.", ph: "[vee-der-HOH-len]" },
    { de: "üben", en: "to practise", ex: "Ich übe jeden Tag.", ph: "[Ü-ben]" },
    { de: "der Zeitplan, ¨-e", en: "schedule", ex: "Mein Zeitplan ist voll.", ph: "[TSEYET-plahn]" },
    { de: "konzentrieren", en: "to concentrate", ex: "Ich kann mich gut konzentrieren.", ph: "[kon-tsen-TREE-ren]" },
    { de: "schriftlich", en: "written", ex: "Die Prüfung ist schriftlich.", ph: "[SHRIFT-likh]" },
  ]},
  29: { theme: "Mix", words: [
    { de: "die Unterhaltung, -en", en: "entertainment", ex: "Das war eine gute Unterhaltung.", ph: "[oon-ter-HAL-toong]" },
    { de: "der Roman, -e", en: "novel", ex: "Ich lese einen spannenden Roman.", ph: "[ro-MAHN]" },
    { de: "die Sendung, -en", en: "(TV) programme", ex: "Die Sendung beginnt um acht.", ph: "[ZEN-doong]" },
    { de: "die Handlung, -en", en: "plot", ex: "Die Handlung ist kompliziert.", ph: "[HAND-loong]" },
    { de: "spannend", en: "exciting", ex: "Der Film ist sehr spannend.", ph: "[SHPAN-nent]" },
    { de: "langweilig", en: "boring", ex: "Die Sendung ist langweilig.", ph: "[LANG-vey-likh]" },
    { de: "lachen", en: "to laugh", ex: "Wir haben viel gelacht.", ph: "[LA-khen]" },
    { de: "weinen", en: "to cry", ex: "Am Ende musste ich weinen.", ph: "[VEY-nen]" },
    { de: "empfehlen", en: "to recommend", ex: "Ich empfehle dir diesen Film.", ph: "[emp-FAY-len]" },
    { de: "der Eindruck, ¨-e", en: "impression", ex: "Der Film macht großen Eindruck.", ph: "[EYEN-drook]" },
  ]},
  30: { theme: "Mix", words: [
    { de: "selbstständig", en: "independent(ly)", ex: "Ich lerne jetzt selbstständig weiter.", ph: "[ZELPST-shten-dikh]" },
    { de: "der Fortschritt, -e", en: "progress", ex: "Ich mache große Fortschritte.", ph: "[FORT-shrit]" },
    { de: "verbessern", en: "to improve", ex: "Ich will mein Deutsch verbessern.", ph: "[fer-BES-sern]" },
    { de: "das Niveau, -s", en: "level", ex: "Ich erreiche bald das Niveau B1.", ph: "[ni-VOH]" },
    { de: "fließend", en: "fluent(ly)", ex: "Sie spricht fließend Deutsch.", ph: "[FLEE-sent]" },
    { de: "die Herausforderung, -en", en: "challenge", ex: "B1 ist eine Herausforderung.", ph: "[he-ROWS-for-de-roong]" },
    { de: "weitermachen", en: "to continue", ex: "Ich mache mit B1 weiter.", ph: "[VEY-ter-ma-khen]" },
    { de: "stolz", en: "proud", ex: "Ich bin stolz auf meinen Fortschritt.", ph: "[SHTOLTS]" },
    { de: "schaffen", en: "to manage / achieve", ex: "Ich habe es geschafft!", ph: "[SHAF-fen]" },
    { de: "bereit", en: "ready", ex: "Ich bin bereit für B1.", ph: "[buh-REYET]" },
  ]},
};

const GRAMMAR = {
  1: {
    title: "Articles & Gender",
    rule: [
      "der (m), die (f), das (n) — gender is grammatical, not logical.",
      "-ung, -heit, -keit, -schaft, -ion, -tät, -e → die.",
      "-er (agent), -ling, -ismus, -or → der.",
      "-chen, -lein, -ment, -um → das. Diminutives are ALWAYS das.",
      "Learn every noun WITH its article + plural — never bare.",
    ],
    edge: "das Mädchen / das Fräulein are das (not die) because -chen/-lein force neuter, overriding 'female' meaning.",
    drills: [
      { q: "___ Wohnung (flat)", a: "die", why: "-ung → always die." },
      { q: "___ Mädchen (girl)", a: "das", why: "-chen diminutive → das, despite meaning 'girl'." },
      { q: "___ Freiheit (freedom)", a: "die", why: "-heit → die." },
      { q: "___ Lehrer (teacher, m)", a: "der", why: "-er agent noun → der." },
      { q: "___ Information", a: "die", why: "-ion → die." },
      { q: "___ Dokument (document)", a: "das", why: "-ment → das." },
      { q: "___ Möglichkeit (possibility)", a: "die", why: "-keit → die." },
      { q: "___ Zentrum (centre)", a: "das", why: "-um → das." },
      { q: "___ Freundschaft (friendship)", a: "die", why: "-schaft → die." },
      { q: "___ Universität (university)", a: "die", why: "-tät → die." },
      { q: "___ Frühling (spring)", a: "der", why: "-ling → der." },
      { q: "___ Tablette (pill)", a: "die", why: "-e ending → typically die." },
      { q: "___ Restaurant", a: "das", why: "Borrowed -ant/-ent neuter here → das Restaurant." },
      { q: "___ Tourismus", a: "der", why: "-ismus → der." },
      { q: "___ Häuschen (little house)", a: "das", why: "-chen → das (base das Haus also neuter)." },
    ],
    prompts: ["Write a sentence with a -ung noun and its correct article.", "Write a sentence using a diminutive (-chen or -lein) noun.", "Write a sentence with a profession noun ending in -er."],
  },
  2: {
    title: "Nominative & Accusative",
    rule: [
      "Nominative = subject (who/what does it). Accusative = direct object (whom/what).",
      "Only MASCULINE changes: der→den, ein→einen, kein→keinen, mein→meinen.",
      "die / das / die(pl) look identical in Nom and Akk.",
      "Akk-only prepositions: durch, für, gegen, ohne, um (+ entlang, bis).",
      "After 'es gibt' → always accusative.",
    ],
    edge: "Feminine & neuter trick learners into thinking 'nothing changed' — correct, but masculine MUST become -en. 'Ich sehe der Mann' is wrong; 'den Mann'.",
    drills: [
      { q: "Ich sehe ___ Mann. (der)", a: "den", why: "Masc. direct object → Akk: der→den." },
      { q: "Ich habe ___ Frau gesehen. (die)", a: "die", why: "Fem. unchanged in Akk." },
      { q: "Er kauft ___ Auto. (ein, n)", a: "ein", why: "Neuter unchanged: ein Auto." },
      { q: "Wir suchen ___ Wohnung. (eine)", a: "eine", why: "Fem. unchanged in Akk." },
      { q: "Es gibt ___ Supermarkt. (ein, m)", a: "einen", why: "'es gibt' + masc. → Akk einen." },
      { q: "Ich kaufe ___ Kühlschrank. (der)", a: "den", why: "Masc. object → den." },
      { q: "Sie liebt ___ Hund. (ihr, m)", a: "ihren", why: "Possessive masc. Akk → ihren." },
      { q: "Ich trinke ___ Kaffee. (kein, m)", a: "keinen", why: "kein masc. Akk → keinen." },
      { q: "___ Mann arbeitet hier. (der)", a: "der", why: "Subject → Nominative der." },
      { q: "Ich gehe durch ___ Park. (der)", a: "den", why: "durch + Akk → den." },
      { q: "Das ist für ___ Kind. (das)", a: "das", why: "für + Akk; neuter unchanged → das." },
      { q: "Ohne ___ Ausweis geht es nicht. (der)", a: "den", why: "ohne + Akk masc → den." },
      { q: "___ Kind spielt. (das)", a: "das", why: "Subject neuter → Nom das." },
      { q: "Ich brauche ___ Stift. (ein, m)", a: "einen", why: "Masc. object → einen." },
      { q: "Gegen ___ Wind laufen. (der)", a: "den", why: "gegen + Akk → den." },
    ],
    prompts: ["Write a sentence with a masculine accusative object (der→den).", "Write a sentence using 'es gibt' + a masculine noun.", "Write a sentence with an accusative preposition (für/ohne/durch/gegen/um)."],
  },
  3: {
    title: "Dative Case",
    rule: [
      "Dative = indirect object (to/for whom). Answers 'wem?'.",
      "der→dem, die→der, das→dem, die(pl)→den +n on noun.",
      "ein→einem (m/n), einer (f); mein→meinem/meiner.",
      "Dative prepositions: aus, bei, mit, nach, seit, von, zu, gegenüber.",
      "Dative verbs: helfen, danken, gefallen, gehören, antworten, passen.",
    ],
    edge: "Plural dative adds -n to the noun itself: die Kinder → den Kindern, mit den Freunden.",
    drills: [
      { q: "Ich helfe ___ Mann. (der)", a: "dem", why: "helfen + Dat; masc → dem." },
      { q: "Ich gebe ___ Frau das Buch. (die)", a: "der", why: "Dative fem → der." },
      { q: "Wir fahren mit ___ Bus. (der)", a: "dem", why: "mit + Dat masc → dem." },
      { q: "Sie wohnt bei ___ Eltern. (die, pl)", a: "den", why: "Dat plural → den + Eltern(n already)." },
      { q: "Nach ___ Arbeit gehe ich heim. (die)", a: "der", why: "nach + Dat fem → der." },
      { q: "Das Auto gehört ___ Kind. (das)", a: "dem", why: "gehören + Dat neuter → dem." },
      { q: "Ich komme aus ___ Schweiz. (die)", a: "der", why: "aus + Dat fem → der." },
      { q: "Seit ___ Monat lerne ich. (ein, m)", a: "einem", why: "seit + Dat masc → einem." },
      { q: "Das gefällt ___ Kollegen. (die, pl)", a: "den", why: "gefallen + Dat pl → den." },
      { q: "Ich danke ___ Lehrerin. (die)", a: "der", why: "danken + Dat fem → der." },
      { q: "Er spielt mit ___ Kindern. (die, pl)", a: "den", why: "Dat pl → den Kindern (+n on noun)." },
      { q: "Zu ___ Arzt gehe ich morgen. (der)", a: "dem", why: "zu + Dat masc → dem (zum)." },
      { q: "Die Jacke passt ___ Mann. (der)", a: "dem", why: "passen + Dat masc → dem." },
      { q: "Gegenüber ___ Bahnhof. (der)", a: "dem", why: "gegenüber + Dat masc → dem." },
      { q: "Von ___ Firma bekomme ich Geld. (die)", a: "der", why: "von + Dat fem → der." },
    ],
    prompts: ["Write a sentence with a dative verb (helfen, danken, gefallen, gehören).", "Write a sentence with a dative preposition + masculine noun.", "Write a sentence with a plural dative (remember the -n on the noun)."],
  },
  4: {
    title: "Two-way Prepositions (Wechselpräpositionen)",
    rule: [
      "The nine: an, auf, hinter, in, neben, über, unter, vor, zwischen.",
      "Wohin? (movement to a target) → ACCUSATIVE.",
      "Wo? (location, no target change) → DATIVE.",
      "Test: motion verb crossing a boundary = Akk; static/within = Dat.",
      "stellen/legen/setzen/hängen (+Akk) vs stehen/liegen/sitzen/hängen (+Dat).",
    ],
    edge: "'hängen' is both: 'Ich hänge das Bild an die Wand' (Akk, action) vs 'Das Bild hängt an der Wand' (Dat, state).",
    drills: [
      { q: "Ich gehe in ___ Küche. (die) — Wohin", a: "die", why: "Movement to → Akk; fem die." },
      { q: "Ich bin in ___ Küche. (die) — Wo", a: "der", why: "Location → Dat fem → der." },
      { q: "Das Buch liegt auf ___ Tisch. (der)", a: "dem", why: "Wo (liegt) → Dat masc → dem." },
      { q: "Ich lege das Buch auf ___ Tisch. (der)", a: "den", why: "Wohin (lege) → Akk masc → den." },
      { q: "Das Bild hängt an ___ Wand. (die)", a: "der", why: "Wo (hängt, state) → Dat fem → der." },
      { q: "Ich hänge es an ___ Wand. (die)", a: "die", why: "Wohin (hänge, action) → Akk fem → die." },
      { q: "Die Katze sitzt unter ___ Stuhl. (der)", a: "dem", why: "Wo → Dat masc → dem." },
      { q: "Er stellt die Lampe neben ___ Sofa. (das)", a: "das", why: "Wohin (stellt) → Akk neuter → das." },
      { q: "Wir warten vor ___ Kino. (das)", a: "dem", why: "Wo → Dat neuter → dem." },
      { q: "Sie geht zwischen ___ Häuser. (die, pl)", a: "die", why: "Wohin → Akk pl → die." },
      { q: "Das Auto steht zwischen ___ Bäumen. (die, pl)", a: "den", why: "Wo → Dat pl → den." },
      { q: "Häng die Jacke über ___ Stuhl. (der)", a: "den", why: "Wohin (häng) → Akk masc → den." },
      { q: "Die Lampe hängt über ___ Tisch. (der)", a: "dem", why: "Wo → Dat masc → dem." },
      { q: "Ich setze mich auf ___ Sofa. (das)", a: "das", why: "Wohin (setze) → Akk neuter → das." },
      { q: "Hinter ___ Haus ist ein Garten. (das)", a: "dem", why: "Wo → Dat neuter → dem." },
    ],
    prompts: ["Write a 'Wohin' sentence (movement) with a two-way preposition + Akkusativ.", "Write a 'Wo' sentence (location) with the same preposition + Dativ.", "Write one sentence with 'hängen' showing the action/state contrast."],
  },
  5: {
    title: "Verb Conjugation",
    rule: [
      "Regular present: ich -e, du -st, er/sie/es -t, wir -en, ihr -t, sie/Sie -en.",
      "Stem ending in -t/-d adds -e- (du arbeitest, er findet).",
      "Stem-change verbs change in du/er forms only: e→i (geben→gibt), e→ie (lesen→liest), a→ä (fahren→fährt).",
      "haben: hat | sein: ist | werden: wird — irregular, memorise.",
      "ich form drops nothing odd; the du/er forms are where errors hide.",
    ],
    edge: "Stem-change verbs only change in du and er/sie/es — NOT in wir/ihr/sie. 'wir fahren' (not 'wir fähren'), 'er fährt'.",
    drills: [
      { q: "du ___ (fahren)", a: "fährst", why: "a→ä in du form." },
      { q: "er ___ (geben)", a: "gibt", why: "e→i in er form." },
      { q: "sie ___ (lesen, she)", a: "liest", why: "e→ie in er/sie form." },
      { q: "ihr ___ (arbeiten)", a: "arbeitet", why: "Stem -t adds -e-: arbeit-e-t." },
      { q: "du ___ (sprechen)", a: "sprichst", why: "e→i in du form." },
      { q: "wir ___ (fahren)", a: "fahren", why: "No change in wir form." },
      { q: "er ___ (schlafen)", a: "schläft", why: "a→ä in er form." },
      { q: "du ___ (finden)", a: "findest", why: "Stem -d adds -e-: find-e-st." },
      { q: "es ___ (werden)", a: "wird", why: "Irregular: werden→wird." },
      { q: "du ___ (haben)", a: "hast", why: "Irregular: haben→hast." },
      { q: "ihr ___ (sein)", a: "seid", why: "Irregular: sein→seid (ihr)." },
      { q: "sie ___ (nehmen, she)", a: "nimmt", why: "e→i + consonant change: nehmen→nimmt." },
      { q: "du ___ (essen)", a: "isst", why: "e→i: essen→isst." },
      { q: "er ___ (laufen)", a: "läuft", why: "au→äu in er form." },
      { q: "wir ___ (sein)", a: "sind", why: "Irregular: sein→sind." },
    ],
    prompts: ["Write a sentence with a stem-changing verb in the 'er/sie' form.", "Write a sentence with 'du' + a verb whose stem ends in -t or -d.", "Write a sentence contrasting 'wir fahren' and 'er fährt' (or similar)."],
  },
  6: {
    title: "Modal Verbs",
    rule: [
      "Six: können, müssen, dürfen, sollen, wollen, mögen (+ möchte).",
      "Modal is conjugated in position 2; main verb = infinitive at the END.",
      "ich/er forms have NO ending and share the same (changed) stem: ich kann, er kann; ich muss, er muss.",
      "möchte = polite 'would like': ich möchte, du möchtest, er möchte.",
      "Meaning: können=can, müssen=must, dürfen=may/allowed, sollen=should, wollen=want, mögen=like.",
    ],
    edge: "ich and er/sie/es modal forms are IDENTICAL and endingless: 'ich kann / er kann', never 'er kannt'. The stem vowel also often changes from the infinitive (können→kann).",
    drills: [
      { q: "Ich ___ Deutsch sprechen. (können)", a: "kann", why: "ich form, no ending: kann." },
      { q: "Du ___ pünktlich sein. (müssen)", a: "musst", why: "du müssen → musst." },
      { q: "Er ___ hier nicht rauchen. (dürfen)", a: "darf", why: "er dürfen → darf (no ending)." },
      { q: "Wir ___ heute lernen. (wollen)", a: "wollen", why: "wir form normal: wollen." },
      { q: "Ich ___ einen Kaffee. (möchte)", a: "möchte", why: "ich möchte (polite want)." },
      { q: "Word order: 'Ich / lernen / muss / Deutsch.'", a: "Ich muss Deutsch lernen.", why: "Modal pos.2, infinitive at end." },
      { q: "Sie ___ das machen. (sollen, she)", a: "soll", why: "er/sie sollen → soll." },
      { q: "Ihr ___ gut kochen. (können)", a: "könnt", why: "ihr können → könnt." },
      { q: "___ ich Ihnen helfen? (dürfen)", a: "Darf", why: "ich dürfen → darf." },
      { q: "Du ___ mehr schlafen. (sollen)", a: "sollst", why: "du sollen → sollst." },
      { q: "Word order: 'Wir / können / morgen / kommen.'", a: "Wir können morgen kommen.", why: "Infinitive 'kommen' at end." },
      { q: "Ich ___ keine Süßigkeiten. (mögen)", a: "mag", why: "ich mögen → mag." },
      { q: "Er ___ ins Kino gehen. (wollen)", a: "will", why: "er wollen → will." },
      { q: "Sie ___ nach Hause. (müssen, they)", a: "müssen", why: "sie(pl) form: müssen." },
      { q: "___ du schwimmen? (können)", a: "Kannst", why: "du können → kannst." },
    ],
    prompts: ["Write a sentence with a modal verb (infinitive correctly at the end).", "Write a question using 'dürfen' or 'können'.", "Write a sentence with 'möchte' ordering something politely."],
  },
  7: {
    title: "Separable & Inseparable Verbs",
    rule: [
      "Separable prefixes split off and go to the END in main clauses: aufstehen → Ich stehe um 7 auf.",
      "Common separable: an-, auf-, aus-, ein-, mit-, nach-, vor-, zu-, zurück-, weg-.",
      "Inseparable prefixes NEVER split: be-, ge-, er-, ver-, zer-, ent-, emp-, miss-.",
      "Perfekt: separable keeps -ge- inside (aufgestanden); inseparable has NO ge- (verstanden, bekommen).",
      "Separable prefixes are stressed; inseparable are unstressed.",
    ],
    edge: "Inseparable verbs form their participle WITHOUT ge-: bekommen→bekommen, verstehen→verstanden, erklären→erklärt. Separable insert -ge-: einkaufen→eingekauft.",
    drills: [
      { q: "Ich ___ um 7 Uhr ___. (aufstehen)", a: "stehe ... auf", why: "Separable: prefix to end." },
      { q: "Er ___ das Problem. (verstehen)", a: "versteht", why: "Inseparable: stays together." },
      { q: "Wir ___ heute ___. (einkaufen)", a: "kaufen ... ein", why: "Separable: ein to end." },
      { q: "Sie ___ den Brief. (bekommen)", a: "bekommt", why: "Inseparable: no split." },
      { q: "Perfekt: Ich habe ___. (einkaufen)", a: "eingekauft", why: "ge inside: ein-ge-kauft." },
      { q: "Perfekt: Ich habe ___. (verstehen)", a: "verstanden", why: "Inseparable: no ge-." },
      { q: "Du ___ den Fernseher ___. (anmachen)", a: "machst ... an", why: "Separable: an to end." },
      { q: "Perfekt: Er hat es ___. (erklären)", a: "erklärt", why: "Inseparable: no ge-." },
      { q: "Wann ___ der Zug ___? (abfahren)", a: "fährt ... ab", why: "Separable: ab to end." },
      { q: "Sie ___ uns zur Party. (einladen)", a: "lädt ... ein", why: "Separable: ein to end (+stem change)." },
      { q: "Perfekt: Wir haben ihn ___. (einladen)", a: "eingeladen", why: "ge inside: ein-ge-laden." },
      { q: "Ich ___ meinen Freund ___. (mitbringen)", a: "bringe ... mit", why: "Separable: mit to end." },
      { q: "Perfekt: Sie hat das ___. (vergessen)", a: "vergessen", why: "Inseparable: no ge-, no change." },
      { q: "Er ___ die Tür ___. (zumachen)", a: "macht ... zu", why: "Separable: zu to end." },
      { q: "Perfekt: Ich habe ___. (aufstehen)", a: "aufgestanden", why: "ge inside: auf-ge-standen (sein)." },
    ],
    prompts: ["Write a present-tense sentence with a separable verb (prefix at the end).", "Write a sentence with an inseparable verb (be-/ver-/er-).", "Write a Perfekt sentence with one separable AND know it differs from an inseparable participle."],
  },
  8: {
    title: "Sentence Structure (V2, TeKaMoLo)",
    rule: [
      "Main clause: conjugated verb is ALWAYS in position 2 (V2 rule).",
      "Front position can be subject, time, or object — but verb stays second, subject moves after it (inversion).",
      "Middle field order: TeKaMoLo = Temporal, Kausal, Modal, Lokal (time, reason, manner, place).",
      "Coordinating (und, aber, oder, denn, sondern) = position 0, no verb movement.",
      "Subordinating (weil, dass, wenn...) push the verb to the END.",
    ],
    edge: "When ANY element other than the subject starts the sentence, you must invert: 'Heute gehe ich' (not 'Heute ich gehe'). The verb refuses to leave position 2.",
    drills: [
      { q: "Order: 'Heute / ich / gehe / ins Kino.'", a: "Heute gehe ich ins Kino.", why: "V2: verb second, subject inverts." },
      { q: "Order: 'Ich / fahre / morgen / mit dem Bus / zur Arbeit.'", a: "Ich fahre morgen mit dem Bus zur Arbeit.", why: "TeKaMoLo: time, manner, place." },
      { q: "Fix: 'Morgen ich besuche meine Oma.'", a: "Morgen besuche ich meine Oma.", why: "Inversion needed after 'Morgen'." },
      { q: "Order: 'Wir / essen / wegen der Party / heute / nicht zu Hause.'", a: "Wir essen heute wegen der Party nicht zu Hause.", why: "Te before Ka before Lo." },
      { q: "Join with 'denn': 'Ich bleibe zu Hause. Es regnet.'", a: "Ich bleibe zu Hause, denn es regnet.", why: "denn = pos.0, normal order follows." },
      { q: "Join with 'weil': 'Ich lerne. Ich will B1 schaffen.'", a: "Ich lerne, weil ich B1 schaffen will.", why: "weil → verb to end." },
      { q: "Fix: 'Deshalb ich bleibe hier.'", a: "Deshalb bleibe ich hier.", why: "deshalb in pos.1 → inversion." },
      { q: "Order: 'Er / kommt / aber / heute / nicht.'", a: "Er kommt aber heute nicht. / Aber er kommt heute nicht.", why: "aber=pos.0 or middle; verb stays V2." },
      { q: "Fix: 'Am Montag wir haben frei.'", a: "Am Montag haben wir frei.", why: "Inversion after time phrase." },
      { q: "Order: 'Ich / gehe / schnell / nach Hause.'", a: "Ich gehe schnell nach Hause.", why: "Modal (schnell) before Lokal." },
      { q: "Join with 'und': 'Ich koche. Du deckst den Tisch.'", a: "Ich koche und du deckst den Tisch.", why: "und=pos.0, no verb movement." },
      { q: "Fix: 'Gestern ich war krank.'", a: "Gestern war ich krank.", why: "Inversion after 'Gestern'." },
      { q: "Order: 'Sie / arbeitet / fleißig / im Büro.'", a: "Sie arbeitet fleißig im Büro.", why: "Manner before place." },
      { q: "Join with 'sondern': 'Er kommt nicht heute. Er kommt morgen.'", a: "Er kommt nicht heute, sondern morgen.", why: "sondern after a negation, pos.0." },
      { q: "Fix: 'Nach der Arbeit ich gehe einkaufen.'", a: "Nach der Arbeit gehe ich einkaufen.", why: "Inversion after time phrase." },
    ],
    prompts: ["Write a sentence starting with a TIME phrase (force the inversion).", "Write a sentence with time + manner + place in correct TeKaMoLo order.", "Join two clauses with a coordinating conjunction (und/aber/denn/oder)."],
  },
  9: {
    title: "Perfekt Tense",
    rule: [
      "Perfekt = haben/sein (pos.2) + past participle (END).",
      "Most verbs use haben. Use SEIN for: movement (gehen, fahren, fliegen) + change of state (werden, aufstehen, einschlafen) + sein/bleiben.",
      "Regular participle: ge- + stem + -t (gemacht, gekauft).",
      "Strong/irregular: ge- + stem(often vowel-changed) + -en (gegangen, gesprochen, getrunken).",
      "No ge- for inseparable (verstanden) or -ieren verbs (studiert, telefoniert).",
    ],
    edge: "Movement and change-of-state verbs take SEIN, not haben: 'Ich bin gefahren' (not 'habe gefahren'), 'Sie ist eingeschlafen'. Mixing this up is the most common Perfekt error.",
    drills: [
      { q: "Ich ___ einen Kuchen ___. (machen)", a: "habe ... gemacht", why: "Regular + haben: ge-mach-t." },
      { q: "Wir ___ nach Berlin ___. (fahren)", a: "sind ... gefahren", why: "Movement → sein; strong: gefahren." },
      { q: "Sie ___ ein Buch ___. (lesen)", a: "hat ... gelesen", why: "haben + strong: gelesen." },
      { q: "Er ___ um 7 ___. (aufstehen)", a: "ist ... aufgestanden", why: "Change of state → sein; ge inside." },
      { q: "Ich ___ Medizin ___. (studieren)", a: "habe ... studiert", why: "-ieren verb: no ge-." },
      { q: "Du ___ den Text ___. (verstehen)", a: "hast ... verstanden", why: "Inseparable: no ge-." },
      { q: "Wir ___ Kaffee ___. (trinken)", a: "haben ... getrunken", why: "Strong: getrunken." },
      { q: "Sie ___ zu Hause ___. (bleiben)", a: "ist ... geblieben", why: "bleiben → sein." },
      { q: "Ich ___ einen Brief ___. (schreiben)", a: "habe ... geschrieben", why: "Strong: geschrieben." },
      { q: "Er ___ schnell ___. (einschlafen)", a: "ist ... eingeschlafen", why: "Change of state → sein; ge inside." },
      { q: "Wir ___ Fußball ___. (spielen)", a: "haben ... gespielt", why: "Regular + haben: gespielt." },
      { q: "Sie ___ nach Hause ___. (gehen)", a: "ist ... gegangen", why: "Movement → sein: gegangen." },
      { q: "Ich ___ das ___. (vergessen)", a: "habe ... vergessen", why: "Inseparable: no ge-, vergessen." },
      { q: "Du ___ mit mir ___. (telefonieren)", a: "hast ... telefoniert", why: "-ieren: no ge-." },
      { q: "Es ___ kalt ___. (werden)", a: "ist ... geworden", why: "Change of state → sein: geworden." },
    ],
    prompts: ["Write a Perfekt sentence with a haben-verb (regular participle).", "Write a Perfekt sentence with a SEIN-verb (movement or change of state).", "Write a Perfekt sentence with an -ieren verb or inseparable verb (no ge-)."],
  },
  10: {
    title: "Negation, Questions & Connectors",
    rule: [
      "kein negates nouns with ein/no article: 'Ich habe kein Auto.' nicht negates everything else.",
      "nicht position: before the negated element; at END if negating the whole verb idea.",
      "W-questions: Wer/Was/Wo/Wohin/Woher/Wann/Warum/Wie + verb pos.2.",
      "Yes/No questions: verb in FIRST position. 'Kommst du?'",
      "Key prepositions & cases: für/ohne/gegen/durch/um (Akk); mit/nach/bei/von/zu/aus/seit (Dat); an/auf/in... (two-way).",
    ],
    edge: "kein vs nicht: use 'kein' only when the noun would otherwise have ein/no article. 'Das ist nicht mein Auto' (defined → nicht), but 'Ich habe kein Auto' (indefinite → kein).",
    drills: [
      { q: "Negate: 'Ich habe ein Auto.'", a: "Ich habe kein Auto.", why: "ein-noun → kein." },
      { q: "Negate: 'Das ist mein Buch.'", a: "Das ist nicht mein Buch.", why: "Possessive defined → nicht." },
      { q: "Negate: 'Er kommt heute.'", a: "Er kommt heute nicht.", why: "nicht at end negates the verb idea." },
      { q: "Negate: 'Ich trinke Kaffee.'", a: "Ich trinke keinen Kaffee.", why: "Bare noun → kein (Akk masc: keinen)." },
      { q: "W-question for 'Ich wohne in Berlin.' (place)", a: "Wo wohnst du?", why: "Wo + verb pos.2." },
      { q: "W-question for 'Ich fahre nach Hamburg.' (direction)", a: "Wohin fährst du?", why: "Wohin asks direction." },
      { q: "Yes/No question: 'du / kommen / heute'", a: "Kommst du heute?", why: "Verb first in yes/no question." },
      { q: "Preposition case: 'mit' takes ___", a: "Dativ", why: "mit is a dative preposition." },
      { q: "Preposition case: 'für' takes ___", a: "Akkusativ", why: "für is accusative." },
      { q: "Negate: 'Ich habe Zeit.'", a: "Ich habe keine Zeit.", why: "Bare noun → keine (fem)." },
      { q: "W-question for 'Es ist drei Uhr.' (time)", a: "Wann / Wie viel Uhr ist es?", why: "Wann asks time." },
      { q: "Preposition case: 'ohne' takes ___", a: "Akkusativ", why: "ohne is accusative." },
      { q: "Negate: 'Sie ist müde.'", a: "Sie ist nicht müde.", why: "Adjective → nicht." },
      { q: "W-question for 'Ich komme aus Polen.' (origin)", a: "Woher kommst du?", why: "Woher asks origin." },
      { q: "Preposition case: 'seit' takes ___", a: "Dativ", why: "seit is dative." },
    ],
    prompts: ["Write a negated sentence using 'kein'.", "Write a negated sentence using 'nicht'.", "Write one W-question and one yes/no question."],
  },
  // ===== Days 11-15: sentence-structure intensive =====
  11: {
    title: "Main Clause Word Order (V2 & Inversion)",
    rule: [
      "The conjugated verb is locked in position 2 — nothing displaces it.",
      "Position 1 holds exactly ONE element (subject, time, object, or adverb).",
      "If position 1 isn't the subject, the subject jumps to right after the verb (inversion).",
      "Time-first is very common and natural: 'Am Montag arbeite ich.'",
      "Pronoun objects come early in the middle field, before noun objects.",
    ],
    edge: "Only ONE unit may sit in position 1. 'Heute Abend ich gehe' is wrong twice: 'Heute Abend' is one unit, then verb must come next → 'Heute Abend gehe ich.'",
    drills: [
      { q: "Fix: 'Morgen ich fahre nach Köln.'", a: "Morgen fahre ich nach Köln.", why: "Inversion after time." },
      { q: "Fix: 'Im Sommer wir reisen viel.'", a: "Im Sommer reisen wir viel.", why: "Inversion after time phrase." },
      { q: "Front the object: 'Ich mag diesen Film.' (start with Diesen Film)", a: "Diesen Film mag ich.", why: "Object pos.1, verb pos.2, subject after." },
      { q: "Fix: 'Deshalb ich lerne mehr.'", a: "Deshalb lerne ich mehr.", why: "Inversion after deshalb." },
      { q: "Order: 'gestern / war / ich / krank'", a: "Gestern war ich krank.", why: "V2 with time in front." },
      { q: "Fix: 'Hier man kann gut essen.'", a: "Hier kann man gut essen.", why: "Inversion after Hier." },
      { q: "Order: 'mit dem Zug / fahren / wir / morgen'", a: "Mit dem Zug fahren wir morgen.", why: "Front phrase → inversion." },
      { q: "Fix: 'Vielleicht er kommt später.'", a: "Vielleicht kommt er später.", why: "Inversion after Vielleicht." },
      { q: "Order: 'jeden Tag / ich / Deutsch / lerne'", a: "Jeden Tag lerne ich Deutsch.", why: "Time front, V2." },
      { q: "Fix: 'Dann wir gehen nach Hause.'", a: "Dann gehen wir nach Hause.", why: "Inversion after Dann." },
      { q: "Order: 'leider / haben / wir / keine Zeit'", a: "Leider haben wir keine Zeit.", why: "Adverb front → inversion." },
      { q: "Fix: 'Natürlich ich helfe dir.'", a: "Natürlich helfe ich dir.", why: "Inversion after Natürlich." },
      { q: "Pronoun first: rewrite 'Ich gebe dem Kind das Buch' with 'es' for Buch", a: "Ich gebe es dem Kind.", why: "Pronoun object before dative noun." },
      { q: "Fix: 'Am Wochenende ich schlafe lange.'", a: "Am Wochenende schlafe ich lange.", why: "Inversion after time." },
      { q: "Order: 'heute Abend / kochen / wir / Pasta'", a: "Heute Abend kochen wir Pasta.", why: "Time front, V2." },
    ],
    prompts: ["Write a sentence starting with a time phrase.", "Write a sentence starting with an adverb like 'Leider/Vielleicht/Natürlich'.", "Write a sentence that fronts the OBJECT for emphasis."],
  },
  12: {
    title: "Subordinate Clauses (verb-final)",
    rule: [
      "Subordinating conjunctions send the conjugated verb to the very END.",
      "The set: weil, dass, wenn, ob, obwohl, damit, als, während, bevor, nachdem, seit(dem), falls.",
      "Comma always separates main and subordinate clause.",
      "If the subordinate clause comes FIRST, the main clause then inverts: 'Weil es regnet, bleibe ich.'",
      "wenn = if/whenever (repeatable); als = when (single past event).",
    ],
    edge: "When the subordinate clause is fronted, the main clause's verb comes immediately after the comma (verb-comma-verb collision): 'Weil ich müde bin, gehe ich.' Two verbs meet around the comma.",
    drills: [
      { q: "Join (weil): 'Ich bleibe zu Hause. Ich bin krank.'", a: "Ich bleibe zu Hause, weil ich krank bin.", why: "weil → verb to end." },
      { q: "Join (dass): 'Ich glaube. Er kommt.'", a: "Ich glaube, dass er kommt.", why: "dass → verb to end." },
      { q: "Join (wenn): 'Ich freue mich. Du kommst.'", a: "Ich freue mich, wenn du kommst.", why: "wenn → verb to end." },
      { q: "Join (obwohl): 'Ich gehe raus. Es regnet.'", a: "Ich gehe raus, obwohl es regnet.", why: "obwohl → verb to end." },
      { q: "Front it: 'Weil ich müde bin, ___ ich. (schlafen)'", a: "schlafe", why: "Main clause inverts: verb right after comma." },
      { q: "Join (ob): 'Ich weiß nicht. Er kommt.'", a: "Ich weiß nicht, ob er kommt.", why: "ob = whether → verb to end." },
      { q: "Join (damit): 'Ich übe viel. Ich werde besser.'", a: "Ich übe viel, damit ich besser werde.", why: "damit → verb to end." },
      { q: "als or wenn: '___ ich ein Kind war, ...'", a: "Als", why: "Single past event → als." },
      { q: "als or wenn: '___ ich Zeit habe, lese ich.'", a: "Wenn", why: "Repeatable/present → wenn." },
      { q: "Join (während): 'Ich koche. Du deckst den Tisch.'", a: "Während ich koche, deckst du den Tisch.", why: "während → verb to end; main inverts." },
      { q: "Fix: 'Ich denke, dass er ist nett.'", a: "Ich denke, dass er nett ist.", why: "Verb 'ist' must go to end." },
      { q: "Join (bevor): 'Ich frühstücke. Ich gehe zur Arbeit.'", a: "Bevor ich zur Arbeit gehe, frühstücke ich.", why: "bevor → verb end; main inverts." },
      { q: "Fix: 'Weil er hat keine Zeit, kommt er nicht.'", a: "Weil er keine Zeit hat, kommt er nicht.", why: "'hat' to end of weil-clause." },
      { q: "Join (dass): 'Es ist gut. Du lernst Deutsch.'", a: "Es ist gut, dass du Deutsch lernst.", why: "dass → verb to end." },
      { q: "Join (wenn): 'Ruf mich an. Du brauchst Hilfe.'", a: "Ruf mich an, wenn du Hilfe brauchst.", why: "wenn → verb to end." },
    ],
    prompts: ["Write a sentence with 'weil' (verb at the end).", "Write a sentence with the subordinate clause FIRST (force main-clause inversion).", "Write a sentence with 'dass' or 'ob'."],
  },
  13: {
    title: "Relative Clauses",
    rule: [
      "Relative pronouns mirror the definite article: der, die, das, die(pl) — plus dative plural denen and genitive forms.",
      "GENDER/NUMBER come from the noun it refers back to; CASE comes from its role inside the relative clause.",
      "Relative clause is a subordinate clause → verb goes to the END.",
      "Dative: dem (m/n), der (f), denen (pl). Genitive: dessen (m/n), deren (f/pl).",
      "Always set off with commas.",
    ],
    edge: "The pronoun's gender comes from the antecedent, but its CASE comes from its job in the clause: 'der Mann, DEM ich helfe' — masculine (from Mann) but dative (because 'helfen' needs dative).",
    drills: [
      { q: "Der Mann, ___ dort steht, ist mein Chef. (subject)", a: "der", why: "Masc + subject (Nom) → der." },
      { q: "Die Frau, ___ ich kenne, ist nett. (object)", a: "die", why: "Fem + Akk object → die." },
      { q: "Das Kind, ___ ich helfe, ist klein. (helfen=Dat)", a: "dem", why: "Neuter + dative → dem." },
      { q: "Der Mann, ___ ich danke, ... (danken=Dat)", a: "dem", why: "Masc + dative → dem." },
      { q: "Die Leute, ___ ich helfe, ... (pl, Dat)", a: "denen", why: "Plural dative → denen." },
      { q: "Das Buch, ___ ich lese, ist gut. (Akk)", a: "das", why: "Neuter + Akk → das." },
      { q: "Die Frau, ___ Auto da steht, ... (her car = Gen)", a: "deren", why: "Fem genitive → deren." },
      { q: "Der Mann, ___ Frau hier arbeitet, ... (his wife = Gen)", a: "dessen", why: "Masc genitive → dessen." },
      { q: "Der Stuhl, auf ___ ich sitze, ... (auf+Dat)", a: "dem", why: "Masc, prep 'auf'=Wo → Dat → dem." },
      { q: "Die Stadt, in ___ ich wohne, ... (in+Dat)", a: "der", why: "Fem, location → Dat → der." },
      { q: "Fix: 'Der Hund, der ich sehe, ...'", a: "Der Hund, den ich sehe, ...", why: "Object role → Akk → den." },
      { q: "Das Auto, ___ neu ist, gehört mir. (subject)", a: "das", why: "Neuter + Nom → das." },
      { q: "Die Kollegen, mit ___ ich arbeite, ... (mit+Dat pl)", a: "denen", why: "Plural + dative prep → denen." },
      { q: "Der Film, ___ wir gesehen haben, war toll. (Akk)", a: "den", why: "Masc + Akk → den." },
      { q: "Fix: 'Die Frau, die ich helfe, ...'", a: "Die Frau, der ich helfe, ...", why: "helfen=Dat → fem dative → der." },
    ],
    prompts: ["Write a relative clause where the pronoun is the SUBJECT (Nominative).", "Write one where the pronoun is an Akkusativ object (e.g. den).", "Write one with a dative-verb or dative-preposition relative pronoun (dem/der/denen)."],
  },
  14: {
    title: "Infinitive Constructions (zu + Infinitiv)",
    rule: [
      "Many verbs/expressions take 'zu + Infinitiv': Ich versuche, früh aufzustehen.",
      "With separable verbs, zu goes INSIDE: auf-zu-stehen, ein-zu-kaufen.",
      "um...zu = 'in order to' (purpose). ohne...zu = 'without doing'. (an)statt...zu = 'instead of'.",
      "These clauses have no subject of their own — the subject is shared with the main clause.",
      "After modal verbs you do NOT use zu: 'Ich kann schwimmen' (no zu).",
    ],
    edge: "With separable verbs, 'zu' is wedged between prefix and stem as one word: 'einzukaufen', 'aufzuräumen' — not 'zu einkaufen'.",
    drills: [
      { q: "Ich versuche, früh ___. (aufstehen + zu)", a: "aufzustehen", why: "Separable: zu inside → auf-zu-stehen." },
      { q: "Es ist wichtig, Deutsch ___. (lernen + zu)", a: "zu lernen", why: "Simple verb: zu + infinitive." },
      { q: "Ich gehe zum Supermarkt, ___ Brot ___ kaufen. (um...zu)", a: "um ... zu", why: "Purpose → um...zu." },
      { q: "Er geht, ___ ___ sagen. (ohne...zu, tschüs)", a: "ohne ... zu", why: "Without doing → ohne...zu." },
      { q: "Ich habe vergessen, dich ___. (anrufen + zu)", a: "anzurufen", why: "Separable: an-zu-rufen." },
      { q: "Hast du Lust, ins Kino ___? (gehen + zu)", a: "zu gehen", why: "Lust haben + zu + Inf." },
      { q: "Sie lernt viel, ___ die Prüfung ___ bestehen. (um...zu)", a: "um ... zu", why: "Purpose → um...zu." },
      { q: "Modal — add zu? 'Ich kann ___ schwimmen.'", a: "(no zu) schwimmen", why: "After modals: NO zu." },
      { q: "Ich freue mich, dich ___. (sehen + zu)", a: "zu sehen", why: "sich freuen + zu + Inf." },
      { q: "Statt ___ fernzusehen, lese ich. (instead of watching)", a: "(an)statt", why: "anstatt...zu = instead of." },
      { q: "Es ist Zeit, ___ ___ gehen. (zu, schlafen→go)", a: "zu gehen", why: "Zeit + zu + Inf." },
      { q: "Ich versuche, mehr ___. (einkaufen→üben? use üben)", a: "zu üben", why: "Simple verb: zu + üben." },
      { q: "Er fährt nach Wien, ___ Freunde ___ besuchen. (um...zu)", a: "um ... zu", why: "Purpose → um...zu." },
      { q: "Bitte vergiss nicht, die Tür ___. (zumachen + zu)", a: "zuzumachen", why: "Separable: zu-zu-machen." },
      { q: "Ohne ___ ___ fragen, ging er weg. (ohne...zu, fragen)", a: "ohne zu fragen", why: "ohne...zu = without asking." },
    ],
    prompts: ["Write a sentence with 'zu + Infinitiv' using a SEPARABLE verb (zu inside).", "Write a sentence with 'um...zu' expressing purpose.", "Write a sentence with 'ohne...zu' or 'anstatt...zu'."],
  },
  15: {
    title: "Word Order Battle (mixed review)",
    rule: [
      "This is a consolidation day: V2, TeKaMoLo, subordinate verb-final, zu-clauses all at once.",
      "Check: is the conjugated verb in position 2 (main) or at the END (subordinate)?",
      "Check: after fronting a non-subject, did you invert?",
      "Check: middle field follows TeKaMoLo (time-reason-manner-place).",
      "Check: separable prefix / participle / zu placed correctly.",
    ],
    edge: "When a main clause follows a subordinate clause, the main verb sits FIRST in the main clause (right after the comma): 'Wenn es regnet, bleiben wir zu Hause.'",
    drills: [
      { q: "Unscramble: 'morgen / ich / muss / früh / aufstehen'", a: "Morgen muss ich früh aufstehen.", why: "V2 modal, infinitive at end, inversion." },
      { q: "Unscramble: 'weil / keine Zeit / ich / habe / , / komme / ich / nicht'", a: "Weil ich keine Zeit habe, komme ich nicht.", why: "Sub verb-final, main inverts." },
      { q: "Fix: 'Ich habe gestern gekauft ein Buch.'", a: "Ich habe gestern ein Buch gekauft.", why: "Participle to the end." },
      { q: "Unscramble: 'am Wochenende / wir / fahren / mit dem Auto / nach Berlin'", a: "Am Wochenende fahren wir mit dem Auto nach Berlin.", why: "Time front; TeKaMoLo." },
      { q: "Fix: 'Er sagt, dass er kommt morgen.'", a: "Er sagt, dass er morgen kommt.", why: "Verb to end of dass-clause." },
      { q: "Unscramble: 'ich / versuche / , / pünktlich / zu / sein'", a: "Ich versuche, pünktlich zu sein.", why: "zu + Inf clause." },
      { q: "Fix: 'Heute Abend ich gehe ins Kino.'", a: "Heute Abend gehe ich ins Kino.", why: "Inversion after time." },
      { q: "Unscramble: 'wenn / du / kommst / , / freue / ich / mich'", a: "Wenn du kommst, freue ich mich.", why: "Sub verb-final; main inverts." },
      { q: "Fix: 'Ich gehe einkaufen, um Brot zu kaufe.'", a: "Ich gehe einkaufen, um Brot zu kaufen.", why: "Infinitive form after zu." },
      { q: "Unscramble: 'er / hat / nach Hause / gegangen / ist' (use sein)", a: "Er ist nach Hause gegangen.", why: "Movement → sein; participle end." },
      { q: "Fix: 'Obwohl es regnet ich gehe raus.'", a: "Obwohl es regnet, gehe ich raus.", why: "Comma + main inversion." },
      { q: "Unscramble: 'ich / kann / heute / leider / nicht / kommen'", a: "Ich kann heute leider nicht kommen.", why: "Modal V2, infinitive end." },
      { q: "Fix: 'Ich weiß nicht, ob kommt er.'", a: "Ich weiß nicht, ob er kommt.", why: "Verb to end of ob-clause." },
      { q: "Unscramble: 'bevor / ich / schlafe / , / lese / ich'", a: "Bevor ich schlafe, lese ich.", why: "bevor verb-final; main inverts." },
      { q: "Fix: 'Sie hat vergessen anrufen mich.'", a: "Sie hat vergessen, mich anzurufen.", why: "zu-clause: an-zu-rufen, object before." },
    ],
    prompts: ["Write one main-clause sentence with a fronted time phrase + correct TeKaMoLo.", "Write one sentence with a subordinate clause FIRST and the main clause inverted.", "Write one sentence with a 'zu + Infinitiv' or 'um...zu' construction."],
  },
  // ===== Days 16-30: B1-preview grammar =====
  16: {
    title: "Adjective Endings (all cases)",
    rule: [
      "Endings depend on the article type: definite (der), indefinite (ein), or none.",
      "After der/die/das (weak): mostly -e (nom sg) or -en (everywhere else).",
      "After ein/kein/mein (mixed): the adjective shows the gender the article hides — guter Mann, gutes Kind.",
      "With NO article (strong): the adjective takes the article's ending — gutER Wein, kaltES Wasser.",
      "Plural and all datives lean heavily on -en.",
    ],
    edge: "After ein-words, the adjective must signal gender the bare 'ein' doesn't: 'ein guter Mann' (m), 'ein gutes Kind' (n), 'eine gute Frau' (f) — the adjective carries the -r/-s/-e.",
    drills: [
      { q: "der ___ Mann (gut, Nom)", a: "gute", why: "Weak after der: -e." },
      { q: "ein ___ Mann (gut, Nom m)", a: "guter", why: "Mixed: adj shows masc -er." },
      { q: "ein ___ Kind (klein, Nom n)", a: "kleines", why: "Mixed: adj shows neuter -es." },
      { q: "eine ___ Frau (nett, Nom f)", a: "nette", why: "Mixed fem nom: -e." },
      { q: "___ Wein (gut, no article, Nom m)", a: "guter", why: "Strong: adj takes -er." },
      { q: "___ Wasser (kalt, no article, n)", a: "kaltes", why: "Strong neuter: -es." },
      { q: "den ___ Mann (alt, Akk)", a: "alten", why: "Weak Akk masc: -en." },
      { q: "mit dem ___ Auto (neu, Dat n)", a: "neuen", why: "Dative → -en." },
      { q: "die ___ Häuser (schön, pl Nom)", a: "schönen", why: "Plural after die: -en." },
      { q: "ein ___ Tag (schön, Akk m)", a: "schönen", why: "Mixed Akk masc: -en." },
      { q: "guten ___! (Morgen — fixed; try: kalter ___ Tag, Nom)", a: "kalter Tag", why: "Strong masc nom: -er." },
      { q: "die ___ Frau (jung, Nom)", a: "junge", why: "Weak fem nom: -e." },
      { q: "mit ___ Freunden (gut, Dat pl)", a: "guten", why: "Dative plural: -en." },
      { q: "ein ___ Problem (groß, Akk n)", a: "großes", why: "Mixed neuter Akk: -es." },
      { q: "frisches ___ (Brot — Nom n no article: which adj ending?) 'frisch'", a: "frisches", why: "Strong neuter: -es." },
    ],
    prompts: ["Write a sentence with adjective + noun after a definite article (der/die/das).", "Write one after an indefinite article (ein/eine) — make the adjective show the gender.", "Write one with no article (strong endings)."],
  },
  17: {
    title: "Comparative & Superlative",
    rule: [
      "Comparative: adjective + -er + als: schneller als, größer als.",
      "Superlative: am ...-sten (predicate) or der/die/das ...-ste (attributive): am schnellsten, der schnellste.",
      "Many short adjectives umlaut: alt→älter→am ältesten; groß→größer→am größten.",
      "Irregulars: gut→besser→am besten; viel→mehr→am meisten; gern→lieber→am liebsten; hoch→höher; nah→näher.",
      "'so ... wie' = as ... as (equality): so groß wie.",
    ],
    edge: "Comparison uses 'als' (than) but equality uses 'wie' (as): 'größer ALS' but 'so groß WIE'. Mixing them ('größer wie') is a classic error.",
    drills: [
      { q: "Comparative of 'schnell'", a: "schneller", why: "+er." },
      { q: "Superlative (predicate) of 'schnell'", a: "am schnellsten", why: "am ...-sten." },
      { q: "Comparative of 'gut'", a: "besser", why: "Irregular: gut→besser." },
      { q: "Superlative of 'gut' (predicate)", a: "am besten", why: "Irregular: am besten." },
      { q: "Comparative of 'alt'", a: "älter", why: "Umlaut: alt→älter." },
      { q: "Comparative of 'viel'", a: "mehr", why: "Irregular: viel→mehr." },
      { q: "Superlative of 'gern' (predicate)", a: "am liebsten", why: "Irregular: gern→am liebsten." },
      { q: "als or wie: 'Er ist größer ___ ich.'", a: "als", why: "Comparison → als." },
      { q: "als or wie: 'Sie ist so alt ___ ich.'", a: "wie", why: "Equality → wie." },
      { q: "Comparative of 'groß'", a: "größer", why: "Umlaut: groß→größer." },
      { q: "Superlative of 'hoch' (predicate)", a: "am höchsten", why: "hoch→höher→am höchsten." },
      { q: "Attributive superlative: 'der ___ Mann' (alt)", a: "älteste", why: "der + -ste: der älteste." },
      { q: "Comparative of 'teuer'", a: "teurer", why: "teuer→teurer (drop e)." },
      { q: "Superlative of 'nah' (predicate)", a: "am nächsten", why: "nah→näher→am nächsten." },
      { q: "Fix: 'Er läuft schneller wie ich.'", a: "Er läuft schneller als ich.", why: "Comparison → als, not wie." },
    ],
    prompts: ["Write a comparative sentence using 'als'.", "Write an equality sentence using 'so ... wie'.", "Write a superlative sentence (am ...-sten or der/die/das ...-ste)."],
  },
  18: {
    title: "Reflexive Verbs",
    rule: [
      "Reflexive verbs use a reflexive pronoun matching the subject: mich, dich, sich, uns, euch, sich.",
      "Accusative reflexive (most common): ich freue mich, du freust dich, er freut sich.",
      "Dative reflexive when there's already a direct object: ich wasche mir die Hände.",
      "Common: sich freuen, sich ärgern, sich erinnern, sich entscheiden, sich treffen, sich fühlen.",
      "The reflexive pronoun sits early in the middle field.",
    ],
    edge: "Use the DATIVE reflexive (mir/dir) when the sentence already has a direct object: 'Ich wasche mir die Hände' (mir, because 'die Hände' is the direct object), vs 'Ich wasche mich' (mich, no other object).",
    drills: [
      { q: "Ich freue ___ auf das Wochenende.", a: "mich", why: "Akk reflexive, ich → mich." },
      { q: "Du ärgerst ___ über den Lärm.", a: "dich", why: "Akk reflexive, du → dich." },
      { q: "Er erinnert ___ an die Reise.", a: "sich", why: "Akk reflexive, er → sich." },
      { q: "Wir treffen ___ um acht.", a: "uns", why: "Akk reflexive, wir → uns." },
      { q: "Ich wasche ___ die Hände.", a: "mir", why: "Direct object present → Dat reflexive mir." },
      { q: "Wie fühlst du ___ heute?", a: "dich", why: "Akk reflexive, du → dich." },
      { q: "Sie entscheidet ___ für den Job.", a: "sich", why: "Akk reflexive, sie → sich." },
      { q: "Ihr freut ___ zu früh.", a: "euch", why: "Akk reflexive, ihr → euch." },
      { q: "Ich kann ___ nicht entscheiden.", a: "mich", why: "Akk reflexive, ich → mich." },
      { q: "Putz ___ die Zähne! (du)", a: "dir", why: "Direct object (die Zähne) → Dat dir." },
      { q: "Er interessiert ___ für Sport.", a: "sich", why: "Akk reflexive, er → sich." },
      { q: "Wir unterhalten ___ über die Arbeit.", a: "uns", why: "Akk reflexive, wir → uns." },
      { q: "Setz ___ bitte! (du)", a: "dich", why: "Akk reflexive, du → dich." },
      { q: "Ich ziehe ___ schnell an.", a: "mich", why: "sich anziehen, Akk → mich." },
      { q: "Sie kümmern ___ um die Kinder.", a: "sich", why: "Akk reflexive, sie(pl) → sich." },
    ],
    prompts: ["Write a sentence with an accusative reflexive verb (sich freuen/ärgern/fühlen).", "Write a sentence with a dative reflexive (mir/dir + a direct object).", "Write a question using a reflexive verb (e.g. 'Wie fühlst du dich?')."],
  },
  19: {
    title: "Perfekt vs Präteritum",
    rule: [
      "Spoken German + everyday past → Perfekt (Ich habe gegessen).",
      "Written/narrative past (stories, reports, news) → Präteritum (Ich aß).",
      "BUT haben, sein, and modals are normally used in Präteritum even when speaking: war, hatte, konnte, musste, wollte.",
      "Präteritum regular: -te endings (machte, lernte). Strong: vowel change (ging, kam, sah).",
      "Modal Präteritum: konnte, musste, durfte, sollte, wollte, mochte.",
    ],
    edge: "Even in casual speech, you say 'Ich war' and 'Ich hatte' (Präteritum), not 'Ich bin gewesen / habe gehabt' in most cases — sein, haben, and modals prefer Präteritum spoken.",
    drills: [
      { q: "Spoken past of 'Ich esse einen Apfel.' (Perfekt)", a: "Ich habe einen Apfel gegessen.", why: "Everyday past → Perfekt." },
      { q: "Präteritum of 'sein' (ich)", a: "war", why: "sein → war (preferred even spoken)." },
      { q: "Präteritum of 'haben' (ich)", a: "hatte", why: "haben → hatte." },
      { q: "Präteritum of 'können' (ich)", a: "konnte", why: "Modal → konnte." },
      { q: "Perfekt or Prät spoken: 'gestern / ich / müde sein'", a: "Gestern war ich müde.", why: "sein → Präteritum spoken." },
      { q: "Präteritum of 'gehen' (er)", a: "ging", why: "Strong: gehen→ging." },
      { q: "Präteritum of 'machen' (ich)", a: "machte", why: "Regular: -te." },
      { q: "Präteritum of 'müssen' (wir)", a: "mussten", why: "Modal: musste(n)." },
      { q: "Perfekt of 'fahren' (wir)", a: "Wir sind gefahren.", why: "Movement → sein + gefahren." },
      { q: "Präteritum of 'kommen' (sie)", a: "kam", why: "Strong: kommen→kam." },
      { q: "Spoken: 'Ich ___ keine Zeit.' (haben, past)", a: "hatte", why: "haben → Präteritum spoken." },
      { q: "Präteritum of 'wollen' (ich)", a: "wollte", why: "Modal: wollte." },
      { q: "Perfekt of 'lesen' (ich)", a: "Ich habe gelesen.", why: "Everyday past → Perfekt." },
      { q: "Präteritum of 'sehen' (er)", a: "sah", why: "Strong: sehen→sah." },
      { q: "Spoken: 'Wir ___ nach Hause gehen.' (müssen, past)", a: "mussten", why: "Modal → Präteritum spoken." },
    ],
    prompts: ["Write an everyday past sentence in Perfekt.", "Write a past sentence with 'war' or 'hatte' (Präteritum, as you'd actually speak).", "Write a past sentence with a modal in Präteritum (konnte/musste/wollte)."],
  },
  20: {
    title: "Passive Voice (basics)",
    rule: [
      "Present passive: werden (conjugated) + past participle at the end.",
      "Das Auto wird repariert. (The car is being repaired.)",
      "The doer is optional; if named, use 'von + Dat': ...wird von dem Mechaniker repariert.",
      "Past passive (Präteritum): wurde + participle. Perfekt: ist + participle + worden.",
      "Focus is on the action/result, not who does it — common in instructions, processes, news.",
    ],
    edge: "In the passive Perfekt, the participle of 'werden' is 'worden' (not 'geworden'): 'Das Haus ist gebaut worden.' The full-verb 'geworden' is only for 'become'.",
    drills: [
      { q: "Passive present: 'Man repariert das Auto.'", a: "Das Auto wird repariert.", why: "werden + participle." },
      { q: "Passive present: 'Man baut das Haus.'", a: "Das Haus wird gebaut.", why: "werden + gebaut." },
      { q: "Add doer: 'Das Auto wird ___ dem Mechaniker repariert.'", a: "von", why: "Agent → von + Dat." },
      { q: "Passive present: 'Man öffnet die Tür.'", a: "Die Tür wird geöffnet.", why: "werden + geöffnet." },
      { q: "Passive Präteritum: 'Das Haus ___ gebaut.'", a: "wurde", why: "Past passive → wurde + participle." },
      { q: "Passive plural: 'Man verkauft die Tickets.'", a: "Die Tickets werden verkauft.", why: "Plural: werden." },
      { q: "Perfekt passive: 'Das Haus ist gebaut ___.'", a: "worden", why: "Passive Perfekt: worden (not geworden)." },
      { q: "Passive present: 'Man kocht das Essen.'", a: "Das Essen wird gekocht.", why: "werden + gekocht." },
      { q: "Passive present: 'Man schreibt den Brief.'", a: "Der Brief wird geschrieben.", why: "werden + geschrieben." },
      { q: "Fix: 'Das Auto ist repariert geworden.'", a: "Das Auto ist repariert worden.", why: "Passive Perfekt → worden." },
      { q: "Passive present: 'Man bezahlt die Rechnung.'", a: "Die Rechnung wird bezahlt.", why: "werden + bezahlt." },
      { q: "Passive Präteritum: 'Die Tür ___ geöffnet.'", a: "wurde", why: "Past passive → wurde." },
      { q: "Passive present (wir-thing): 'Man informiert die Kunden.'", a: "Die Kunden werden informiert.", why: "Plural werden + informiert." },
      { q: "Passive present: 'Man putzt das Zimmer.'", a: "Das Zimmer wird geputzt.", why: "werden + geputzt." },
      { q: "Add doer (von): 'Der Brief wird ___ der Chefin geschrieben.'", a: "von", why: "Agent → von + Dat (der Chefin)." },
    ],
    prompts: ["Write a present passive sentence (wird + participle).", "Write a passive sentence naming the doer with 'von'.", "Write a past passive sentence with 'wurde'."],
  },
  21: {
    title: "Konjunktiv II (basics)",
    rule: [
      "Used for politeness, wishes, and hypotheticals (would/could/should).",
      "Most common: würde + Infinitiv → Ich würde gern kommen.",
      "But hätte, wäre, könnte, müsste, möchte are used directly (not 'würde haben').",
      "Politeness: Könnten Sie...? Ich hätte gern... Würden Sie...?",
      "Wishes: Ich wäre gern reicher. Wenn ich Zeit hätte, würde ich reisen.",
    ],
    edge: "Don't say 'würde haben' or 'würde sein' — use the direct forms 'hätte' and 'wäre'. Same for modals: 'könnte', 'müsste'. 'würde' is for most OTHER verbs.",
    drills: [
      { q: "Polite: 'Ich ___ gern einen Kaffee.' (haben K2)", a: "hätte", why: "haben → hätte (not würde haben)." },
      { q: "Polite: '___ Sie mir helfen?' (können K2)", a: "Könnten", why: "Modal → könnten." },
      { q: "Hypothetical: 'Ich ___ gern reicher.' (sein K2)", a: "wäre", why: "sein → wäre (not würde sein)." },
      { q: "'Ich ___ gern nach Italien fahren.' (würde)", a: "würde", why: "Normal verb → würde + Infinitiv." },
      { q: "Wish: 'Wenn ich Zeit ___, würde ich reisen.' (haben K2)", a: "hätte", why: "haben → hätte in the if-clause." },
      { q: "Polite: '___ Sie bitte die Tür schließen?' (werden K2)", a: "Würden", why: "Polite request → Würden Sie." },
      { q: "'Er ___ jetzt schlafen.' (sollen K2 → should)", a: "sollte", why: "Modal → sollte." },
      { q: "Fix: 'Ich würde gern reich sein.' → use direct form for 'reich sein'", a: "Ich wäre gern reich.", why: "sein → wäre, not würde sein." },
      { q: "'Wir ___ gern kommen.' (würde)", a: "würden", why: "würden + kommen." },
      { q: "Polite: 'Ich ___ gern bezahlen.' (möchte)", a: "möchte", why: "möchte = polite K2 of mögen." },
      { q: "'Du ___ mehr lernen.' (müssen K2 → ought to)", a: "müsstest", why: "Modal → müsstest." },
      { q: "Fix: 'Ich würde gern Zeit haben.' → direct form", a: "Ich hätte gern Zeit.", why: "haben → hätte." },
      { q: "Wish: 'Ich ___, ich könnte fliegen.' (wünschen — use wünschte)", a: "wünschte", why: "Fixed K2 wish form: wünschte." },
      { q: "Polite: '___ ich Sie etwas fragen?' (dürfen K2)", a: "Dürfte", why: "Modal → dürfte (very polite)." },
      { q: "'An deiner Stelle ___ ich das nicht machen.' (würde)", a: "würde", why: "Advice → würde + Infinitiv." },
    ],
    prompts: ["Write a polite request with 'könnten Sie' or 'würden Sie'.", "Write a sentence with 'hätte' or 'wäre' (direct K2, not würde).", "Write a hypothetical with 'Wenn ich ... hätte, würde ich ...'."],
  },
  22: {
    title: "Future Tense (werden)",
    rule: [
      "Future = werden (conjugated, pos.2) + Infinitiv (END).",
      "Ich werde morgen kommen. Sie wird studieren.",
      "werden: ich werde, du wirst, er wird, wir werden, ihr werdet, sie werden.",
      "German often uses PRESENT + time word for the future: 'Morgen fahre ich nach Berlin.'",
      "Future also expresses assumptions: 'Er wird wohl zu Hause sein.' (he's probably home).",
    ],
    edge: "Don't confuse future 'werden' (+ infinitive) with passive 'werden' (+ participle): 'Er wird kommen' (future) vs 'Es wird gemacht' (passive). The second verb form tells them apart.",
    drills: [
      { q: "Future: 'Ich ___ morgen kommen.'", a: "werde", why: "ich werde + Infinitiv." },
      { q: "Future: 'Du ___ das schaffen.'", a: "wirst", why: "du wirst." },
      { q: "Future: 'Er ___ Medizin studieren.'", a: "wird", why: "er wird." },
      { q: "Future: 'Wir ___ nach Hause gehen.'", a: "werden", why: "wir werden." },
      { q: "Word order: 'ich / werde / morgen / dich / anrufen'", a: "Ich werde dich morgen anrufen.", why: "werden pos.2, infinitive end." },
      { q: "Future: 'Ihr ___ das verstehen.'", a: "werdet", why: "ihr werdet." },
      { q: "Future: 'Sie ___ bald heiraten.' (they)", a: "werden", why: "sie(pl) werden." },
      { q: "Assumption: 'Er ___ wohl krank sein.'", a: "wird", why: "Future of assumption: wird." },
      { q: "Future vs passive: 'Das Haus ___ gebaut.' (passive present)", a: "wird", why: "werden + participle = passive." },
      { q: "Future: 'Ich ___ es versuchen.'", a: "werde", why: "ich werde + Infinitiv." },
      { q: "Rewrite as future: 'Morgen fahre ich nach Köln.'", a: "Morgen werde ich nach Köln fahren.", why: "werden + Infinitiv at end." },
      { q: "Future: 'Du ___ es bald sehen.'", a: "wirst", why: "du wirst." },
      { q: "Word order: 'wir / werden / nächstes Jahr / umziehen'", a: "Wir werden nächstes Jahr umziehen.", why: "Infinitive (sep. verb) at end." },
      { q: "Future: 'Es ___ morgen regnen.'", a: "wird", why: "es wird + Infinitiv." },
      { q: "Assumption: 'Sie ___ jetzt zu Hause sein.'", a: "wird", why: "wird + sein = probably is." },
    ],
    prompts: ["Write a future sentence (werden + Infinitiv at the end).", "Write a future sentence with a separable verb.", "Write a sentence using the present tense + a time word to mean the future."],
  },
  23: {
    title: "Genitive Case (basics)",
    rule: [
      "Genitive shows possession/relationship: 'das Auto DES Mannes' (the man's car).",
      "des (m/n) + -s/-es on the noun; der (f); der (pl).",
      "Masculine/neuter nouns add -s or -es: des Hundes, des Kindes.",
      "Genitive prepositions: wegen, während, trotz, (an)statt — though spoken German often uses Dativ.",
      "Question word: wessen? (whose?).",
    ],
    edge: "Masculine and neuter nouns take an extra -s/-es in genitive: 'der Titel DES Buches', 'das Auto DES Mannes'. Feminine and plural nouns do NOT add -s.",
    drills: [
      { q: "das Auto ___ Mannes (der → Gen)", a: "des", why: "Masc genitive article → des." },
      { q: "die Farbe ___ Hauses (das → Gen)", a: "des", why: "Neuter genitive → des + Haus-es." },
      { q: "der Titel ___ Buch__ (das → Gen, + noun ending)", a: "des Buches", why: "Neuter: des + -es on noun." },
      { q: "die Tasche ___ Frau (die → Gen)", a: "der", why: "Fem genitive → der (no -s on noun)." },
      { q: "die Namen ___ Kinder (die pl → Gen)", a: "der", why: "Plural genitive → der." },
      { q: "wegen ___ Wetters (das → Gen)", a: "des", why: "wegen + Gen; neuter → des Wetters." },
      { q: "während ___ Woche (die → Gen)", a: "der", why: "während + Gen; fem → der." },
      { q: "trotz ___ Regens (der → Gen)", a: "des", why: "trotz + Gen; masc → des Regens." },
      { q: "das Ende ___ Films (der → Gen)", a: "des", why: "Masc genitive → des + Film-s." },
      { q: "Question word for possession (whose?)", a: "wessen", why: "Genitive question word." },
      { q: "der Beruf ___ Vaters (der → Gen)", a: "des", why: "Masc genitive → des Vaters." },
      { q: "Add ending: 'das Spielzeug des Kind__'", a: "Kindes", why: "Neuter noun adds -es." },
      { q: "statt ___ Kaffees (der → Gen)", a: "des", why: "statt + Gen; masc → des." },
      { q: "die Tür ___ Wohnung (die → Gen)", a: "der", why: "Fem genitive → der." },
      { q: "die Eltern ___ Studenten (die pl → Gen)", a: "der", why: "Plural genitive → der." },
    ],
    prompts: ["Write a genitive phrase showing possession with a masculine/neuter noun (remember the -s/-es).", "Write one with a feminine noun (der, no -s).", "Write a sentence with a genitive preposition (wegen/während/trotz)."],
  },
  24: {
    title: "Conditional Sentences",
    rule: [
      "Real condition (likely): wenn + present, present/future. 'Wenn es regnet, bleibe ich zu Hause.'",
      "Unreal/hypothetical: wenn + Konjunktiv II, würde/hätte/wäre. 'Wenn ich Zeit hätte, würde ich reisen.'",
      "wenn-clause is subordinate → verb to the END.",
      "If wenn-clause comes first, the main clause inverts (verb right after comma).",
      "Both halves of an unreal condition use Konjunktiv II.",
    ],
    edge: "In an unreal condition, BOTH clauses go Konjunktiv II: 'Wenn ich reich WÄRE, WÜRDE ich nicht arbeiten.' Don't leave the wenn-clause in the indicative.",
    drills: [
      { q: "Real: 'Wenn es regnet, ___ ich zu Hause.' (bleiben)", a: "bleibe", why: "Real condition: present + present." },
      { q: "Unreal: 'Wenn ich Zeit ___, würde ich reisen.' (haben K2)", a: "hätte", why: "Unreal → hätte." },
      { q: "Unreal: 'Wenn ich reich wäre, ___ ich nicht arbeiten.' (würde)", a: "würde", why: "Main clause → würde + Inf." },
      { q: "Real: 'Wenn du kommst, ___ ich mich.' (sich freuen)", a: "freue", why: "Real: present." },
      { q: "Order: 'Wenn es schneit, ___ wir Ski. (fahren)'", a: "fahren", why: "Main inverts: verb after comma." },
      { q: "Unreal: 'Wenn er hier ___, wäre ich glücklich.' (sein K2)", a: "wäre", why: "Both clauses K2." },
      { q: "Fix: 'Wenn ich Geld habe, würde ich ein Auto kaufen.'", a: "Wenn ich Geld hätte, würde ich ein Auto kaufen.", why: "Unreal: wenn-clause also K2 (hätte)." },
      { q: "Real: 'Wenn du Hilfe ___, ruf mich an.' (brauchen)", a: "brauchst", why: "Real condition: present." },
      { q: "Unreal: 'Wenn ich du ___, würde ich gehen.' (sein K2)", a: "wäre", why: "wäre in wenn-clause." },
      { q: "Order: 'Wenn ich Zeit hätte, ___ ich dich. (besuchen → würde)'", a: "würde ich dich besuchen", why: "Main inverts: würde after comma." },
      { q: "Real: 'Wenn es kalt ___, ziehe ich eine Jacke an.' (sein/werden)", a: "ist", why: "Real: present (ist)." },
      { q: "Unreal: 'Wenn wir mehr Geld ___, würden wir reisen.' (haben K2)", a: "hätten", why: "haben K2 plural → hätten." },
      { q: "Fix: 'Wenn ich Zeit würde haben, ...'", a: "Wenn ich Zeit hätte, ...", why: "haben → hätte, not würde haben." },
      { q: "Real: 'Wenn das Wetter schön ist, ___ wir spazieren. (gehen)'", a: "gehen", why: "Main inverts: gehen after comma." },
      { q: "Unreal: 'Wenn ich könnte, ___ ich helfen.' (würde)", a: "würde", why: "Main → würde + helfen." },
    ],
    prompts: ["Write a REAL conditional (wenn + present, present).", "Write an UNREAL conditional with both clauses in Konjunktiv II.", "Write a conditional with the wenn-clause first (force main-clause inversion)."],
  },
  25: {
    title: "Reported Speech (basics)",
    rule: [
      "Everyday reported speech often uses 'dass' + Indicative: Er sagt, dass er müde ist.",
      "Or drop dass and keep V2: Er sagt, er ist müde.",
      "Pronouns and time/place words shift to the reporter's perspective (ich→er, heute→an dem Tag).",
      "Formal/written German uses Konjunktiv I (er sei, er habe) — recognise it, but dass+Indikativ is fine at A2/B1.",
      "Questions reported with ob (yes/no) or the W-word: Er fragt, ob ich komme / wann ich komme.",
    ],
    edge: "When reporting a yes/no question, use 'ob'; when reporting a W-question, keep the W-word — both send the verb to the end: 'Er fragt, OB ich komme' / 'Er fragt, WANN ich komme.'",
    drills: [
      { q: "Report (dass): 'Ich bin müde.' → Er sagt, ___", a: "dass er müde ist", why: "dass + verb to end; ich→er." },
      { q: "Report (dass): 'Ich komme später.' → Sie sagt, ___", a: "dass sie später kommt", why: "Pronoun shift, verb to end." },
      { q: "Report a yes/no Q: 'Kommst du?' → Er fragt, ___", a: "ob ich komme", why: "Yes/no → ob + verb end." },
      { q: "Report a W-Q: 'Wann kommst du?' → Er fragt, ___", a: "wann ich komme", why: "W-word kept, verb to end." },
      { q: "Report (dass): 'Wir haben keine Zeit.' → Sie sagen, ___", a: "dass sie keine Zeit haben", why: "Verb to end." },
      { q: "Drop dass: 'Er sagt, ___ er ist krank.' (keep V2)", a: "(no dass) er ist krank", why: "Without dass → V2 order." },
      { q: "Report a yes/no Q: 'Hast du Zeit?' → Sie fragt, ___", a: "ob ich Zeit habe", why: "ob + verb to end." },
      { q: "Report (dass): 'Ich wohne in Berlin.' → Er sagt, ___", a: "dass er in Berlin wohnt", why: "Pronoun + verb end." },
      { q: "Report a W-Q: 'Wo arbeitest du?' → Er fragt, ___", a: "wo ich arbeite", why: "wo kept, verb to end." },
      { q: "Konjunktiv I (recognise): 'er ___ müde' (sein, formal)", a: "sei", why: "Formal reported: er sei." },
      { q: "Report (dass): 'Das Wetter ist schlecht.' → Sie sagt, ___", a: "dass das Wetter schlecht ist", why: "Verb to end." },
      { q: "Report a yes/no Q: 'Lernst du Deutsch?' → Er fragt, ___", a: "ob ich Deutsch lerne", why: "ob + verb end." },
      { q: "Fix: 'Er sagt, dass er hat keine Zeit.'", a: "Er sagt, dass er keine Zeit hat.", why: "Verb 'hat' to the end." },
      { q: "Report a W-Q: 'Warum kommst du nicht?' → Sie fragt, ___", a: "warum ich nicht komme", why: "warum kept, verb to end." },
      { q: "Konjunktiv I (recognise): 'er ___ Zeit' (haben, formal)", a: "habe", why: "Formal reported: er habe." },
    ],
    prompts: ["Report a statement using 'Er/Sie sagt, dass ...' (verb at the end, pronouns shifted).", "Report a yes/no question with 'ob'.", "Report a W-question keeping the W-word."],
  },
  26: {
    title: "Two-clause Connectors (deshalb, trotzdem...)",
    rule: [
      "These are ADVERBS (position 1), so they force inversion — not subordinating conjunctions.",
      "deshalb/deswegen/darum = therefore (consequence). trotzdem = nevertheless. außerdem = besides.",
      "Structure: Clause 1. Deshalb + VERB + subject... 'Es regnet. Deshalb bleibe ich.'",
      "Compare: weil sends the verb to the END (subordinating); deshalb keeps V2 with inversion.",
      "Use them to link two MAIN clauses with logical flow.",
    ],
    edge: "deshalb is NOT like weil. weil → verb to end ('weil es regnet'). deshalb → inversion, verb stays second ('deshalb bleibe ich'). Same idea, opposite verb position.",
    drills: [
      { q: "Link (deshalb): 'Es regnet. Ich bleibe zu Hause.'", a: "Es regnet. Deshalb bleibe ich zu Hause.", why: "deshalb pos.1 → inversion." },
      { q: "Link (trotzdem): 'Es regnet. Ich gehe raus.'", a: "Es regnet. Trotzdem gehe ich raus.", why: "trotzdem pos.1 → inversion." },
      { q: "Fix: 'Deshalb ich lerne mehr.'", a: "Deshalb lerne ich mehr.", why: "Inversion after deshalb." },
      { q: "Link (außerdem): 'Es ist teuer. Es ist hässlich.'", a: "Es ist teuer. Außerdem ist es hässlich.", why: "außerdem → inversion." },
      { q: "Fix: 'Trotzdem er kommt nicht.'", a: "Trotzdem kommt er nicht.", why: "Inversion after trotzdem." },
      { q: "Link (deswegen): 'Ich bin krank. Ich gehe zum Arzt.'", a: "Ich bin krank. Deswegen gehe ich zum Arzt.", why: "deswegen → inversion." },
      { q: "weil vs deshalb: 'Ich lerne, ___ ich B1 will.' (verb to end)", a: "weil", why: "Verb-final needed → weil." },
      { q: "weil vs deshalb: 'Ich will B1. ___ lerne ich viel.' (inversion)", a: "Deshalb", why: "Inversion → deshalb." },
      { q: "Fix: 'Außerdem das ist zu teuer.'", a: "Außerdem ist das zu teuer.", why: "Inversion after außerdem." },
      { q: "Link (darum): 'Ich habe Hunger. Ich koche etwas.'", a: "Ich habe Hunger. Darum koche ich etwas.", why: "darum → inversion." },
      { q: "Fix: 'Deswegen wir bleiben hier.'", a: "Deswegen bleiben wir hier.", why: "Inversion after deswegen." },
      { q: "Link (trotzdem): 'Er ist müde. Er arbeitet weiter.'", a: "Er ist müde. Trotzdem arbeitet er weiter.", why: "trotzdem → inversion." },
      { q: "Fix: 'Deshalb sie kann nicht kommen.'", a: "Deshalb kann sie nicht kommen.", why: "Inversion: modal after deshalb." },
      { q: "Link (deshalb): 'Der Bus ist weg. Wir nehmen ein Taxi.'", a: "Der Bus ist weg. Deshalb nehmen wir ein Taxi.", why: "deshalb → inversion." },
      { q: "weil vs deshalb: 'Es ist spät. ___ gehe ich schlafen.'", a: "Deshalb", why: "Inversion form → deshalb." },
    ],
    prompts: ["Link two clauses with 'deshalb' or 'deswegen' (force inversion).", "Link two clauses with 'trotzdem'.", "Write one pair contrasting 'weil' (verb-final) and 'deshalb' (inversion) for the same idea."],
  },
  27: {
    title: "Infinitive with zu (extended)",
    rule: [
      "Review: verb + zu + Infinitiv; separable → zu inside (anzurufen).",
      "Triggers: versuchen, vergessen, anfangen, aufhören, vorhaben, sich freuen, Lust/Zeit haben, es ist wichtig/schön...",
      "um...zu (purpose), ohne...zu (without), (an)statt...zu (instead of) — all share the main subject.",
      "After modal verbs: NO zu. ('Ich will gehen', not 'zu gehen'.)",
      "The zu-clause is set off by a comma when it has its own objects/extensions.",
    ],
    edge: "If the two clauses have DIFFERENT subjects, you can't use um...zu — you need 'damit'. 'Ich erkläre es, damit DU es verstehst' (different subject) vs 'Ich lerne, um zu bestehen' (same subject).",
    drills: [
      { q: "Ich habe vor, Deutsch ___. (lernen + zu)", a: "zu lernen", why: "vorhaben + zu + Inf." },
      { q: "Ich versuche, dich ___. (anrufen + zu)", a: "anzurufen", why: "Separable: an-zu-rufen." },
      { q: "Es ist Zeit, ___ ___ gehen. (zu, go)", a: "zu gehen", why: "Zeit + zu + Inf." },
      { q: "um...zu or damit: 'Ich lerne, ___ die Prüfung zu bestehen.'", a: "um", why: "Same subject → um...zu." },
      { q: "um...zu or damit: 'Ich erkläre es, ___ du es verstehst.'", a: "damit", why: "Different subject → damit." },
      { q: "Ich höre auf, ___ ___ rauchen. (zu)", a: "zu rauchen", why: "aufhören + zu + Inf." },
      { q: "Hast du Lust, ins Kino ___? (gehen + zu)", a: "zu gehen", why: "Lust haben + zu." },
      { q: "Er ging weg, ohne ___ ___ sagen. (zu, say)", a: "zu sagen", why: "ohne...zu." },
      { q: "Modal — zu? 'Ich möchte ___ schlafen.'", a: "(no zu) schlafen", why: "After möchte: no zu." },
      { q: "Ich fange an, Deutsch ___. (lernen + zu)", a: "zu lernen", why: "anfangen + zu." },
      { q: "Vergiss nicht, das Licht ___. (ausmachen + zu)", a: "auszumachen", why: "Separable: aus-zu-machen." },
      { q: "Statt ___ ___ arbeiten, schläft er. (zu, work)", a: "zu arbeiten", why: "(an)statt...zu." },
      { q: "Ich freue mich, dich ___. (sehen + zu)", a: "zu sehen", why: "sich freuen + zu." },
      { q: "um...zu or damit: 'Ich spare Geld, ___ ___ reisen.'", a: "um ... zu", why: "Same subject → um...zu." },
      { q: "Fix: 'Ich habe vor zu einkaufen.'", a: "Ich habe vor, einzukaufen.", why: "Separable: ein-zu-kaufen, comma." },
    ],
    prompts: ["Write a sentence with 'um...zu' (same subject).", "Write a contrast sentence needing 'damit' (different subjects).", "Write a zu-Infinitiv sentence with a separable verb (zu inside)."],
  },
  28: {
    title: "Relative Clauses (extended)",
    rule: [
      "Review: gender/number from the antecedent, case from the role in the clause.",
      "Prepositions move IN FRONT of the relative pronoun: 'der Stuhl, AUF DEM ich sitze'.",
      "Dative plural: denen. Genitive: dessen (m/n), deren (f/pl).",
      "wo can replace 'in/an + dem' for places: 'die Stadt, wo ich wohne'.",
      "was refers to whole clauses or indefinites: 'alles, was ich weiß'; 'etwas, was...'.",
    ],
    edge: "After 'alles, etwas, nichts, das' and superlatives, the relative pronoun is 'was', not 'das': 'Das ist alles, WAS ich habe', 'das Beste, WAS es gibt'.",
    drills: [
      { q: "der Mann, mit ___ ich spreche (mit+Dat masc)", a: "dem", why: "Prep mit + masc → Dat dem." },
      { q: "die Frau, ___ ich helfe (helfen=Dat fem)", a: "der", why: "Fem + dative → der." },
      { q: "die Leute, mit ___ ich arbeite (pl, mit+Dat)", a: "denen", why: "Plural dative → denen." },
      { q: "der Stuhl, auf ___ ich sitze (auf=Wo, Dat masc)", a: "dem", why: "Location → Dat dem." },
      { q: "Alles, ___ ich weiß, ist hier.", a: "was", why: "After 'alles' → was." },
      { q: "das Buch, ___ Titel ich vergessen habe (its title=Gen n)", a: "dessen", why: "Neuter genitive → dessen." },
      { q: "die Frau, ___ Auto da steht (her car=Gen f)", a: "deren", why: "Fem genitive → deren." },
      { q: "Das ist das Beste, ___ es gibt.", a: "was", why: "After superlative → was." },
      { q: "die Stadt, in ___ ich wohne (in=Wo, Dat fem)", a: "der", why: "Location → Dat fem → der." },
      { q: "Replace with wo: 'das Haus, in dem ich wohne' →", a: "das Haus, wo ich wohne", why: "Place → wo." },
      { q: "der Film, über ___ wir reden (über+Akk masc)", a: "den", why: "über+Akk masc → den." },
      { q: "die Kinder, ___ ich helfe (helfen=Dat pl)", a: "denen", why: "Plural dative → denen." },
      { q: "etwas, ___ mich interessiert", a: "was", why: "After 'etwas' → was." },
      { q: "der Kollege, ___ Frau hier arbeitet (his wife=Gen m)", a: "dessen", why: "Masc genitive → dessen." },
      { q: "Fix: 'die Leute, mit der ich arbeite'", a: "die Leute, mit denen ich arbeite", why: "Plural dative → denen." },
    ],
    prompts: ["Write a relative clause with a PREPOSITION + relative pronoun (e.g. 'mit dem', 'auf der').", "Write one with a dative-plural 'denen' or a genitive 'dessen/deren'.", "Write one using 'was' after alles/etwas/nichts or a superlative."],
  },
  29: {
    title: "Mixed B1-Preview Review",
    rule: [
      "Consolidation of Days 16–28: adjective endings, comparison, passive, Konjunktiv II, future, genitive, conditionals, relative clauses.",
      "Self-check 1: adjective endings match article + case + gender.",
      "Self-check 2: hypotheticals use Konjunktiv II in BOTH clauses.",
      "Self-check 3: passive = werden + participle; future = werden + infinitive.",
      "Self-check 4: relative pronoun gender from antecedent, case from its clause role.",
    ],
    edge: "The single most common B1 slip: leaving the wenn-clause of an unreal condition in the indicative. 'Wenn ich Zeit HÄTTE, würde ich...' — both halves Konjunktiv II.",
    drills: [
      { q: "Adj ending: 'ein ___ Tag' (schön, Nom m)", a: "schöner", why: "Mixed masc nom: -er." },
      { q: "Comparative + als: 'Er ist ___ als ich.' (alt)", a: "älter", why: "Umlaut comparative + als." },
      { q: "Passive present: 'Man baut das Haus.'", a: "Das Haus wird gebaut.", why: "werden + participle." },
      { q: "Konjunktiv II polite: '___ Sie mir helfen?' (können)", a: "Könnten", why: "K2 modal." },
      { q: "Future: 'Ich ___ morgen kommen.'", a: "werde", why: "werden + Infinitiv." },
      { q: "Genitive: 'das Auto ___ Mannes' (der)", a: "des", why: "Masc genitive → des." },
      { q: "Unreal cond: 'Wenn ich Zeit ___, würde ich reisen.' (haben K2)", a: "hätte", why: "K2 in wenn-clause." },
      { q: "Relative: 'der Mann, ___ dort steht' (Nom m)", a: "der", why: "Masc subject → der." },
      { q: "Adj (no article): '___ Wasser' (kalt, Nom n)", a: "kaltes", why: "Strong neuter: -es." },
      { q: "Superlative: 'Er läuft am ___.' (schnell)", a: "schnellsten", why: "am ...-sten." },
      { q: "Konjunktiv II direct: 'Ich ___ gern reich.' (sein)", a: "wäre", why: "sein → wäre." },
      { q: "Relative dative: 'die Frau, ___ ich helfe' (fem)", a: "der", why: "helfen=Dat fem → der." },
      { q: "Passive past: 'Das Haus ___ gebaut.' (Präteritum)", a: "wurde", why: "Past passive → wurde." },
      { q: "Reflexive: 'Ich freue ___ darauf.'", a: "mich", why: "Akk reflexive ich → mich." },
      { q: "Fix: 'Wenn ich reich bin, würde ich nicht arbeiten.'", a: "Wenn ich reich wäre, würde ich nicht arbeiten.", why: "Unreal → wäre in wenn-clause." },
    ],
    prompts: ["Write a sentence combining an adjective ending + comparative.", "Write an unreal conditional (both clauses Konjunktiv II).", "Write a sentence with a relative clause OR a passive construction."],
  },
  30: {
    title: "Full A2 Diagnostic (Goethe format)",
    rule: [
      "Mirrors the Goethe-Zertifikat A2 skills: Lesen, Hören (via reading), Schreiben, Sprechen (via self-record).",
      "Pass mark logic: ~60% overall. Today samples grammar + vocab + production across all 24 topics.",
      "There is no isolated grammar section in the real exam — it's tested through the four skills.",
      "Your score here maps to a B1-readiness report: which topics to drill first.",
      "Treat it as a real sitting: no notes, time yourself loosely (~30 min).",
    ],
    edge: "The real Goethe A2 fails you if any single module is too weak, even with a high total. Balance matters — the diagnostic flags your weakest skill, not just your average.",
    drills: [
      { q: "[Articles] ___ Freundschaft", a: "die", why: "-schaft → die." },
      { q: "[Akkusativ] Ich sehe ___ Mann. (der)", a: "den", why: "Masc Akk → den." },
      { q: "[Dativ] Ich helfe ___ Frau. (die)", a: "der", why: "helfen=Dat fem → der." },
      { q: "[Wechselpräp.] Ich lege es auf ___ Tisch. (der, Wohin)", a: "den", why: "Movement → Akk masc → den." },
      { q: "[Konjugation] er ___ (fahren)", a: "fährt", why: "a→ä." },
      { q: "[Modal] Ich ___ schwimmen. (können)", a: "kann", why: "ich kann." },
      { q: "[Trennbar] Perfekt: 'Ich habe ___' (einkaufen)", a: "eingekauft", why: "ge inside." },
      { q: "[Wortstellung] Fix: 'Morgen ich fahre weg.'", a: "Morgen fahre ich weg.", why: "Inversion after time." },
      { q: "[Perfekt] 'Wir ___ nach Berlin ___' (fahren)", a: "sind ... gefahren", why: "Movement → sein." },
      { q: "[Negation] Negate: 'Ich habe ein Auto.'", a: "Ich habe kein Auto.", why: "ein-noun → kein." },
      { q: "[weil] Join: 'Ich bleibe. Ich bin krank.'", a: "Ich bleibe, weil ich krank bin.", why: "Verb to end." },
      { q: "[Relativ] 'die Frau, ___ ich kenne' (Akk fem)", a: "die", why: "Fem Akk → die." },
      { q: "[zu-Inf] 'Ich versuche, dich ___' (anrufen)", a: "anzurufen", why: "Separable zu inside." },
      { q: "[Adjektiv] 'ein ___ Tag' (schön, Nom m)", a: "schöner", why: "Mixed masc → -er." },
      { q: "[Komparativ] 'größer ___ ich'", a: "als", why: "Comparison → als." },
      { q: "[Reflexiv] 'Ich freue ___ darauf.'", a: "mich", why: "Akk reflexive." },
      { q: "[Passiv] 'Das Auto ___ repariert.' (present)", a: "wird", why: "werden + participle." },
      { q: "[Konjunktiv II] 'Ich ___ gern Kaffee.' (haben, polite)", a: "hätte", why: "K2: hätte." },
      { q: "[Futur] 'Ich ___ morgen kommen.'", a: "werde", why: "werden + Inf." },
      { q: "[Genitiv] 'das Auto ___ Mannes' (der)", a: "des", why: "Masc genitive → des." },
    ],
    prompts: ["[Schreiben] Write a short message (3–4 sentences) inviting a friend to do something, with a reason (weil) and a time.", "[Schreiben] Describe your day yesterday in 3 sentences using Perfekt.", "[Sprechen] Write 2 sentences about your B1 goals using future (werden) and a Konjunktiv II wish — then say them aloud."],
  },
};

/* ============================ DERIVED DATA ============================ */
const TOTAL_DAYS = 30;
const PHASES = [
  { id: 1, name: "Grammatik-Sprint", days: [1, 10], color: "#FFD700", badge: "Grammar Revised", tag: "Days 1–10 · A1+A2 grammar consolidation" },
  { id: 2, name: "Satz-Intensiv", days: [11, 15], color: "#E59500", badge: "Sentence Master", tag: "Days 11–15 · sentence structure" },
  { id: 3, name: "B1-Vorschau", days: [16, 30], color: "#6BBF2A", badge: "Word Warrior", tag: "Days 16–30 · B1 preview + diagnostic" },
];
function phaseOf(day) {
  return PHASES.find((p) => day >= p.days[0] && day <= p.days[1]) || PHASES[0];
}
const THEME_LETTER = { A: "Daily life", B: "Professional life", C: "Mix" };
const IDIOMS = [
  "Übung macht den Meister. — Practice makes perfect.",
  "Aller Anfang ist schwer. — Every beginning is hard.",
  "Wer rastet, der rostet. — Who rests, rusts.",
  "Morgenstund hat Gold im Mund. — The early bird catches the worm.",
  "Es ist noch kein Meister vom Himmel gefallen. — No master has fallen from the sky.",
  "Kleinvieh macht auch Mist. — Small things add up.",
  "Wer A sagt, muss auch B sagen. — In for a penny, in for a pound.",
  "Ende gut, alles gut. — All's well that ends well.",
  "Was du heute kannst besorgen, das verschiebe nicht auf morgen. — Don't put off till tomorrow.",
  "Steter Tropfen höhlt den Stein. — Constant dripping wears the stone.",
  "Man lernt nie aus. — You never stop learning.",
  "Probieren geht über Studieren. — Trying beats studying.",
];

/* ============================ SMALL UI HELPERS ============================ */
function normalize(s) {
  return (s || "")
    .toLowerCase()
    .trim()
    .replace(/[.,!?;:]+$/g, "")
    .replace(/\s+/g, " ")
    .replace(/ß/g, "ss")
    .replace(/ä/g, "ae").replace(/ö/g, "oe").replace(/ü/g, "ue");
}
function answerMatches(input, answer) {
  const ni = normalize(input);
  if (!ni) return false;
  // answer may contain alternatives separated by " / "
  const opts = answer.split(/\s*\/\s*/).map(normalize);
  if (opts.some((o) => o === ni)) return true;
  // accept if user typed the core token of a longer answer
  if (opts.some((o) => o.includes(ni) && ni.length >= 3 && o.split(" ").includes(ni))) return true;
  return false;
}

function ProgressBar({ value, color }) {
  return (
    <div style={{ height: 8, background: "#1e1e22", borderRadius: 99, overflow: "hidden" }}>
      <div style={{ width: `${Math.min(100, value * 100)}%`, height: "100%", background: color, transition: "width .35s ease", borderRadius: 99 }} />
    </div>
  );
}

function Pill({ children, color }) {
  return (
    <span style={{ fontSize: 11, fontWeight: 700, letterSpacing: ".06em", textTransform: "uppercase", color: color || "#9a9aa2", border: `1px solid ${color ? color + "55" : "#33333a"}`, padding: "3px 9px", borderRadius: 99 }}>
      {children}
    </span>
  );
}

/* ============================ MAIN APP ============================ */
export default function App() {
  const [view, setView] = useState("home"); // home | session | vault
  const [activeDay, setActiveDay] = useState(1);

  // progress state (in-memory only)
  const [completedDays, setCompletedDays] = useState({}); // {day: {grammarScore, vocabLearned}}
  const [wordsLearned, setWordsLearned] = useState(0);
  const [grammarDone, setGrammarDone] = useState(0); // count of grammar topics finished
  const [streak, setStreak] = useState(0);
  const [diagnostic, setDiagnostic] = useState(null);

  const grammarTopicsTotal = 24; // Days 1-10 (10) + 11-15 (5) + 16-29 mapped... we count finished grammar blocks days 1-29
  const earnedBadges = PHASES.filter((p) => {
    for (let d = p.days[0]; d <= p.days[1]; d++) if (!completedDays[d]) return false;
    return true;
  }).map((p) => p.badge);

  function completeDay(day, payload) {
    setCompletedDays((prev) => {
      const next = { ...prev, [day]: payload };
      return next;
    });
    setWordsLearned((w) => w + (payload.vocabLearned || 0));
    setGrammarDone((g) => g + 1);
    setStreak((s) => s + 1);
    if (payload.diagnostic) setDiagnostic(payload.diagnostic);
  }

  const nextDay = useMemo(() => {
    for (let d = 1; d <= TOTAL_DAYS; d++) if (!completedDays[d]) return d;
    return TOTAL_DAYS;
  }, [completedDays]);

  return (
    <div style={{ minHeight: "100vh", background: "#0c0c0e", color: "#ECECEE", fontFamily: "'Inter', system-ui, sans-serif" }}>
      <style>{`
        * { box-sizing: border-box; }
        button { font-family: inherit; cursor: pointer; }
        input { font-family: inherit; }
        ::selection { background: #FFD70055; }
        @keyframes pop { 0%{transform:scale(.96);opacity:0} 100%{transform:scale(1);opacity:1} }
        .card-anim { animation: pop .25s ease; }
        .flagbar { height:4px; background:linear-gradient(90deg,#111 0 33%,#D00 33% 66%,#FFD700 66% 100%); }
      `}</style>
      <div className="flagbar" />

      <Header view={view} setView={setView} wordsLearned={wordsLearned} grammarDone={grammarDone} grammarTopicsTotal={grammarTopicsTotal} streak={streak} />

      {view === "home" && (
        <Home
          completedDays={completedDays}
          nextDay={nextDay}
          wordsLearned={wordsLearned}
          grammarDone={grammarDone}
          grammarTopicsTotal={grammarTopicsTotal}
          streak={streak}
          earnedBadges={earnedBadges}
          diagnostic={diagnostic}
          onStart={(d) => { setActiveDay(d); setView("session"); }}
          onVault={() => setView("vault")}
        />
      )}
      {view === "session" && (
        <Session
          day={activeDay}
          onExit={() => setView("home")}
          onComplete={(payload) => { completeDay(activeDay, payload); setView("home"); }}
          alreadyDone={!!completedDays[activeDay]}
        />
      )}
      {view === "vault" && <Vault onBack={() => setView("home")} />}

      <footer style={{ textAlign: "center", padding: "28px 16px 48px", color: "#55555c", fontSize: 12 }}>
        Vokabeln aus Netzwerk neu A1/A2 (Klett 2020) · Tag 30 im Goethe-A2-Format · 300 Wörter · 24 Grammatikthemen
      </footer>
    </div>
  );
}

/* ============================ HEADER ============================ */
function Header({ view, setView, wordsLearned, grammarDone, grammarTopicsTotal, streak }) {
  return (
    <header style={{ position: "sticky", top: 0, zIndex: 20, background: "rgba(12,12,14,.88)", backdropFilter: "blur(10px)", borderBottom: "1px solid #1c1c20" }}>
      <div style={{ maxWidth: 880, margin: "0 auto", padding: "14px 18px", display: "flex", alignItems: "center", gap: 14, flexWrap: "wrap" }}>
        <button onClick={() => setView("home")} style={{ background: "none", border: "none", padding: 0, display: "flex", alignItems: "center", gap: 10 }}>
          <span style={{ fontSize: 22, fontWeight: 800, letterSpacing: "-.02em", color: "#ECECEE" }}>
            30<span style={{ color: "#FFD700" }}>·</span>Tage
          </span>
          <span style={{ fontSize: 12, color: "#7a7a82", fontWeight: 600 }}>A2 → B1</span>
        </button>
        <div style={{ flex: 1 }} />
        <div style={{ display: "flex", gap: 16, alignItems: "center", fontSize: 13 }}>
          <Stat label="Wörter" value={`${wordsLearned}/300`} color="#6BBF2A" />
          <Stat label="Grammatik" value={`${Math.min(grammarDone, grammarTopicsTotal)}/${grammarTopicsTotal}`} color="#FFD700" />
          <Stat label="Streak" value={`${streak}🔥`} color="#E59500" />
          <button
            onClick={() => setView(view === "vault" ? "home" : "vault")}
            style={{ background: view === "vault" ? "#FFD70022" : "#17171b", color: view === "vault" ? "#FFD700" : "#bcbcc4", border: "1px solid #2a2a30", borderRadius: 9, padding: "7px 12px", fontWeight: 700, fontSize: 13 }}
          >
            📖 Vault
          </button>
        </div>
      </div>
    </header>
  );
}
function Stat({ label, value, color }) {
  return (
    <div style={{ textAlign: "right", lineHeight: 1.1 }}>
      <div style={{ fontWeight: 800, color }}>{value}</div>
      <div style={{ fontSize: 10, color: "#6a6a72", textTransform: "uppercase", letterSpacing: ".05em" }}>{label}</div>
    </div>
  );
}

/* ============================ HOME ============================ */
function Home({ completedDays, nextDay, wordsLearned, grammarDone, grammarTopicsTotal, streak, earnedBadges, diagnostic, onStart, onVault }) {
  const doneCount = Object.keys(completedDays).length;
  return (
    <main style={{ maxWidth: 880, margin: "0 auto", padding: "28px 18px 0" }}>
      {/* HERO */}
      <section style={{ marginBottom: 30 }}>
        <div style={{ fontSize: 12, fontWeight: 700, letterSpacing: ".14em", textTransform: "uppercase", color: "#FFD700", marginBottom: 10 }}>
          Tag {nextDay} · {phaseOf(nextDay).name}
        </div>
        <h1 style={{ fontSize: "clamp(28px,6vw,46px)", lineHeight: 1.05, margin: "0 0 14px", fontWeight: 800, letterSpacing: "-.025em" }}>
          {doneCount === 0 ? <>Konsolidiere dein Deutsch.<br /><span style={{ color: "#6BBF2A" }}>A2 fertig — auf nach B1.</span></>
            : doneCount >= TOTAL_DAYS ? <>30 Tage geschafft.<br /><span style={{ color: "#6BBF2A" }}>Du bist bereit für B1.</span></>
            : <>Weiter geht's.<br /><span style={{ color: "#FFD700" }}>{TOTAL_DAYS - doneCount} Tage bis B1-Bereitschaft.</span></>}
        </h1>
        <p style={{ color: "#9a9aa2", fontSize: 15, maxWidth: 560, lineHeight: 1.55, margin: "0 0 22px" }}>
          15–30 Minuten am Tag: Regel, Drill, Korrektur, weiter. Jeden Tag 10 neue Wörter und ein Grammatikthema — keine Anfänger-Erklärungen, nur Wiederholung mit Tempo.
        </p>
        <button
          onClick={() => onStart(nextDay)}
          style={{ background: "#FFD700", color: "#111", border: "none", borderRadius: 12, padding: "15px 26px", fontSize: 17, fontWeight: 800, letterSpacing: "-.01em", boxShadow: "0 6px 22px #FFD70033" }}
        >
          {doneCount === 0 ? "Tag 1 starten →" : doneCount >= TOTAL_DAYS ? "Tag 30 wiederholen →" : `Tag ${nextDay} starten →`}
        </button>
      </section>

      {/* PROGRESS RINGS / STATS */}
      <section style={{ display: "grid", gridTemplateColumns: "repeat(auto-fit,minmax(150px,1fr))", gap: 12, marginBottom: 26 }}>
        <StatCard big={`${wordsLearned}`} small="/ 300 Wörter" color="#6BBF2A" pct={wordsLearned / 300} />
        <StatCard big={`${Math.min(grammarDone, grammarTopicsTotal)}`} small={`/ ${grammarTopicsTotal} Grammatik`} color="#FFD700" pct={Math.min(grammarDone, grammarTopicsTotal) / grammarTopicsTotal} />
        <StatCard big={`${streak}`} small="Tage-Streak 🔥" color="#E59500" pct={streak / TOTAL_DAYS} />
        <StatCard big={`${doneCount}`} small={`/ ${TOTAL_DAYS} Tage`} color="#5B9BD5" pct={doneCount / TOTAL_DAYS} />
      </section>

      {/* BADGES */}
      <section style={{ display: "flex", gap: 10, flexWrap: "wrap", marginBottom: 28 }}>
        {PHASES.map((p) => {
          const earned = earnedBadges.includes(p.badge);
          return (
            <div key={p.id} style={{ flex: "1 1 200px", border: `1px solid ${earned ? p.color + "66" : "#222228"}`, background: earned ? p.color + "12" : "#131316", borderRadius: 12, padding: "13px 15px", opacity: earned ? 1 : 0.7 }}>
              <div style={{ display: "flex", alignItems: "center", gap: 8, marginBottom: 4 }}>
                <span style={{ fontSize: 17 }}>{earned ? "✓" : "○"}</span>
                <span style={{ fontWeight: 800, color: earned ? p.color : "#cfcfd6", fontSize: 14 }}>{p.badge}</span>
              </div>
              <div style={{ fontSize: 11.5, color: "#7a7a82" }}>{p.tag}</div>
            </div>
          );
        })}
      </section>

      {/* DIAGNOSTIC REPORT (after day 30) */}
      {diagnostic && (
        <section style={{ border: "1px solid #6BBF2A55", background: "#6BBF2A10", borderRadius: 14, padding: 20, marginBottom: 28 }}>
          <h3 style={{ margin: "0 0 8px", color: "#6BBF2A", fontSize: 18 }}>🎓 B1-Bereitschaftsbericht</h3>
          <p style={{ margin: "0 0 12px", fontSize: 14, color: "#cfcfd6" }}>
            Diagnose-Score: <b style={{ color: "#fff" }}>{diagnostic.score}/{diagnostic.total}</b> ({Math.round((diagnostic.score / diagnostic.total) * 100)}%).{" "}
            {diagnostic.score / diagnostic.total >= 0.6 ? "Bestanden — du bist bereit, mit B1 zu beginnen." : "Noch unter 60% — wiederhole die markierten Themen."}
          </p>
          <div style={{ fontSize: 13, color: "#9a9aa2" }}>
            Schwächstes Thema zum Wiederholen: <b style={{ color: "#E59500" }}>{diagnostic.weakest}</b>
          </div>
        </section>
      )}

      {/* DAY GRID */}
      <section style={{ marginBottom: 36 }}>
        <div style={{ display: "flex", alignItems: "baseline", justifyContent: "space-between", marginBottom: 14 }}>
          <h2 style={{ fontSize: 18, fontWeight: 800, margin: 0 }}>Der 30-Tage-Plan</h2>
          <button onClick={onVault} style={{ background: "none", border: "none", color: "#FFD700", fontWeight: 700, fontSize: 13 }}>Grammatik-Vault →</button>
        </div>
        {PHASES.map((p) => (
          <div key={p.id} style={{ marginBottom: 18 }}>
            <div style={{ display: "flex", alignItems: "center", gap: 8, marginBottom: 9 }}>
              <span style={{ width: 9, height: 9, borderRadius: 99, background: p.color }} />
              <span style={{ fontWeight: 700, fontSize: 13, color: p.color }}>{p.name}</span>
              <span style={{ fontSize: 12, color: "#66666e" }}>{p.tag}</span>
            </div>
            <div style={{ display: "grid", gridTemplateColumns: "repeat(auto-fill,minmax(86px,1fr))", gap: 8 }}>
              {Array.from({ length: p.days[1] - p.days[0] + 1 }, (_, i) => p.days[0] + i).map((d) => {
                const done = !!completedDays[d];
                const isNext = d === nextDay;
                const g = GRAMMAR[d];
                return (
                  <button
                    key={d}
                    onClick={() => onStart(d)}
                    style={{
                      textAlign: "left", borderRadius: 10, padding: "9px 10px",
                      border: `1px solid ${isNext ? p.color : done ? p.color + "44" : "#26262c"}`,
                      background: done ? p.color + "16" : isNext ? p.color + "10" : "#131316",
                      color: "#ECECEE", position: "relative", minHeight: 64,
                    }}
                  >
                    <div style={{ fontSize: 11, color: done ? p.color : "#7a7a82", fontWeight: 700 }}>
                      Tag {d} {done ? "✓" : isNext ? "▶" : ""}
                    </div>
                    <div style={{ fontSize: 11.5, color: "#bcbcc4", marginTop: 3, lineHeight: 1.25 }}>{g.title}</div>
                  </button>
                );
              })}
            </div>
          </div>
        ))}
      </section>
    </main>
  );
}
function StatCard({ big, small, color, pct }) {
  return (
    <div style={{ background: "#131316", border: "1px solid #222228", borderRadius: 12, padding: "14px 15px" }}>
      <div style={{ fontSize: 26, fontWeight: 800, color, lineHeight: 1 }}>{big}</div>
      <div style={{ fontSize: 12, color: "#8a8a92", margin: "3px 0 9px" }}>{small}</div>
      <ProgressBar value={pct} color={color} />
    </div>
  );
}

/* ============================ SESSION ============================ */
const STEPS = ["warmup", "theme", "grammar", "challenge", "vocab", "say", "summary"];

function Session({ day, onExit, onComplete }) {
  const g = GRAMMAR[day];
  const vocab = WORD_BANK[day];
  const prevVocab = WORD_BANK[day - 1];
  const [step, setStep] = useState(day === 1 ? "theme" : "warmup"); // skip warmup on day 1
  const [grammarScore, setGrammarScore] = useState(0);

  const stepIndex = STEPS.indexOf(step);
  const progress = (stepIndex + 1) / STEPS.length;

  function go(next) { setStep(next); window.scrollTo({ top: 0, behavior: "smooth" }); }

  return (
    <main style={{ maxWidth: 720, margin: "0 auto", padding: "20px 18px 0" }}>
      {/* session header */}
      <div style={{ display: "flex", alignItems: "center", gap: 12, marginBottom: 14 }}>
        <button onClick={onExit} style={{ background: "#17171b", border: "1px solid #2a2a30", color: "#bcbcc4", borderRadius: 9, padding: "7px 12px", fontWeight: 700, fontSize: 13 }}>← Beenden</button>
        <div style={{ flex: 1 }}>
          <div style={{ fontSize: 12, color: phaseOf(day).color, fontWeight: 700 }}>Tag {day} · {g.title}</div>
        </div>
        <span style={{ fontSize: 12, color: "#7a7a82" }}>{stepIndex + 1}/{STEPS.length}</span>
      </div>
      <div style={{ marginBottom: 24 }}><ProgressBar value={progress} color={phaseOf(day).color} /></div>

      {step === "warmup" && <Warmup prevVocab={prevVocab} day={day} onNext={() => go("theme")} />}
      {step === "theme" && <ThemePicker vocab={vocab} onNext={() => go("grammar")} />}
      {step === "grammar" && <GrammarBlock g={g} day={day} onScore={setGrammarScore} onNext={() => go("challenge")} />}
      {step === "challenge" && <SentenceChallenge prompts={g.prompts} title="Satz-Challenge" subtitle="Schreib deine eigenen Sätze mit der heutigen Grammatik." onNext={() => go("vocab")} />}
      {step === "vocab" && <VocabBlock vocab={vocab} onNext={() => go("say")} />}
      {step === "say" && <SayItBlock vocab={vocab} onNext={() => go("summary")} />}
      {step === "summary" && (
        <Summary
          day={day} g={g} vocab={vocab} grammarScore={grammarScore}
          onComplete={onComplete}
        />
      )}
    </main>
  );
}

/* ---------- WARM-UP: flashcards of yesterday's words ---------- */
function Warmup({ prevVocab, day, onNext }) {
  const cards = prevVocab ? prevVocab.words : [];
  const [i, setI] = useState(0);
  const [flipped, setFlipped] = useState(false);
  if (!cards.length) { onNext(); return null; }
  const c = cards[i];
  const last = i === cards.length - 1;
  return (
    <div className="card-anim">
      <SectionTitle n="①" title="Warm-up" sub={`Gestrige Wörter (Tag ${day - 1}) — antippen zum Umdrehen`} />
      <div
        onClick={() => setFlipped((f) => !f)}
        style={{ background: "#15151a", border: "1px solid #2a2a30", borderRadius: 16, padding: "38px 22px", textAlign: "center", minHeight: 168, display: "flex", flexDirection: "column", justifyContent: "center", cursor: "pointer", userSelect: "none" }}
      >
        {!flipped ? (
          <div style={{ fontSize: 26, fontWeight: 800, color: "#ECECEE" }}>{c.de}</div>
        ) : (
          <>
            <div style={{ fontSize: 22, fontWeight: 700, color: "#6BBF2A", marginBottom: 8 }}>{c.en}</div>
            <div style={{ fontSize: 14, color: "#9a9aa2", fontStyle: "italic" }}>{c.ex}</div>
            <div style={{ fontSize: 13, color: "#E59500", marginTop: 8 }}>{c.ph}</div>
          </>
        )}
        <div style={{ fontSize: 11, color: "#5a5a62", marginTop: 18 }}>{flipped ? "Tap zum Zurückdrehen" : "Tap für Bedeutung"}</div>
      </div>
      <div style={{ display: "flex", justifyContent: "space-between", alignItems: "center", marginTop: 16 }}>
        <span style={{ fontSize: 13, color: "#7a7a82" }}>{i + 1} / {cards.length}</span>
        <div style={{ display: "flex", gap: 10 }}>
          {i > 0 && <GhostBtn onClick={() => { setI(i - 1); setFlipped(false); }}>Zurück</GhostBtn>}
          {!last ? (
            <PrimaryBtn onClick={() => { setI(i + 1); setFlipped(false); }} color={phaseOf(day).color}>Nächstes</PrimaryBtn>
          ) : (
            <PrimaryBtn onClick={onNext} color={phaseOf(day).color}>Weiter zur Grammatik →</PrimaryBtn>
          )}
        </div>
      </div>
    </div>
  );
}

/* ---------- THEME PICKER ---------- */
function ThemePicker({ vocab, onNext }) {
  const [picked, setPicked] = useState(null);
  const options = [
    { k: "A", label: "Daily life", desc: "Alltag, Familie, Wohnen, Essen" },
    { k: "B", label: "Professional life", desc: "Arbeit, Büro, Bewerbung, Termine" },
    { k: "C", label: "Mix", desc: "Quer durch alle Themen" },
  ];
  const todays = vocab.theme;
  return (
    <div className="card-anim">
      <SectionTitle n="②" title="Wähle deinen Fokus" sub="Die heutigen 10 Wörter gehören zu einem Thema. Rate zuerst — dann wird es aufgedeckt." />
      <div style={{ display: "grid", gap: 10 }}>
        {options.map((o) => {
          const isPick = picked === o.k;
          const reveal = picked !== null;
          const correct = o.label === todays;
          return (
            <button
              key={o.k}
              disabled={reveal}
              onClick={() => setPicked(o.k)}
              style={{
                textAlign: "left", padding: "15px 16px", borderRadius: 12,
                border: `1px solid ${reveal ? (correct ? "#6BBF2A" : isPick ? "#D0444466" : "#26262c") : "#2a2a30"}`,
                background: reveal ? (correct ? "#6BBF2A14" : "#131316") : "#15151a",
                color: "#ECECEE",
              }}
            >
              <div style={{ display: "flex", justifyContent: "space-between", alignItems: "center" }}>
                <span style={{ fontWeight: 800, fontSize: 16 }}>{o.label}</span>
                {reveal && correct && <span style={{ color: "#6BBF2A", fontWeight: 800 }}>✓ heute</span>}
              </div>
              <div style={{ fontSize: 13, color: "#8a8a92", marginTop: 3 }}>{o.desc}</div>
            </button>
          );
        })}
      </div>
      {picked !== null && (
        <div style={{ marginTop: 18, textAlign: "right" }}>
          <PrimaryBtn onClick={onNext} color={phaseOf(0).color}>Los geht's →</PrimaryBtn>
        </div>
      )}
    </div>
  );
}

/* ---------- GRAMMAR BLOCK: rule card + drills ---------- */
function GrammarBlock({ g, day, onScore, onNext }) {
  const [phase, setPhase] = useState("rule"); // rule | drill
  const [i, setI] = useState(0);
  const [input, setInput] = useState("");
  const [result, setResult] = useState(null); // null | 'right' | 'wrong'
  const [score, setScore] = useState(0);
  const inputRef = useRef(null);
  const color = phaseOf(day).color;
  const drills = g.drills;

  useEffect(() => { if (phase === "drill" && inputRef.current) inputRef.current.focus(); }, [phase, i]);

  function check() {
    if (result) { advance(); return; }
    const ok = answerMatches(input, drills[i].a);
    setResult(ok ? "right" : "wrong");
    if (ok) setScore((s) => s + 1);
  }
  function advance() {
    if (i === drills.length - 1) { onScore(score); onNext(); return; }
    setI(i + 1); setInput(""); setResult(null);
  }
  function onKey(e) { if (e.key === "Enter") check(); }

  if (phase === "rule") {
    return (
      <div className="card-anim">
        <SectionTitle n="③" title={g.title} sub="Die Regel — kurz und direkt." />
        <div style={{ background: "#15151a", border: `1px solid ${color}44`, borderRadius: 14, padding: "18px 18px 6px" }}>
          {g.rule.map((line, idx) => (
            <div key={idx} style={{ display: "flex", gap: 10, marginBottom: 12 }}>
              <span style={{ color, fontWeight: 800, fontSize: 13, minWidth: 16 }}>{idx + 1}.</span>
              <span style={{ fontSize: 14.5, lineHeight: 1.5, color: "#dcdce2" }}>{line}</span>
            </div>
          ))}
        </div>
        <div style={{ background: "#E5950012", border: "1px solid #E5950044", borderRadius: 12, padding: "13px 15px", marginTop: 12 }}>
          <div style={{ fontSize: 11, fontWeight: 800, letterSpacing: ".08em", textTransform: "uppercase", color: "#E59500", marginBottom: 5 }}>⚠ Häufigster Fehler</div>
          <div style={{ fontSize: 14, lineHeight: 1.5, color: "#dcdce2" }}>{g.edge}</div>
        </div>
        <div style={{ marginTop: 18, textAlign: "right" }}>
          <PrimaryBtn onClick={() => setPhase("drill")} color={color}>{drills.length} Drills starten →</PrimaryBtn>
        </div>
      </div>
    );
  }

  const d = drills[i];
  return (
    <div className="card-anim">
      <SectionTitle n="③" title={`${g.title} · Drill`} sub={`Frage ${i + 1} von ${drills.length} · Score ${score}`} />
      <div style={{ marginBottom: 14 }}><ProgressBar value={(i + (result ? 1 : 0)) / drills.length} color={color} /></div>
      <div style={{ background: "#15151a", border: "1px solid #2a2a30", borderRadius: 14, padding: "20px 18px" }}>
        <div style={{ fontSize: 18, fontWeight: 700, lineHeight: 1.4, color: "#fff", marginBottom: 16 }}>{d.q}</div>
        <input
          ref={inputRef}
          value={input}
          onChange={(e) => setInput(e.target.value)}
          onKeyDown={onKey}
          disabled={!!result}
          placeholder="Deine Antwort…"
          style={{
            width: "100%", padding: "13px 14px", fontSize: 16, borderRadius: 10,
            background: "#0e0e11", color: "#fff",
            border: `1px solid ${result === "right" ? "#6BBF2A" : result === "wrong" ? "#D04444" : "#33333a"}`,
            outline: "none",
          }}
        />
        {result && (
          <div className="card-anim" style={{ marginTop: 14, padding: "12px 14px", borderRadius: 10, background: result === "right" ? "#6BBF2A14" : "#D0444414", border: `1px solid ${result === "right" ? "#6BBF2A55" : "#D0444455"}` }}>
            <div style={{ fontWeight: 800, color: result === "right" ? "#6BBF2A" : "#ff8080", marginBottom: result === "right" ? 0 : 6 }}>
              {result === "right" ? "✓ Richtig!" : <>✗ Richtig wäre: <span style={{ color: "#fff" }}>{d.a}</span></>}
            </div>
            <div style={{ fontSize: 13.5, color: "#bcbcc4", lineHeight: 1.45 }}>{d.why}</div>
          </div>
        )}
      </div>
      <div style={{ marginTop: 16, textAlign: "right" }}>
        <PrimaryBtn onClick={check} color={color}>
          {!result ? "Prüfen" : i === drills.length - 1 ? "Zur Satz-Challenge →" : "Nächste Frage →"}
        </PrimaryBtn>
      </div>
    </div>
  );
}

/* ---------- SENTENCE CHALLENGE (free production, self-checked) ---------- */
function SentenceChallenge({ prompts, title, subtitle, onNext }) {
  const [answers, setAnswers] = useState(prompts.map(() => ""));
  const filled = answers.filter((a) => a.trim().length > 3).length;
  return (
    <div className="card-anim">
      <SectionTitle n="④" title={title} sub={subtitle} />
      <div style={{ display: "grid", gap: 14 }}>
        {prompts.map((p, idx) => (
          <div key={idx} style={{ background: "#15151a", border: "1px solid #2a2a30", borderRadius: 12, padding: "14px 15px" }}>
            <div style={{ fontSize: 14, color: "#dcdce2", marginBottom: 9, lineHeight: 1.45 }}>
              <span style={{ color: "#FFD700", fontWeight: 800, marginRight: 6 }}>{idx + 1}.</span>{p}
            </div>
            <textarea
              value={answers[idx]}
              onChange={(e) => setAnswers((a) => a.map((x, j) => (j === idx ? e.target.value : x)))}
              placeholder="Schreib deinen Satz…"
              rows={2}
              style={{ width: "100%", padding: "11px 12px", fontSize: 15, borderRadius: 9, background: "#0e0e11", color: "#fff", border: "1px solid #33333a", outline: "none", resize: "vertical" }}
            />
          </div>
        ))}
      </div>
      <div style={{ background: "#5B9BD512", border: "1px solid #5B9BD544", borderRadius: 10, padding: "11px 14px", marginTop: 14, fontSize: 13, color: "#bcbcc4" }}>
        💡 Produktion ist Selbstkontrolle: vergleiche deine Sätze mit der Regel oben. Sind Verb-Position und Endungen korrekt?
      </div>
      <div style={{ marginTop: 16, display: "flex", justifyContent: "space-between", alignItems: "center" }}>
        <span style={{ fontSize: 13, color: "#7a7a82" }}>{filled}/{prompts.length} geschrieben</span>
        <PrimaryBtn onClick={onNext} color="#FFD700">Weiter zu den Wörtern →</PrimaryBtn>
      </div>
    </div>
  );
}

/* ---------- VOCAB BLOCK: 10 words + per-word sentence challenge ---------- */
function VocabBlock({ vocab, onNext }) {
  const words = vocab.words;
  const [i, setI] = useState(0);
  const [revealed, setRevealed] = useState(false);
  const [sentence, setSentence] = useState("");
  const w = words[i];
  const last = i === words.length - 1;
  function next() {
    if (last) { onNext(); return; }
    setI(i + 1); setRevealed(false); setSentence("");
  }
  return (
    <div className="card-anim">
      <SectionTitle n="⑤" title={`Wörter des Tages · ${THEME_LETTER[vocab.theme] || vocab.theme}`} sub={`Wort ${i + 1} von ${words.length}`} />
      <div style={{ marginBottom: 14 }}><ProgressBar value={(i + 1) / words.length} color="#6BBF2A" /></div>
      <div style={{ background: "#15151a", border: "1px solid #2a2a30", borderRadius: 14, padding: "20px 18px" }}>
        <div style={{ display: "flex", justifyContent: "space-between", alignItems: "flex-start", gap: 12 }}>
          <div style={{ fontSize: 24, fontWeight: 800, color: "#fff" }}>{w.de}</div>
          <span style={{ fontSize: 13, color: "#E59500", whiteSpace: "nowrap" }}>{w.ph}</span>
        </div>
        {!revealed ? (
          <button onClick={() => setRevealed(true)} style={{ marginTop: 16, background: "#1d1d22", border: "1px solid #33333a", color: "#9a9aa2", borderRadius: 9, padding: "10px 14px", fontWeight: 600, width: "100%" }}>
            Bedeutung & Beispiel zeigen
          </button>
        ) : (
          <div className="card-anim" style={{ marginTop: 14 }}>
            <div style={{ fontSize: 18, fontWeight: 700, color: "#6BBF2A", marginBottom: 8 }}>{w.en}</div>
            <div style={{ fontSize: 15, color: "#cfcfd6", fontStyle: "italic", lineHeight: 1.5 }}>„{w.ex}“</div>
          </div>
        )}
      </div>

      {revealed && (
        <div className="card-anim" style={{ background: "#15151a", border: "1px solid #2a2a30", borderRadius: 12, padding: "14px 15px", marginTop: 12 }}>
          <div style={{ fontSize: 13, color: "#9a9aa2", marginBottom: 8 }}>Schreib einen eigenen Satz mit <b style={{ color: "#fff" }}>{w.de.replace(/,.*$/, "")}</b>:</div>
          <input
            value={sentence}
            onChange={(e) => setSentence(e.target.value)}
            placeholder="Dein Satz…"
            style={{ width: "100%", padding: "11px 12px", fontSize: 15, borderRadius: 9, background: "#0e0e11", color: "#fff", border: "1px solid #33333a", outline: "none" }}
          />
        </div>
      )}

      <div style={{ marginTop: 16, display: "flex", justifyContent: "space-between", alignItems: "center" }}>
        {i > 0 ? <GhostBtn onClick={() => { setI(i - 1); setRevealed(true); setSentence(""); }}>Zurück</GhostBtn> : <span />}
        <PrimaryBtn onClick={next} color="#6BBF2A">{last ? "Aussprache-Runde →" : "Nächstes Wort →"}</PrimaryBtn>
      </div>
    </div>
  );
}

/* ---------- SAY IT: pronunciation cards ---------- */
function SayItBlock({ vocab, onNext }) {
  const words = vocab.words;
  return (
    <div className="card-anim">
      <SectionTitle n="⑥" title="SAY IT — Aussprache" sub="Sprich jedes Wort laut. Achte auf Betonung und Umlaute." />
      <div style={{ display: "grid", gap: 8 }}>
        {words.map((w, idx) => (
          <div key={idx} style={{ display: "flex", alignItems: "center", gap: 12, background: "#15151a", border: "1px solid #26262c", borderRadius: 10, padding: "11px 14px" }}>
            <span style={{ fontSize: 15, fontWeight: 700, color: "#fff", flex: 1 }}>{w.de.replace(/,.*$/, "")}</span>
            <span style={{ fontSize: 14, color: "#E59500", fontFamily: "ui-monospace, monospace" }}>{w.ph}</span>
            <span style={{ fontSize: 12, color: "#6a6a72" }}>{w.en}</span>
          </div>
        ))}
      </div>
      <div style={{ marginTop: 18, textAlign: "right" }}>
        <PrimaryBtn onClick={onNext} color="#E59500">Tag abschließen →</PrimaryBtn>
      </div>
    </div>
  );
}

/* ---------- SUMMARY ---------- */
function Summary({ day, g, vocab, grammarScore, onComplete }) {
  const idiom = IDIOMS[day % IDIOMS.length];
  const nextG = GRAMMAR[day + 1];
  const isDiagnostic = day === 30;
  // For day 30, grammarScore counts as the diagnostic score across 20 questions.
  const diagnostic = isDiagnostic
    ? { score: grammarScore, total: g.drills.length, weakest: weakestFromDay30(grammarScore, g.drills.length) }
    : null;
  return (
    <div className="card-anim">
      <SectionTitle n="⑦" title={isDiagnostic ? "Diagnose abgeschlossen" : "Tag geschafft"} sub={isDiagnostic ? "Dein B1-Bereitschaftsbericht" : "Zusammenfassung"} />
      <div style={{ background: "linear-gradient(135deg,#15151a,#101013)", border: `1px solid ${phaseOf(day).color}44`, borderRadius: 16, padding: "22px 20px", textAlign: "center", marginBottom: 16 }}>
        <div style={{ fontSize: 40, marginBottom: 6 }}>{isDiagnostic ? "🎓" : "✓"}</div>
        <div style={{ fontSize: 20, fontWeight: 800, color: "#fff", marginBottom: 4 }}>Tag {day} · {g.title}</div>
        <div style={{ fontSize: 14, color: "#9a9aa2" }}>
          Grammatik-Drills: <b style={{ color: "#FFD700" }}>{grammarScore}/{g.drills.length}</b> · Neue Wörter: <b style={{ color: "#6BBF2A" }}>+{vocab.words.length}</b>
        </div>
      </div>

      {isDiagnostic && (
        <div style={{ background: diagnostic.score / diagnostic.total >= 0.6 ? "#6BBF2A12" : "#E5950012", border: `1px solid ${diagnostic.score / diagnostic.total >= 0.6 ? "#6BBF2A55" : "#E5950055"}`, borderRadius: 14, padding: 18, marginBottom: 16 }}>
          <div style={{ fontSize: 15, lineHeight: 1.55, color: "#dcdce2" }}>
            {diagnostic.score / diagnostic.total >= 0.6
              ? <>Du hast <b style={{ color: "#6BBF2A" }}>{Math.round((diagnostic.score / diagnostic.total) * 100)}%</b> erreicht — über der 60%-Schwelle des Goethe-A2. Du bist bereit, mit B1 zu starten. 🚀</>
              : <>Du hast <b style={{ color: "#E59500" }}>{Math.round((diagnostic.score / diagnostic.total) * 100)}%</b> erreicht — noch unter 60%. Wiederhole zuerst: <b style={{ color: "#fff" }}>{diagnostic.weakest}</b>.</>}
          </div>
        </div>
      )}

      <div style={{ background: "#15151a", border: "1px solid #26262c", borderRadius: 12, padding: "14px 16px", marginBottom: 14 }}>
        <div style={{ fontSize: 11, fontWeight: 800, letterSpacing: ".08em", textTransform: "uppercase", color: "#E59500", marginBottom: 6 }}>Redewendung des Tages</div>
        <div style={{ fontSize: 15, color: "#dcdce2", lineHeight: 1.5 }}>{idiom}</div>
      </div>

      {nextG && (
        <div style={{ background: "#15151a", border: "1px solid #26262c", borderRadius: 12, padding: "14px 16px", marginBottom: 18 }}>
          <div style={{ fontSize: 11, fontWeight: 800, letterSpacing: ".08em", textTransform: "uppercase", color: "#5B9BD5", marginBottom: 6 }}>Morgen · Tag {day + 1}</div>
          <div style={{ fontSize: 15, color: "#dcdce2" }}>{nextG.title}</div>
        </div>
      )}

      <button
        onClick={() => onComplete({ grammarScore, vocabLearned: vocab.words.length, diagnostic })}
        style={{ width: "100%", background: phaseOf(day).color, color: "#111", border: "none", borderRadius: 12, padding: "15px", fontSize: 16, fontWeight: 800 }}
      >
        {day === TOTAL_DAYS ? "Plan abschließen ✓" : "Tag speichern & zurück →"}
      </button>
    </div>
  );
}
function weakestFromDay30(score, total) {
  // simple heuristic: if not perfect, point to most error-prone classic topics
  const pct = score / total;
  if (pct >= 0.9) return "Konjunktiv II (Feinschliff)";
  if (pct >= 0.75) return "Adjektivendungen & Genitiv";
  if (pct >= 0.55) return "Nebensätze & Wortstellung";
  return "Kasus (Akkusativ/Dativ) — Tag 2 & 3";
}

/* ============================ GRAMMAR VAULT ============================ */
function Vault({ onBack }) {
  const [tab, setTab] = useState("rules");
  const tabs = [
    { k: "rules", label: "Alle Regeln" },
    { k: "articles", label: "Artikel-Tabellen" },
    { k: "preps", label: "Präpositionen" },
    { k: "verbs", label: "Verben & Partizipien" },
    { k: "connectors", label: "Konnektoren" },
  ];
  return (
    <main style={{ maxWidth: 880, margin: "0 auto", padding: "22px 18px 0" }}>
      <div style={{ display: "flex", alignItems: "center", gap: 12, marginBottom: 16 }}>
        <button onClick={onBack} style={{ background: "#17171b", border: "1px solid #2a2a30", color: "#bcbcc4", borderRadius: 9, padding: "7px 12px", fontWeight: 700, fontSize: 13 }}>← Home</button>
        <h2 style={{ margin: 0, fontSize: 22, fontWeight: 800 }}>📖 Grammatik-Vault</h2>
      </div>
      <div style={{ display: "flex", gap: 8, flexWrap: "wrap", marginBottom: 20 }}>
        {tabs.map((t) => (
          <button key={t.k} onClick={() => setTab(t.k)} style={{ background: tab === t.k ? "#FFD700" : "#17171b", color: tab === t.k ? "#111" : "#bcbcc4", border: "1px solid " + (tab === t.k ? "#FFD700" : "#2a2a30"), borderRadius: 9, padding: "8px 13px", fontWeight: 700, fontSize: 13 }}>{t.label}</button>
        ))}
      </div>

      {tab === "rules" && (
        <div style={{ display: "grid", gap: 10 }}>
          {Object.entries(GRAMMAR).map(([d, g]) => (
            <details key={d} style={{ background: "#131316", border: "1px solid #222228", borderRadius: 12, padding: "13px 16px" }}>
              <summary style={{ cursor: "pointer", fontWeight: 700, color: phaseOf(+d).color, fontSize: 14.5 }}>
                Tag {d} · {g.title}
              </summary>
              <div style={{ marginTop: 12 }}>
                {g.rule.map((line, i) => (
                  <div key={i} style={{ display: "flex", gap: 8, marginBottom: 8, fontSize: 13.5, color: "#cfcfd6", lineHeight: 1.5 }}>
                    <span style={{ color: phaseOf(+d).color, fontWeight: 800 }}>{i + 1}.</span><span>{line}</span>
                  </div>
                ))}
                <div style={{ fontSize: 12.5, color: "#E59500", marginTop: 8, lineHeight: 1.5 }}><b>⚠ </b>{g.edge}</div>
              </div>
            </details>
          ))}
        </div>
      )}

      {tab === "articles" && <ArticleTables />}
      {tab === "preps" && <PrepLists />}
      {tab === "verbs" && <VerbTable />}
      {tab === "connectors" && <ConnectorTable />}
    </main>
  );
}

function VaultTable({ title, head, rows, color = "#FFD700" }) {
  return (
    <div style={{ background: "#131316", border: "1px solid #222228", borderRadius: 12, padding: "16px 16px", marginBottom: 16, overflowX: "auto" }}>
      <h3 style={{ margin: "0 0 12px", fontSize: 16, color }}>{title}</h3>
      <table style={{ width: "100%", borderCollapse: "collapse", fontSize: 13.5, minWidth: 360 }}>
        <thead>
          <tr>{head.map((h, i) => <th key={i} style={{ textAlign: "left", padding: "7px 9px", color: "#8a8a92", borderBottom: "1px solid #2a2a30", fontWeight: 700, whiteSpace: "nowrap" }}>{h}</th>)}</tr>
        </thead>
        <tbody>
          {rows.map((r, i) => (
            <tr key={i}>{r.map((c, j) => <td key={j} style={{ padding: "7px 9px", borderBottom: "1px solid #1c1c20", color: j === 0 ? "#fff" : "#cfcfd6", fontWeight: j === 0 ? 700 : 400 }}>{c}</td>)}</tr>
          ))}
        </tbody>
      </table>
    </div>
  );
}

function ArticleTables() {
  return (
    <>
      <VaultTable title="Bestimmter Artikel (der/die/das)" head={["Kasus", "maskulin", "feminin", "neutral", "Plural"]} rows={[
        ["Nominativ", "der", "die", "das", "die"],
        ["Akkusativ", "den", "die", "das", "die"],
        ["Dativ", "dem", "der", "dem", "den (+n)"],
        ["Genitiv", "des (+s)", "der", "des (+s)", "der"],
      ]} color="#FFD700" />
      <VaultTable title="Unbestimmter Artikel (ein/kein/mein)" head={["Kasus", "maskulin", "feminin", "neutral", "Plural (kein)"]} rows={[
        ["Nominativ", "ein", "eine", "ein", "keine"],
        ["Akkusativ", "einen", "eine", "ein", "keine"],
        ["Dativ", "einem", "einer", "einem", "keinen"],
        ["Genitiv", "eines", "einer", "eines", "keiner"],
      ]} color="#6BBF2A" />
      <VaultTable title="Adjektivendungen nach 'der' (schwach)" head={["Kasus", "m", "f", "n", "Pl"]} rows={[
        ["Nom", "-e", "-e", "-e", "-en"],
        ["Akk", "-en", "-e", "-e", "-en"],
        ["Dat", "-en", "-en", "-en", "-en"],
        ["Gen", "-en", "-en", "-en", "-en"],
      ]} color="#E59500" />
      <VaultTable title="Adjektivendungen nach 'ein' (gemischt)" head={["Kasus", "m", "f", "n", "Pl"]} rows={[
        ["Nom", "-er", "-e", "-es", "-en"],
        ["Akk", "-en", "-e", "-es", "-en"],
        ["Dat", "-en", "-en", "-en", "-en"],
        ["Gen", "-en", "-en", "-en", "-en"],
      ]} color="#5B9BD5" />
      <VaultTable title="Relativpronomen" head={["Kasus", "m", "f", "n", "Pl"]} rows={[
        ["Nom", "der", "die", "das", "die"],
        ["Akk", "den", "die", "das", "die"],
        ["Dat", "dem", "der", "dem", "denen"],
        ["Gen", "dessen", "deren", "dessen", "deren"],
      ]} color="#FFD700" />
    </>
  );
}

function PrepLists() {
  return (
    <>
      <VaultTable title="Akkusativ-Präpositionen" head={["Präposition", "Bedeutung"]} rows={[
        ["durch", "through"], ["für", "for"], ["gegen", "against"], ["ohne", "without"], ["um", "around / at"], ["bis", "until"], ["entlang", "along"],
      ]} color="#6BBF2A" />
      <VaultTable title="Dativ-Präpositionen" head={["Präposition", "Bedeutung"]} rows={[
        ["aus", "out of / from"], ["bei", "at / near"], ["mit", "with"], ["nach", "to / after"], ["seit", "since / for"], ["von", "from / by"], ["zu", "to"], ["gegenüber", "opposite"],
      ]} color="#FFD700" />
      <VaultTable title="Wechselpräpositionen (Akk=Wohin / Dat=Wo)" head={["Präposition", "Bedeutung"]} rows={[
        ["an", "on (vertical) / at"], ["auf", "on (horizontal)"], ["hinter", "behind"], ["in", "in / into"], ["neben", "next to"], ["über", "over / above"], ["unter", "under"], ["vor", "in front of"], ["zwischen", "between"],
      ]} color="#E59500" />
      <VaultTable title="Genitiv-Präpositionen" head={["Präposition", "Bedeutung"]} rows={[
        ["wegen", "because of"], ["während", "during"], ["trotz", "despite"], ["(an)statt", "instead of"],
      ]} color="#5B9BD5" />
    </>
  );
}

function VerbTable() {
  return (
    <>
      <VaultTable title="Wichtige unregelmäßige Verben (Perfekt)" head={["Infinitiv", "er-Form", "Partizip II", "Hilfsverb"]} rows={[
        ["sein", "ist", "gewesen", "ist"],
        ["haben", "hat", "gehabt", "hat"],
        ["werden", "wird", "geworden", "ist"],
        ["gehen", "geht", "gegangen", "ist"],
        ["fahren", "fährt", "gefahren", "ist"],
        ["kommen", "kommt", "gekommen", "ist"],
        ["essen", "isst", "gegessen", "hat"],
        ["trinken", "trinkt", "getrunken", "hat"],
        ["sprechen", "spricht", "gesprochen", "hat"],
        ["lesen", "liest", "gelesen", "hat"],
        ["sehen", "sieht", "gesehen", "hat"],
        ["nehmen", "nimmt", "genommen", "hat"],
        ["geben", "gibt", "gegeben", "hat"],
        ["schreiben", "schreibt", "geschrieben", "hat"],
        ["finden", "findet", "gefunden", "hat"],
        ["bleiben", "bleibt", "geblieben", "ist"],
        ["schlafen", "schläft", "geschlafen", "hat"],
        ["laufen", "läuft", "gelaufen", "ist"],
        ["vergessen", "vergisst", "vergessen", "hat"],
        ["verstehen", "versteht", "verstanden", "hat"],
      ]} color="#FFD700" />
      <VaultTable title="Modalverben (Präsens + Präteritum)" head={["Infinitiv", "ich/er", "Präteritum", "Bedeutung"]} rows={[
        ["können", "kann", "konnte", "can / able"],
        ["müssen", "muss", "musste", "must"],
        ["dürfen", "darf", "durfte", "may / allowed"],
        ["sollen", "soll", "sollte", "should"],
        ["wollen", "will", "wollte", "want"],
        ["mögen", "mag", "mochte", "like"],
        ["möchten", "möchte", "—", "would like"],
      ]} color="#6BBF2A" />
    </>
  );
}

function ConnectorTable() {
  return (
    <>
      <VaultTable title="Subordinierend (Verb ans Ende)" head={["Konnektor", "Bedeutung"]} rows={[
        ["weil", "because"], ["dass", "that"], ["wenn", "if / whenever"], ["als", "when (past, once)"], ["ob", "whether"], ["obwohl", "although"], ["damit", "so that"], ["während", "while"], ["bevor", "before"], ["nachdem", "after"], ["falls", "in case"],
      ]} color="#E59500" />
      <VaultTable title="Adverbial (Inversion, Verb bleibt Position 2)" head={["Konnektor", "Bedeutung"]} rows={[
        ["deshalb / deswegen / darum", "therefore"], ["trotzdem", "nevertheless"], ["außerdem", "besides"], ["dann", "then"], ["danach", "after that"], ["sonst", "otherwise"],
      ]} color="#FFD700" />
      <VaultTable title="Koordinierend (Position 0, keine Bewegung)" head={["Konnektor", "Bedeutung"]} rows={[
        ["und", "and"], ["aber", "but"], ["oder", "or"], ["denn", "because"], ["sondern", "but rather"],
      ]} color="#6BBF2A" />
    </>
  );
}

/* ============================ SHARED ATOMS ============================ */
function SectionTitle({ n, title, sub }) {
  return (
    <div style={{ marginBottom: 18 }}>
      <div style={{ display: "flex", alignItems: "center", gap: 10, marginBottom: 4 }}>
        <span style={{ fontSize: 22, color: "#FFD700" }}>{n}</span>
        <h2 style={{ margin: 0, fontSize: 22, fontWeight: 800, letterSpacing: "-.02em" }}>{title}</h2>
      </div>
      {sub && <p style={{ margin: 0, color: "#8a8a92", fontSize: 14, paddingLeft: 32 }}>{sub}</p>}
    </div>
  );
}
function PrimaryBtn({ children, onClick, color = "#FFD700" }) {
  return (
    <button onClick={onClick} style={{ background: color, color: "#111", border: "none", borderRadius: 11, padding: "12px 20px", fontSize: 15, fontWeight: 800 }}>
      {children}
    </button>
  );
}
function GhostBtn({ children, onClick }) {
  return (
    <button onClick={onClick} style={{ background: "#17171b", color: "#bcbcc4", border: "1px solid #2a2a30", borderRadius: 11, padding: "12px 18px", fontSize: 15, fontWeight: 700 }}>
      {children}
    </button>
  );
}
