# wan-engine

Ready-made [stable-diffusion.cpp](https://github.com/leejet/stable-diffusion.cpp) engine (`sd-cli`, CUDA build for NVIDIA T4) for the Wan Studio notebook, so Colab/Kaggle sessions skip the hour-long compile.

- Build: **Actions → Build Wan engine → Run workflow** (~1 hour). The result is published as a release.
- Use in the notebook (cell after `%%writefile wan_kaggle.py`):

```
!mkdir -p /kaggle/working/wanstudio_bin && cd /kaggle/working/wanstudio_bin && wget -q https://github.com/kalpeshravariya13579-dot/wan-engine/releases/latest/download/sd-cli-cuda12-sm75.tar.gz && tar xzf sd-cli-cuda12-sm75.tar.gz && rm sd-cli-cuda12-sm75.tar.gz && ls
```

The tarball holds `sd-cli` plus the CUDA 12 runtime libs it needs (`libcudart`, `libcublas`, `libcublasLt`, `libnccl`), found next to the binary via `RPATH=$ORIGIN`. The GPU driver (`libcuda.so.1`) comes from the machine.
