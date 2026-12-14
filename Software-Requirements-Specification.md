# Software Requirements Specification (SRS)

## 1. Purpose

The purpose of this project is to improve the performance of JPEG image compression on RISC-V processors by optimizing computationally intensive stages of an existing reference JPEG library. The project focuses on optimizing the RGB-to-YCbCr color transformation and the Forward Discrete Cosine Transform, which are essential operations in the JPEG compression pipeline and involve substantial amounts of repetitive arithmetic computation. By implementing these operations using RISC-V Vector Extension instructions, which provide SIMD capabilities, the project aims to process multiple data elements in parallel, reducing execution time and improving overall compression performance.

The existing reference library provides a reliable baseline for evaluating the correctness and performance of the optimized implementation. This approach is considered viable because both color transformation and DCT operate on independent groups of pixel or coefficient values, making them suitable for data-level parallelism and SIMD optimization. The project will compare the optimized implementations against the reference library to assess the performance improvements while preserving JPEG compression compatibility.

## 2. Glossary

**Product** — The static library developed as part of this project, which provides JPEG image compression through the specified API interfaces.

**Reference implementation** — The existing JPEG Compressor library implementation used as a baseline for evaluating the correctness and performance of the project's implementations.

**RISC-V scalar implementation** — The implementation of JPEG compression intended for RISC-V processors that do not support the required vector functionality. It also serves as an alternative when the user explicitly selects scalar compression.

**RISC-V Vector (RVV) implementation** — The implementation of JPEG compression optimized for RISC-V processors supporting the required RISC-V Vector functionality. It uses vector instructions to accelerate computationally intensive compression operations.

**Implementation selection** — The process of determining which compression implementation (RISC-V scalar or RISC-V Vector) shall be invoked, based on the user's selection and the processor's hardware capabilities.

**Automatic implementation selection (AUTO)** — The implementation selection mode in which the library checks whether the processor supports the RISC-V Vector implementation and selects it if supported; otherwise, it selects the RISC-V scalar implementation.

**Bitmap** — A matrix stored in row-major order as an array of pixels, with dimensions specified by the image height and width. Each pixel consists of a fixed number of bytes, determined by the number of channels: one byte for grayscale (Y), three bytes for RGB, or four bytes for RGBA. Each channel byte represents the corresponding component of the pixel.

**Compression parameters** — The configuration values stored in the `params` structure that determine the compression settings and the implementation selection mode.

## 3. Functional Requirements

### 3.1. Product API

The product shall be a static library that supports the following API interfaces. It must perform JPEG compression of the input data according to specified parameters. In case of valid input data (input data validity is defined below), the library must always produce valid JPEG images as output.

#### 3.1.1. File Compression

```cpp
bool compress_image_to_jpeg_file(
    const char *pFilename,
    int width,
    int height,
    int num_channels,
    const uint8 *pImage_data,
    const params &comp_params = params()
);
```

Compresses the input image into JPEG format and saves the resulting image to the file specified by `pFilename`. The function supports images with 1, 3, or 4 color channels.

**Parameters:**

- `pFilename` — path to the output JPEG file.
- `width` — width of the input image in pixels.
- `height` — height of the input image in pixels.
- `num_channels` — number of color channels in the input image: 1 (grayscale), 3 (RGB), or 4 (RGBA).
- `pImage_data` — pointer to the input image's pixel data.
- `comp_params` — JPEG compression parameters.

**Return value:**

- `true` — if the image is successfully compressed and saved to the specified file.
- `false` — if the operation fails, for example, because the output file cannot be opened, the compression parameters are invalid, or an error occurs during compression or writing.

#### 3.1.2. In-Memory Compression

```cpp
bool compress_image_to_jpeg_file_in_memory(
    void *pDstBuf,
    int &buf_size,
    int width,
    int height,
    int num_channels,
    const uint8 *pImage_data,
    const params &comp_params = params()
);
```

