# Hadui overlay package

A stack package can be incorporated into other projects to be published
with Hadui, by exposing functions from its modules, and web resources
placed under its `web` directory at package root, specifically, to
have the following in its `package.yaml`:

```yaml
data-files:
  - web/**/*
```

Then a stack project can list such a package in the `overlay` list
in its `hadui.yaml`, like:

```yaml
overlay:
  - haze
```
