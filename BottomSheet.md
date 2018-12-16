To instantiate the bottomsheet use:
```dart
RubberBottomSheet(
     lowerLayer: _lowerLayer, // The page under the bottomsheet
     upperLayer: _upperLayer, // The bottomsheet content
     animationController: _controller,
)
```
See [Animation controller](https://github.com/mcrovero/rubber/wiki/Animation-controller)

For every widget in the bottomsheet subtree is available the *RubberBottomSheetScope* that currently can only hide and show the bottomsheet with:
```dart
RubberBottomSheetScope.of(context).display.value = true; //false
```