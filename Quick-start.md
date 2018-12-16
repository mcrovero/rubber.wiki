Firstly add the dependency to your pubspec.yaml
```yaml
dependencies:
  rubber: ^0.1.1
```
And import it with:
```dart
import 'package:rubber/rubber.dart';
```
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
