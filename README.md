# mkv-sbs

A Rust desktop tool for comparing two video files with a draggable vertical split-screen wipe. It targets Windows, Linux, and macOS from one codebase.

## Project source

The complete source tree is provided as a gzip-compressed tar archive split into four GitHub-hosted parts. Download all four `mkv-sbs-source.tar.gz.part0N` files into the same directory, then concatenate them in order.

Linux/macOS:

```sh
cat mkv-sbs-source.tar.gz.part01 mkv-sbs-source.tar.gz.part02 mkv-sbs-source.tar.gz.part03 mkv-sbs-source.tar.gz.part04 > mkv-sbs-source.tar.gz
tar -xzf mkv-sbs-source.tar.gz
cd mkv-sbs
```

Windows PowerShell:

```powershell
$parts = 1..4 | ForEach-Object { "mkv-sbs-source.tar.gz.part{0:D2}" -f $_ }
$out = [System.IO.File]::Create("mkv-sbs-source.tar.gz")
try { foreach ($part in $parts) { $bytes = [System.IO.File]::ReadAllBytes($part); $out.Write($bytes, 0, $bytes.Length) } } finally { $out.Dispose() }
tar -xzf mkv-sbs-source.tar.gz
Set-Location mkv-sbs
```

## Requirements

Install FFmpeg, including `ffmpeg` and `ffprobe`, and add both executables to `PATH`.

- Windows: install an FFmpeg distribution and add its `bin` directory to `PATH`.
- macOS: `brew install ffmpeg`
- Debian/Ubuntu: `sudo apt install ffmpeg`
- Fedora: `sudo dnf install ffmpeg`

## Run and build

Install the stable Rust toolchain, then run:

```sh
cargo run --release
cargo build --release
```

The same Rust source is used on all supported desktop platforms. GitHub Actions compiles native executables on each OS; a single native executable cannot run directly on Windows, Linux, and macOS.

## Comparison model

Both inputs are decoded to a common 30 fps preview timeline. The viewer waits for matching sample indices from both decoders before updating the displayed pair. The shared timeline ends at the shorter input duration. Audio is ignored. Preview frames are scaled into a 1280x720 comparison canvas with letterboxing, so this is not a native-resolution pixel-inspection mode.

## License

MIT. See `LICENSE`.
