# CoreDisTools: instruction-wise disassembler used by dotnet/runtime (SuperPMI,
# R2RDump). Originally developed in dotnet/jitutils (src/coredistools).

set(LLVM_LINK_COMPONENTS
  AllTargetsAsmParsers
  AllTargetsDescs
  AllTargetsDisassemblers
  AllTargetsInfos
  MC
  Support)

set(SOURCES coredistools.cpp)

if (MSVC)
  add_compile_options(/guard:cf)
  add_link_options(/guard:cf)
endif()

# The dotnet Linux build links everything against a bootstrapped libc++ that is
# shipped next to the tools (see llvm.proj). coredistools is consumed as a single
# file by dotnet/runtime, so link libc++ statically to keep it self-contained.
if (CMAKE_SYSTEM_NAME STREQUAL "Linux" AND CMAKE_SHARED_LINKER_FLAGS MATCHES "-lc\\+\\+ -lc\\+\\+abi")
  string(REPLACE "-lc++ -lc++abi" "-l:libc++.a -l:libc++abi.a"
         CMAKE_SHARED_LINKER_FLAGS "${CMAKE_SHARED_LINKER_FLAGS}")
endif()

set(LLVM_EXPORTED_SYMBOL_FILE ${CMAKE_CURRENT_SOURCE_DIR}/coredistools.exports)

include_directories(${CMAKE_CURRENT_SOURCE_DIR})

# BUILDTREE_ONLY keeps coredistools out of the installed LLVM exports and the
# lib/ directory that the Mono LLVM SDK packages pick up; it is installed
# explicitly below under its own component.
add_llvm_library(coredistools SHARED BUILDTREE_ONLY ${SOURCES} DEPENDS intrinsics_gen)

# Consumers load coredistools by its plain file name, so drop LLVM's
# versioned SONAME / dylib name and the accompanying symlinks.
set_property(TARGET coredistools PROPERTY VERSION)
set_property(TARGET coredistools PROPERTY SOVERSION)

install(TARGETS coredistools
        RUNTIME DESTINATION bin COMPONENT coredistools
        LIBRARY DESTINATION bin COMPONENT coredistools
        ARCHIVE DESTINATION bin COMPONENT coredistools)

if (NOT LLVM_ENABLE_IDE)
  add_llvm_install_targets(install-coredistools
                           DEPENDS coredistools
                           COMPONENT coredistools)
endif()
