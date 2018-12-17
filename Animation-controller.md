The animation controller is responsible for the state of the bottomsheet and the animations.
```dart
_controller = RubberAnimationController(
    vsync: this,
    lowerBound: 0.15, // The percentage at which the bottomsheet is collapsed
    halfBound: 0.5, // The percentage when half expanded
    upperBound: 0.9, // The percentage when expanded
    duration: Duration(milliseconds: 200), // The animation duration
    springDescription: _mySpringDescription
);
```
The halfBound parameter is optional, if not defined the bottomsheet will anchor only to the lower and upper bounds.
The springDescription, also optional, changes the physics behind the fling animation.
```dart
// Default spring description
final SpringDescription _mySpringDescription = SpringDescription.withDampingRatio(
  mass: 1.5, // The weight of the bottomsheet
  stiffness: 300.0, // Defines the spring constant
  ratio: 0.4, // The damping ratio
);

// A possible alternative with no bounce
final SpringDescription _mySpringDescription = SpringDescription.withDampingRatio(
  mass: 1.0,
  stiffness: 500.0,
  ratio: 1.0,
);
```
...more at [Andorid Developers](https://developer.android.com/guide/topics/graphics/spring-animation#setting-properties)

To interact with the animation controller you can use: 
```dart
// Animate the bottomsheet to that state with spring animation (value = upperBound,lowerBound,halfBound)
_controller.launchTo(value); 

// For linear animation
_controller.expand();
_controller.halfExpand();
_controller.collapse();
```