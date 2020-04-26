# Guidelines

The following section contains some guidelines to follow while coding, in order to make the code more readable and in order to create a sufficient documentation throughout the development.


## General coding guidelines

The [Dart documentation](https://dart.dev/guides/language/effective-dart/style) gives some general coding guidelines. Here's a summary of the most important ones:

* Classes, enums, typedefs and type paramteres are written in `UpperCamelCase`, example:
```
class SliderMenu{ ... }
```
* Libraries, packages, directories and source file names are written `lowercase_with_underscores`, example:
```
import 'file_system.dart';
import 'slider_menu.dart';
```
* Class members, top-level definitions, variables and parameters are written using `lowerCamelCase`, example:
```
var item;

HttpRequest httpRequest;

void align(bool clearItems) {
  // ...
}
```

## Formatting

Flutter/Dart includes a handy little tool called **dartfmt**, which formats code automatically. To use it, just select all the lines of code you want to format and do a _right click_, in the options select _dartfmt_.

Use curly braces for all flow control statements just like in this example:
```
if (isWeekDay) {
  print('Bike to work!');
} else {
  print('Go dancing or read a book!');
}
```

## Documentation

Please document your code, so that it remains understandable for yourself and others (the classical please document thing...).

Dart provides another handy feature, **dartdoc**, which parses specially formatted comments into documentation. This documentation can be used, for example when using a `widget` in a `screen` class, to make sure whoever uses it gets which arguments the constructor needs, what the widget does and so on.

In order to use it you should use `///` comments (JavaDoc Style `/** ... */` is also supported but **dartdoc** is preferred). Here is an example on how to use it correctly:
```
/// Deletes the file at [path].
///
/// Throws an [IOError] if the file could not be found. Throws a
/// [PermissionError] if the file is present but could not be deleted.
void delete(String path) {
  ...
}
```
The square brackets in doc comments refer to in-scope identifiers. 

If you want to you could even use [markdown](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet) to format your doc comments.

Here you can find [more info](https://dart.dev/guides/language/effective-dart/documentation)
 about documentation with dart