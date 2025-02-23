---
title: Service registration at runtime
version: '>v2.1.0'
---

Sometimes you need to register services at runtime. For this, you can use the `register` method:

```dart
void main() {
  var provider = ExampleProvider();

  provider.register(
        (provider) => MySelfRegisteredService(provider.resolve()),
  );

  var selfRegistered = provider.resolve<MySelfRegisteredService>();
  selfRegistered.sayHello();
}
```