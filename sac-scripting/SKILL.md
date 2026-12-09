---
name: sac-scripting
description: Use when writing or debugging SAP Analytics Cloud (SAC) Analytic Application scripts, especially graphomate chartrix deviations, widget handlers and reactive state patterns.
---

# SAC Scripting

Leitfaden für Skripte in SAP Analytics Cloud (Analytic Applications), inkl. graphomate chartrix. Entstanden aus einer Debugging-Session; die Regeln unten sind dort verifiziert.

## Grundregeln

- **Nichts raten, was die API betrifft.** Methoden, Enums und Events des Widgets nicht erfinden. Den Nutzer bitten, im Editor `widget.` zu tippen und die Autovervollständigung bzw. die Outline-Events zu prüfen. Eigene Vermutungen immer als solche kennzeichnen.
- **Antworten mit dem Nutzer-Stand abgleichen.** Bei längeren Iterationen das aktuelle Skript im Ganzen anfordern, statt es aus dem Gedächtnis umzubauen.
- **Erst Konfiguration, dann Skript.** Passiert nichts und es gibt keinen Fehler, zuerst im Builder-Panel prüfen, ob die konfigurierten Objekte (z. B. Deviations) überhaupt existieren und aktiv sind. Das spart viele Umwege.

## Eigenheiten des SAC-Script-Editors

| Problem | Meldung / Symptom | Lösung |
|---|---|---|
| Objektliteral mit Zahlen/Booleans | `Properties of an object you declare must be of type "string" or "string[]"` | Keine Objektliterale verwenden; einzelne Variablen oder `if`-Blöcke nutzen |
| `JSON.stringify` | `JSON is an unknown variable` | Nicht verfügbar. Objekte direkt per `console.log(obj)` ausgeben |
| Boolean/Zahl an String hängen | `Auto-type conversion isn't supported.` | Getrennte `console.log`-Aufrufe oder vorher per `if` in Strings umwandeln |
| Enum mit String vergleichen | `Auto-type conversion isn't supported.` | SDK-Enum verwenden, z. B. `sdk_com_graphomate_chartrix__1_DeviationType.ABSOLUTE` (Name per Autovervollständigung ermitteln) |
| Fehler nur zur Laufzeit | Editor zeigt nichts, Konsole zeigt Stacktrace | Zugriffe auf Arrays absichern (`length > 0`) |
| Timer-Widget | `Timer_1.start` unbekannt, kein `onTimeout` | Nicht in jedem Anwendungstyp verfügbar; nicht vorschlagen, ohne dass es verifiziert ist |
| Chartrix-Events | Es gibt kein `onResultChanged` | Events nur nennen, wenn sie in der Outline stehen |

`console.log` akzeptiert Werte jedes Typs, aber nur einzeln: Text und Wert in getrennten Aufrufen ausgeben.

## Häufige Logikfehler

- `x === 'A' || 'B'` ist immer wahr. Jede Seite braucht einen eigenen Vergleich, oder `selectedKeys.indexOf('A') !== -1` verwenden.
- Den Schleifenindex über `getSelectedKeys()` nicht als Index in andere Arrays verwenden. Er ist die Position in der Auswahl, nicht in der Ziel-Liste.
- Nicht in jedem Schleifendurchlauf Setter aufrufen, sondern einmal am Ende zurückschreiben.
- Schleifen nicht `<= length` laufen lassen.

## Muster: Reaktiver Datenfluss (wie React)

1. **Globale Variablen als State** (Outline > Scripting > Global Variables), z. B. `stateSeries` (string), `stateShowAbs` (boolean), `stateShowPct` (boolean), `appliedSeries` (string, Merker für den zuletzt gesetzten Filter).
2. **Minimale Handler:** schreiben nur den State und rufen `ChartControl.render()` auf. Keine Logik über Calculations oder Layout in den Handlern.
3. **Eine idempotente `render()`-Funktion** in einem Script-Objekt, die den State auf das Widget überträgt.
4. **`onInitialization`:** State aus den Widgets übernehmen und `render()` aufrufen.

Beispiel Handler:

```javascript
// Radio Button, onSelect
stateSeries = this.getSelectedKey();
ChartControl.render();

// Checkbox Group, onSelect
var keys = this.getSelectedKeys();
stateShowAbs = keys.indexOf('Deviations ABS') !== -1;
stateShowPct = keys.indexOf('Deviations in %') !== -1;
ChartControl.render();
```

## graphomate chartrix: Deviations schalten

