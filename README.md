# numc-example

Example programs for [numc](https://github.com/rizukirr/numc), a high-performance N-dimensional tensor library in pure C23.

## Build

Requires CMake 3.25+ and a C23 compiler (Clang 19+, GCC 14+).

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build
```

numc is fetched automatically via CMake FetchContent.

## Examples

| Category | Binary | Description |
|----------|--------|-------------|
| **core** | `demo_creation` | Array creation and initialization |
| | `demo_properties` | Inspecting array shape, strides, dtype |
| | `demo_shape` | Reshape, transpose, slice |
| | `demo_error` | Error handling |
| **elemwise** | `demo_binary` | Element-wise add, sub, mul, div |
| | `demo_scalar` | Scalar arithmetic |
| | `demo_neg` | Negation |
| | `demo_abs` | Absolute value |
| | `demo_log` | Logarithm |
| | `demo_exp` | Exponential |
| | `demo_clip` | Clip values to a range |
| | `demo_maximum_minimum` | Element-wise max/min |
| | `demo_broadcast` | Broadcasting rules |
| **reduction** | `demo_sum` | Sum reduction |
| | `demo_mean` | Mean reduction |
| | `demo_max_min` | Max/min reduction |
| | `demo_argmax_argmin` | Argmax/argmin |
| | `demo_dot` | Dot product |
| **matmul** | `demo_matmul` | Matrix multiplication |
| **nn** | `demo_mnist` | MNIST digit classifier |
| | `demo_linear_regression` | Linear regression |
| | `demo_kmeans` | K-means clustering |

## Running

```bash
./build/bin/demo_creation
./build/bin/demo_matmul
./build/bin/demo_mnist data
```

The `demo_mnist` example expects MNIST data files in the `data/` directory (included in this repo).

## License

LGPL-3.0 — same as numc.
