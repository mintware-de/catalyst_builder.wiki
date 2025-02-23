---
title: Include services from dependencies
---

By default, the builder includes only services from the root package.
If you've dependencies that provides decorated services (`@Service`) you need to set `includePackageDependencies` to
true.

```dart
@GenerateServiceProvider(
  providerClassName: 'ExampleProvider',
  includePackageDependencies: true, // Set this to true
)
```