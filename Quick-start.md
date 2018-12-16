Firstly add the dependency to your project as explained [here](https://pub.dartlang.org/packages/rubber#-installing-tab-)
Now add the *SingleTickerProviderStateMixin* to the State containing the bottomsheet.
```dart
class _MyHomePageState extends State<MyHomePage> with SingleTickerProviderStateMixin {
    ...
```
Then create the RubberAnimationController object that controls the bottomsheet animation.
```dart
@override
  void initState() {
    _controller = RubberAnimationController(
        vsync: this, // Thanks to the mixin
    );
    super.initState();
  }
```
And finally add the bottomsheet to our layout with:
```dart
RubberBottomSheet(
    lowerLayer: _getLowerLayer(), // The underlying page
    upperLayer: _getUpperLayer(), // The bottomsheet content
    animationController: _controller, // The one we created earlier
)
```
