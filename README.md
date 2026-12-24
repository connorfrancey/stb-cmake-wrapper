# stb cmake wrapper
The popular [stb libraries](https://github.com/nothings/stb) are a set of header-only libraries which are very easy to just copy and paste into existing codebases.
However, if you have already set up a cmake based project it is sometimes convenient to have proper cmake targets for the individual libraries.
This wrapper creates cmake targets for each library that takes care of adding the actual implementation for the libraries, i.e., adding the proper `STB_(...)_IMPLEMENTATION` define.

After adding this wrapper to your project you have access to the `stb::LIBRARY_NAME` targets.
For example, to use the image library you simply add this to your cmake script:
```cmake
target_link_libraries(YOUR_TARGET PUBLIC stb::image)
```

### Adding the wrapper to your project
1. Via [CPM](https://github.com/cpm-cmake/CPM.cmake): simply add `CPMAddPackage("gh:connorfrancey/stb-cmake-wrapper#main")` to your cmake script.
2. Via git submodules: add a submodule to your repository and add `add_subdirectory(path/to/stb-cmake-wrapper)`. Alternatively you can also copy and paste the content of this repository instead of using git submodules.

### Options
Every library target is built by default. To skip one, turn off its option, named `STB_WITH_<LIBRARY>` in upper case, e.g. `-DSTB_WITH_TRUETYPE=OFF`, or with CPM:
```cmake
CPMAddPackage(
  NAME stb-cmake-wrapper
  GITHUB_REPOSITORY connorfrancey/stb-cmake-wrapper
  GIT_TAG main
  OPTIONS "STB_WITH_TRUETYPE OFF"
)
```

### Library support
This list gives an overview of the currently supported libraries.
The libraries currently not supported by the wrapper are the ones needing additional defines to work (textedit, voxel_render, tilemap_editor, connected_components).
For vorbis, link `stb::vorbis` and `#include "stb_vorbis.c"`: the target defines `STB_VORBIS_HEADER_ONLY` for you, so only the declarations are pulled in.

- [x] [stb::vorbis](https://github.com/nothings/stb/blob/master/stb_vorbis.c)
- [x] [stb::hexwave](https://github.com/nothings/stb/blob/master/stb_hexwave.h)
- [x] [stb::image](https://github.com/nothings/stb/blob/master/stb_image.h)
- [x] [stb::truetype](https://github.com/nothings/stb/blob/master/stb_truetype.h)
- [x] [stb::image_write](https://github.com/nothings/stb/blob/master/stb_image_write.h)
- [x] [stb::image_resize](https://github.com/nothings/stb/blob/master/deprecated/stb_image_resize.h)
- [x] [stb::rect_pack](https://github.com/nothings/stb/blob/master/stb_rect_pack.h)
- [x] [stb::perlin](https://github.com/nothings/stb/blob/master/stb_perlin.h)
- [x] [stb::ds](https://github.com/nothings/stb/blob/master/stb_ds.h)
- [x] [stb::sprintf](https://github.com/nothings/stb/blob/master/deprecated/stb_sprintf.h)
- [ ] [stb::textedit](https://github.com/nothings/stb/blob/master/stb_textedit.h)
- [ ] [stb::voxel_render](https://github.com/nothings/stb/blob/master/stb_voxel_render.h)
- [x] [stb::dxt](https://github.com/nothings/stb/blob/master/stb_dxt.h)
- [x] [stb::easy_font](https://github.com/nothings/stb/blob/master/stb_easy_font.h)
- [ ] [stb::tilemap_editor](https://github.com/nothings/stb/blob/master/stb_tilemap_editor.h)
- [x] [stb::herringbone_wang_tile](https://github.com/nothings/stb/blob/master/stb_herringbone_wang_tile.h)
- [x] [stb::c_lexer](https://github.com/nothings/stb/blob/master/stb_c_lexer.h)
- [x] [stb::divide](https://github.com/nothings/stb/blob/master/stb_divide.h)
- [ ] [stb::connected_components](https://github.com/nothings/stb/blob/master/stb_connected_components.h)
- [x] [stb::leakcheck](https://github.com/nothings/stb/blob/master/stb_leakcheck.h)
- [x] [stb::include](https://github.com/nothings/stb/blob/master/stb_include.h)

### License
[MIT](LICENSE)
