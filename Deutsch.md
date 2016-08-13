> Dieses Wiki ist verlag mit dem Projekt vorgelegt.

# Index

1. [Das Ziel der Applikation](https://github.com/HeinPauwelyn/Routeplanner/wiki/Deutsch#das-ziel-der-applikation)
2. [Bedienung und Screenshots der Applikation](https://github.com/HeinPauwelyn/Routeplanner/wiki/Deutsch#bedienung-und-screenshots-der-applikation)
3. [Realisierung](https://github.com/HeinPauwelyn/Routeplanner/wiki/Deutsch#realisierung)
   1. [Die Karte](https://github.com/HeinPauwelyn/Routeplanner/wiki/Deutsch#die-karte)
   2. [Um die Koordinaten erhalten](https://github.com/HeinPauwelyn/Routeplanner/wiki/Deutsch#um-die-koordinaten-erhalten)
   3. [Speichern Sie importierte Orte](https://github.com/HeinPauwelyn/Routeplanner/wiki/Deutsch#speichern-sie-importierte-orte)
4. [Quellenmaterial und Dokumentation](https://github.com/HeinPauwelyn/Routeplanner/wiki/Deutsch#quellenmaterial-und-dokumentation)

# Das Ziel der Applikation

Das Ziel ist, leicht von einem Punkt auf der Erde zu einem anderen Punkt gebracht werden. Auf der Google-Karte finden Sie zwei Pins. Es ist auch noch eine Linie zwischen zwei Punkten auf den Punkt Ihr Ziel oder einfach gezogen zu erreichen, den kürzesten Weg durch das Auto zu finden.

Hier finden Sie zwei Screenshots der Karte.

<img src="https://cloud.githubusercontent.com/assets/16222780/17628030/c0196420-60b3-11e6-822e-35cf5af25978.png" width = "250" /> <img src="https://cloud.githubusercontent.com/assets/16222780/17628041/c8568924-60b3-11e6-8d58-2309d2e60e15.png" height = "250" />

# Bedienung und Screenshots der Applikation

Auf der ersten Seite können Sie eine Abfahrts- und Ankunftspunkt angeben. Sie können die Lupe für Ihre bereits gefunden zuvor eingegebenen Standorten drücken und geben Sie auf der Bildschirmmitte. Schließlich können Sie auf der letzten Seite, um einen neuen Standort eingeben. Geben Sie den Speicherort in das Textfeld ein und klicken Sie auf den Refresh-Button die Position zu bestätigen. Diese verwendet, um eine Google-API für die vollständige Adresse und die Koordinaten des Ortes zu bestimmen.

![image](https://cloud.githubusercontent.com/assets/16222780/17628140/3f6b8d16-60b4-11e6-9044-13903ee3f7a2.png)

Im Folgenden noch einmal Sie die Clips im Querformat zu sehen.

![image](https://cloud.githubusercontent.com/assets/16222780/17628180/69fab6ba-60b4-11e6-846d-f01769dac77c.png)

Die Navigationsleiste können Sie gehen zwischen den verschiedenen Fragmenten leicht navigieren.

<img src="https://cloud.githubusercontent.com/assets/16222780/17629116/184886da-60b9-11e6-9c46-98f5b2ec6c6a.png" width = "250" />

# Realisierung

## Die Karte

Die Google-Karte wurde durch das Hinzufügen einer neuen _'Google Karten Acticity'_ erreicht. Hier aber änderte ich ein paar Dinge. Zum einen habe ich die `Activity` angepasst durch einen` Fragment` mit und überschreiben Sie die `newInstance ()` Methode so dass ich mit einem `Route` Objekt aufgerufen.

![image](https://cloud.githubusercontent.com/assets/16222780/17628230/bd7b694c-60b4-11e6-998a-f3ec2d198f79.png)

Anschließend wurde es in der `onMapReady (GoogleMap)` Code für die Platzierung der Stifte und dem Polygon hinzugefügt. Dies wird wie folgt formatiert.

```Java
if (_route != null && _route.getAankomstLocatie() != null && _route.getVertrekLocatie() != null) 
{
    LatLng aankomst = new LatLng(_route.getAankomstLocatie().getLatitude(), _route.getAankomstLocatie().getLongitude());
    googleMap.addMarker(new MarkerOptions().position(aankomst).title("aankomst"));
    googleMap.moveCamera(CameraUpdateFactory.newLatLng(aankomst));
    
    LatLng vertrek = new LatLng(_route.getVertrekLocatie().getLatitude(), _route.getVertrekLocatie().getLongitude());
    googleMap.addMarker(new MarkerOptions().position(vertrek).title("vertrek"));
    googleMap.moveCamera(CameraUpdateFactory.newLatLng(vertrek));

    googleMap.addPolygon(new PolygonOptions().add(aankomst, vertrek).fillColor(Color.BLUE).strokeWidth(2));
}
```

Hier traf ich ein paar Probleme.

* Das erste Problem war, dass die Karte nicht auf Benutzeraktionen reagiert hat. Dies wird nun durch das Ignorieren der Support-Bibliothek gelöst.
* Wollte sich auch die Karte nicht neu geladen, wenn der Benutzer ihn ein zweites Mal zu sehen. Dies wird durch die Antwort auf [diese Frage auf Stack gelöst Overflow](http://stackoverflow.com/questions/14083950/duplicate-id-tag-null-or-parent-id-with-another-fragment-for-com-google-androi/14695397#14695397).
* Die dritte und letzte Problem war, dass die `onMapReady (GoogleMap)` Methode, wenn die Karte geladen wurde nicht ausgeführt wurde. Durch die Zugabe von unten den Code wurde behoben.

```java
MapFragment mapFragment = (MapFragment) getFragmentManager().findFragmentById(R.id.mapFragment);
mapFragment.getMapAsync(RoeteActivity.this);
```

## Um die Koordinaten erhalten

Um die Koordinaten des neuen Standortes Aktivität zu erhalten, gibt es eine Google-API mit der folgenden URL:

[<code>http://maps.googleapis.com/maps/api/geocode/json?sensor=false&language=nlbe&address=<b>graaf%20karel%20de%20goedelaan%20kortrijk</b></code>](http://maps.googleapis.com/maps/api/geocode/json?sensor=false&language=nlbe&address=graaf%20karel%20de%20goedelaan%20kortrijk)

Der fettgedruckte Teil ist die eingegebene Adresse auf die Aktivität. Google Tipp- und Rechtschreibfehler zu kümmern. Die zurückgegebene JSON-Daten ausgelesen dann aus, verarbeitet, im Lager gespeichert und auf die Aktivität zurückgeführt.

## Speichern Sie importierte Orte

Die `LocatieRepo` wird verwendet, um die eingegebenen Orten wie lokale Speicherung auf dem Gerät zu schreiben. Für alle Standorte im Lesen zu schreiben JSON verwendet.

# Quellenmaterial und Dokumentation

* Präsentationen und Demos [mr. **@Walcarius** S. ][7] für den Kurs Mobile App. Development
* Bild auf navigation drawer: [pixabay.com][4]
* Logo-Applikation: [iconmonstr.com][5]
* Stack Overflow: 
  * [`mapview.onmapready()` never called in fragment for load google map in mapview][1]
  * [loading fragment with google map gives exception when return][2]
  * [duplicate id tag null or parent id with another fragment for `com.google.android.gms.maps.MapFragment`][3]
* Google Dokumentation: [developers.google.com/maps][6]

[1]: http://stackoverflow.com/questions/36809284/mapview-onmapready-never-called-in-fragment-for-load-google-map-in-mapview
[2]: http://stackoverflow.com/questions/37204838/loading-fragment-with-google-map-gives-exception-when-return
[3]: http://stackoverflow.com/questions/14083950/duplicate-id-tag-null-or-parent-id-with-another-fragment-for-com-google-androi/14695397#14695397
[4]: https://pixabay.com/en/map-location-navigation-symbol-525349/
[5]: http://iconmonstr.com/crosshair-10/
[6]: https://developers.google.com/maps/documentation/android-api/
[7]: https://github.com/walcariuss