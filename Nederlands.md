> Deze wiki is het verlag dat mee ingediend werd met het project.

# Inhoud

1. [Doel van de applicatie](https://github.com/HeinPauwelyn/Routeplanner/wiki/Nederlands#doel-van-de-applicatie)
2. [Werking en screenshots van de applicatie](https://github.com/HeinPauwelyn/Routeplanner/wiki/Nederlands#werking-en-screenshots-van-de-applicatie)
3. [Realisatie](https://github.com/HeinPauwelyn/Routeplanner/wiki/Nederlands#realisatie)
   1. [De kaart](https://github.com/HeinPauwelyn/Routeplanner/wiki/Nederlands#de-kaart)
   2. [Verkrijgen van de coördinaten](https://github.com/HeinPauwelyn/Routeplanner/wikiNederlands#verkrijgen-van-de-co%C3%B6rdinaten)
   3. [Opslaan van ingevoerde plaatsen](https://github.com/HeinPauwelyn/Routeplanner/wiki/Nederlands#opslaan-van-ingevoerde-plaatsen)
4. [Gecreëerd door](https://github.com/HeinPauwelyn/Routeplanner/wiki/Nederlands#gecre%C3%ABerd-door) 
5. [Bronmateriaal en documentatie](https://github.com/HeinPauwelyn/Routeplanner/wiki/Nederlands#bronmateriaal-en-documentatie)

# Doel van de applicatie

Het doel is om gemakkelijk van het ene punt op aarde naar een ander punt gebracht te worden. Op de Google kaart vind je twee pinnen. Er wordt ook nog een lijn getrokken tussen beide punten voor in vogelvlucht uw bestemming te bereiken of via de auto gemakkelijk de kortste route te vinden.

Hier vind u twee screenshots van de kaart.

<img src="https://cloud.githubusercontent.com/assets/16222780/17628030/c0196420-60b3-11e6-822e-35cf5af25978.png" width="250"/> <img src="https://cloud.githubusercontent.com/assets/16222780/17628041/c8568924-60b3-11e6-8d58-2309d2e60e15.png" height="250"/>

# Werking en screenshots van de applicatie

Op het eerste scherm, kan je een vertrek- en aankomstpunt ingeven. Je kan op de vergrootglazen te drukken voor uw reeds eerder ingegeven locaties terug te vinden en opnieuw in te voeren op het middelste scherm. Tenslotte kan u op het laatste scherm een nieuwe locatie invoeren. Geef de locatie in, in het tekst vak en klik op de vernieuw knop voor de locatie te bevestigen. Dit gebruikt een API van Google voor het volledig adres en de coördinaten van de locatie te bepalen.

![image](https://cloud.githubusercontent.com/assets/16222780/17628140/3f6b8d16-60b4-11e6-9044-13903ee3f7a2.png)

Hieronder ziet u nog eens de fragmenten in landschap mode.

![image](https://cloud.githubusercontent.com/assets/16222780/17628180/69fab6ba-60b4-11e6-846d-f01769dac77c.png)

Met de navigation drawer kan je gemakkelijk gaan navigeren tussen de verschillende fragmenten.

<img src="https://cloud.githubusercontent.com/assets/16222780/17629116/184886da-60b9-11e6-9c46-98f5b2ec6c6a.png" width="250"/>

# Realisatie

## De kaart

De Google kaart werd gerealiseerd door een nieuwe _'Google Maps Acticity'_ toe te voegen. Hier heb ik echter een paar zaken aangepast. Ten eerste heb ik de `Activity` aangepast door een `Fragment` te gebruiken en de `newInstance()` methode te overschrijven waardoor ik een eigen object genaamd `Route`.

![image](https://cloud.githubusercontent.com/assets/16222780/17628230/bd7b694c-60b4-11e6-998a-f3ec2d198f79.png)

Vervolgens werd er in de `onMapReady(GoogleMap)` code toegevoegd voor het plaatsen van de pinnen en de polygoon. Deze is als volgt opgemaakt.

```java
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

Hier kwam ik een paar problemen tegen.

* Het eerste probleem was dat de kaart niet wilde reageren op de acties van de gebruiker. Dit is ondertussen opgelost door de support library te negeren.
* Ook wilde de kaart niet meer opnieuw laden als de gebruiker hem voor een tweede keer wilt weergeven. Dit is opgelost door het antwoord op [deze vraag op Stack Overflow](http://stackoverflow.com/questions/14083950/duplicate-id-tag-null-or-parent-id-with-another-fragment-for-com-google-androi/14695397#14695397).
* Het derde en het laatste probleem was dat de `onMapReady(GoogleMap)` methode niet uitgevoerd werd als de kaart geladen was. Door het toevoegen van onderstaande code was dit opgelost.

```java
MapFragment mapFragment = (MapFragment) getFragmentManager().findFragmentById(R.id.mapFragment);
mapFragment.getMapAsync(RoeteActivity.this);
```

## Verkrijgen van de coördinaten

Voor het verkrijgen van de coördinaten op de nieuwe locatie activity, wordt er een API van Google met volgende URL:

[<code>http://maps.googleapis.com/maps/api/geocode/json?sensor=false&language=nlbe&address=<b>graaf%20karel%20de%20goedelaan%20kortrijk</b></code>](http://maps.googleapis.com/maps/api/geocode/json?sensor=false&language=nlbe&address=graaf%20karel%20de%20goedelaan%20kortrijk)

Het vette gedeelte is het ingevoerde adres op de activity. Google houd rekening met typ- en spellingfouten. De teruggekeerde JSON data wordt hierna uitgelezen, verwerkt, gestockeerd in de opslagplaats en teruggestuurd naar de activity.

## Opslaan van ingevoerde plaatsen

De `LocatieRepo` wordt gebruikt om de ingevoerde plaatsen weg te schrijven als local storage op het toestel. Voor alle locaties weg te schrijven in inlezen wordt er JSON gebruikt.

------------------------

# Gecreëerd door

* [**@HeinPauwelyn**](https://github.com/HeinPauwelyn) - Student NMCT

# Bronmateriaal en documentatie

* Presentaties en demo’s [dhr. **@Walcarius** S. ][7] voor het vak Mobile App. Development
* Afbeelding op navigation drawer: [pixabay.com][4]
* Logo applicatie: [iconmonstr.com][5]
* Stack Overflow: 
  * [`mapview.onmapready()` never called in fragment for load google map in mapview][1]
  * [loading fragment with google map gives exception when return][2]
  * [duplicate id tag null or parent id with another fragment for `com.google.android.gms.maps.MapFragment`][3]
* Google documentatie: [developers.google.com/maps][6]

[1]: http://stackoverflow.com/questions/36809284/mapview-onmapready-never-called-in-fragment-for-load-google-map-in-mapview
[2]: http://stackoverflow.com/questions/37204838/loading-fragment-with-google-map-gives-exception-when-return
[3]: http://stackoverflow.com/questions/14083950/duplicate-id-tag-null-or-parent-id-with-another-fragment-for-com-google-androi/14695397#14695397
[4]: https://pixabay.com/en/map-location-navigation-symbol-525349/
[5]: http://iconmonstr.com/crosshair-10/
[6]: https://developers.google.com/maps/documentation/android-api/
[7]: https://github.com/walcariuss
