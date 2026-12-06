# Obs Lite AppImage

Build the x86_64 release following the Linux instructions in the [project README](../../README.md). Cargo generates `icon256.png` under `target/release/build/obs-lite-<hash>/out/`. From the repository root, use [cargo-about 0.9.2](https://github.com/EmbarkStudios/cargo-about/releases/tag/0.9.2) to generate the dependency notices. Then pass the icon from your release build and the executable [AppImage appimagetool](https://github.com/AppImage/appimagetool/releases) to the packaging script.

```sh
cargo about generate --locked --fail --target x86_64-unknown-linux-gnu about.hbs -o THIRD-PARTY-LICENSES.html
packaging/appimage/build.sh /path/to/appimagetool target/release/obs-lite \
  /path/to/icon256.png "$PWD/ObsLite-x86_64.AppImage"
```

The AppImage packages the native recorder and desktop metadata. It loads GStreamer libraries and plugins from the host. On Debian 13, the runtime packages include `libgstreamer1.0-0`, `libgstreamer-plugins-base1.0-0`, `gstreamer1.0-pipewire`, and the `gstreamer1.0-plugins-{base,good,bad,ugly}` and `gstreamer1.0-libav` plugin sets. Screen capture also requires a graphical session with PipeWire and a working screen-sharing portal for your desktop. Hardware encoding uses the host's GPU drivers.

On a machine without FUSE, run `APPIMAGE_EXTRACT_AND_RUN=1 ./ObsLite-x86_64.AppImage`. The binary built on Debian 13 targets that distribution's system libraries.

## Black preview after selecting a screen

On Debian 13, the desktop can show the screen picker even when GStreamer is missing its PipeWire capture plugin. If the preview stays black and Obs Lite asks you to add a source again, install the plugin and reopen the AppImage.

```sh
sudo apt install gstreamer1.0-pipewire
```

This AppImage is an unofficial ZonaEducacional build of [Obs Lite](https://github.com/25Dark25/ObsLite). The package includes the upstream MIT license and third-party notices under `usr/share/doc/obs-lite/`.
