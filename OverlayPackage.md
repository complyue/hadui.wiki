# Hadui overlay package

A Haskell package can be incorporated into other projects to be published
with Hadui, by exposing functions from its modules, and web resources
placed under its `web` directory at package root, specifically, to
have the following in its `<pkg>.cabal` or `package.yaml`:

```yaml
data-files:
  - web/**/*
```

Then a Hadui project can list such a package in the `overlay` list
in its `hadui.yaml`, like:

```yaml
overlay:
  - haze
```
