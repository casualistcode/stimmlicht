# Stimmlicht

Kleine Hilfe beim Legen einer Temperatur nach Gehör, ausgelegt für den Orgelbau.
In der Mitte eines Quintenzirkels pulsiert ein Licht im Takt der Schwebung des
aktuellen Intervalls – orange bei engen, blau bei weiten Intervallen, ruhig weiß bei
reinen Intervallen.

Zwei Stimmzirkel stehen zur Wahl:

- **Quintenzirkel a–a¹ (4′):** zwölf Quinten und Quarten, Tasten a–a¹ auf einem 4′-Register
  (klingend a¹–a², 440–880 Hz).
- **Vallotti:** ungleichstufige Stimmung, im 4′ auf den Tasten D–d (große Oktave; Start auf
  Taste A, dem ersten a von unten, klingend 220 Hz). Die Quinten F–C–G–D–A–E–H sind um je
  1/6 pythagoreisches Komma verengt, H–Fis–Cis–Gis–Dis–B–F sind rein. Bei reinen
  Intervallen leuchtet das Licht ruhig – stimmen, bis keine Schwebung mehr da ist.

**Zur Seite:** <https://casualistcode.github.io/stimmlicht/>

Die ganze Seite steckt in `index.html` (kein Framework, keine externen Bibliotheken).
Die übrigen Dateien machen daraus eine installierbare App, die ohne Netz läuft:
`manifest.webmanifest` (Name und Icon), `sw.js` (hält die Seite auf dem Gerät vor)
und die beiden Icons.

## Als App installieren

Einmal mit Internet die Seite öffnen, danach läuft Stimmlicht auch ohne Empfang.

- **Android (Chrome):** Menü ⋮ → **App installieren** bzw. **Zum Startbildschirm hinzufügen**.
- **iPhone/iPad (Safari):** Teilen-Symbol → **Zum Home-Bildschirm**.
- **Rechner (Chrome/Edge):** Installieren-Symbol rechts in der Adresszeile.

Nach einer Änderung lädt sich die offene App mit Internet kurz selbst neu und zeigt dann die
neue Fassung. Dafür muss in `sw.js` die Nummer in `SPEICHER` erhöht werden.

## Bedienung

- **◀ Zurück** / **Weiter ▶** schalten durch die Schritte; nach dem letzten geht
  es wieder zum ersten.
- **Zirkel wählen:** In der Kopfzeile auf den Zirkelnamen tippen (z. B.
  „Quintenzirkel a–a¹ (4′)“) und einen anderen auswählen. Die Wahl bleibt auf dem Gerät
  gespeichert.
- **Tastennamen:** Es stehen die Namen der Tasten, die man im
  4′ greift – die Taste a klingt dort mit 440 Hz (= a¹).
  Gerechnet wird immer mit dem klingenden Ton.
- **Proben ansehen (Vallotti):** Jede Probe ist im Ring als innerer Bogen von
  Ton zu Ton eingezeichnet (orange = eng, blau = weit). Auf den Bogen oder die
  Probe-Zeile tippen – das Licht pulsiert dann im Takt und in der Farbe dieser Probe,
  ihre beiden Töne leuchten mit, das Hauptintervall wird blasser. Nochmal tippen, aufs
  Licht tippen oder weiterschalten führt zurück zum Hauptintervall.
- **Springen:** Auf einen Tonnamen am Ring tippen – die Seite springt zu dem Schritt,
  in dem dieser Ton gestimmt wird. Der Ring zeigt nebenbei, wie weit man im Zirkel ist
  und welches Intervall gerade gestimmt wird.
- **Kammerton:** In der Kopfzeile auf „Kammerton 440 Hz“ tippen, Zahl eingeben (200–520 Hz,
  auch mit Komma, z. B. 442,5) und bestätigen. Der Wert bleibt auf dem Gerät gespeichert.
- Am Rechner gehen auch die Pfeiltasten (und damit Bluetooth-Fußtaster zum Umblättern).
- Der Bildschirm bleibt an, solange die Seite zu sehen ist (wo der Browser das erlaubt).

## Repository anlegen

1. Auf <https://github.com> anmelden, oben rechts **+** → **New repository**.
2. Namen vergeben (z. B. `stimmlicht`), Sichtbarkeit **Public** wählen,
   **Create repository** klicken.
3. Auf der Seite des neuen Repositorys **uploading an existing file** anklicken
   (oder **Add file** → **Upload files**).
4. Alle Dateien (`index.html`, `manifest.webmanifest`, `sw.js`, `icon-192.png`,
   `icon-512.png`, `README.md`) ins Fenster ziehen und mit **Commit changes** bestätigen.

## GitHub Pages aktivieren

