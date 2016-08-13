> Ce wiki est verlag soumis au projet.

# Indice

1. [Le but de l'application](https://github.com/HeinPauwelyn/Routeplanner/wiki/Fran%C3%A7ais#le-but-de-lapplication)
2. [Opération et captures d'écran de la application](https://github.com/HeinPauwelyn/Routeplanner/wiki/Fran%C3%A7ais#exploitation-et-captures-d%C3%A9cran-de-lapplication)
3. [La concrétisation](https://github.com/HeinPauwelyn/Routeplanner/wiki/Fran%C3%A7ais#la-concr%C3%A9tisation)
   1. [La carte](https://github.com/HeinPauwelyn/Routeplanner/wiki/Fran%C3%A7ais#la-carte)
   2. [Pour obtenir les coordonnées](https://github.com/HeinPauwelyn/Routeplanner/wiki/Fran%C3%A7ais#pour-obtenir-les-coordonn%C3%A9es)
   3. [Enregistrer endroits importés](https://github.com/HeinPauwelyn/Routeplanner/wiki/Fran%C3%A7ais#enregistrer-endroits-import%C3%A9s)
4. [Matériel source et documentation](https://github.com/HeinPauwelyn/Routeplanner/wiki/Fran%C3%A7ais#mat%C3%A9riel-source-et-documentation)

# Le but de l'application

L'objectif est d'être facilement amené d'un point sur la terre à un autre point. Sur la carte Google, vous trouverez deux broches. Il est également d'atteindre même tracé une ligne entre deux points en quelques mots votre destination ou facile de trouver le chemin le plus court à travers la voiture.

Vous trouverez ici deux captures d'écran de la carte.

<img src="https://cloud.githubusercontent.com/assets/16222780/17628030/c0196420-60b3-11e6-822e-35cf5af25978.png" width = "250" /> <img src="https://cloud.githubusercontent.com/assets/16222780/17628041/c8568924-60b3-11e6-8d58-2309d2e60e15.png" height = "250" />

# Exploitation et captures d'écran de l'application

Sur le premier écran, vous pouvez spécifier un point de départ et d'arrivée. Vous pouvez appuyer sur la loupe pour vos emplacements précédemment entrées déjà trouvés et entrer à nouveau sur l'écran central. Enfin, vous pouvez cliquer sur le dernier écran pour entrer dans un nouvel emplacement. Entrez l'emplacement dans la zone de texte et cliquez sur le bouton de rafraîchissement pour confirmer l'emplacement. Cette utilisée pour déterminer une API Google pour l'adresse complète et les coordonnées de l'emplacement.

![image](https://cloud.githubusercontent.com/assets/16222780/17628140/3f6b8d16-60b4-11e6-9044-13903ee3f7a2.png)

Ci-dessous vous voyez à nouveau les clips en mode paysage.

![image](https://cloud.githubusercontent.com/assets/16222780/17628180/69fab6ba-60b4-11e6-846d-f01769dac77c.png)

Le tiroir de navigation, vous pouvez aller facilement naviguer entre les différents fragments.

<img src="https://cloud.githubusercontent.com/assets/16222780/17629116/184886da-60b9-11e6-9c46-98f5b2ec6c6a.png" width = "250" />

# La concrétisation

## La carte

La carte Google a été obtenue par l'ajout d'une nouvelle carte de _'Google Acticity'_. Ici, cependant, j'ai changé quelques petites choses. Tout d'abord, je l'ai fait la `Activity` adaptée en utilisant un` Fragment` et remplacer la méthode `newInstance () donc j'ai appelé avec un objet` route`.

![image](https://cloud.githubusercontent.com/assets/16222780/17628230/bd7b694c-60b4-11e6-998a-f3ec2d198f79.png)

Par la suite, on a ajouté dans le onMapReady (GoogleMap) le code `` pour la mise en place des broches et le polygone. Ceci est formaté comme suit.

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

Ici, je rencontré quelques problèmes.

* Le premier problème était que la carte n'a pas répondu aux actions de l'utilisateur. Ceci est maintenant résolu en ignorant la bibliothèque de support.
* Voulait aussi la carte ne recharger lorsque l'utilisateur veut le voir pour une deuxième fois. Ceci est résolu par la réponse à [cette question sur Stack Overflow](http://stackoverflow.com/questions/14083950/duplicate-id-tag-null-or-parent-id-with-another-fragment-for-com-google-androi/14695397#14695397).
* Le troisième et dernier problème était que le onMapReady (GoogleMap) méthode `` n'a pas été exécutée si la carte a été chargé. En ajoutant le code ci-dessous a été résolu.

```java
MapFragment mapFragment = (MapFragment) getFragmentManager().findFragmentById(R.id.mapFragment);
mapFragment.getMapAsync(RoeteActivity.this);
```

## Pour obtenir les coordonnées

Pour obtenir les coordonnées de la nouvelle activité de localisation, il y a une API Google à l'adresse URL suivante:

[<code>http://maps.googleapis.com/maps/api/geocode/json?sensor=false&language=nlbe&address=<b>graaf%20karel%20de%20goedelaan%20kortrijk</b></code>](http://maps.googleapis.com/maps/api/geocode/json?sensor=false&language=nlbe&address=graaf%20karel%20de%20goedelaan%20kortrijk)

La partie en gras est l'adresse indiquée à l'activité. Google garde fautes de frappe et d'orthographe. Les données JSON renvoyée est ensuite lue, traitée, stockée dans l'entrepôt et est retourné à l'activité.

## Enregistrer endroits importés

Le `LocatieRepo` est utilisé pour écrire les lieux entrés comme le stockage local sur le périphérique. Pour tous les endroits à écrire en lecture est utilisé JSON.

# Matériel source et documentation

* présentations et démos [mr. Walcarius S.][7] pour le cours Mobile App. Development
* Image sûr le navigation drawer: [pixabay.com][4]
* Logo application: [iconmonstr.com][5]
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