## Font File Formats :

[TrueType File Format](https://developer.apple.com/fonts/TrueType-Reference-Manual/)

[OpenType File Format](https://docs.microsoft.com/en-us/typography/opentype/spec/)

## Icon Fonts :

* [FiraCode : free monospaced font with programming ligatures](https://github.com/tonsky/FiraCode)
* [weather](https://github.com/erikflowers/weather-icons)

## Git tricks :

Update all submodules and set to master : [Found here](https://stackoverflow.com/questions/10168449/git-update-submodules-recursively)
```cpp
git submodule init
git submodule update
git submodule foreach 'git fetch origin; git checkout $(git rev-parse --abbrev-ref HEAD); git reset --hard origin/$(git rev-parse --abbrev-ref HEAD); git submodule update --recursive; git clean -dfx'
```
