# Independent C++ Software Rasterizer

A small CPU-based 3D rasterizer written in C++. I studied Dmitry V. Sokolov's [Tiny Renderer](https://github.com/ssloy/tinyrenderer) as a learning reference, then implemented my own rendering pipeline and supporting math code.

This is an educational project, not a production renderer.

## What it implements

- Model, view, projection, and viewport transformations using 4×4 matrices.
- Triangle rasterization using a screen-space bounding box and barycentric coordinates.
- A Z-buffer for visibility / depth testing.
- Perspective-correct interpolation of texture coordinates and vertex normals using reciprocal clip-space (w).
- TGA texture sampling and simple Lambert diffuse lighting.
- A small OBJ loader for the sample mesh.

The renderer runs on the CPU and writes a TGA image; it does not use OpenGL, Vulkan, Direct3D, or another GPU graphics API.

## Build and run

The current entry point uses the Windows `_getcwd` API, so this version is Windows/MSVC-oriented.

Open a Visual Studio Developer Command Prompt in the repository root:

```bat
cl /nologo /std:c++17 /EHsc main.cpp our_gl.cpp model.cpp tgaimage.cpp /Fe:software-rasterizer.exe
software-rasterizer.exe
```

Keep `african_head.obj` and `african_head_diffuse.tga` in the working directory. The program writes `output.tga`.

## Learning and authorship

After studying the Tiny Renderer educational material, I independently wrote the core rasterization and mathematical pipeline in this repository. The TGA image I/O helper is adapted from the upstream project and is separately attributed below.

The TGA image I/O helper (`tgaimage.cpp` and `tgaimage.h`) is adapted from the upstream Tiny Renderer implementation. Its required attribution and license notice are preserved in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

See [PROJECT_STRUCTURE.md](PROJECT_STRUCTURE.md) for a short map of the source files and rendering flow.

## Current limitations

- The sample path assumes triangular faces; arbitrary polygon triangulation is not implemented.
- There is no general homogeneous clipping stage.
- The renderer has a fixed camera, resolution, and sample scene.
- The implementation is intended for learning and experimentation, not performance or feature completeness.
