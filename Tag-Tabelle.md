Die Tag-Tabelle muss als CSV-Datei (**WO?**) hinterlegt werden und der folgenden Struktur folgenden:

*  1. Spalte: Tag-ID
*  2. Spalte: Typ: `display` oder `displayAndReminder`
*  3. Spalte: [Display](./Displays), das angezeigt werden soll mit Parametern. Beispiel: `twitter` oder `gutenMorgen?name=Till`
*  4. Spalte: Die Nummer der Box, auf dem das Display angezeigt werden soll.



## REMINDER
* Im Google Kalender nach dem Format: "REMINDER: ElmexGelee"
* In der actions.csv die Box (0), dann Farbcodierung (s.u.) und den reminder Namen "ElmexGelee".
* PROTIPP: Am Besten Reminder-Zeilen ans Ende der Tabelle
* Farben: 0 = aus; 1 = rot; 2 = grün; 3 = blau; 4 = weiß; 5 = orange(ElmexGelee);
