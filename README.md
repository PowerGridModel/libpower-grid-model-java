<!--
SPDX-FileCopyrightText: Contributors to the Power Grid Model project <powergridmodel@lfenergy.org>

SPDX-License-Identifier: MPL-2.0
-->

[![Power Grid Model logo](https://raw.githubusercontent.com/PowerGridModel/.github/main/artwork/svg/color.svg)](#)

# libpower-grid-model-java

## Usage

The PGM methods are available through class `org.lfenergy.pgm.PowerGridModelC`. The method names are identical to the method names in the C-documentation.

To load the native library there are two options:
- on supported architectures, the library can be autoloaded using `new PGMLoader().autoload()`
- on other architectures, you can build and load the library yourself using `System.load(...)`, and verify it using `new PGMLoader().check(true)`.

## Supported architectures

- macOS ARM64
- macOS x86-64
- Linux ARM64
- Linux x86-64
- Windows x86-64

## Building from source

Install Java 25, CMake 4.3+, a native toolchain with C++23 support and system
headers. The Clang prefix must contain the driver in `bin`, `include/clang-c/Index.h`,
and the matching libclang shared library (import library on Windows) in `lib` or `lib64`.
On Windows, install the Windows SDK and MSVC headers, and use `libclang.lib` with
`libclang.dll` in `bin` or on `PATH`. On macOS, use Xcode command-line tools;
on Ubuntu, install `clang` and `libclang-dev`.

Set `PGM_CLANG_DIR` to the absolute Clang installation path (or pass
`-PpgmClangDir=...`) and run `./gradlew build --configuration-cache`
(`gradlew.bat` on Windows). On Ubuntu, use the parent of the resolved driver's
`bin` directory: `dirname "$(dirname "$(realpath /usr/bin/clang)")"`.
The pinned Linux x86-64 wheel supplies the C headers on every host. JAR
consumers don't need Clang, libclang, or CMake.

The generated API omits system-header helpers, `C_LONG`, and setters for const metadata.

### Verifying a build on another supported host

Verify the reference JAR's checksum and smoke-test that same JAR:

```sh
javac -cp path/to/reference.jar -d build/pgm/verification buildSrc/verification/BindingSmoke.java
java --enable-native-access=ALL-UNNAMED -cp "path/to/reference.jar:build/pgm/verification" BindingSmoke
```

On Windows, use `;` in the classpath. To test explicit loading, pass the path
to the matching library extracted from the JAR as an argument to `BindingSmoke`.

## License

This project is licensed under the Mozilla Public License, version 2.0 - see
[LICENSE](https://github.com/PowerGridModel/libpower-grid-model-java/blob/main/LICENSE) for details.

## Licenses third-party libraries

This project includes third-party libraries,
which are licensed under their own respective Open-Source licenses.
SPDX-License-Identifier headers are used to show which license is applicable.
The concerning license files can be found in the
[LICENSES](https://github.com/PowerGridModel/libpower-grid-model-java/tree/main/LICENSES) directory.

## Contributing

Please read [CODE_OF_CONDUCT](https://github.com/PowerGridModel/.github/blob/main/CODE_OF_CONDUCT.md) and [CONTRIBUTING](https://github.com/PowerGridModel/.github/blob/main/CONTRIBUTING.md) for details on the process 
for submitting pull requests to us.

## Citations

If you are using Power Grid Model in your research work, please consider citing our library using the following
references.

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.8054429.svg)](https://zenodo.org/record/8054429)

```bibtex
@software{Xiang_PowerGridModel_power-grid-model,
  author = {Xiang, Yu and Salemink, Peter and van Westering, Werner and Bharambe, Nitish and Govers, Martinus G.H. and van den Bogaard, Jonas and Stoeller, Bram and Wang, Zhen and Guo, Jerry Jinfeng and Figueroa Manrique, Santiago and Jagutis, Laurynas and Wang, Chenguang and van Raalte, Marc and {Contributors to the LF Energy project Power Grid Model}},
  doi = {10.5281/zenodo.8054429},
  license = {MPL-2.0},
  title = {{PowerGridModel/power-grid-model}},
  url = {https://github.com/PowerGridModel/power-grid-model}
}
@inproceedings{Xiang2023,
  author = {Xiang, Yu and Salemink, Peter and Stoeller, Bram and Bharambe, Nitish and van Westering, Werner},
  booktitle={27th International Conference on Electricity Distribution (CIRED 2023)},
  title={Power grid model: a high-performance distribution grid calculation library},
  year={2023},
  volume={2023},
  number={},
  pages={1089-1093},
  keywords={},
  doi={10.1049/icp.2023.0633}
}
```

## Contact

Please read [SUPPORT](https://github.com/PowerGridModel/.github/blob/main/SUPPORT.md) for how to connect and get into
contact with the Power Grid Model project.
