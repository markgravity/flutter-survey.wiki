### Problem
When I begin trying to adapt VIPER architecture into this project, I faced the problem that I can't update UI normally as I did in iOS.

For example:
```swift
// presenter
view.hideAButton()

// view controller
func hideAButton() {
    aButton.isHidden = true
}
```

But we can't do something like this in Flutter, so we may end up with `StatefulWidget` and `setState` but they provide some problems. Let's me explain this by this example:

Imagine we have a StatefulWidget with child widgets like below, and our intent that when the user types a wrong email we will set an error message to `Error Label` otherwise, it will be emptied.

![](https://i.ibb.co/c2LbtQw/Blank-diagram.png)

So if we use `setState` for every time we want to update `Error Label` it will rebuild the whole tree
![](https://i.ibb.co/gg20xvk/Blank-diagram-Page-2.png)

This is bad because it reduces the performance, one thing that we sacrifice from native to have **_write once to everywhere_**

Ok, so to make it rights Flutter provides for us some solutions: [provider](https://pub.dev/packages/provider), [bloc](https://pub.dev/packages/bloc)