cmake_minimum_required(VERSION 3.5...3.31)
project(stb-cmake-wrapper)

function(add_stb_library library_name)
  set(target_name stb-${library_name})
  string(TOUPPER ${library_name} uppercase_library_name)

  add_library(
    ${target_name}
    main.cpp
  )
  target_compile_definitions(
    ${target_name}
    PRIVATE
      STB_${uppercase_library_name}_IMPLEMENTATION
      STB_CMAKE_WRAPPER_LIBRARY_INCLUDE="stb_${library_name}.h"
  )
  target_include_directories(
    ${target_name}
    PUBLIC
      stb
      stb/deprecated # image_resize and sprintf moved here upstream
  )
  add_library(stb::${library_name} ALIAS stb-${library_name})
endfunction()

set(libraries

  hexwave
  image
  truetype
  image_write # The library is called image_writer but the header file is called image_write
  image_resize
  rect_pack
  perlin
  ds
  sprintf
  # textedit Too many definitions needed so leave it out for now
  # voxel_render
  dxt
  easy_font
  # tilemap_editor
  herringbone_wang_tile
  c_lexer
  divide
  # connected_components
  leakcheck
  include
)

foreach(library ${libraries})
  string(TOUPPER ${library} uppercase_library_name)
  option(STB_WITH_${uppercase_library_name} "Build the stb::${library} target" ON)
  if(STB_WITH_${uppercase_library_name})
    add_stb_library(${library})
  endif()
endforeach()

option(STB_WITH_VORBIS "Build the stb::vorbis target" ON)
if(STB_WITH_VORBIS)
  # stb_vorbis.c is the implementation itself; consumers include it as a header via STB_VORBIS_HEADER_ONLY
  add_library(stb-vorbis stb/stb_vorbis.c)
  target_compile_definitions(stb-vorbis INTERFACE STB_VORBIS_HEADER_ONLY)
  target_include_directories(stb-vorbis PUBLIC stb)
  add_library(stb::vorbis ALIAS stb-vorbis)
endif()
