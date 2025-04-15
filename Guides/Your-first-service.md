Decorate your services with `@Service`:

```dart
@Service()
class MyService {}
```

Decorate in your entry point file one top level symbol with `@GenerateServiceContainerPlugin`:

```dart
// my_entrypoint.dart

import 'package:catalyst_builder_contracts/catalyst_builder_contracts.dart';

@GenerateServiceContainerPlugin(
  pluginClassName: 'ExampleContainerPlugin', // Enter a name that is used for the service container class
)
void main() {
  // ...
}
```

Then run `pub run build_runner build` or `flutter pub run build_runner build`. <br>
You can also run `pub run build_runner watch` or `flutter pub run build_runner watch` to update the container
automatically as you perform changes.

You should see a new file `*.catalyst_builder.plugin.g.dart` after the build. Import it to use the service container.

```dart
// my_entrypoint.dart

// Import the service container 
import 'my_entrypoint.catalyst_builder.plugin.g.dart';

@GenerateServiceContainer()
void main() {
  // Create a new instance of the service container
  var container = ServiceContainer();
  container.useExampleContainerPlugin();

  // Boot it to wire services
  container.boot();

  // Resolve a service.
  var myService1 = container.resolve<MyService>();

  // Inferred types are also supported
  MyService myService2 = container.resolve();
}
```
