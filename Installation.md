What you need to install depends on whether you are building an app that requires a DI container or whether you want 
to create a plugin for the service container.

```bash
dart pub add dev:build_runner catalyst_builder_contracts

# For app development you need the catalyst_builder package as a dependency
# dart pub add catalyst_builder

# For plugin development you need the catalyst_builder package as a dev-dependency
# dart pub add dev:catalyst_builder
```