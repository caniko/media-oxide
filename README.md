# media-oxide

<!-- simit:badges:start -->

![CI](https://img.shields.io/badge/CI-managed-2088ff) [![docs](https://img.shields.io/badge/docs-enabled-6f42c1)](https://docs.rs/media-oxide) [![crates.io](https://img.shields.io/badge/crates.io-publishable-f46623)](https://crates.io/crates/media-oxide)

<!-- simit:badges:end -->

Immich media transcoding pipeline that replaces original assets with JPEG XL
images and AV1/Opus MP4 videos.

The workspace hosts `media-oxide` (shared media format helpers) and the Immich
converter built on it. Small crates isolate the helpers, Immich API backend,
pipeline orchestration, and codecs so each evolves independently. The CLI crate
wires them together for one-shot conversion, polling daemon mode, and a small
webhook listener. The converter keeps its crate, binary, NixOS module, and flake
output names unchanged for existing deployments.

## Status

Early-stage software. `run` and `watch` default to dry-run discovery, logging
candidate assets without transcoding, uploading, or deleting anything.

With dry-run disabled, both write modes:

1. upload the transcoded asset to Immich,
2. copy selected metadata from the original,
3. verify the new asset is readable;

only `trash-original` then moves the original asset to Immich trash through the
Immich API (`upload-only` leaves the original in place).

Use a test Immich library or a fresh backup before processing irreplaceable
media.

## Workspace

| Crate | Purpose |
| --- | --- |
| `media-oxide` | Shared JPEG XL encoding, container, and decoding helpers |
| `rs-immicher-oxide` | CLI runtime in `crates/cli` |
| `rs-immicher-oxide-core` | Pipeline traits, state, outcomes, and shared media types |
| `rs-immicher-oxide-backend-immich` | Immich asset discovery, download, upload, metadata copy, and deletion |
| `rs-immicher-oxide-codec-jxl` | JPEG XL image transcoder via libjxl's `cjxl` |
| `rs-immicher-oxide-codec-av1` | SVT-AV1 video transcoder via the `ffmpeg` CLI |

Also exports the `nixosModules.immich-convert-originals` NixOS module.

## Requirements

- Rust 1.93+.
- Immich server URL and API key.
- Native build dependencies from the flake: OpenSSL, Clang, pkg-config, and mold.
- `cjxl` (libjxl) and `ffmpeg`/`ffprobe` with libsvtav1 and libvmaf on `PATH`
  (wrapped by the flake package).

For the easiest development setup:

```sh
nix develop
```

## Build And Test

```sh
nix flake check
nix build
```

Inside the dev shell:

```sh
cargo test --workspace
cargo clippy --workspace --all-targets -- --deny warnings
cargo fmt --check
```

## CLI Usage

Set `IMMICH_URL` and `IMMICH_API_KEY`, or pass their values as CLI flags:

```sh
export IMMICH_URL="http://localhost:2283/api"
export IMMICH_API_KEY="..."
```

Discover assets without changing Immich (default write mode):

```sh
rs-immicher-oxide run
rs-immicher-oxide run --write-mode dry-run
```

Process only images or only videos:

```sh
rs-immicher-oxide run --image-only
rs-immicher-oxide run --video-only
```

Run a bounded production canary without touching originals:

```sh
rs-immicher-oxide run \
  --write-mode upload-only \
  --asset-id IMAGE_ASSET_ID \
  --asset-id VIDEO_ASSET_ID \
  --state-path ./state.jsonl \
  --manifest-path ./manifest.jsonl
```

`upload-only` uploads replacements, copies supported metadata, verifies the new
asset through the Immich API, and leaves originals untouched. Only
`trash-original` moves originals to Immich trash after verification; the CLI
does not expose force-delete.

Tune codecs:

```sh
rs-immicher-oxide run --image-distance 1.0 --video-crf 28 --video-min-vmaf 95 --concurrency 2
```

Poll for newly discoverable assets:

```sh
rs-immicher-oxide watch --interval 5min
```

Run the webhook listener (dry-run only until single-asset webhook processing is
implemented):

```sh
rs-immicher-oxide serve --bind 0.0.0.0:8088
```

`RUST_LOG` controls tracing output:

```sh
RUST_LOG=debug rs-immicher-oxide run
```

## Supported Media Paths

The pipeline converts only assets owned by the API key's user and skips
live-photo stills and their hidden motion parts so pairings survive.

- **Images:** libjxl's `cjxl` encodes JPEG and PNG at butteraugli distance 1.0
  (visually lossless), carrying Exif, XMP, ICC, and orientation so dates, GPS,
  camera data, colour, and rotation survive. HEIC, AVIF, WebP, GIF, TIFF, and
  RAW are skipped (already efficient, unreadable by `cjxl`, or carrying gain
  maps, depth, or animation).
- **Videos:** `ffmpeg` encodes H.264, HEVC, and VP9 with 10-bit SVT-AV1 using
  the perceptual (VQ) tune and 192 kb/s Opus audio. By default, encoding starts
  at CRF 28 (`--video-crf`) and retries by stepping down 4 up to twice (24,
  then 20 by default) if it misses the VMAF floor, yielding the smallest file
  that passes. Every frame and timestamp is kept so
  variable-frame-rate phone clips stay in sync and are scored frame for frame;
  creation time and Apple location/make/model keys are preserved, and display
  rotation is applied to the pixels. Existing AV1 and HDR (PQ/HLG) videos are
  kept untouched.
- **Verification:** Every replacement must be at most 90% of the original's
  size. Video encodes are scored frame for frame with VMAF against their source
  and must reach the configured mean threshold (default 95 via
  `--video-min-vmaf`) plus five points below that mean (default 90) for both
  the worst 1% of frames and the worst second of playback; both files must
  decode without errors and have the same frame count. An original that fails
  either check or cannot be read by the encoder is kept; when `--state-path` is
  configured, it is recorded in the state file so it is not retried.
- **Metadata:** Discovery excludes stacked assets (`with_stacked: false`) and
  skips assets marked edited in Immich (such as crops or rotations), as well as
  hidden/live-photo assets. For processed assets, after upload Immich's
  `PUT /assets/copy` copies albums, shared links, favorite state, and XMP
  sidecar metadata to the replacement; archive visibility, description, and
  rating are set too. Faces are detected afresh.

## NixOS Module

`nixosModules.immich-convert-originals` configures a systemd service around
`rs-immicher-oxide watch`:

```nix
{
  inputs.rs-immicher-oxide.url = "git+https://github.com/caniko/rs-immicher-oxide.git";

  outputs = { self, nixpkgs, rs-immicher-oxide, ... }: {
    nixosConfigurations.host = nixpkgs.lib.nixosSystem {
      system = "x86_64-linux";
      modules = [
        rs-immicher-oxide.nixosModules.immich-convert-originals
        {
          services.immich-convert-originals = {
            enable = true;
            package = rs-immicher-oxide.packages.x86_64-linux.default;
            immichUrl = "http://localhost:2283/api";
            apiKeyFile = "/run/secrets/immich-convert-api-key";
            writeMode = "dry-run";
            pollInterval = "5min";
            assetIds = [];
            statePath = "/var/lib/rs-immicher-oxide/state.jsonl";
            manifestPath = "/var/lib/rs-immicher-oxide/manifest.jsonl";
          };
        }
      ];
    };
  };
}
```

The module passes `apiKeyFile` to the CLI via `--api-key-file`; the file must
contain only the raw Immich API key (leading/trailing whitespace is trimmed),
not `KEY=value` environment-file syntax.

Before switching production from `dry-run` to `upload-only`, create and
validate a fresh Immich PostgreSQL dump and a readonly btrfs snapshot of the
media location. Do not run production writes if either artifact is missing.

## Repository Maintenance

`simit` generates the GitHub Actions CI and publish workflows. The repository
runs Nix-backed CI on `ubuntu-24.04` per workspace crate and requires signed,
exact-version tags to publish.

Checks:

```sh
simit init ci --platform github --check --diff
simit release trust check
```

## License

Licensed under `AGPL-3.0-only`. See `LICENSE`. The `media-oxide` crate is the
exception: it is `MIT OR Apache-2.0` (see `crates/media-oxide`).
