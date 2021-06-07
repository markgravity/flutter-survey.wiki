### Problem
When begin I try to adapt VIPER architecture into this project, I faced the main problem that I can update UI normally as I did in iOS.
For example:
```swift
// presenter
view.hideAButton()

// view controller
func hideAButton() {
 aButton.isHidden = true
}
```

But, in Flutter we can't do something like that, we will end up with `StatefulWidget` and `setState` but it provides some problem

```dart
class AScreen extends StatefulWidget
```