Catalyst Builder is a dependency injection provider builder for both, Dart and Flutter. It's easy to use and dependency
injection is almost done automatically. You only have to decorate your services with `@Service` and the build_runner
will create a service provider for you.

The project is made of two packages, [catalyst_builder](https://pub.dev/packages/catalyst_builder) (code generator) and [catalyst_builder_contracts](https://pub.dev/packages/catalyst_builder_contracts) (annotations, interfaces, etc.)

# Installation & Setup
- [Installation](Installation)
- [Config reference](Config-reference)

# Guides
- [Your first service](Guides/Your-first-service)
- [Service lifetime](Guides/Service-lifetime)
- [Exposing services for abstractions](Guides/Exposing)
- [Preloading services](Guides/Preloading-services)
- [Parameters](Guides/Parameters)
- [Service maps](Guides/Service-maps)
- [Service registration at runtime](Guides/Runtime-registration)
- [Sub providers with additional services](Guides/Sub-providers)
- [Tagged services](Guides/Tagged-services)
- [Include services from dependencies](Guides/Include-dependencies)

# Upgrading
- [Upgrade to v4](Upgrading/v4)
- [Upgrade to v3](Upgrading/v3)
