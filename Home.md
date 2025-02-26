# AstraCpp Docs

**This wiki contains the getting started guide and detailed documentation for AstraCpp, please refer to the corresponding pages to see their documentation.**

* ## [Getting Started](Getting-Started)

AstraCpp provides multiple ways for users to get started with the library. Whether you prefer pre-built binaries or compiling from source, the following options are available:

### Pre-built Binaries (MSVC)
For ease of use, pre-built binaries for Microsoft Visual Studio (MSVC) will be available on the [Releases](https://github.com/SillyCatto/AstraCpp/releases) page. Users can download the appropriate ZIP file, extract its contents, and include the library in their projects as needed.

### Building from Source
Users who prefer to build the library from source can do so using Visual Studio 2022 or MinGW-GCC.

- #### Building with Visual Studio 2022
    Download the repo and open the `.sln` VS project, then compile it. The binaries will be available in the `project-root/bin` folder.

- #### Building with MinGW-GCC
    The repository does not provide out-of-the-box support for MinGW-GCC. However, a separate ZIP package (`AstraCpp-mingw-src.zip`) will be available in the [Releases](https://github.com/SillyCatto/AstraCpp/releases) page. This package contains the source files and a folder structure setup for easy compilation with MinGW-GCC, including build scripts.

  - #### Manual Compilation Commands
    To manually compile the library using `g++` and get the static library `libAstraCpp.a` file, run the following commands:

    ```sh
    g++ -Iinclude -std=c++17 -c src/Decomposer.cpp -o obj/Decomposer.o
    g++ -Iinclude -std=c++17 -c src/Solver.cpp -o obj/Solver.o
    g++ -Iinclude -std=c++17 -c src/Matrix.cpp -o obj/Matrix.o
    g++ -Iinclude -std=c++17 -c src/Vector.cpp -o obj/Vector.o

    ar rcs libAstraCpp.a obj/Decomposer.o obj/Solver.o obj/Matrix.o obj/Vector.o
    ```

  - #### Using `build.bat`
    To automate the compilation process, run the included `build.bat` file.

  - #### Using `Makefile`
    Alternatively, run the included `Makefile` to compile using `gnu-make` if you prefer.

* ## [How to use](How-to-use)
  - #### For Visual Studio (MSVC)
    - Add Library Files:
      - Copy `.h` files to an `include` directory.
      - Copy `AstraCpp.lib` to a `lib` directory.

    - Configure Project:
        In Project Properties:
        - Under C/C++ → General, add the `include` directory path to Additional Include Directories.
        - Under Linker → General, add the `lib` directory path to Additional Library Directories.
        - Under Linker → Input, add `AstraCpp.lib` to Additional Dependencies.

    You're done!

  - #### For MinGW-GCC
    **Example folder structure:**
    ```
    .
    ├──📂include
    │   ├── Decomposer.h
    │   ├── Matrix.h
    │   ├── Solver.h
    │   └── Vector.h
    ├──📂lib
    │   └── libAstraCpp.a
    └── main.cpp
    ```
    <br>

    **Example code:**
    ```cpp
    #include "include/Matrix.h"
    #include "include/Vector.h"
    #include "include/Solver.h"

    #include <iostream>

    int main() {
        astra::Matrix mat1(3, 4,
            {
              1, 2, 3, 3,
              2, 2, 1, 4,
              3, 4, 4, 7
            });

        std::cout << "RREF(mat1):\n";
        std::cout << mat1.rref();

        std::cout << "\n\nNullspace of mat1:\n";
        std::cout << mat1.nullspace();

        // solving linear equations
        astra::Matrix mat2(4, 4,
            {
              1, 2, -1, 5,
              3, 6, -3, -2,
              7, -5, 3, -1,
              5, 10, 2, -7
            });

        astra::Vector vec{22, -2, 2, 3};

        auto res = astra::Solver::solve(mat2, vec);

        std::cout << "\n\nSolution:\n";
        std::cout << res;

        return 0;
    }
    ```
    <br>

    **Compile your code `main.cpp` by the command:**
    ```shell
    g++ -std=c++17 -Iinclude -Llib -o main main.cpp -lAstraCpp
    ```
<br>

* ## [Vector Class](Vector-Class)
    **A class for representing mathematical vectors with various operations.**\
This class supports basic vector operations such as addition, subtraction, scalar multiplication, dot product, cross product, and more.

* ## [Matrix Class](Matrix-Class)
    **A class for representing mathematical matrices with various operations.**\
This class supports basic matrix operations such as addition, subtraction, scalar multiplication, matrix multiplication, transpose and more.

* ## [Decomposer Class](Decomposer-Class)
    **Utility Class for Matrix Decompositions**\
Provides functions and utilities for matrix decompositions such as PA=LU.

* ## [Solver Class](Solver-Class)
    **Utility class for solving linear systems of equations.**\
Provides static methods for solving systems of linear equations of the form \(Ax = b\) using LU decomposition and forward/backward substitution.