Compresses the input image into JPEG format and stores the resulting image data in the memory buffer provided by the caller, without writing it to a file. The function supports images with 1, 3, or 4 color channels. The function should not write anything outside the buffer.

**Parameters:**

- `pDstBuf` — pointer to the destination memory buffer where the JPEG data will be stored. This buffer must be allocated by the user and have a size that is greater than or equal to `buf_size`.
- `buf_size` — on input, the available capacity of the destination buffer in bytes; on successful return, the actual size of the generated JPEG data in bytes.
- `width` — width of the input image in pixels.
- `height` — height of the input image in pixels.
- `num_channels` — number of color channels in the input image: 1 (grayscale), 3 (RGB), or 4 (RGBA).
- `pImage_data` — pointer to the input image's pixel data.
- `comp_params` — JPEG compression parameters.

**Return value:**

- `true` — if the image is successfully compressed and the resulting JPEG data is stored in the destination buffer. `buf_size` is updated to the size of the generated data.
- `false` — if the destination buffer is invalid or too small, the compression parameters are invalid, or an error occurs during compression.

### 3.2. Image Format and Output Requirements

The product shall be able to process images in RGBA format. However, it shall ignore the fourth alpha component due to its storage being unsupported by the JPEG image format.

The `pImage_data` buffer mentioned in both signatures is supposed to store image data in the bitmap order. The in-memory compression function shall never write beyond the capacity specified by `buf_size`. If the provided buffer is insufficient to store the compressed image, the function shall return `false`.

### 3.3. Implementation Selection and Compatibility

The wrapper functions defined by the said library shall expose the same parameters and return values, allowing callers to use them in the same way regardless of the platform. The appropriate RISC-V Vector or RISC-V scalar implementation shall be selected at runtime.

The scalar and RISC-V Vector implementations shall produce valid JPEG files that can be decoded by standard-compliant JPEG decoders. Both implementations shall respect the same compression parameters and produce visually equivalent results for identical input images and parameters. Byte-for-byte identical output is not required.

The user must be able to select either RISC-V Vector or RISC-V scalar implementation.

If the processor that the library is running on supports the RISC-V Vector implementation and the user has requested the library to use it by setting the corresponding field in the `params` object passed to the library functions described earlier, the library shall use it. In case the user has explicitly selected the RISC-V Vector implementation but it is not supported by the hardware that the library is running on, the library shall report the error.

If the user has requested the library to use the scalar implementation, it must use it as well. If the user has not chosen an implementation, the library should check whether the RISC-V Vector implementation is supported and, if so, use it. Otherwise, it should use the RISC-V scalar implementation.

The Non-Functional Requirements section specifies the exact hardware that the RISC-V Vector implementation shall support.

### 3.4. `params` Structure

The `params` structure stores the configuration options used during JPEG image compression. It provides settings for image quality, chroma subsampling, chroma quantization, number of compression passes, and the implementation that the library shall invoke for compression if it is supported by hardware.

**Constructor**

`params()` initializes the compression parameters with the following default values:

- `m_quality = 85`
- `m_subsampling = H2V2`
- `m_no_chroma_discrim_flag = false`
- `m_two_pass_flag = false`
- `use_rvv = AUTO`

#### 3.4.1. Public Attributes

**`m_quality`**

Specifies the JPEG compression quality on a scale from 1 to 100. Higher values produce better image quality, generally at the cost of a larger output file. Typical values are between 50 and 95.

*Possible values:*

- `1–100` — valid quality settings.
- Values outside this range are invalid.

**`m_subsampling`**

Specifies the chroma subsampling mode used during JPEG compression.

*Possible values:*

- `Y_ONLY (0)` — stores only the luminance component; shall only be used for grayscale images.
- `H1V1 (1)` — no chroma subsampling; all three color components use the same sampling resolution.
- `H2V1 (2)` — horizontal chroma subsampling by a factor of 2; vertical resolution is unchanged.
- `H2V2 (3)` — horizontal and vertical chroma subsampling by a factor of 2. This is a common mode for color JPEG images.

