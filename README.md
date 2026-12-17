# Letter Box — Android app

Letter Box is a private messaging app for a closed community, built on
[Element X Android](https://github.com/element-hq/element-x-android) v26.12.2 (AGPL-3.0).

- `letterbox.patch` — every change made to Element X Android: the Letter Box name and icon,
  package `in.letterbox.chat`, sign-in locked to the Letter Box server, no self sign-up,
  and notifications through the Letter Box push service.
- `.github/workflows/build.yml` — builds the APK on GitHub: it downloads Element X Android
  v26.12.2, applies `letterbox.patch`, and uploads the APK.

## Licence

Element X Android is licensed under AGPL-3.0. This repository publishes the source changes
for the Letter Box build under the same licence.
