> This wiki is verlag submitted with the project.

# Index

1. [The aim of the application](https://github.com/HeinPauwelyn/Routeplanner/wiki/Englich#the-aim-of-the-application)
2. [Operation and screenshots of the application](https://github.com/HeinPauwelyn/Routeplanner/wiki/Englich#operation-and-screenshots-of-the-application)
3. [Realization](https://github.com/HeinPauwelyn/Routeplanner/wiki/Englich#realization)
   1. [The card](https://github.com/HeinPauwelyn/Routeplanner/wiki/Englich#the-card)
   2. [To obtain the coordinates](https://github.com/HeinPauwelyn/Routeplanner/wiki/Englich#to-obtain-the-coordinates)
   3. [Save imported places](https://github.com/HeinPauwelyn/Routeplanner/wiki/Englich#save-imported-places)
4. [Source material and documentation](https://github.com/HeinPauwelyn/Routeplanner/wiki/Englich#source-material-and-documentation)

# The aim of the application 

The objective is to easily be brought from one point on the earth to another point. On the Google map you will find two pins. It is also to reach even drawn a line between two points in a nutshell your destination or easy to find the shortest route through the car.

Here you will find two screenshots of the map.

<img src="https://cloud.githubusercontent.com/assets/16222780/17628030/c0196420-60b3-11e6-822e-35cf5af25978.png" width = "250" /> <img src="https://cloud.githubusercontent.com/assets/16222780/17628041/c8568924-60b3-11e6-8d58-2309d2e60e15.png" height = "250" />

# Operation and screenshots of the application

On the first screen, you can specify a departure and arrival point. You can press the magnifying glass for your already found previously entered locations and re-enter on the center screen. Finally, you can click on the last screen to enter a new location. Enter the location in the text box and click the refresh button to confirm the location. This used to determine a Google API for the complete address and the coordinates of the location.

![image](https://cloud.githubusercontent.com/assets/16222780/17628140/3f6b8d16-60b4-11e6-9044-13903ee3f7a2.png)

Below you again see the clips in landscape mode.

![image](https://cloud.githubusercontent.com/assets/16222780/17628180/69fab6ba-60b4-11e6-846d-f01769dac77c.png)

The navigation drawer you can go easily navigate between the various fragments.

<img src="https://cloud.githubusercontent.com/assets/16222780/17629116/184886da-60b9-11e6-9c46-98f5b2ec6c6a.png" width = "250" />

# Realization

## The card

The Google map was achieved by adding a new _'Google Maps Acticity'_. Here, however, I changed a few things. Firstly, I did the `Activity` adapted by using a `Fragment` and override the `newInstance()` method so I called with a `Route` object.

![image](https://cloud.githubusercontent.com/assets/16222780/17628230/bd7b694c-60b4-11e6-998a-f3ec2d198f79.png)

Subsequently, there was added in the `onMapReady (GoogleMap)` code for the placing of the pins and the polygon. This is formatted as follows.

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

Here I encountered a few problems.

* The first problem was that the card did not respond to user actions. This is now solved by ignoring the support library.
* Also wanted the card not reload when the user want to see him for a second time. This is solved by the answer to [this question on Stack Overflow](http://stackoverflow.com/questions/14083950/duplicate-id-tag-null-or-parent-id-with-another-fragment-for-com-google-androi/14695397#14695397).
* The third and final problem was that the `onMapReady(GoogleMap)` method was not executed if the card was loaded. By adding the code below was resolved.

```java
MapFragment mapFragment = (MapFragment) getFragmentManager().findFragmentById(R.id.mapFragment);
mapFragment.getMapAsync(RoeteActivity.this);
```

## To obtain the coordinates

To obtain the coordinates of the new location activity, there is a Google API with the following URL:

[<code>http://maps.googleapis.com/maps/api/geocode/json?sensor=false&language=nlbe&address=<b>graaf%20karel%20de%20goedelaan%20kortrijk</b></code>](http://maps.googleapis.com/maps/api/geocode/json?sensor=false&language=nlbe&address=graaf%20karel%20de%20goedelaan%20kortrijk)

The bold part is the entered address to the activity. Google minding typos and spelling errors. The returned JSON data is then read out, processed, stored in the warehouse and returned to the activity.

## Save imported places

The `LocatieRepo` is used to write the entered places like local storage on the device. For all locations to write in reading is used JSON.

# Source material and documentation

* presentations and demo’s [mr. **@Walcarius** S. ][7] for the course Mobile App. Development
* Image on navigation drawer: [pixabay.com][4]
* Icon application: [iconmonstr.com][5]
* Stack Overflow: 
  * [`mapview.onmapready()` never called in fragment for load google map in mapview][1]
  * [loading fragment with google map gives exception when return][2]
  * [duplicate id tag null or parent id with another fragment for `com.google.android.gms.maps.MapFragment`][3]
* Google documentation: [developers.google.com/maps][6]

[1]: http://stackoverflow.com/questions/36809284/mapview-onmapready-never-called-in-fragment-for-load-google-map-in-mapview
[2]: http://stackoverflow.com/questions/37204838/loading-fragment-with-google-map-gives-exception-when-return
[3]: http://stackoverflow.com/questions/14083950/duplicate-id-tag-null-or-parent-id-with-another-fragment-for-com-google-androi/14695397#14695397
[4]: https://pixabay.com/en/map-location-navigation-symbol-525349/
[5]: http://iconmonstr.com/crosshair-10/
[6]: https://developers.google.com/maps/documentation/android-api/
[7]: https://github.com/walcariuss