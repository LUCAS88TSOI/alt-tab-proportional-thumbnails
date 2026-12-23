# Alt+Tab Proportional Thumbnails

[Install](#install) · [繁體中文](README.zh-TW.md)

A [Windhawk](https://windhawk.net/) mod for Windows 11 that makes Alt+Tab thumbnails match how big your windows really are: large windows look large, small windows look small.

![Five windows in native Alt+Tab, where most thumbnails are equally tall, and with the mod, where they keep their relative sizes](images/comparison.png)

## Why

Windows shrinks large windows to a common height in Alt+Tab and never enlarges small ones. A big window and a small one can end up with the same thumbnail, so size tells you nothing about which window is which.

This mod uses one scale for all thumbnails. It picks the largest scale that fits every open window without Windows shrinking any of them further, so the proportions hold with two windows or thirty.

## Measured sizes

Taken on a 2560×1440 screen. Percentages are the thumbnail width relative to the real window width.

| Window | Native thumbnail | With this mod |
| ---: | ---: | ---: |
| 1600×1000 | 374×234 (23%) | 495×309 (31%) |
| 800×500 | 374×234 (47%) | 246×153 (31%) |
| 400×250 | 374×234 (94%) | 123×76 (31%) |
| 400×1000 | 92×234 (23%) | 123×310 (31%) |
| 1200×300 | 624×156 (52%) | 371×92 (31%) |

The scale depends on your screen and open windows. Adding 3, 7 and 25 windows of 1400×900 to these five gave 20%, 23% and 17%, and the five measured windows stayed within one percentage point of each other each time.

## Install

Requires Windows 11 24H2, 25H2 or 26H2 (x64) and [Windhawk](https://windhawk.net/).

1. Open [`alt-tab-proportional-thumbnails.wh.cpp`](alt-tab-proportional-thumbnails.wh.cpp) and copy the whole file.
2. In Windhawk, click **Create a new mod**.
3. Replace everything in the editor with the code you copied.
4. Compile the mod and enable it.

The mod is not in Windhawk's official catalog yet, so searching for it inside Windhawk will not find it.

To go back to native Alt+Tab, disable the mod in Windhawk.

## Settings

| Setting | Default | What it does |
| --- | ---: | --- |
| Fixed scale (%) | `0` | `0` picks the scale automatically. `1` to `100` sets a fixed percentage. Windows still shrinks thumbnails that do not fit, so a high value can break the proportions. |
| Minimum side (pixels) | `0` | Minimum length of a thumbnail's shortest side, in pixels. `0` means no minimum. Set it if tiny windows become hard to recognize; windows raised to the minimum are no longer in proportion, and Windows may shrink larger thumbnails to make room. |

## Limitations

- For Windows 11 24H2, 25H2 and 26H2, which share the same shell files. On other versions the mod does not load.
- Tested only on 26H2 (build 26300.10251) with Windhawk 1.7.3, x64, at 100% display scaling. ARM64 and other scaling levels are untested.
- Snap groups shown as one Alt+Tab entry are handled in code but untested.
- The automatic scale is based on the primary display and the current virtual desktop. If another mod shows Alt+Tab on a different display, or Alt+Tab also lists browser tabs or windows from other desktops, Windows may shrink some thumbnails further.
- Always-on-top windows can make Windows shrink some thumbnails further.
- The mod relies on private Windows symbols and layout rules, so a Windows update can break it. In rare cases explorer could stop responding. If that happens, disable the mod.
- When a very large window is open, small windows get very small thumbnails. The minimum side setting is there for that.
- Only Alt+Tab changes. Task View (Win+Tab) is not affected.

## How it works

Windows lays out Alt+Tab from the source size it reads for each window, through `WindowThumbnailFactoryBase::get_SourceSize` in `DesktopSwitcherDataModel.dll`. The mod hooks that function and multiplies every size by the same scale before the layout runs. To choose the scale, it reproduces the row layout that Alt+Tab uses, each time Alt+Tab opens. Windows still does the layout and drawing.

## Credits

The `get_SourceSize` hook is adapted from [Sticky Notes: Alt+Tab group](https://github.com/ramensoftware/windhawk-mods/pull/6277) by Choihyunseok1. The MIT copyright notices of Choihyunseok1, L3r0yThingz and David Trapp (CherryDT) are kept in the source file and in [LICENSE](LICENSE).

## License

[MIT](LICENSE)
