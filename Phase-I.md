# Development cycle I
## AppIcon
We used the `Flutter Launcher Icons` package which simplifies the task of updating the Flutter app's launcher icon. It allows us to choose what platform we wish to update the launcher icon for and it creates all the icon files needed for all the Android and all the IOS versions.

Find package description here: 
[Flutter Launcher Icons](https://pub.dev/packages/flutter_launcher_icons)

## AppName
For Android: 
We modified `android/app/src/main/AndroidManifest.xml`, inside the `application` tag, we changed `android:label="Trip It!"`. 

For IOS: 
We modified `ios/Runner/Info.plist`, we changed 
```
<key>CFBundleName</key> 
<string>Trip It!</string>
```
## Drawer Widget
To implement the `drawer` widget, we used the `drawer` Flutter class. The documentation can be found [here](https://api.flutter.dev/flutter/material/Drawer-class.html).
We created a class whose constructor returns a `drawer` with all the parameters it needed to fit the specifications.

## Map Widget

To implement the `map` widget, we used the `flutter_map` package. The documentation can be found [here](https://pub.dev/packages/flutter_map). 

In it's first version the widgets uses tiles requested from _mapbox.com_, where the access required an _access token_ (free of charge).

Furthermore, the current implementation shows a `marker` at the coordinates of the city of Grenoble to illustrate the usage of markers.

## Search Bar Widget

To implement the `searchbar` widget, we used the `mapbox_search_flutter` package. The documentation can be found [here](https://pub.dev/packages/mapbox_search_flutter).

This widget too uses tiles requested from mapbox.com, where the access required an access token (free of charge).

It can give the coordinates of the selected place, next is to implement what to do after selecting a place, and use these coordinates to update the map position.
