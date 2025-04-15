# Service registration at runtime

Sometimes you need to register services at runtime. For this, you can use the `register` method:

```dart
void main() {
  var container = ServiceContainer();

  container.register(
        (container) => MySelfRegisteredService(container.resolve()),
  );

  var selfRegistered = container.resolve<MySelfRegisteredService>();
  selfRegistered.sayHello();
}
```