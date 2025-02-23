---
title: Overview
---

Catalyst Builder is a dependency injection provider builder for both, Dart and Flutter. It's easy to use and dependency
injection is almost done automatically. You only have to decorate your services with `@Service` and the build_runner
will create a service provider for you.

The project is made of two packages, [catalyst_builder](https://pub.dev/packages/catalyst_builder) (code generator) and [catalyst_builder_contracts](https://pub.dev/packages/catalyst_builder_contracts) (annotations, interfaces, etc.)

# Installation & Setup
- [Installation](Installation.md)
- [Config reference](Config-reference.md)

# Guides
- [Your first service](Guides/Your-first-service.md)
- [Service lifetime](Guides/Service-lifetime.md)
- [Exposing services for abstractions](Guides/Exposing.md)
- [Preloading services](Guides/Preloading-services.md)
- [Parameters](Guides/Parameters.md)
- [Service maps](Guides/Service-maps.md)
- [Service registration at runtime](Guides/Runtime-registration.md)
- [Sub providers with additional services](Guides/Sub-providers.md)
- [Tagged services](Guides/Tagged-services.md)
- [Include services from dependencies](Guides/Include-dependencies.md)

# Upgrading
- [Upgrade to v4](Upgrading/v4.md)
- [Upgrade to v3](Upgrading/v3.md)
