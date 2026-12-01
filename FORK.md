# Fork notes

This is a fork of [maplibre/flutter-maplibre-gl](https://github.com/maplibre/flutter-maplibre-gl),
branch `custom-attribution-0.26.2`, based on tag `v0.26.2`.

## Why

[FieldSketch](https://github.com/tmatsumoto-conn-with) (a disaster-response field app)
renders map attributions in its own accessible widget, so that the attribution text is
readable with screen readers, sized for field use, and consistent across the Web console
and the mobile app. The upstream SDK always shows its built-in attribution button on
Android and iOS, which would duplicate the notice.

## What changed

* `MapLibreMap(attributionButtonEnabled: bool = true)` — when `false`, the built-in
  attribution button is not shown. This mirrors `attributionControl: false` in
  MapLibre GL JS.
* `MapLibreMapController.getAttributions()` — the attribution strings of every source
  in the current style (style order, deduplicated), regardless of layer visibility.
  New platform-channel method `style#getAttributions`.

* Android: CJK ideographs, kana and hangul are rendered with the system's `sans-serif`
  font (`MapLibreMapOptions.localIdeographFontFamily`), the same default the Android SDK
  uses when the map view is inflated from XML. The programmatic options used by this
  plugin left it unset, so CJK labels were fetched from the style's glyph PBFs and did
  not render when those PBFs omit CJK ranges (e.g. Protomaps' Noto Sans). iOS already
  renders CJK locally by default (`MLNIdeographicFontFamilyName`).
* iOS: `CameraUpdate.newLatLngZoom` converts the zoom to an altitude at the **destination**
  latitude. Upstream used the current center's latitude, so moving the camera to another
  latitude landed slightly below the requested zoom (e.g. 11.99… for 12) and MapLibre
  rendered the lower tile zoom (tiles are chosen by `floor(zoom)`), dropping minor roads.

The button is hidden but the attribution **data stays exposed**; an app that disables the
button MUST display the attributions itself, as required by the data licences
(e.g. ODbL for OpenStreetMap). This is custom attribution rendering, not a way to hide
the licence notice.

## Intended for upstreaming

The change is kept minimal and follows the existing option/channel patterns so it can be
proposed to upstream as-is. Until then, depend on it with:

```yaml
dependencies:
  maplibre_gl:
    git:
      url: https://github.com/tmatsumoto-conn-with/flutter-maplibre-gl.git
      ref: <commit sha>
      path: maplibre_gl
```

## Licence

The upstream BSD-2-Clause licence (`LICENSE`) is preserved unchanged; the fork is
distributed under the same terms.
