# Building for Skyrim SE/AE 1.7.x

Skyrim 1.7.x (e.g. 1.7.104) ships both a new Address Library format **and** a
`RE::MenuEventHandler` vtable layout change introduced in **1.7.99**
(`ProcessMotionGesture` and `ProcessSixaxis` were inserted at slots `0x02`/`0x03`,
shifting `ProcessButton` from `0x05` to `0x07`).

This branch rebuilds against **CommonLibSSE-NG 13.1.0** and migrates `faction_menu`
and `stats_menu` to CommonLibSSE-NG's runtime-version-safe `RE::MenuEventHandlerEx`
vtable shim so the same DLL works across SE, AE 1.6.x, and AE 1.7.x.

Changes on this branch:

- `src/scaleform/menus/faction_menu.{h,cpp}`, `src/scaleform/menus/stats_menu.{h,cpp}`:
  inherit `RE::MenuEventHandlerEx` instead of `RE::MenuEventHandler` and pass `Handler()`
  to `RE::MenuControls::RegisterHandler` / `RemoveHandler`.
- `src/scaleform/menus/{faction_menu,stats_menu,stats_inventory_menu}.cpp`: drop `const`
  from `std::va_list` parameter passed to `va_copy` (rejected by clang-cl).
- `src/main.cpp`: replace removed `SKSEAPI` macro with `__cdecl` and pass `false` to
  `Init(a_skse, false)` so CommonLibSSE-NG 13.x keeps the custom spdlog file sink.
- `src/util/key_util.cpp`: update `RE::INPUT_DEVICE::kVirtualKeyboard` to
  `kFlatVirtualKeyboard` (CommonLibSSE-NG 13.x).
- `src/util/player/player.cpp`: unwrap `REX::EnumSet` from `TESObjectARMO::GetSlotMask()`
  via `.get()` / `.underlying()` (CommonLibSSE-NG 13.x).
- `src/PCH.h`: add `fmt::formatter<nlohmann::json>` for fmt 11+/spdlog 1.17+.
- `CMakeLists.txt`: optional `SCS_COMMONLIB_ROOT` to build against a CommonLibSSE-NG
  source checkout without vcpkg; without it, the original build is unchanged.
- `cmake/cross/directxtkConfig.cmake`: header-only stand-in for `Microsoft::DirectXTK`.

## Cross-compiling on macOS/Linux (clang-cl + xwin), as used for the release DLL

Tools: LLVM (`clang-cl`, `lld-link`, `llvm-rc`, `llvm-mt`), CMake, Ninja, [xwin](https://github.com/Jake-Shadle/xwin) 0.10.

```bash
xwin --accept-license --arch x86_64 splat --output ./xwin-out \
     --use-winsysroot-style --preserve-ms-arch-notation

git clone https://github.com/alandtse/CommonLibSSE-NG.git
git -C CommonLibSSE-NG checkout --detach 12d61f3c39f7d4ba1b1ab543df2bca0e613dc747
TC=$PWD/CommonLibSSE-NG/cmake/toolchain-linux-clangcl.cmake

# deps
git clone --depth 1 -b v1.17.0 https://github.com/gabime/spdlog
git clone --depth 1 -b v8.92  https://github.com/d99kris/rapidcsv
git clone --depth 1 -b v7.28  https://github.com/herumi/xbyak
git clone --depth 1 -b v4.22  https://github.com/brofield/simpleini
git clone --depth 1 -b v3.12.0 https://github.com/nlohmann/json
git clone --depth 1 -b v0.9.7 https://github.com/Neargye/magic_enum
git clone --depth 1 -b v4.5.0 https://github.com/martinus/unordered_dense
git clone --depth 1 -b v3.4.0 https://github.com/marzer/tomlplusplus
git clone --depth 1 https://github.com/powerof3/CLibUtil clib-util
git clone --depth 1 https://github.com/microsoft/DirectXTK

cmake -S spdlog -B spdlog/build -G Ninja -DCMAKE_BUILD_TYPE=Release \
      -DCMAKE_TOOLCHAIN_FILE=$TC -DXWIN_SYSROOT=$PWD/xwin-out \
      -DCMAKE_MSVC_RUNTIME_LIBRARY=MultiThreadedDLL -DSPDLOG_BUILD_EXAMPLE=OFF \
      -DCMAKE_INSTALL_PREFIX=$PWD/deps-install
cmake --build spdlog/build && cmake --install spdlog/build

cmake -S SkyrimCharacterSheet -B scs-build -G Ninja -DCMAKE_BUILD_TYPE=Release \
      -DCMAKE_TOOLCHAIN_FILE=$TC -DXWIN_SYSROOT=$PWD/xwin-out \
      -DCMAKE_MSVC_RUNTIME_LIBRARY=MultiThreadedDLL \
      -DSCS_COMMONLIB_ROOT=$PWD/CommonLibSSE-NG \
      -Dspdlog_DIR=$PWD/deps-install/lib/cmake/spdlog \
      -Ddirectxtk_DIR=$PWD/SkyrimCharacterSheet/cmake/cross \
      -DDIRECTXTK_INCLUDE_DIR=$PWD/DirectXTK/Inc \
      -DRAPIDCSV_INCLUDE_DIRS=$PWD/rapidcsv/src \
      -DCLIB_UTIL_INCLUDE_DIRS=$PWD/clib-util/include \
      -DTOMLPLUSPLUS_INCLUDE_DIRS=$PWD/tomlplusplus/include \
      "-DCMAKE_CXX_FLAGS=-I$PWD/xbyak -I$PWD/simpleini -I$PWD/json/include -I$PWD/magic_enum/include/magic_enum -I$PWD/unordered_dense/include"
cmake --build scs-build
# -> scs-build/SkyrimCharacterSheet.dll
```

Tested on Skyrim 1.7.104 with SKSE 2.3.1: loads (`loaded correctly`), registers Scaleform
menus (`ShowStats`, `ShowFactions`, `ShowStatsInventory`) and installs the `MenuControls`
hook cleanly. As the CommonLib docs note, a clean clang-cl build proves the toolchain,
not full runtime correctness; report in-game issues.
