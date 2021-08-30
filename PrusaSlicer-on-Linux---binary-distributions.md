We at Prusa Research build and test AppImages and self-containing binary blobs. These AppImages and binary blobs are available at [github Releases page]( https://github.com/prusa3d/PrusaSlicer/releases) and [Prusa3D drivers page](https://www.prusa3d.com/drivers/). We build our binary Linux distributions using a fixed set of dependencies. Namely, we build PrusaSlicer using a [patched wxWidgets 3.1.4 library](https://github.com/prusa3d/wxwidgets/tree/v3.1.4-patched).

Pre-compiled PrusaSlicer is also available through all major Linux distributions (Ubuntu, Debian, Fedora / CentOS, SuSE, Arch Linux), as FlatPak or Snap image. While we at PrusaSlicer are thankful to the contributors, these distribution channels are not officially tested by PrusaResearch thus not guaranteed to be working or up to date.

As wxWidgets 3.1.xx is still considered unstable (binary API is not considered stable), Linux distros often contain old wxWidgets 3.0 only. While PrusaSlicer compiles against wxWidgets 3.0, one may experience some user interface glitches.

FlatPak build of PrusaSlicer [is available at FlatHub](https://flathub.org/apps/details/com.prusa3d.PrusaSlicer). [FlatPak build](https://github.com/flathub/com.prusa3d.PrusaSlicer) is maintained by @xarbit, thanks a lot.

Snap build of PrusaSlicer [is available at snapcraft.io](https://snapcraft.io/prusa-slicer). [Snap build](https://github.com/ivocavalcante/PrusaSlicer-snap) is maintained by @ivocavalcante, thanks a lot.

FlatPak and Snap builds may be best discussed at [github issue #1124](https://github.com/prusa3d/PrusaSlicer/issues/1124).

Raspberry PI 4 and ChromeOS on ARM users may find these [Linux builds](https://github.com/davidk/PrusaSlicer-ARM.AppImage/releases/tag/version_2.3.3) by @davidk useful.