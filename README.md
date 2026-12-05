# NX-FanControl

### Requirements

[devkitPro](https://devkitpro.org/wiki/Getting_Started)

### Building from source

```
git clone --recurse-submodules https://github.com/Zathawo/NX-FanControl.git
cd NX-FanControl
make all
```

### Translations

Place UTF-8 JSON files in `sdmc:/config/NX-FanControl/lang/`.
The overlay uses the language selected in Ultrahand (`default_lang`).
Use the original English UI strings as keys. Missing entries retain the original text.
All 12 languages (de, en, es, fr, it, ja, ko, nl, pt, ru, zh-hans, zh-hant) are included in `out/config/NX-FanControl/lang/` after building.
Reopen the overlay after editing a translation file.
