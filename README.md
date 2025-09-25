Sugarformat
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![C++11](https://img.shields.io/badge/C++-11%2B-blue.svg)](https://en.cppreference.com/w/cpp/compiler_support)
![Header Only](https://img.shields.io/badge/Status-Header--Only-green)
===========
[简体中文](README_zh.md)

Sugarformat is a **header-only**, C-style wrapper for the `fmt` library.

## Third-Party Dependencies

- [`fmt`](https://github.com/fmtlib/fmt) – MIT License with optional binary redistribution exception.
  See [fmt's LICENSE](https://github.com/fmtlib/fmt/blob/master/LICENSE.rst) for details.

## Usage

As a header-only library, it's extremely easy to use:

```cpp
#include "sugarformat.hpp"
```

You can also refer to [example.cpp](example.cpp) for more details.
```cpp
#include <cstdio>

#include "sugarformat.hpp"

int main()
{
    // 1. Basic usage: format_to writes formatted string into a character buffer
    char aBuf[64];
    int length = sugarformat::format_to(aBuf, sizeof(aBuf), "User: {}, Balance: {:.2f}", "Bob", 99.99);
    printf("%s (%d bytes written)\n", aBuf, length);
    // Output: User: Bob, Balance: 99.99 (25 bytes written)

    // 2. Buffer too small: test truncation behavior
    char aSmallBuf[20];
    length = sugarformat::format_to(aSmallBuf, sizeof(aSmallBuf), "Very long message: {}, {}", "Hello", "World");
    printf("Truncated: '%s' (%d bytes needed)\n", aSmallBuf, length);
    // Example output: Truncated: 'Very long message:' (31 bytes needed)

    // 3. Calculate required size only (simulate snprintf behavior)
    // Pass nullptr and 0 to compute the needed size without writing
    //length = sugarformat::format_to(nullptr, 0, "Name: {}, Age: {}, City: {}", "Alice", 30, "Beijing");
    //printf("Required buffer size: %zu bytes\n", length); // Excludes null terminator

    // 4. Use format to return std::string (recommended for dynamic use)
    std::string result = sugarformat::format("Welcome, {}! Today is {}.", "Charlie", "Monday");
    printf("%s\n", result.c_str());
    // Output: Welcome, Charlie! Today is Monday.

    // 5. Number formatting: hex, zero-padding, scientific notation
    char aNumBuf[64];
    length = sugarformat::format_to(aNumBuf, sizeof(aNumBuf),
                                    "Hex: 0x{:X}, Padded: {:05d}, Sci: {:.2e}", 255, 42, 12345.678);
    printf("%s\n", aNumBuf);
    // Output: Hex: 0xFF, Padded: 00042, Sci: 1.23e+04

    // 6. Format strings with special characters (backslashes, quotes)
    length = sugarformat::format_to(aNumBuf, sizeof(aNumBuf),
                                    "Path: {}\\{}.ext, Quote: \"file.txt\"", "C:", "Users\\Bob");
    printf("%s\n", aNumBuf);
    // Output: Path: C:\Users\Bob.ext, Quote: "file.txt"

    // 7. Handle null buffer or zero size (safe computation)
    //length = sugarformat::format_to(nullptr, 10, "This should not crash");
    //printf("Nullptr buffer returns length: %d\n", length); // Returns full string length

    char aEmptyBuf[3] = {'{', '}', '\0'}; // Buffer can only hold '\0'
    length = sugarformat::format_to(aEmptyBuf, 3, "Too long for buffer");
    printf("aEmptyBuf: '%s' (length: %d)\n", aEmptyBuf, length); // aEmptyBuf == "\0"
    // Output: aEmptyBuf: '' (length: 18)

    // 8. Use format for dynamic string construction
    auto name = "Eve";
    auto score = 98.5;
    auto msg = sugarformat::format("Player {}: Score {:.1f} ({:.0f}%)", name, score, score / 100.0);
    printf("%s\n", msg.c_str());
    // Output: Player Eve: Score 98.5 (98%)

    // 9. Check return value to detect truncation
    // If returned length >= buffer_size - 1, truncation occurred
    char aWarnBuf[32];
    length = sugarformat::format_to(aWarnBuf, sizeof(aWarnBuf), "Warning: System overload on node-{}", 123456789);
    if (length >= sizeof(aWarnBuf) - 1)
    {
        printf("[WARNING] Message truncated! (%zu chars written, %d needed)\n",
                    sizeof(aWarnBuf) - 1, length);
    }
    else
    {
        printf("Full message: %s\n", aWarnBuf);
    }

    return 0;
}
```