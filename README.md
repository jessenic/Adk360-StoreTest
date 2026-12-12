# ADK Store Test

A test app for the [Silverdash360 store](https://github.com/Digiex/Silverdash360-Store): an app made with
`dotnet new xbox360app` from the [Xbox 360 Homebrew App Development Kit](https://digiex.github.io/Xbox360ADK/), whose
releases come from the template's workflow (`.github/workflows/release.yml`). Pushing a `v*` tag builds the app,
attests the zip and publishes the release, which the store then lists.

```
dotnet build -c Release
```

makes `bin\Release\xbox`, the package. See [The Silverdash360 store](https://digiex.github.io/Xbox360ADK/store/).

PolyForm Noncommercial License 1.0.0 ([LICENSE.md](LICENSE.md)).