**Empfohlenes Setup:** Im Builder genau zwei Deviation-Calculations anlegen (absolut und prozentual) samt Deviation-Charts. Beim Wechsel der Serien nur den Datenfilter tauschen (`getDataSource().setDimensionFilter(Alias.MeasureDimension, [..])`), nicht pro Member-Kombination neue Calculations anlegen. Den Filter nur setzen, wenn sich die Auswahl geändert hat (`appliedSeries`).

**Objektmodell (aus der Konsole ermittelt):**

- `getDeviationCalculations()` liefert Einträge mit u. a. `description`, `key`, `ratio`, `deviationMemberKey`, `deviationMemberName`, `deviationType`, `enabled`, `targetDimension`.
- `getChartsLayout()` liefert Einträge mit `key` und `enabled`. Der erste ist `base_chart`; der `key` eines Deviation-Charts entspricht dem `deviationMemberKey` seiner Calculation.
- Schreiben mit `setDeviationCalculations(calculations)` und `setChartsLayout(charts)`.

**Wichtig:**

- Die **Reihenfolge im Layout-Array ist nicht stabil.** Keine festen Indizes wie `charts[1]`/`charts[2]` und keine Zuordnung nach Anzahl aktiver Calculations verwenden. Zuordnung immer über `key` und `deviationMemberKey`.
- Calculations nach `deviationType` unterscheiden (Enum, siehe oben), nicht nach Index oder Name.
- Ein Deviation-Chart im Layout muss denselben `enabled`-Wert haben wie seine Calculation, sonst bleibt der Sub Chart leer oder die Werte landen im Base Chart.
- Immer zurückschreiben, statt nur bei erkannter Änderung. Die Getter liefern vermutlich Referenzen; eine Änderungsprüfung kann dann fälschlich "nichts zu tun" melden.
- Layout nach dem Setzen der Calculations frisch auslesen.

**Referenz-`render()`:**

```javascript
var first = "Revenue";
var second = "Profit";
if (stateSeries !== 'Kumuliert/Rollierend') {
    first = "CM1";
    second = "CM2";
}

if (stateSeries !== appliedSeries) {
    graphomate_chartrix_1.getDataSource().setDimensionFilter(Alias.MeasureDimension, [first, second]);
    appliedSeries = stateSeries;
}

var calculations = graphomate_chartrix_1.getDeviationCalculations();
if (calculations.length > 0) {
    for (var k = 0; k < calculations.length; k++) {
        var target = false;
        if (calculations[k].deviationType === sdk_com_graphomate_chartrix__1_DeviationType.ABSOLUTE) { target = stateShowAbs; }
        if (calculations[k].deviationType === sdk_com_graphomate_chartrix__1_DeviationType.PERCENT) { target = stateShowPct; }
        calculations[k].enabled = target;
    }
    graphomate_chartrix_1.setDeviationCalculations(calculations);

    var charts = graphomate_chartrix_1.getChartsLayout();
    for (var c = 0; c < charts.length; c++) {
        for (var m = 0; m < calculations.length; m++) {
            if (charts[c].key === calculations[m].deviationMemberKey) {
                charts[c].enabled = calculations[m].enabled;
            }
        }
    }
    graphomate_chartrix_1.setChartsLayout(charts);
} else {
    console.log("Keine Deviation-Calculations vorhanden");
}
```

Widget-, Script-Objekt- und Key-Namen (`graphomate_chartrix_1`, `ChartControl`, `'Kumuliert/Rollierend'`, `'Deviations ABS'`) sind Beispiele und müssen an die Anwendung angepasst werden.

## Debugging-Checkliste

1. **Kein Fehler, nichts passiert:** Logs in Handler und `render()` setzen, um zu sehen, wo die Kette abbricht. Danach `length` von `getDeviationCalculations()` und `getChartsLayout()` ausgeben. Ist `length` 0, fehlt die Konfiguration im Builder (Deviations deaktiviert oder nicht gespeichert), nicht das Skript.
2. **Fehler in `onInitialization` (`Cannot read properties of undefined`):** Widget-Konfiguration noch nicht geladen oder Zugriff mit festem Index. Zugriffe mit `length`-Prüfung absichern; die Zeilennummer im Stacktrace zeigt die Stelle (Kommentare und Logs verschieben sie).
3. **Deviation landet im Base Chart oder Sub Chart leer:** Layout-Einträge und Calculations sind nicht synchron. Zuordnung über Key prüfen.
4. **Kontrollausgabe nach dem Schreiben:** Calculations und Layout erneut lesen und `deviationMemberName`, `enabled`, `key` einzeln loggen.
5. **Kontroll-Logs nach dem Test wieder entfernen.**
