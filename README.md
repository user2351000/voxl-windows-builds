# voxl Windows builds

This public repository builds a pinned Windows `voxl.exe` from
[tembo/voxl](https://github.com/tembo/voxl) and publishes it as a GitHub Release.
The desktop workflow in
[user2351000/Windows-on-github](https://github.com/user2351000/Windows-on-github)
downloads the version and checksum pinned in its startup script.

Run the **Build voxl for Windows** workflow manually with an upstream release
version, or push a `voxl-v<version>` tag to this repository. Releases include
the executable, its SHA-256 checksum, and corresponding source archives.

## Licensing

voxl is MIT-licensed. Its Windows executable links x264, so upstream documents
the executable and anything distributing it as GPL-2.0. Each release includes
the voxl source and the x264 source plus the vcpkg port patches used to build
it. The x264 source bundle is generated from the exact source tree used by the
build.
