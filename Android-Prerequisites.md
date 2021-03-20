**1.** The following packages are required by the build scripts.
```
autoconf automake libtool pkg-config curl git
```

**2.** These optional packages should be installed only if you want to build corresponding external libraries.
```
cmake gcc gperf texinfo yasm nasm bison autogen wget autopoint meson ninja
```

- **autogen** required for libsndfile
- **bison** > 2.4, **wget**, **autopoint** required for gnutls
- **cmake v3.9.x or later** required by libwebp and x265
- **gcc** required by freetype and fribidi
- **gperf** required by fontconfig
- **meson** > 0.47, **ninja** for dav1d
- **nasm** required for x264 on x86 and x86-64 platforms
- **texinfo** required by gmp on some platforms
- **yasm** required for libvpx and x265 on some platforms

**3.** Android builds require these additional packages.
- **Android SDK Build Tools**
- **Android NDK r21e** or later with LLDB and CMake as shown in [Android NDK Guide](https://developer.android.com/ndk/guides)