# Saugroboter Dreame X60 Pro Master – Stand 03.12.2026

Gerät in Home Assistant: `vacuum.x60_pro_master`
Anschluss: fester Frischwasser- und Abwasseranschluss (keine Tanks)

## Ablauf

- **Jeden Tag saugen**, wenn Andy und Sandra beide weg sind (Alarmanlage seit 10 Min. scharf, 09–18 Uhr).
- **Alle 3 Tage wischen**: dann „Erst saugen, dann wischen“.
- Kommt jemand heim, fährt er zurück zur Station. Die restlichen Räume macht er bei der nächsten Abwesenheit.
- Raumreihenfolge: Schlafzimmer → Büro → Flur → Bad → Waschraum → Küche → Wohnzimmer

## Helfer

| Helfer | Wert | Wofür |
|---|---|---|
| `input_datetime.saugroboter_zuletzt_gewischt` | wird automatisch gesetzt | Datum vom letzten Wischen |
| `input_number.saugroboter_wisch_abstand` | 3 Tage (einstellbar 1–7) | Alle wie viele Tage gewischt wird |
| `input_boolean.saugroboter_heute_gereinigt` | wird automatisch gesetzt | Heute schon gereinigt (Reset um Mitternacht) |
| `input_text.saugroboter_restraume` | wird automatisch gesetzt | Räume, die nach einem Abbruch noch fehlen |

## Automationen und Script

- **Script `script.saugroboter_reinigung_starten`**
  - Wischen fällig (letztes Wischen ≥ Wisch-Abstand)? → Modus „Erst saugen, dann wischen“, Fleckenvermeidung **aus**
  - Sonst → Modus „Saugen“, Fleckenvermeidung **an** (damit Flecken nicht verteilt werden)
  - Gibt es Resträume → nur diese reinigen, mit dem Modus vom abgebrochenen Lauf
- **Automation „Saugroboter – Reinigung bei Abwesenheit“**
  - startet die Reinigung, schickt zurück zur Station bei Heimkehr
  - jede Reinigung mit Wischen (auch manuell aus der App) setzt „zuletzt gewischt“ auf heute
- **Automation „Saugroboter – Benachrichtigungen“** (an `notify.mobile_app_leck_mich`)
  - ⚠️ Fehler / steckt fest (länger als 30 Sek.) und ✅ Fehler behoben
  - 🔧 Wartung fällig
  - ✨ Reinigung fertig (über `sensor.x60_pro_master_task_status` = completed)
  - 🏠 Reinigung wegen Heimkehr abgebrochen (noch nicht in echt getestet)
- **Automation „Saugroboter – Reihenfolge nach Lauf setzen (einmalig)“**: ist aus, hat ihre Arbeit getan, kann gelöscht werden.

## Geänderte Roboter-Einstellungen (03.12.2026)

| Einstellung | Neu |
|---|---|
| Bodenmaterial Wohnzimmer | Holz (vorher Teppich). Teppich nur rechts ab dem grünen Balken, in der Dreame-App eingezeichnet |
| Hindernisbilder | an |
| Wischen unter Möbeln | an (Sofa soll später höher gestellt werden, dann fährt er auch dort drunter) |
| Absaugen (Auto-Entleerung) | Standard (vorher Hohe Frequenz) |
| Fleckenvermeidung | wird vom Script je nach Tag geschaltet |

Alles andere ist geprüft und bleibt so (Hinderniserkennung komplett an, Hindernisbild-Upload aus, Teppich-Boost an, Teppich „Anpassen“, Feuchtigkeit 13 / Feucht, warmes Wasser, Trocknen 4 Std.).

## Noch offen / beobachten

- **06.12.2026 – erster Wischtag**: Ist der linke Teil vom Wohnzimmer gewischt und der Teppich rechts trocken geblieben?
- Sensoren und Räder reinigen (Wartung ca. 04.12. fällig), danach den Zähler in der App zurücksetzen.
- Kommt die Wartungs-Nachricht mit dem richtigen Teil im Text oder nur „Bitte in der Dreame-App nachsehen“?
- Kommt bei Abbruch durch Heimkehr die 🏠-Nachricht?
- Optional: „Flache Bereiche“ von täglich auf wöchentlich stellen.
