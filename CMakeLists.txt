cmake_minimum_required(VERSION 3.25)
if(POLICY CMP0194)
    cmake_policy(SET CMP0194 NEW)
endif()
project(numc-example LANGUAGES C ASM)

set(CMAKE_C_STANDARD 23)
set(CMAKE_C_STANDARD_REQUIRED ON)
set(CMAKE_RUNTIME_OUTPUT_DIRECTORY ${CMAKE_BINARY_DIR}/bin)

# Fetch numc
include(FetchContent)
FetchContent_Declare(
    numc
    GIT_REPOSITORY https://github.com/rizukirr/numc.git
    GIT_TAG        main
)
FetchContent_MakeAvailable(numc)

# Helper macro
macro(numc_demo name src)
    add_executable(${name} ${src})
    target_link_libraries(${name} PRIVATE numc::numc)
endmacro()

# ── core ─────────────────────────────────────────────────────────────────────
numc_demo(demo_creation        core/demo_creation.c)
numc_demo(demo_properties      core/demo_properties.c)
numc_demo(demo_shape           core/demo_shape.c)
numc_demo(demo_error           core/demo_error.c)

# ── elemwise ─────────────────────────────────────────────────────────────────
numc_demo(demo_binary          elemwise/demo_binary.c)
numc_demo(demo_scalar          elemwise/demo_scalar.c)
numc_demo(demo_neg             elemwise/demo_neg.c)
numc_demo(demo_abs             elemwise/demo_abs.c)
numc_demo(demo_log             elemwise/demo_log.c)
numc_demo(demo_exp             elemwise/demo_exp.c)
numc_demo(demo_clip            elemwise/demo_clip.c)
numc_demo(demo_maximum_minimum elemwise/demo_maximum_minimum.c)
numc_demo(demo_broadcast       elemwise/demo_broadcast.c)

# ── reduction ─────────────────────────────────────────────────────────────────
numc_demo(demo_sum             reduction/demo_sum.c)
numc_demo(demo_mean            reduction/demo_mean.c)
numc_demo(demo_max_min         reduction/demo_max_min.c)
numc_demo(demo_argmax_argmin   reduction/demo_argmax_argmin.c)
numc_demo(demo_dot             reduction/demo_dot.c)

# ── matmul ─────────────────────────────────────────────────────────────────
numc_demo(demo_matmul          matmul/demo_matmul.c)

# ── nn ─────────────────────────────────────────────────────────────────────
numc_demo(demo_mnist             nn/mnist.c)
numc_demo(demo_linear_regression nn/linear_regression.c)
numc_demo(demo_kmeans            nn/kmeans.c)
if(NOT WIN32)
    target_link_libraries(demo_mnist PRIVATE m)
endif()
