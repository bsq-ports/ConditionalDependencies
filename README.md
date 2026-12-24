# Conditional Dependencies

A header-only C++20 library for exposing and looking up optional mod APIs on Quest.

## Build and package

Use QPM2, PowerShell (`pwsh`), CMake 3.25 or later, and Ninja.
The headers use `modloader::get_files_dir()` from Scotland2. The manifest accepts
any Scotland2 version (`*`). The test build uses `0.2.0` from the lockfile.

```sh
qpm2 ndk resolve -d
qpm2 restore
qpm2 qpkg
```

`qpm2 qpkg` builds both Android ARM64 test libraries with NDK 30 and Android
API 24. Only the public headers and package metadata go into
`conditional-dependencies.qpkg`.

## Using the headers

Add these entries to the `dependencies` object in your mod's `qpm2.json` if
your build links direct dependencies only.

```json
{
  "conditional-dependencies": { "versionRange": "^0.3.1", "qmod": "none" },
  "scotland2": { "versionRange": "*", "qmod": "none" }
}
```

Builds that link transitive dependencies from `toolchain.json` can omit the
direct Scotland2 entry. Link `libsl2.so`, `log`, and `dl`. Define `MOD_ID` and
`VERSION` as string literals before including the public header.

```cpp
#include "conditional-dependencies/main.hpp"
```

## CI

Branch and pull-request builds upload the QPKG and the two test libraries as CI
artifacts. Version tags (`v*`) publish the header-only package with QPM Action v2
using the repository's `QPM_TOKEN` secret and the action's default caching.
