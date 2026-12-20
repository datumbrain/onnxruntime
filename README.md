# onnxruntime binaries

Prebuilt ONNX Runtime shared libraries that Picono ships. Picono downloads
them from the official `github.com/microsoft/onnxruntime` releases and falls
back to this copy if those go away again, as they did from 17 November 2026
until December 2026.

These are unmodified Microsoft builds, stored with Git LFS:

| Path | Version | Platform | Taken from |
| --- | --- | --- | --- |
| `1.32.0/osx-arm64/libonnxruntime.dylib` | 1.32.0 | macOS, Apple Silicon | `onnxruntime-osx-arm64-1.32.0.tgz` (official GitHub release), `lib/libonnxruntime.1.32.0.dylib` |
| `1.32.0/linux-x64/libonnxruntime.so` | 1.32.0 | Linux x86-64 | `onnxruntime-linux-x64-1.32.0.tgz` (official GitHub release), `lib/libonnxruntime.so.1.32.0` |
| `1.32.0/linux-aarch64/libonnxruntime.so` | 1.32.0 | Linux arm64 | `onnxruntime-linux-aarch64-1.32.0.tgz` (official GitHub release), `lib/libonnxruntime.so.1.32.0` |
| `1.31.1/osx-arm64/libonnxruntime.dylib` | 1.31.1 | macOS, Apple Silicon | `onnxruntime-osx-arm64-1.31.1.tgz` (official GitHub release), `lib/libonnxruntime.1.31.1.dylib` |
| `1.23.2/osx-x86_64/libonnxruntime.dylib` | 1.23.2 | macOS, Intel | `onnxruntime-osx-x86_64-1.23.2.tgz` (official GitHub release), `lib/libonnxruntime.1.23.2.dylib` |
| `1.31.1/linux-x64/libonnxruntime.so` | 1.31.1 | Linux x86-64 | NuGet `Microsoft.ML.OnnxRuntime` 1.31.1, `runtimes/linux-x64/native/` (byte-identical to the GitHub release) |
| `1.31.1/linux-aarch64/libonnxruntime.so` | 1.31.1 | Linux arm64 | NuGet `Microsoft.ML.OnnxRuntime` 1.31.1, `runtimes/linux-arm64/native/` (byte-identical to the GitHub release) |

`SHA256SUMS` lists each file's checksum. They are the sums Picono pins in
`scripts/fetch-resources.sh` (1.32.0 and 1.23.2 now; 1.31.1 for older builds), so check them after downloading:

```sh
shasum -a 256 -c SHA256SUMS
```

ONNX Runtime is MIT licensed, copyright Microsoft Corporation. See `LICENSE`
and `ThirdPartyNotices.txt`.
