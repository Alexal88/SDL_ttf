## VCMI memory-stream fork

This is an unofficial, AI-assisted modification of SDL_ttf for VCMI. The
[upstream project](https://github.com/libsdl-org/SDL_ttf) maintains the original library.

- [main](https://github.com/Alexal88/SDL_ttf/tree/main) tracks the experiment on SDL_ttf 3.3.0 at upstream revision 79fd27d.
- [vcmi-3.2.2](https://github.com/Alexal88/SDL_ttf/tree/vcmi-3.2.2) carries the same change on release 3.2.2 for our VCMI build.

When several sizes of a large color font share one SDL memory buffer,
FreeType can still copy large font tables per face through the read callback.
The fork exposes the original bytes to FreeType when the stream advertises a
matching memory pointer and size and the offset and lengths fit. Other streams
keep their usual read callback. The caller must keep the bytes valid and
unchanged until all dependent fonts have closed.

### What the Mac test measured

On macOS arm64 with SDL 3.4.20, FreeType 2.14.3, HarfBuzz 14.2.0 and
PlutoSVG off, the median increase in live heap allocations was 209.50 MiB
on upstream 79fd27d and 25.23 MiB with the change. The median increase in
process footprint was 210.44 and 25.75 MiB respectively. These are isolated
font measurements. Savings vary with the font and number of open faces.

Each of five pairs ran in separate processes, alternating order. After
TTF_Init, load NotoColorEmoji-Regular.ttf once (25,111,640 bytes, SHA-256
7fb39738ab18f10612d6f4595e2e8e47a0afdf34738460442d99cd0c344a4d90).
Open one SDL_IOFromConstMem stream with TTF_OpenFontIO and make eight
TTF_CopyFont copies of the first font. Use sizes 16 through 40 in steps of
three, alternating normal and bold starting with normal. Render U+1F6A2
once at each size and free the surfaces. Measure the increase from before
loading the file with all nine fonts still open. All 45 RGBA comparisons
matched byte for byte. This sample covers one glyph.

The [local stream check](test/MemoryStream.cpp) exercises offsets, custom
readers, mismatched sizes and both close orders. Compile it as C++20 with
assertions enabled against this build of SDL_ttf and SDL3, then pass the
font path as its only argument. No font files are included.

---


SDL_ttf 3.0

This library is a wrapper around the FreeType and Harfbuzz libraries, allowing you to use TrueType fonts to render text in SDL applications.

The latest version of this library is available from GitHub:
https://github.com/libsdl-org/SDL_ttf/releases

Installation instructions and a quick introduction is available in
[INSTALL.md](INSTALL.md)

This library is distributed under the terms of the zlib license,
available in [LICENSE.txt](LICENSE.txt).

This library also uses the following libraries:
- FreeType, licensed under the [FTL](https://gitlab.freedesktop.org/freetype/freetype/-/blob/master/docs/FTL.TXT)
- HarfBuzz, licensed under the [MIT license](https://github.com/harfbuzz/harfbuzz/blob/main/COPYING)
- PlutoSVG, licensed under the [MIT license](https://github.com/sammycage/plutosvg/blob/master/LICENSE)
- PlutoVG, licensed under the [MIT license](https://github.com/sammycage/plutovg/blob/master/LICENSE)

Enjoy!

Sam Lantinga (slouken@libsdl.org)
