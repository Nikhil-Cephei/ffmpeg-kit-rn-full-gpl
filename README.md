# ffmpeg-kit-rn-full-gpl

Pre-built binary distribution of [ffmpeg-kit-react-native](https://github.com/arthenica/ffmpeg-kit) using the **full-gpl** package. Drop this repo into your React Native project as a local dependency to skip the native build step entirely.

## What's Included

| Platform | File | Description |
|----------|------|-------------|
| Android  | `android/ffmpeg-kit-full-gpl.aar` | Pre-built AAR for all Android ABIs |
| iOS      | `ios/*.xcframework` | XCFrameworks for device, simulator, and Mac Catalyst |

### iOS XCFrameworks

| Framework | Architectures |
|-----------|---------------|
| `ffmpegkit.xcframework` | `arm64` (device), `arm64` + `x86_64` (simulator), `arm64` + `x86_64` (maccatalyst) |
| `libavcodec.xcframework` | same |
| `libavdevice.xcframework` | same |
| `libavfilter.xcframework` | same |
| `libavformat.xcframework` | same |
| `libavutil.xcframework` | same |
| `libswresample.xcframework` | same |
| `libswscale.xcframework` | same |

## External Libraries

The **full-gpl** package bundles all 25 external libraries plus the 4 GPL-licensed ones:

**Standard (LGPL):** `dav1d`, `fontconfig`, `freetype`, `fribidi`, `gmp`, `gnutls`, `kvazaar`, `lame`, `libass`, `libiconv`, `libilbc`, `libtheora`, `libvorbis`, `libvpx`, `libwebp`, `libxml2`, `opencore-amr`, `opus`, `shine`, `snappy`, `soxr`, `speex`, `twolame`, `vo-amrwbenc`, `zimg`

**GPL:** `vid.stab`, `x264`, `x265`, `xvidcore`

## Requirements

| Platform | Minimum Version |
|----------|----------------|
| Android  | API Level 24   |
| iOS      | SDK 12.1       |

## Installation

### 1. Add as a local dependency

In your project's `package.json`:

```json
{
  "dependencies": {
    "ffmpeg-kit-react-native": "file:../path/to/ffmpeg-kit-rn-full-gpl"
  }
}
```

Then install:

```sh
yarn install
# or
npm install
```

### 2. Android — enable the full-gpl package

Edit `android/build.gradle` and add:

```gradle
ext {
    ffmpegKitPackage = "full-gpl"
}
```

### 3. iOS — configure the Podfile

Edit `ios/Podfile`. If you have `use_native_modules!`, define the dependency **before** it:

```ruby
pod 'ffmpeg-kit-react-native', :subspecs => ['full-gpl'],
    :podspec => '../node_modules/ffmpeg-kit-react-native/ffmpeg-kit-react-native.podspec'

use_native_modules!
```

Then run:

```sh
cd ios && pod install
```

## Usage

```js
import { FFmpegKit, FFprobeKit, ReturnCode } from 'ffmpeg-kit-react-native';

// Run an FFmpeg command
FFmpegKit.execute('-i input.mp4 -c:v libx264 output.mp4').then(async (session) => {
  const returnCode = await session.getReturnCode();

  if (ReturnCode.isSuccess(returnCode)) {
    // success
  } else if (ReturnCode.isCancel(returnCode)) {
    // cancelled
  } else {
    const output = await session.getOutput();
    console.error('FFmpeg failed:', output);
  }
});

// Get media information
FFprobeKit.getMediaInformation('file.mp4').then(async (session) => {
  const info = await session.getMediaInformation();
  console.log(info?.getDuration());
});

// Cancel all running sessions
FFmpegKit.cancel();
```

## License

The **full-gpl** package links against GPL-licensed libraries (`x264`, `x265`, `vid.stab`, `xvidcore`), which means the effective license for this binary distribution is **GPL v3.0**. Applications using this package must comply with the GPL.

See the [ffmpeg-kit License wiki](https://github.com/arthenica/ffmpeg-kit/wiki/License) for full details.
