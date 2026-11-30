# TRELLIS.2 Multi-View CUDA Runtime

A standalone Windows command-line runtime for generating a 3D mesh from multiple images using existing TRELLIS.2 GGUF weights, including Q4. No Blender add-on is required.

Built from [raven38/pixal3d.cpp](https://github.com/raven38/pixal3d.cpp), a fork of [pwilkin/trellis.cpp](https://github.com/pwilkin/trellis.cpp). These instructions use **TRELLIS.2 multi-image mode** (`--trellis2-mv`). The separate Pixal3D pipeline (`--views` / `--sv-image`) uses different weights and input requirements.

## Download and requirements

- Download the Windows x64 runtime ZIP from the [release page](../../releases/tag/multiview-d1b4926-cuda12-r1).
- Archive size: **908,205,059 bytes**, approximately **908 MB**. Model weights are **not included** and are not downloaded automatically by the CLI.
- GPU inference requires Windows x64 and an NVIDIA GPU with a driver compatible with CUDA 12.9. CUDA runtime libraries are bundled; the CUDA development toolkit is not required to run the program.
- Compiled CUDA architectures: `sm_60`, `sm_61`, `sm_70`, `sm_75`, `sm_80`, `sm_86`, `sm_89`, and `sm_90`.
- Memory requirements vary. Start with Q4 weights, 512 resolution, and geometry-only output. No minimum VRAM figure has been validated for this build.

Extract the **entire ZIP**, for example to `C:\trellis-runtime`. Keep the executable and accompanying DLLs together.

Expected archive SHA256:

```text
3b407cf439df6437fe144fef9784a46401508354eadba833e37e7bfb20afcaec
```

Check the ZIP using PowerShell's `Get-FileHash -Algorithm SHA256`, followed by its path.

## Model weights

Reuse a compatible TRELLIS.2 GGUF model folder, or obtain files from the [pinned Q4 collection](https://huggingface.co/ilintar/trellis2-gguf/tree/a57397bd3d351599d9729fc144b3f87c3f87d65b/q4). Preserve filenames and place files directly inside the folder passed to `--models`.

Required for the **512 geometry-only** example:

```text
C:\trellis-models\
  dinov3.gguf
  ss_flow.gguf
  ss_dec.gguf
  shape_flow_512.gguf
  shape_dec.gguf
```

Additional models:

- `birefnet.gguf`: recommended for background removal from opaque images. Images with transparency retain their alpha. Without this model, opaque inputs fall back to threshold matting, which can remove bright object details.
- `tex_flow_512.gguf` and `tex_dec.gguf`: required for textures at 512 resolution.
- Higher-resolution cascade generation also requires the corresponding 1024 flow models. The examples below use 512.

Model weights have separate licenses and terms; check the provider's documentation before use or redistribution.

## Prepare the views

Put **2–8 images** of the same object in one folder. For a four-view turnaround:

```text
C:\trellis-input\views\
  01_front.png
  02_right.png
  03_back.png
  04_left.png
```

Use separate PNG or JPEG images, not a contact sheet. Keep proportions, framing, camera height, and lighting consistent. Transparent backgrounds are preferred. Keep unrelated images out of the folder.

This mode reads images in natural filename order and uses **pose-free image conditioning**. It does not require `transforms.json`, and filenames do not assign calibrated camera poses. Conflicting details in AI-generated turnarounds can reduce reconstruction quality.

## Generate a mesh

Open PowerShell in the extracted runtime folder:

```powershell
New-Item -ItemType Directory -Force C:\trellis-output | Out-Null
.\trellis-cli.exe --help
.\trellis-cli.exe --trellis2-mv "C:\trellis-input\views" --trellis2-mv-mode stochastic --models "C:\trellis-models" --output "C:\trellis-output\mesh.glb" --res 512 --seed 42 --gpu 0 --require-gpu --webp off --no-texture
```

The GLB output can be imported into Blender or another compatible application.

- `--gpu 0` selects the first CUDA GPU; change the index if needed.
- `--require-gpu` prevents CPU fallback for model inference.
- Remove `--no-texture` to generate textures after installing the texture models.
- `--webp off` uses PNG rather than WebP for generated textures.
- `stochastic` selects stochastic multi-image fusion; `multidiffusion` is also available.
- This pinned TRELLIS path uses **12 sampling steps** internally and does **not** accept a `--steps` flag.

Single-image generation with the same TRELLIS weights:

```powershell
.\trellis-cli.exe --image "C:\trellis-input\front.png" --models "C:\trellis-models" --output "C:\trellis-output\single.glb" --res 512 --seed 42 --gpu 0 --require-gpu --webp off --no-texture
```

## Run as a subprocess

Python example using only the standard library; adjust paths to your installation:

```python
from pathlib import Path
import subprocess

runtime = Path(r"C:\trellis-runtime")
output = Path(r"C:\trellis-output")
output.mkdir(parents=True, exist_ok=True)
command = [
    str(runtime / "trellis-cli.exe"),
    "--trellis2-mv", r"C:\trellis-input\views",
    "--trellis2-mv-mode", "stochastic",
    "--models", r"C:\trellis-models",
    "--output", str(output / "mesh.glb"),
    "--res", "512", "--seed", "42",
    "--gpu", "0", "--require-gpu", "--webp", "off", "--no-texture",
]
with (output / "inference.log").open("w", encoding="utf-8") as log:
    subprocess.run(
        command, cwd=runtime, stdout=log, stderr=subprocess.STDOUT,
        check=True, creationflags=subprocess.CREATE_NO_WINDOW,
    )
```

## Troubleshooting and validation

- **Missing DLL / startup failure:** extract all archive contents together, verify the ZIP checksum, and ensure an NVIDIA driver is installed for GPU inference.
- **Missing model:** check exact filenames and the `--models` folder. The CLI does not fetch weights.
- **Out of memory:** use Q4, 512 resolution, geometry-only output, and close other GPU-heavy applications. These settings do not guarantee every input fits.
- **Windows Code Integrity / signing-policy block:** binaries are **unsigned**. Policies requiring trusted signatures may block them. This build does not resolve that restriction or change Windows security settings.

Verified: Windows CUDA compilation, CLI startup and flags, archive checksum, and four-image CPU preprocessing. **Full GPU inference, output quality, and peak VRAM have not been validated on NVIDIA hardware by this build's publisher.** CPU preprocessing and `--help` checks do not establish end-to-end GPU generation results.

## Build provenance and licenses

- Source revision: [`d1b4926452f9e09702b891db5f05acc845e153ed`](https://github.com/raven38/pixal3d.cpp/tree/d1b4926452f9e09702b891db5f05acc845e153ed), with pinned submodules.
- Toolchain: Windows, MSVC, CUDA **12.9.1**, CMake, and Ninja.
- Fixes: a static-constexpr adjustment for MSVC and delayed loading of `nvcuda.dll`, allowing startup and CPU preprocessing on hosts without an NVIDIA driver. GPU inference still requires the driver.
- Build recipe: [Windows CUDA workflow](.github/workflows/build.yml).

Source and dependency licenses remain with their respective owners. The archive includes upstream licenses/notices, CUDA terms, and third-party notices. Model weights have their own licenses.
