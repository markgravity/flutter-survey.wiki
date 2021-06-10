# Introduction
<p align="center"><img src="https://i.ibb.co/R3wb5vP/Blank-diagram-Page-3.png"/></p>

The module is known as a feature, such: Login, Forget Password... and it's located at `lib/module`. 

Each module will contain: `View`, `Interactor`, `Presenter` & `Router` follow the definition of VIPER architecture and `Module`.

### What is `Module`? 
`Module` is a `StatelessWidget` with 3 missions
- Create instance for `View`, `Interactor`, `Presenter` & `Router`
- Connect between parts
<p align="center"><img src="https://i.ibb.co/sK2P6Y8/Blank-diagram-Page-5.png"/></p>

- Contain UI of this module
```dart
// HomeModule, a subclass of Module class
@override
Widget build(BuildContext context) {
  return const HomeViewImpl();
}

// App.dart
@override
Widget build(BuildContext context) {
  return HomeModule()
}
```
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

  void toggleAButtonHidden(bool isHidden);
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

To respond and update UI when a View Interface function is called, we use a [BehaviourSubject](https://pub.dev/documentation/rxdart/latest/rx/BehaviorSubject-class.html)
```dart
// _AViewImplState
final aButtonHidden = BehaviourSubject<bool>()

void toggleAButtonHidden(bool isHidden) {
  aButtonHidden.add(isHidden)     
}
```
Then we listen to this subject emits and update UI
```dart
// _AViewImplState
@override
Widget build(BuildContext context) {
  return Center(
     child: StreamSelector<bool>(
        stream: aButtonHidden,
        builder: (context, isHidden, child) => isHidden ? SizedBox().shrink() : Button("a button")
    )
  );
}
```
