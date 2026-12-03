# time_utilities

Header-only utilities for working with POSIX `timespec` and `timeval` structures in C and C++.

The libraries preserve nanosecond or microsecond precision by keeping time values in their native structures instead of converting them to floating-point or integer types.

## Features

- Header-only implementation
- C and C++ APIs
- Nanosecond (`timespec`) and microsecond (`timeval`) support
- Time normalization
- Addition and subtraction
- Comparisons
- Millisecond conversion
- Realtime, monotonic, and monotonic-raw clock access
- Conversion between `timespec` and `timeval`
- Optional `timeval` support through the `USING_TIMEVAL` macro
- MIT license

## Requirements

- A C compiler supporting C99 or later
- A C++ compiler supporting C++11 or later
- A POSIX-like operating system, such as Linux or BSD
- Headers supporting `clock_gettime`, `struct timespec`, and `struct timeval`

On older systems, linking the C test program may also require the realtime library:

```bash
-lrt
```

## Project Files

| File | Description |
|---|---|
| `time_utilities.h` | C API |
| `time_utilities.hpp` | C++ API |
| `unit_test_time_utilities.c` | Unit tests for the C API |
| `unit_test_time_utilities.cpp` | Unit tests for the C++ API |

## C API

Include `time_utilities.h` in a C source file:

```c
#include "time_utilities.h"
```

The `timespec` API is always available:

```c
struct timespec start;
struct timespec finish;
struct timespec elapsed;

timespec_now_monotonic(&start);

/* Perform work. */

timespec_now_monotonic(&finish);
timespec_subtract(&elapsed, &finish, &start);
```

### `timespec` Functions

| Function | Purpose |
|---|---|
| `timespec_now()` | Read the realtime clock |
| `timespec_now_monotonic()` | Read the monotonic clock |
| `timespec_now_monotonic_raw()` | Read the monotonic-raw clock |
| `timespec_add()` | Add two normalized `timespec` values |
| `timespec_subtract()` | Subtract two normalized `timespec` values |
| `timespec_from_ms()` | Construct a `timespec` from milliseconds |
| `timespec_compare()` | Compare two normalized `timespec` values |
| `timespec_normalize()` | Normalize seconds and nanoseconds |

The comparison functions use the following return values:

- `-1` — the first value is less than the second
- `0` — the values are equal
- `1` — the first value is greater than the second

### `timeval` Support

The `timeval` API requires `struct timeval`, which is commonly available on POSIX-like systems but is not part of POSIX itself. Enable the additional declarations by defining `USING_TIMEVAL` before including the header:

```c
#define USING_TIMEVAL
#include "time_utilities.h"
```

This enables the following functions:

| Function | Purpose |
|---|---|
| `timeval_now()` | Read the realtime clock |
| `timeval_now_monotonic()` | Read the monotonic clock |
| `timeval_now_monotonic_raw()` | Read the monotonic-raw clock |
| `timeval_add()` | Add two normalized `timeval` values |
| `timeval_subtract()` | Subtract two normalized `timeval` values |
| `timeval_from_ms()` | Construct a `timeval` from milliseconds |
| `timeval_compare()` | Compare two normalized `timeval` values |
| `timeval_normalize()` | Normalize seconds and microseconds |
| `timespec_to_timeval()` | Convert `timespec` to `timeval` |
| `timeval_to_timespec()` | Convert `timeval` to `timespec` |

Conversions from `timespec` to `timeval` necessarily reduce precision because microseconds cannot represent every nanosecond value.

## C++ API

Include `time_utilities.hpp` in a C++11 source file:

```cpp
#include "time_utilities.hpp"
```

The C++ API provides two classes:

- `CTimeSpec` — wraps `struct timespec`
- `CTimeVal` — wraps `struct timeval`

Enable `CTimeVal` by defining `USING_TIMEVAL` before including the header:

```cpp
#define USING_TIMEVAL
#include "time_utilities.hpp"
```

### Example

```cpp
#include <iostream>

#define USING_TIMEVAL
#include "time_utilities.hpp"

int main()
{
    CTimeSpec start = CTimeSpec::NowMonotonic();

    /* Perform work. */

    CTimeSpec finish = CTimeSpec::NowMonotonic();
    CTimeSpec elapsed = finish - start;

    std::cout << "Elapsed: " << elapsed << std::endl;
    return 0;
}
```

### `CTimeSpec`

`CTimeSpec` supports:

- Default construction
- Construction from milliseconds
- Construction from `struct timespec`
- Construction from seconds and nanoseconds
- Construction from `struct timeval` when `USING_TIMEVAL` is defined
- `Now()`, `NowMonotonic()`, and `NowMonotonicRaw()` factories
- Addition and subtraction with `+`, `-`, `+=`, and `-=`
- Comparison with `==`, `!=`, `<`, `<=`, `>`, and `>=`
- Conversion to a copy of the underlying `struct timespec` using `c_timespec()`
- Output to `std::ostream`

### `CTimeVal`

`CTimeVal` supports:

- Default construction
- Construction from milliseconds
- Construction from `struct timeval`
- Construction from `struct timespec`
- Construction from `CTimeSpec`
- Construction from seconds and microseconds
- `Now()`, `NowMonotonic()`, and `NowMonotonicRaw()` factories
- Addition and subtraction with `+`, `-`, `+=`, and `-=`
- Comparison with `==`, `!=`, `<`, `<=`, `>`, and `>=`
- Conversion to a copy of the underlying `struct timeval` using `c_timeval()`
- Output to `std::ostream`

Constructors normalize their inputs so that fractional seconds remain within the valid range:

- Nanoseconds: `0` through `999,999,999`
- Microseconds: `0` through `999,999`

## Building and Running the Tests

Run these commands from the directory containing the project files.

### C Tests

```bash
gcc -Wall unit_test_time_utilities.c -o unit_test_time_utilities
./unit_test_time_utilities
```

If the linker requires the realtime library:

```bash
gcc -Wall unit_test_time_utilities.c -o unit_test_time_utilities -lrt
```

### C++ Tests

```bash
g++ -Wall -std=c++11 unit_test_time_utilities.cpp -o unit_test_time_utilities
./unit_test_time_utilities
```

A successful test run ends with `Passed` for the C program or `passed` for the C++ program.

## License

MIT License

Copyright (c) 2016, Michael Becker

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
