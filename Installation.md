What you need to install depends on whether you are building an app that requires a DI container or whether you want 
to create a plugin for the service container.

For both, app and plugin development:
```bash
dart pub add dev:build_runner            # Dart build runner for code generation
dart pub add dev:catalyst_builder        # The code generator for the service container plugin
dart pub add catalyst_builder_contracts  # The contracts package that contains annotations like @Service
```

For app development you additionally need the container
```bash
dart pub add catalyst_builder_container  # The container itself
```