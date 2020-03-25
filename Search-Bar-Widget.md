To implement the search bar widget, we used the mapbox_search_flutter package. The documentation can be found [here](https://pub.dev/packages/mapbox_search_flutter).

This widget too uses tiles requested from mapbox.com, where the access required an access token (free of charge).

It can give the coordinates of the selected place, next is to implement what to do after selecting a place, and use these coordinates to update the map position.