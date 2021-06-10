# Introduction
<p align="center"><img src="https://i.ibb.co/R3wb5vP/Blank-diagram-Page-3.png"/></p>

The module is known as a feature, such: Login, Forget Password... and it's located at `lib/module`. 

Each module contains: `View`, `Interactor`, `Presenter` & `Router` follow the definition of VIPER architecture and `Module`.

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
# How to create a module

## View

It requires 3 parts

```dart
// Delegate
abstract class AViewDelegate {
  void aButtonDidTap()

  void aTextFieldDidChange(String text)
}

// Interface
abstract class AView extends View<AViewDelegate> {
  static const viewKey = Key("view");

  void toggleAButtonHidden(bool isHidden);
}

// Implements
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

### How's UI updated?
By adding event into [BehaviourSubject](https://pub.dev/documentation/rxdart/latest/rx/BehaviorSubject-class.html) each time a View Interface function is called, we listen to this subject to update the UI

```dart
// _AViewImplState
final aButtonHidden = BehaviourSubject<bool>()

void toggleAButtonHidden(bool isHidden) {
  aButtonHidden.add(isHidden)     
}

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
