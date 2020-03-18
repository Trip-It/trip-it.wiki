# Development cycle II
## AboutScreen
To implement the `aboutListView` widget, we used the `ListView.builder` constructor. The documentation can be found [here](https://flutter.dev/docs/cookbook/lists/long-lists). 

Below can be found some sources of inspiration for the realisation of the About Screen: 
*  [About lists](https://pusher.com/tutorials/flutter-listviews) 
*  [About expandable cards](https://stackoverflow.com/questions/54986328/how-to-make-expandable-card)

## Naming 

### Task manager
The app had no name when displayed in the Task Manager for Android. Therefore we changed the `Material App` in the main by adding `title:"Trip It!"`. The documentation can be found [here](https://stackoverflow.com/questions/50615006/flutter-where-is-the-title-of-material-app-used). 

### AppBar
The titles in the `AppBar` of the screens are now centered. Use the following code to center the title in future screens:
```
AppBar(
   centerTitle: true,
   title: Text("centered Title"),
),
```
##YourCards
https://www.youtube.com/watch?v=6C5qvdUEfNc
https://medium.com/@agungsurya/create-a-simple-animated-floatingactionbutton-in-flutter-2d24f37cfbcc
https://inducesmile.com/google-flutter/how-to-filter-or-search-listview-in-flutter/
https://www.youtube.com/watch?v=-EUsRa2G1zk