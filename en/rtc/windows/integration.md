---
title: "Integration"
description: "Download links, environment requirements, project configuration, and runtime deployment for the Windows SRTC SDK, covering both the C++ native API and the C# (srtcNet) wrapper."
---

The Windows SDK offers two ways in that share **the same package and the same runtime dependencies**: call the native API from C++, or use the bundled `srtcNet` wrapper from C# — it exposes the srtc C++ interfaces ([IRTCEngine](/en/rtc/windows/api-reference/IRTCEngine) / [IRTCChannel](/en/rtc/windows/api-reference/IRTCChannel) / tracks / views) as an idiomatic .NET API (`class` / `event` / `IDisposable`) under the `Srtc` namespace, so you never write a callback vtable. Pick your language:

### Environment requirements

<Tabs>
<Tab title="C++">

<Warning>
**The SDK comes in two packages, x86 (Win32 / 32-bit) and x64 (64-bit), and the one you use must match your project's target platform.**
Linking the x86 package into a 64-bit project (or the other way around) fails at link time with
`fatal error LNK1112: module machine type 'x86' conflicts with target machine type 'x64'`.
</Warning>

+ Target platform: Windows x86 (Win32 / 32-bit) or x64 (64-bit)—**choose the package that matches your project's target platform**
+ Language: C++
+ Runtime: the target machine needs the Microsoft Visual C++ 2015–2022 Redistributable ([x86](https://aka.ms/vs/17/release/vc_redist.x86.exe), [x64](https://aka.ms/vs/17/release/vc_redist.x64.exe)), matching the bitness of your app. The SDK package doesn't include the complete runtime

</Tab>
<Tab title="C#">

<Warning>
**`srtcNet.dll` is a C++/CLI mixed-mode assembly, not a pure managed DLL**: it links the native
`srtc.dll` directly, so **its bitness must match the native package you use**. A mismatch fails at
runtime with `BadImageFormatException`, not at compile time.
</Warning>

+ Target framework: **.NET Framework 4.7.2 or later** (the assembly targets 4.7.2 and runs on the 4.8 runtime)
+ Target platform: **must match the native package**—an x86 program uses `rtc_dll/net/srtcNet.dll` + `rtc_dll/bin`
  from the x86 package; an x64 program uses the same files from the x64 package
+ Language: C# (other .NET languages work too)
+ Runtime: the target machine needs the Microsoft Visual C++ 2015–2022 Redistributable ([x86](https://aka.ms/vs/17/release/vc_redist.x86.exe), [x64](https://aka.ms/vs/17/release/vc_redist.x64.exe)), matching the bitness of your app

</Tab>
</Tabs>

---

### Download the SDK

The C++ SDK and the C# wrapper ship in the **same package**, so the download is the same:

| Version | Architecture | Download |
| --- | --- | --- |
| 0.2.1-alpha.16 | x86 (32-bit) | [rtc-win-sdk-0.2.1-alpha.16.zip](https://repo.open.seastart.cn/repository/vcs-releases/rtc-win-sdk-0.2.1-alpha.16.zip) |
| 0.2.1-alpha.16 | x64 (64-bit) | [rtc-win-sdk-x64-0.2.1-alpha.16.zip](https://repo.open.seastart.cn/repository/vcs-releases/rtc-win-sdk-x64-0.2.1-alpha.16.zip) |

Each version has its own package with the full version number in the file name; replace the version number to get another version. The x64 package has an extra `-x64` segment **before** the version number:

```text
https://repo.open.seastart.cn/repository/vcs-releases/rtc-win-sdk-<version>.zip
https://repo.open.seastart.cn/repository/vcs-releases/rtc-win-sdk-x64-<version>.zip
```

<Note>
`rtc-win-sdk-2.1.zip` / `rtc-win-sdk-x64-2.1.zip` are the fixed file names used for 0.2.1-alpha.14 and earlier and are no longer updated.
Packages named by version number are available starting with 0.2.1-alpha.15.
</Note>

---

### Directory structure

After extracting you get the following (both packages have exactly the same structure, and the root directory inside is `rtc_dll/` in both):

```text
rtc_dll/
├── include/          # Header files (C++)
│   ├── srtc.h
│   └── srtc_def.h
├── lib/
│   └── srtc.lib      # Import library, used at link time (C++)
├── net/
│   └── srtcNet.dll   # C# wrapper assembly (for C#; see "Project configuration" below)
├── models/           # Model files; ship them with your program when needed
│   ├── selfie_segmenter_fixed.onnx   # Virtual background, person masking
│   ├── face_detection.onnx
│   └── face_landmark.onnx
└── bin/              # Runtime dependencies, all of which must ship with your program
    ├── srtc.dll      # SDK core
    ├── srtcLive.dll  # Capture / encoding and decoding / rendering
    ├── visionkit.dll                   # Virtual background, person masking
    ├── onnxruntime.dll                 # Model inference
    ├── onnxruntime_providers_shared.dll
    ├── audiokit.dll                    # AI noise suppression
    ├── dpdfnet2_48khz_hr.akm           # AI noise suppression model
    ├── akvoice.dll                     # Voice changer
    ├── ...           # Media, codec, networking, and other dependencies
    └── plugin/       # Plugins and their xml configuration
```

<Warning>
Both packages extract to a directory with the same name, so **don't extract them into the same directory where they overwrite each other**, and don't mix
`lib` and `bin` across architectures (the x86 `srtc.lib` / `srtc.dll` are not the same binaries as the x64 ones).
</Warning>

<Note>
The file list in the package (number and names of files) changes between versions, so don't pick files one by one by name.
The AnyLive/OOK runtime isn't in the package; see the note under "Deploy runtime dependencies" below.
</Note>

---

### Project configuration

<Tabs>
<Tab title="C++">

<Steps>
<Step title="Add the include directory">
Add `rtc_dll/include` to your project's additional include directories, and include the headers in your code:

```cpp
#include <srtc.h>
#include <srtc_def.h>
```
</Step>

<Step title="Link the import library">
Add `rtc_dll/lib` to the additional library directories and link `srtc.lib`.
</Step>

<Step title="Deploy runtime dependencies">
Copy **everything** under `rtc_dll/bin` into the directory that contains your executable:

```text
YourAppDir/
├── YourApp.exe
├── srtc.dll
├── ...              ← the other DLLs under bin
└── plugin/          ← keep the subdirectory structure unchanged
    ├── *.dll
    └── *.xml
```

Files added in 0.2.1-alpha.15:

| File | Purpose | If missing |
| --- | --- | --- |
| `visionkit.dll`, `onnxruntime.dll` | Virtual background, person masking | **`srtc.dll` can't load and the program doesn't start**. Ship them even if you don't use these features |
| `onnxruntime_providers_shared.dll` | Companion file of `onnxruntime.dll` | Ship it together with `onnxruntime.dll` |
| `audiokit.dll`, `dpdfnet2_48khz_hr.akm` | AI noise suppression | AI noise suppression is unavailable; other features work |
| `akvoice.dll` | Voice changer | The microphone is silent once the voice changer is turned on; other features work |
| `selfie_segmenter_fixed.onnx` under `rtc_dll/models/` | Model for virtual background and person masking | Virtual background and person masking are unavailable; other features work |

`models/` isn't inside `bin`. Copy it separately if you use virtual background or person masking,
and pass the path to [installVirtualBackground](/en/rtc/windows/api-reference/IRTCLocalCameraTrack#install-and-uninstall). AI noise suppression and the voice changer require Windows 10 or later.

<Note>
When upgrading from 0.2.1-alpha.15, the AI noise suppression model file changes from `DeepFilterNet3_onnx.tar.gz` to `dpdfnet2_48khz_hr.akm`.
Replace `audiokit.dll` and the model file together; old and new files can't be mixed. You can delete the old model file.
</Note>

<Warning>
Three things that are easy to miss:

+ **The DLL bitness must match `YourApp.exe`**: a 32-bit program uses `bin` from the x86 package, and a 64-bit program uses `bin` from the x64 package
+ **`plugin/` must stay a subdirectory**; don't flatten the DLLs inside it into the root directory
+ **Also copy the `.xml` configuration files under `plugin/`** (`conf.xml`, `cocktail_service.xml`,
  `linkmic_service.xml`). If they're missing, plugins fail to load, and features such as screen sharing don't work
</Warning>

<Warning>
**Starting with 0.2.1-alpha.6, neither the x86 nor the x64 package includes the AnyLive/OOK runtime**:
`AnyLiveMVSC.dll`, `libEGL.dll`, `libGLESv2.dll`, `libeay32.dll`, `ssleay32.dll`,
`stlport.5.1.dll`, plus `anyLiveM.dll`, `cocktail_service.dll`, `libmm.dll`,
`linkmic_service.dll`, `onvif_receiver.dll`, `transcoder.dll` under `plugin/`, and the three `.xml` files mentioned above.

These files haven't changed, but you need to **obtain them separately** (for example, from the SMeeting Windows SDK package or the previous SRTC package).
If they're missing, the program **fails to load them at runtime** rather than failing to compile—sending and receiving streams doesn't work after you join a channel.
When you upgrade from an earlier version, make sure these files are still in your distribution directory.
</Warning>
</Step>
</Steps>

<Note>
The contents of the `bin` directory change between versions, so we recommend **copying it as a whole** rather than picking files one by one by name—picking files individually
makes it easy to miss newly added dependencies when you upgrade the SDK.
</Note>

</Tab>
<Tab title="C#">

<Steps>
<Step title="Reference srtcNet.dll">
Add an assembly reference to `rtc_dll\net\srtcNet.dll`:

```xml
<Reference Include="srtcNet">
  <HintPath>...\rtc_dll\net\srtcNet.dll</HintPath>
  <SpecificVersion>false</SpecificVersion>
  <Private>true</Private>
</Reference>
```

With `Private` (Copy Local) set to `true`, `srtcNet.dll` lands next to your exe.
</Step>

<Step title="Deploy the native runtime dependencies">
Copy `rtc_dll/net/srtcNet.dll` **and everything** under `rtc_dll/bin` into the directory that
contains your executable:

```text
YourAppDir/
├── YourApp.exe
├── srtcNet.dll      ← the wrapper from rtc_dll/net
├── srtc.dll         ← the native core from rtc_dll/bin
├── ...              ← the other DLLs under bin
└── plugin/          ← keep the subdirectory structure unchanged
```

<Warning>
`net` and `bin` are **two separate directories** and the program needs both next to the exe. Missing
native DLLs from `bin` fail at load time or when joining a channel
(`DllNotFoundException` or a load failure).
</Warning>
</Step>
</Steps>

<Note>
The `plugin/` subdirectory and the `.xml` configuration files under it must be kept as-is—otherwise
features such as screen sharing don't work. The native dependency deployment is the same as for C++ (including the files added in 0.2.1-alpha.15);
see "Deploy runtime dependencies" in the C++ tab above.
</Note>

</Tab>
</Tabs>

---

### Next steps

+ [C++ quickstart](/en/rtc/windows/quickstart-cpp) · [C# quickstart](/en/rtc/windows/quickstart-csharp): initialize, join a channel, and send and receive audio and video
+ [Key concepts](/en/rtc/key-concepts): the channel, user, and track model
+ [Token and authentication](/en/rtc/token): the token for joining a channel is issued by your backend