Values outside the listed range are invalid.

**`m_no_chroma_discrim_flag`**

Controls whether separate quantization tables are used for luminance and chrominance components.

*Possible values:*

- `false` — uses separate quantization tables for luminance and chrominance.
- `true` — uses the luminance quantization table for both luminance and chrominance components. This option is intended for testing.

**`m_two_pass_flag`**

Controls whether JPEG compression uses one or two passes.

*Possible values:*

- `false` — performs compression in one pass.
- `true` — performs compression in two passes.

**`use_rvv`**

Specifies which implementation the library shall use for JPEG compression.

*Possible values:*

- `AUTO` — the library automatically checks whether the processor supports the RISC-V Vector implementation. If supported, it uses that implementation; otherwise, it uses the scalar implementation.
- `RVV` — requests the RISC-V Vector implementation. This option can be used only if the processor supports the required vector functionality.
- `SCALAR` — requests the scalar implementation, regardless of whether the processor supports the RISC-V Vector implementation.

#### 3.4.2. Parameter Validation

The structure must also support the `bool check()` method, which shall return `true` if all compression parameters contain supported values and `false` otherwise. The compression functions shall not proceed with compression when the supplied parameters are invalid.

Compression must work for any valid values of `params` structure fields and report an error through the return value if they are invalid.

### 3.5. Input Image Data Validity

The library shall consider input image data valid if all of the following conditions are satisfied:

- `pImage_data` is a non-null pointer to a valid memory buffer containing the input image.
- `width` and `height` are positive integers.
- `num_channels` is one of the following values:
  - `1` — grayscale image containing one luminance (Y) byte per pixel.
  - `3` — RGB image containing three bytes per pixel in RGB order.
  - `4` — RGBA image containing four bytes per pixel in RGBA order.
- The input buffer contains sufficient memory to store the entire image, with pixels arranged in consecutive rows and no additional row padding. Each row contains exactly `width × num_channels` bytes.
- The supplied `params` object contains valid compression parameters, as determined by its `check()` method.

## 4. Non-Functional Requirements

### 4.1. Performance

The library's RISC-V Vector implementation shall demonstrate better JPEG compression performance than its scalar implementation on representative benchmark workloads. Performance shall be evaluated using identical input images and compression parameters under equivalent hardware and software configurations. The evaluation shall include images of different resolutions and report the execution time of both implementations.

### 4.2. Operating System Requirements

The library shall support Linux operating systems running on RISC-V processors. The operating system shall provide a compatible RISC-V application binary interface (ABI), support execution of applications compiled for the target RISC-V architecture, and provide the standard C and C++ runtime libraries required by the product.

### 4.3. Hardware Requirements

The library shall use its RISC-V Vector (RVV) implementation for JPEG compression when executed on a RISC-V processor supporting either the Zve32x and Zvl256b extensions or the full V extension with Zvl256b. Both RV32 and RV64 architectures shall be supported. Processors satisfying these requirements shall use the vectorized implementation rather than the general scalar implementation.

On RISC-V processors that do not satisfy the requirements for the RVV implementation, the library shall use its scalar implementation to perform JPEG compression.

### 4.4. Development Environment and Technologies

The project shall be developed in C++20, using GCC as the primary compiler. CMake shall be used as the build-system configuration and generation tool, while CTest shall be used to execute automated tests.

The RISC-V Vector implementation shall use the standard RISC-V Vector Intrinsics API provided by the RISC-V C/C++ intrinsic specification, through the `riscv_vector.h` header, rather than handwritten assembly or compiler-specific vector extensions.

Shell scripts shall be used to automate recurring development tasks, including building, testing, and benchmarking. The Linux `perf` utility shall be used to measure execution time and analyze the performance of the library. The project shall use Git for version control.