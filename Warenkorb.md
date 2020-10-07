Hier werden nun die Teile je nach Verfügbarkeit und Preis in die Warenkörbe für den Steine & Teile und Pick a Brick Service sowie für BrickLink gemäss deinen Einstellungen verteilt.

## Verteilung in die Warenkörbe
Grundsätzlich wird ein Teil in den Warenkorb gelegt, bei dem er zum niedrigsten Preis zu haben ist. Verfügt eine Position über gar keinen Preis wird er aber immer in der BrickLink Warenkorb gelegt. Ist ein Teil bei zwei oder mehr Shops zum gleichen Preis zu haben, entscheidet die Priorität aus den Einstellungen. Standardmässig hat der Steine & Teile Service vor Pick a Brick und BrickLink die höchste Priorität.

### Verteilung anhand der Standardeinstellung
| BL* Max Preis | PaB* Preis | SuT* Preis | BL* Warenkorb | PaB* Warenkorb | SuT* Warenkorb |
|-:|-:|-:|:-:|:-:|:-:|
|  |  |  | x |  |  |
|  |  | 0.1 |  |  | x |
|  | 0.1 |  |  | x |  |
| 0.1 |  |  | x |  |  |
|  | 0.1 | 0.2 |  | x |  |
|  | 0.2 | 0.1 |  |  | x |
|  | 0.2 | 0.2 |  |  | x |
| 0.1 | 0.2 | 0.2 | x |  |  |
| 0.2 | 0.2 | 0.3 |  | x |  |
| 0.2 | 0.2 | 0.2 |  |  | x |
* BL: BrickLink, PaB: Pick a Brick, SuT: Steine & Teile

## Einstellungen
![](https://github.com/BrickTwo/BrickHunter/blob/master/wiki/images/de/shopping_settings.jpg)

### Prio1-3
Bei gleichem Preis gewinnt der Warenkorb mit der höheren Priorität. Soll ein Warenkorb generell nicht verwendet werden, kann die in der Dropdownlist auch die Option "Nicht verwenden" ausgewählt werden.

### WantedList-Have von Anzahl abziehen
Bei BrickLink kann in der WantedList für jede Position unter "have" auch die Anzahl Steine, welche man schon besitzt, angegeben werden. Ist die "WantedList-Have von Anzahl abziehen" Funktion aktiviert, so wird diese Anzahl von der Bestellposition abgezogen. Ist die zu bestellende Menge nach dem Abzug 0, so wird die Position immer dem BrickLink Warenkorb zugeteilt.

## Übersicht
![](https://github.com/BrickTwo/BrickHunter/blob/master/wiki/images/de/shopping_overview.jpg)
### Anzahl Positionen
* **Wanted List:** Total Anzahl Positionen in der aktuell geladenen Wanted List
* **Steine & Teile:** Anzahl Positionen die dem Steine & Teile Warenkorb zugeteilt wurden
* **Pick a Brick:** Anzahl Positionen die dem Pick a Brick Warenkorb zugeteilt wurden
* **BrickLink:** Anzahl Positionen die dem BrickLink Warenkorb zugeteilt wurden
* **Total bei LEGO:** Total bei LEGO gefundene Positionen, entsprich der Anzahl Positionen aus Steine & Teile und Pick a Brick

### Preis
* **Steine & Teile:** Summe aller Menge * Preis aller Positionen aus dem Steine & Teile Warenkorb
* **Pick a Brick:** Summe aller Menge * Preis aller Positionen aus dem Pick a Brick Warenkorb
* **BrickLink:** Summe aller Menge * Preis aller Positionen aus dem BirckLink Warenkorb. **Achtung:** Währung entspricht der Einstellung auf BrickLink. Siehe auch Tipps & Tricks [BrickLink Preise](https://github.com/BrickTwo/BrickHunter/wiki/Tipps-&-Tricks#bricklink-preise)
* **Total:** Summer aller Warenkörbe.

## Steine & Teile
![](https://github.com/BrickTwo/BrickHunter/blob/master/wiki/images/de/shopping_bricks_and_pieces.jpg)

Hier werden alle Positionen angezeigt, welche dem Steine & Teile Warenkorb hinzugefügt wurden.<br>
**Achtung:** Aufgrund der Beschränkung im Steine & Teile Service, wird die Anzahl Teile pro Position auf **200** beschränkt.

* **Warenkorb füllen:** Hiermit wird der Warenkorb in den Steine & Teileservice im LEGO&reg; Shop übertragen. Nach erfolgreiche Übermittlung wird man direkt zu dem Steine & Teile Service weitergeleitet. Hier unbedingt das gleiche Land wie im BrickHunter auswählen, ansonsten bleibt der Warenkorb bei LEGO&reg; leer.
**Achtung:** Vorher dem Warenkorb per Hand hinzugefügte Positionen werden bei diesem Vorgang überschrieben.

![](https://github.com/BrickTwo/BrickHunter/blob/master/wiki/images/de/lego_bricksAndPieces_service.png)

* **Warenkorb leeren:** Hiermit wird der Warenkorb des Steine & Teile Service im LEGO&reg; Shop geleert.
* **Drucken:** Hiermit kann die Steine & Teile Liste ausgedruckt werden
* **Info:** Anzeige Allgemeiner Informationen

## Pick a Brick
![](https://github.com/BrickTwo/BrickHunter/blob/master/wiki/images/de/shopping_pick_a_brick.jpg)

Hier werden alle Positionen angezeigt, welche dem Pick a Brick Warenkorb hinzugefügt wurden.<br>
**Achtung:** Aufgrund der Beschränkung im Pick a Brick Service, wird die Anzahl Teile pro Position auf **999** beschränkt.

* **Warenkorb füllen:** Hiermit wird der Warenkorb dem Pick a Brick Service im LEGO&reg; Shop hinzugefügt. Nach erfolgreiche Übermittlung wird man direkt zum Pick a Brick Service weitergeleitet.
* **Warenkorb leeren:** Hiermit wird der Warenkorb des Pick a Brick Service im LEGO&reg; Shop geleert.
* **Drucken:** Hiermit kann die Pick a Brick Liste ausgedruckt werden
* **Info:** Anzeige Allgemeiner Informationen

## BrickLink
![](https://github.com/BrickTwo/BrickHunter/blob/master/wiki/images/de/shopping_bricklink.jpg)

Hier werden alle Positionen angezeigt, welche dem BrickLink Warenkorb hinzugefügt wurden.

* **Download:** Hiermit kann man eine BrickLink konforme WantedList.xml herunterladen.
* **In Zwischenablage kopieren:** Hiermit wird eine BrickLink konforme WantesList XML für den direkten Upload bei BrickLink in die Zwischenablage kopiert. Weitere Infos zu diesem Vorgang unter Export [Zu BrickLink übertragen](https://github.com/BrickTwo/BrickHunter/wiki/Export#zu-bricklink-%C3%BCbetragen).
* **Drucken:** Hiermit kann die Pick a Brick Liste ausgedruckt werden
* **Info:** Anzeige Allgemeiner Informationen