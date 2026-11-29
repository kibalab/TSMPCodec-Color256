[한국어](README.ko.md) | **English** | [日本語](README.md)

# TSMP Codec Color256

Color256 records payload using a constrained color set as TSMP symbols. It provides higher density than Luma4 while keeping symbol decisions more explicit than high-density RGB codecs.

## Characteristics

- 256-color TSMP symbols
- Higher payload density than Luma4
- Standard, robust, and refine decode shaders
- Best for stream paths without heavy color compression or post-processing
- Automatically discovered in the `TSMPSetup` Codec tab

## Requirements

- TSMP Core: https://github.com/kibalab/TSMP-Core
- `com.kibalab.tsmp.core` 1.2.0-beta.1
- `com.kibalab.tsmp.codec.luma4` 1.1.1-beta.1
- Unity 2022.3
- VRChat Worlds SDK 3.9.0 or newer only for VRChat; not required in ordinary Unity

## Installation

Add the VPM repository in VRChat Creator Companion.

```text
https://vpm.kiba.red/index.json
```

Enable **Show Pre-Release Packages** in VCC Settings → Packages and install Color256 2.2.0-beta.1. VPM installs the required beta dependencies listed above.

For ordinary Unity, use Unity Package Manager's **Add package from disk** to install Core 1.2.0-beta.1, Luma4 1.1.1-beta.1, and Color256 2.2.0-beta.1 from their respective `package.json` files.

## Usage

1. Add `Packages/com.kibalab.tsmp.core/Samples/TSMPController.prefab` from the Core package to your scene.
2. Open the Codec tab in `TSMPSetup` and select `Color256` from the automatically discovered codecs.
3. Setup prepares the codec and its materials automatically in both ordinary Unity and VRChat. No conversion menu is needed.

## Release Status

[Color256 2.2.0-beta.1](https://github.com/kibalab/TSMPCodec-Color256/releases/tag/v2.2.0-beta.1) reuses the native sender's frame buffer. The previous stable release is [Color256 2.1.0](https://github.com/kibalab/TSMPCodec-Color256/releases/tag/v2.1.0).

## License

MIT License. Copyright (c) 2026 KIBA_Labs.

## Preparation API compatibility

This release requires Core 1.2.0-beta.1 and its codec preparation/output APIs. Update Core before installing this codec. Missing preparation materials can select the legacy shader path, but cannot compensate for an incompatible Core API.

Both UPM and VPM require the exact beta versions listed above. For a local or Git install, specify Core and Luma4 directly in the Unity project's dependencies. The VRChat Worlds SDK remains a VPM-only dependency.
