My main focus with crescent is to support Linux, more specific Linux `aarch64` and `x86_64`.

-   Linux `x86_64` - Built and tested.
-   Linux `aarch64`, `armv7` and `arm` - Built.
-   macOS `x86_64`- Built and tested.
-   macOS `aarch64` - Built.
-   Windows - Not supported.

> Core dependencies used in crescent do not support Windows.

> I don't have access to a macOS to properly validate that everything works so I rely on just the results of the Github [Workflows](https://github.com/Kyagara/crescent/actions).

## Testing

A simple [cross](https://github.com/cross-rs/cross) configuration file is provided for testing different architectures, it simply installs `python3-minimal` before building as python is necessary to run `long_running_service`.

```bash
cross test --target aarch64-unknown-linux-gnu
```

> If you see permission errors when running tests, you can try setting the flag `CROSS_ROOTLESS_CONTAINER_ENGINE=1`.