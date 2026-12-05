# Project Structure

This document describes the current repository layout. The source code is intentionally kept close to the original learning project; it has not been reorganized into a larger engine framework.

```text
Tiny-Renderer/
├── README.md
├── PROJECT_STRUCTURE.md
├── THIRD_PARTY_NOTICES.md
├── .gitattributes
├── .gitignore
│
├── main.cpp
├── geometry.h
├── our_gl.h
├── our_gl.cpp
│
├── model.h
├── model.cpp
│
├── tgaimage.h
├── tgaimage.cpp
│
├── african_head.obj
├── african_head_diffuse.tga
└── output.tga
```

## Source files

| File | Responsibility |
| --- | --- |
| `main.cpp` | Program entry point. Loads the sample OBJ model and diffuse texture, configures the camera and shader, runs the triangle loop, and writes the rendered TGA image. |
| `geometry.h` | Small vector and 4×4 matrix types, arithmetic operations, dot/cross products, normalization and matrix-vector transforms. |
| `our_gl.h / our_gl.cpp` | Rendering math and rasterization routines: model/view/projection and viewport transforms, camera look-at, barycentric coordinates, triangle bounding boxes, pixel coverage and Z-buffer depth testing. |
| `model.h / model.cpp` | Loads the sample OBJ mesh and stores vertex positions, texture coordinates, normals and face indices. |
| `tgaimage.h / tgaimage.cpp` | TGA image and color helpers used for texture loading and rendered-image output. This helper is adapted from upstream Tiny Renderer; see the third-party notice. |

## Assets and output

- `african_head.obj`: sample geometry.
- `african_head_diffuse.tga`: diffuse texture used by the sample shader.
- `output.tga`: checked-in example render produced by the program.

## Main rendering flow

1. Load the OBJ model and its diffuse TGA texture.
2. Transform each triangle's vertices through the model/view/projection and viewport matrices.
3. Find the triangle's screen-space bounding box.
4. Compute barycentric coordinates for candidate pixel centers.
5. Interpolate depth and perform the Z-buffer test.
6. Interpolate UVs and normals with reciprocal clip-space (w) correction.
7. Sample the diffuse texture, apply simple Lambert lighting, and write the pixel.
8. Save the final image as `output.tga`.

The project is a compact educational implementation. It is not intended to be a complete or production-ready graphics pipeline.
