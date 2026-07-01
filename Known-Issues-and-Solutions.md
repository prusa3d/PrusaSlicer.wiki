This document describes known problems that people ran into when running Slic3r and provides a way to solve them.


# Linux specific
## ibus incompatibility
If you have issues with weird behavior of keyboard input on Linux, please make sure you are not having the [ibus](https://github.com/ibus/ibus) tool running. It is known to cause issues with wxWidgets, see the discussion at [kicad list](https://bugs.launchpad.net/kicad/+bug/1385020/comments/13) and our github issue [#1943](https://github.com/prusa3d/Slic3r/issues/1943).

