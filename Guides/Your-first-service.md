Decorate your services with `@Service`:

```dart
@Service()
class MyService {}
```

Decorate in your entry point file one top level symbol with `@GenerateServiceProviderPlugin`:

```dart
// my_entrypoint.dart

import 'package:catalyst_builder_contracts/catalyst_builder_contracts.dart';

@GenerateServiceProviderPlugin(
  pluginClassName: 'ExampleProviderPlugin', // Enter a name that is used for the service provider class
)
void main() {
  // ...
}
```

Then run `pub run build_runner build` or `flutter pub run build_runner build`. <br>
You can also run `pub run build_runner watch` or `flutter pub run build_runner watch` to update the provider
automatically as you perform changes.

You should see a new file `*.catalyst_builder.plugin.g.dart` after the build. Import it to use the service provider.

```dart
// my_entrypoint.dart

// Import the service provider 
import 'my_entrypoint.catalyst_builder.plugin.g.dart';

@GenerateServiceProvider()
void main() {
  // Create a new instance of the service provider
  var provider = ServiceContainer();
  provider.useExampleProviderPlugin();

  // Boot it to wire services
  provider.boot();

  // Resolve a service.
  var myService1 = provider.resolve<MyService>();

  // Inferred types are also supported
  MyService myService2 = provider.resolve();
}
```
