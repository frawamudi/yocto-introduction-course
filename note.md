## Kernel Source Baseline
* **Repository:** `https://github.com/raspberrypi/linux.git`
* **Branch:** `rpi-6.18.y`
* **Commit SHA:** `2e93109c62609ebe1c4c1125eb7ecc220cd3be6d`

### Reproduce Exact Source Tree
```bash
git clone --depth=1 --branch rpi-6.18.y https://github.com/raspberrypi/linux.git
cd linux
git fetch --depth=1 origin 2e93109c62609ebe1c4c1125eb7ecc220cd3be6d
git checkout 2e93109c62609ebe1c4c1125eb7ecc220cd3be6d


## Challenges & Troubleshooting

* **Wrong Target Architecture (`x86_64` instead of `arm64`):**
  * **Issue:** Built the kernel targeting the host machine (`x86_64`) instead of `arm64` because the toolchain and architecture variables were not exported properly.
  * **Resolution:** Ensure `ARCH=arm64` and `CROSS_COMPILE=aarch64-linux-` are exported in your active shell session (and passed to `make`) before compiling.
* **Custom Kernel Version Tag (`uname -r`):**
  * **Issue:** `uname -r` did not display the custom identifier (`mudiaga`).
  * **Resolution:** Configured `CONFIG_LOCALVERSION="-v8-mudiaga"` in the kernel configuration (`.config` / `menuconfig`) and verified the release string prior to deployment:
    ```bash
    make -s kernelrelease
    # Output: 6.18.44-v8-mudiaga+
    ```
