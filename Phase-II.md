# Development cycle II
## AboutScreen
To implement the `aboutListView` widget, we used the `ListView.builder` constructor. The documentation can be found [here](https://flutter.dev/docs/cookbook/lists/long-lists). 

Below can be found some sources of inspiration for the realisation of the About Screen: 
*  [About lists](https://pusher.com/tutorials/flutter-listviews) 
*  [About expandable cards](https://stackoverflow.com/questions/54986328/how-to-make-expandable-card)

## AddProfileScreen
To design this screen, we used the `Column` class with a few `Container` for the picture, the two text fields and the save button.

Here are the main classes which have been used :
- `RawMaterialButton` for the picture button, documentation [here](https://api.flutter.dev/flutter/material/RawMaterialButton-class.html),
- `CircleAvatar` for the picture image, documentation [here](https://api.flutter.dev/flutter/material/CircleAvatar-class.html),
- `TextField` for the text fields, documentation [here](https://api.flutter.dev/flutter/material/TextField-class.html),
- `RaisedButton` for the save button, documentation [here](https://api.flutter.dev/flutter/material/RaisedButton-class.html),
- `ButtonTheme` to adapt the size of the save button documentation [here](https://api.flutter.dev/flutter/material/ButtonTheme-class.html).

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

## PreferencesScreen
The preferences screen uses the following widgets, which have been created in order to build the screen:
* `DropdownWidget`: Widget implementing a dropdown menu, using `DropdownButton` class [documentation](https://api.flutter.dev/flutter/material/DropdownButton-class.html)
* `ChargeSliderWidget`: Widget implementing a slider, using `FluidSlider` class [package](https://pub.dev/packages/flutter_fluid_slider)
* `CheckboxOptionsWidget`: Widget implemeting a row containing a checkbox and text, using `CheckboxListTile` class [documentation](https://api.flutter.dev/flutter/material/CheckboxListTile-class.html)
* `SwitchOptionsWidget`: Widget implementing a row containing two options and a switch in between which uses `Switch` class [documentation](https://api.flutter.dev/flutter/material/Switch-class.html)


## YourCards
The `Your Cards` screen uses the following widgets, which have been created in order to build the screen: 
* `SearchBarCards`: Widget implementing a search bar, using `TextField` class with a `controller` which will take care of the filtering part
* `CardList`: Widget implementing a horizontal listview of the cards (names and pictures) stored in a database. For now the database is just three arrays in the `CardList` widget, but once the Database Manager will be ready, the widget will be updated accordingly
The text of each card is a hyperlink that launches the URL corresponding to the card [documentation](https://stackoverflow.com/questions/43583411/how-to-create-a-hyperlink-in-flutter-widget)
* `FloatingActionButton`: Widget implementing a flotation button that links to the `Add Cards` screen, using `Navigator`

Below can be found some sources of inspiration for the realisation of the MyCards Screen: 
*  [Horizontal ListView](https://www.youtube.com/watch?v=6C5qvdUEfNc) 
*  [Floating Action Button](https://medium.com/@agungsurya/create-a-simple-animated-floatingactionbutton-in-flutter-2d24f37cfbcc)
*  [Search/Filter from a Database 1](https://inducesmile.com/google-flutter/how-to-filter-or-search-listview-in-flutter/)
*  [Search/Filter from a Database 2](https://www.youtube.com/watch?v=-EUsRa2G1zk)