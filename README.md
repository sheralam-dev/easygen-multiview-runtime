# EasyGen multi-view runtime

Reproducible Windows CUDA runtime build for EasyGen's TRELLIS multi-image mode.
Source: https://github.com/raven38/pixal3d.cpp at
`d1b4926452f9e09702b891db5f05acc845e153ed` (fork of pwilkin/trellis.cpp).

Uses existing TRELLIS GGUF weights, not Pixal3D weights. CUDA 12.9.1,
including RTX 3070 sm86. All source licenses remain with their respective owners;
runtime archives include upstream LICENSE and NOTICE files.

Hosted build runners verify CLI startup and required flags. They do not have an
NVIDIA GPU to validate full inference. Runtime binaries are not code-signed.
