## Interaktion 
* Bewohner steuerbar
* Interagieren mit anderen Objekten
* NPC Logik
* Bewohner bekommen Aufgaben und fu¨hren diese aus
* dauerhafte Aufgaben
* einzelne Aufgaben
* automatische Ressourcenlieferung von A nach B
* verhungerter Bewohner liegt 5 Minuten am Boden und ist nicht mehr anklickbar
* Informationen sind bei toten Bewohnern nicht abrufbar

## Logik Bauen
*  Bewohner auswa¨hlen > auf Bauplatz befehlen
*  Bewohner navigiert automatisch zum Bauplatz
*  weicht Hindernissen aus
*  Informationen automatisch u¨ber Ressourcen am Bauplatz abrufen
*  Bei zu wenig Ressourcen la¨uft der Bewohner automatisch zum Lager und wartet/liefert
fehlende Ressourcen zum Bauplatz
*  sind ausreichend Ressourcen vorhanden, beginnt der Bau

## Lebensbalken: Bewohner - Nahrung
*  0 bis 100 Punkte*balken
*  0 = tot/verhungert
*  100 = gesund
*  Lebensbalken vera¨ndert sich durch ablaufende Zeit
*  mehr als 75 Punkte = Gesund ( gru¨ne Darstellung im Informationsfenster des Bewohners )
*  weniger als 50 Punkte = Hungrig ( orangene Darstellung im Informationsfenster des Bewohners )
*  weniger als 15 Punkte = Hungersnot ( rote Darstellung im Informationsfenster des Bewohners )
*  1 Punkt Verlust Pro Minute
*  Bewohner wird mit 100 Leben geboren
*  steht ein Bewohner unta¨tig ( ohne Aufgabe ) herum ( 5 Minuten ) und ist innerhalb
des Radius des Lagers, besorgt er sich automatisch etwas zu essen. ( ab 25 Punkte
oder weniger )
*  Ist man mit seinem Bewohner außerhalb des Radius des Lagers, muss man um das
Leben des Bewohners zu retten, jagen oder sammeln.
*  Wa¨hrend der Arbeit eines Bewohners sinkt der Lebensbalken nicht.
*  Mit Ausnahme von Baumeistern