1. Im Repository **Settings** → links **Pages** öffnen.
2. Unter **Build and deployment** bei **Source** „Deploy from a branch“ wählen.
3. Bei **Branch** `main` und Ordner `/ (root)` einstellen, **Save** klicken.
4. Nach ein bis zwei Minuten ist die Seite erreichbar unter
   `https://<benutzername>.github.io/<repository-name>/`
   (die Adresse steht dann auch oben auf der Pages-Seite).

Die Dateien selbst lassen sich im Repository über **Code** → **Download ZIP**
herunterladen.

## Anpassen

Der Kammerton wird auf der Seite eingestellt (siehe Bedienung). Ganz oben im
`<script>`-Teil von `index.html` stehen die Vorgaben:

```js
const KAMMERTON_HZ = 440;   // Vorgabe für a1 in Hz, solange auf dem Gerät nichts eingestellt ist
const START_MIDI   = 69;    // Startton des Quintenzirkels, klingend (69 = a1 = Taste a im 4')
```

Die Schritte des Vallotti-Zirkels stehen weiter unten im Skript in `ZIRKEL.vallotti`.

Wert ändern, Datei speichern, erneut hochladen (bzw. direkt auf GitHub über das
Stift-Symbol bearbeiten) – nach kurzer Zeit ist die Seite aktualisiert.

## Rechenweg

- Gleichstufige Frequenz: `f = 440 · 2^((n − 69)/12)`, n = MIDI-Notennummer (a1 = 69)
- Schwebung über die Koinzidenzteiltöne, `f_oben`/`f_unten` = oberer/unterer Ton:
  - Quinte (3:2): `|2 · f_oben − 3 · f_unten|` (eng)
  - Quarte (4:3): `|3 · f_oben − 4 · f_unten|` (weit)
  - große Terz (5:4): `|4 · f_oben − 5 · f_unten|` (weit)
  - kleine Terz (6:5): `|5 · f_oben − 6 · f_unten|` (eng)
- Helligkeit des Lichts: `|cos(π · Schwebungsrate · t)|`

### Quintenzirkel a–a¹ (4′)

Tasten im 4′, Schwebungen für a¹ = 440 Hz:

| Schritt | Intervall | | Schwebungen/s |
|---|---|---|---|
| 1 | Quinte a – e1 | eng | 1,49 |
| 2 | Quarte e1 – h | weit | 2,23 |
| 3 | Quinte h – fis1 | eng | 1,67 |
| 4 | Quarte fis1 – cis1 | weit | 2,51 |
| 5 | Quinte cis1 – gis1 | eng | 1,88 |
| 6 | Quarte gis1 – dis1 | weit | 2,81 |
| 7 | Quarte dis1 – b | weit | 2,11 |
| 8 | Quinte b – f1 | eng | 1,58 |
| 9 | Quarte f1 – c1 | weit | 2,36 |
| 10 | Quinte c1 – g1 | eng | 1,77 |
| 11 | Quarte g1 – d1 | weit | 2,65 |
| 12 | Quinte d1 – a1 | eng | 1,99 |

### Vallotti

Abweichung von gleichstufig in Cent (a = 0):

| c | cis | d | es | e | f | fis | g | gis | a | b | h |
|---|---|---|---|---|---|---|---|---|---|---|---|
| +5,87 | 0 | +1,96 | +3,91 | −1,96 | +7,82 | −1,96 | +3,91 | +1,96 | 0 | +5,87 | −3,91 |

Tasten im 4′ (Taste A = erstes a von unten, klingt 220 Hz). Von A aus Terz, Quarte und
Quinte abwärts – mit 3 / 1,5 / 1 Schwebungen gut hörbar –, dann von F aus die reinen
Quinten bis H, zuletzt die verengten Quinten D–G–c:

| Schritt | gestimmt | | Schw./s | Proben (Schw./s) |
|---|---|---|---|---|
| 1 | Terz A → F | weit | 2,98 | – |
| 2 | Quarte A → E | weit | 1,49 | – |
| 3 | Quinte A → D | eng | 0,99 | kleine Terz D–F eng 4,97 |
| 4 | Quarte F → B | rein | 0 | – |
| 5 | Quinte B → Es | rein | 0 | – |
| 6 | Quarte Es → Gis | rein | 0 | – |
| 7 | Quarte Gis → cis | rein | 0 | – |
| 8 | Quinte cis → Fis | rein | 0 | Terz D–Fis weit 4,16 |
| 9 | Quarte Fis → H | rein | 0 | Quinte E–H eng 1,11 |
| 10 | Quarte D → G | weit | 1,33 | Terz G–H weit 3,33 |
| 11 | Quarte G → c | weit | 1,78 | Quinte F–c eng 1,19 · Terz Gis–c weit 10,62 · Terz A–cis weit 8,73 |
