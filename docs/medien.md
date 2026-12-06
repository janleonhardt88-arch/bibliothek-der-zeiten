# Musik und Bilder

Stand 2026-11-12: Alle 12 Musikstücke und 20 Geräusche liegen in `assets/`. Herkunft und Lizenz jeder Datei stehen in `data/quellen.json`, die App zeigt sie unter Hilfe → Quellen. Wer eine Datei austauscht, trägt die neue Quelle dort ein.

## Musik

Lege die Dateien in `assets/musik/` mit genau diesen Namen ab. Die App findet sie dann von selbst.

| Datei | Wofür | Stimmung |
| --- | --- | --- |
| `bibliothek.mp3` | Bibliothek, jedes Abenteuer | geheimnisvoll, gemütlich, leise Spieluhr |
| `roemerlager.mp3` | Abenteuer 1, Szene 2 | Marschtrommeln, Lagerfeuer, Vögel |
| `dino.mp3` | Abenteuer 1, Szene 3 | tapsig, Tuba, fröhlich |
| `nil.mp3` | Abenteuer 2, Szene 1 | warm, Wasserplätschern, Flöte |
| `wueste.mp3` | Abenteuer 2, Szene 2 | Wind, Trommel, leicht komisch |
| `pyramide.mp3` | Abenteuer 2, Szene 3 | dunkel, hallend, spannend, nicht gruselig |
| `burg.mp3` | Abenteuer 3, Szene 1 | Laute, Fanfare, heiter |
| `turm.mp3` | Abenteuer 3, Szene 2 | aufsteigend, Spannung, Fackelknistern |
| `boss.mp3` | Abenteuer 3, Szene 3 | dramatisch-komisch, Cembalo |
| `versoehnung.mp3` | Abenteuer 3, Versöhnung | sanft, Klavier, rührend |
| `riff.mp3` | Abenteuer 4, Szene 1 | fröhlich, Marimba, Wasserplätschern |
| `wrack.mp3` | Abenteuer 4, Szene 2 | knarzig, Seemannslied, lustig |
| `tiefe.mp3` | Abenteuer 4, Szene 3 | geheimnisvoll, Glocken, leise, nicht gruselig |
| `kampf-lustig.mp3` | Alle Kämpfe | schnell, verspielt, Pizzicato |
| `sieg.mp3` | Jeder Abschluss | feierlich, Glockenspiel |

Mögliche Quellen für lizenzfreie Musik sind Tabletop Audio, Pixabay Music und Incompetech. Deren aktuelle Lizenzbedingungen sind nicht geprüft. Bitte vor dem Herunterladen selbst lesen, auch wenn ihr nur zu Hause spielt.

## Geräusche

Die Liste steht in `data/sounds.json`: 20 kurze Geräusche, von „Tür knarzt“ bis „Huhn gackert“. Lege die Dateien mit genau diesen Namen in `assets/sounds/`. Kurze Geräusche unter 3 Sekunden funktionieren am besten.

Freesound und Pixabay Sound Effects sind mögliche Quellen. Auch hier sind die Lizenzbedingungen nicht geprüft.

## Bilder

Stand 2026-12-06: Alle Figuren, die drei Karten und das App-Icon sind gemalte Bilder im Bilderbuch-Stil, erzeugt mit Google Gemini (Bildgenerator in der Gemini-App). Eulalia stammt aus Antigravity, ebenfalls Gemini.

| Datei in `assets/bilder/` | Inhalt | Größe |
| --- | --- | --- |
| `eulalia.png`, `kruemel.png`, `graefin-glitzer.png`, `kraehenbande.png` | Figuren für alle Abenteuer | 768 × 768 |
| `gaius.png`, `trixi.png` | Abenteuer 1 | 768 × 768 |
| `neferet.png`, `nilpferd.png`, `kamel-karl.png` | Abenteuer 2 | 768 × 768 |
| `ritter-rostig.png` | Abenteuer 3 | 768 × 768 |
| `clara.png`, `hai-hermann.png`, `anni.png`, `krake-kuno.png` | Abenteuer 4 | 768 × 768 |
| `staubmaeuse.png` | Übungsabenteuer | 768 × 768 |
| `karte-roemerlager.png`, `karte-aegypten.png`, `karte-burg.png` | Karten, Ortsnamen nachträglich eingesetzt | 1280 × 853 |

Das App-Icon liegt in `app/icons/` (`icon-512.png`, `icon-192.png`).

Die App sucht zuerst das `.png` und nimmt sonst das `.svg` oder `.html` mit gleichem Namen. Die alten SVG-Zeichnungen bleiben als Ersatz liegen. Die Karten-SVGs schreibt `werkzeuge/druckvorlagen.js` weiterhin neu.

Noch im alten Stil:

- Die beiden Handouts (`handout-hieroglyphen.html`, `handout-roemische-zahlen.html`). Sie sind genaue Rätseltafeln und bleiben gezeichnet.
- Die Druckvorlagen in `druck/`. Sie entstehen aus `assets/quelle/` und zeigen noch die alten Zeichnungen.

Stilvorgabe für weitere Bilder: „Warm European children's picture-book illustration in soft gouache and watercolour on lightly textured cream paper, gentle warm-brown ink outlines, clean rounded shapes, expressive friendly eyes, humorous storybook atmosphere, muted warm-and-pastel palette, completely child-friendly and never scary. No text, letters, numbers, signatures or frames. The picture fades softly into the cream paper at the edges.“
