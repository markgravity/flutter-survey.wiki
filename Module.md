# Introduction
The module is known as a feature, such: Login, Forget Password... and it's located at `lib/module`. 

Each module will contain: `View`, `Interactor`, `Presenter` & `Router` follow the definition of VIPER architecture.

<p align="center"><img src="https://i.ibb.co/R3wb5vP/Blank-diagram-Page-3.png"/></p>

# A module

## View

It requires 3 parts

**View Delegate**

```dart
abstract class AViewDelegate {
  void aButtonDidTap()

  void aTextFieldDidChange(String text)
}
```
**View Interface**
```dart
abstract class AView extends View<AViewDelegate> {
  static const viewKey = Key("view");

  void beginAnimation();
}
```
**View Implements**
```dart
class AViewImpl extends StatefulWidget {
  const AViewImpl() : super(key: AView.viewKey);

  @override
  _AViewImplState createState() => _AViewImplState();
}

class _AViewImplState
    extends ViewState<AViewImpl, AModule, AViewDelegate>
    implements AView {
}
```