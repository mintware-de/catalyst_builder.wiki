---
title: Config reference
---

Some parts of the builder can be configured by adding a `catalyst_builder` section to the `pubspec.yaml`

```yaml
# pubspec.yaml
name: your_package
# dependencies:
#   catalyst_builder: 
# ... 
catalyst_builder:
  cacheDir: '.cache/catalyst_builder'
```

| Property   | Type    | Description                                          | Default                 |
|------------|---------|------------------------------------------------------|-------------------------|
| `cacheDir` | String? | The path to the cache directory for preflight files. | .catalyst_builder_cache |
