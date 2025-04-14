Catalyst Builder is a dependency injection provider builder for both, Dart and Flutter. It's easy to use and dependency
injection is almost done automatically. You only have to decorate your services with `@Service` and the build_runner
will create a service provider for you.

The project is made of three packages:
- [catalyst_builder](https://pub.dev/packages/catalyst_builder) (code generator),
- [catalyst_builder_container](https://pub.dev/packages/catalyst_builder_container) (service container) and
- [catalyst_builder_contracts](https://pub.dev/packages/catalyst_builder_contracts) (annotations, interfaces, etc.)

# Installation & Setup
- [Installation](Installation)

# Guides
- [Your first service](Your-first-service)
- [Service lifetime](Service-lifetime)
- [Exposing services for abstractions](Exposing)
- [Preloading services](Preloading-services)
- [Parameters](Parameters)
- [Service maps](Service-maps)
- [Service registration at runtime](Runtime-registration)
- [Sub providers with additional services](Sub-providers)
- [Tagged services](Tagged-services)
- [Include services from dependencies](Include-dependencies)

# Upgrading
- [Upgrade to v5](v5)
- [Upgrade to v4](v4)
- [Upgrade to v3](v3)
