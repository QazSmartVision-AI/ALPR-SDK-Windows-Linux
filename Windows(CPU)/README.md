# Vehicle Recognition SDK - Windows (CPU)

The SDK finds vehicles and license plates in a photo and reads the plate text. For
each vehicle it can also report color, make and model, and body style, and for each plate the country
or region. Everything runs on the CPU of your computer. No photo is sent anywhere.

Applications can call the C API from C or C++, use the supplied Python wrapper, or send images to the
supplied Flask HTTP service. Demos are included for C++, C#, Python and the Web API.

Run the PowerShell commands in this guide from the SDK folder, the one holding `bin`, `models` and
`runtime.sha256`.

## Documentation

Open **[docs/index.html](docs/index.html)** in a browser. It works offline and includes search.

## Contents

- [Quick start](#quick-start)
- [Install the runtime](#install-the-runtime)
- [License activation](#license-activation)
- [System requirements](#system-requirements)
- [Package contents](#package-contents)
- [Demos](#demos)
- [Web API](#web-api)
- [Integrate the SDK](#integrate-the-sdk)
- [Results](#results)
- [Performance](#performance)
- [Troubleshooting](#troubleshooting)

## Quick start

1. Extract the complete package to a folder you can write to.
2. Double-click a launcher. It checks the package and installs what is missing.
3. If the activation window opens, see [License activation](#license-activation).

| Launcher | Opens |
| --- | --- |
| `Start_CPP_Demo.cmd` | C++ demo in your browser on port 8770 |
| `Start_CSharp_Demo.cmd` | C# desktop demo |
| `Start_Python_Demo.cmd` | Python demo in your browser on port 8771 |
| `Start_WebAPI_Demo.cmd` | Web API demo in your browser on port 8772 |

The first start needs an internet connection if something has to be installed. To stop a browser demo,
press Ctrl+C in its console window. Closing the browser tab does not stop it.

## Install the runtime

The launchers do this automatically. To install everything yourself:

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\install_runtime.ps1
```

The script:

- checks the SHA-256 hashes of the SDK's programs, libraries and models against `runtime.sha256`;
- installs the Microsoft Visual C++ x64 Redistributable if it is missing or older than 14.44.35112
  (the Microsoft installer, with signature check and administrator approval);
- sets up a portable Python with its packages in `bin\demo-python` for the Python and Web API demos.
  No system Python is needed.

`Start_CSharp_Demo.cmd` also installs .NET Framework 4.8 or the Edge WebView2 Runtime if missing.

Add `-CheckOnly` to check without changing anything, or `-NativeOnly` to skip Python. For an offline
computer, run the script on it once while it is online, or install the redistributable beforehand.

## License activation

The SDK needs a license to run. A license is a signed text file for this SDK (product `lpr`) on
Windows, and can be bound to one computer.

### Get a license

Each license covers one SDK edition, one operating system and one machine. Get the Machine ID on the
computer where you plan to run the SDK.

1. Open a demo. If the demo cannot find a valid license, it opens the activation dialog.
2. Click **Copy** beside **Machine ID**. You can also run `.\bin\alpr_demo.exe --machine-id`.

**Free 30-day trial (self-service)**

1. Visit [lic.qazsmartvision.com](https://lic.qazsmartvision.com/). Register with your company name
   and work email, then sign in with the code sent to your inbox.
2. Under **SDK**, select **ALPR SDK**.
3. Under **Operating system**, select **Windows**.
4. Paste the ID into **Machine ID**.
5. Click **Generate trial license** and download the `.txt` file. You can use it without renaming it.

**Perpetual license (paid)**

Email [info@qazsmartvision.com](mailto:info@qazsmartvision.com) with your company name, operating
system, CPU edition and Machine ID. Specify that you need a perpetual license.

### Activate a demo

1. Save the license file on the computer.
2. In the activation window, click **Browse** and select the file.
3. Leave **Remember this license path** checked to share it with all the demos on your Windows account.
4. Click **Activate**. Keep the file in place: the demos save only its path and check it on every start.

The demos look for a license in this order: the `ALPR_LICENSE_FILE` environment variable, then the
remembered path in `%LOCALAPPDATA%\QazSmartVision\AlprSDK\WindowsCPU\license-path.txt`. To choose a
different license, delete that text file, or run `.\Start_Python_Demo.cmd -Activate`.

| Message | Meaning |
| --- | --- |
| The license is invalid. | The file is not a license for this SDK, or it was changed. |
| Other license messages | The license has expired, or is for another product, platform or computer. |

## System requirements

- Windows 10 or 11, 64-bit, on an x86-64 processor. No graphics card is needed.
- Microsoft Visual C++ x64 Redistributable 14.44 or later (installed by the launchers).
- C# demo: .NET Framework 4.8 and the Microsoft Edge WebView2 Runtime (both part of Windows 11).
- Python and Web API demos: nothing to install by hand; see [Install the runtime](#install-the-runtime).

## Package contents

```text
README.md
Start_CPP_Demo.cmd
Start_CSharp_Demo.cmd
Start_Python_Demo.cmd
Start_WebAPI_Demo.cmd
install_runtime.ps1        Verify the files and install the Visual C++ and Python runtimes
runtime.sha256             SHA-256 checksums of programs, libraries and models
include/qsv_alprsdk.h      Public C API
lib/qsv_alprsdk.lib           Import library
bin/                       qsv_alprsdk.dll, its libraries, and the console and C++ demos
bin/csharp/                C# demo
models/                    Encrypted model files (.qsv)
demo/cpp, demo/csharp      C++ and C# demo source
demo/python                Python wrapper and demos
demo/web_api               REST server and its reference page
demo/web                   Screen shared by the demos
demo/samples               Sample photos
licenses/                  Third-party licenses
docs/index.html            Offline documentation
```

Keep the files together. Do not rename model files or mix files from different releases.

## Demos

The demos share one screen:

- Open a photo, drop it on the viewer, paste it with Ctrl+V, or pick a sample.
- Turn color, make and model, body style and plate country on or off.
- Drag on the photo to limit recognition to a region. The area outside it is shaded.
- Adjust the detection, overlap and minimum reading thresholds.
- See plates, vehicles and JSON, and save the annotated image, CSV or JSON.

**C++** (`Start_CPP_Demo.cmd`): a local web server using the C API. `-Port N` changes the port.

**C#** (`Start_CSharp_Demo.cmd`): a Windows desktop application; it opens no network port. To rebuild
it, run `demo\csharp\build.cmd` (Visual Studio 2022 or the .NET SDK).

**Python** (`Start_Python_Demo.cmd`): uses the portable Python in `bin\demo-python`.

**Command line:**

```powershell
.\bin\alpr_demo.exe C:\path\license.txt C:\path\car.jpg
```

## Web API

`Start_WebAPI_Demo.cmd` serves a REST API, the demo screen (`/`) and a reference page with a request
tester (`/reference`).

```powershell
curl.exe -F "image=@car.jpg" http://127.0.0.1:8772/recognize
```

`POST /recognize` accepts `multipart/form-data` with the file field `image`, or `application/json` with
`image` as base64. JPG, PNG or BMP, up to 20 MB.

| Setting | Default | Meaning |
| --- | --- | --- |
| `color`, `make_model`, `body_style`, `country` | `true` | Optional outputs |
| `in_vehicle` | `false` | Report only plates on vehicles |
| `score` | `0.7` | Detection threshold |
| `iou` | `0.5` | Overlap allowed between boxes |
| `min_recognition_score` | `0.1` | Plates read below this are dropped |
| `left`, `top`, `right`, `bottom` | whole image | Region, as fractions 0 - 1 of the image |

Errors return `{"error": "..."}` with status 400 (invalid input), 413 (too large), 415 (wrong content
type), 422 (rejected by the SDK) or 500.

The service accepts connections from this computer only and has **no user authentication**. Add
authentication and transport security before offering it to a network.

## Integrate the SDK

Create one handle, use it for every image, then release it. Loading the models takes much longer than
recognizing an image.

### C / C++

Add `include/` to the include path, link `lib/qsv_alprsdk.lib`, and keep the DLLs of `bin/` together.

```c
#include <qsv_alprsdk.h>
#include <stdio.h>

int read_plates(const char* license_text) {
    qsv_handle sdk = NULL;
    if (qsv_activate_license(license_text) != QSV_OK || qsv_initialize(NULL, &sdk) != QSV_OK) {
        fprintf(stderr, "%s\n", qsv_get_last_error());
        return 1;
    }
    /* color, make/model, body style, country, plate scope */
    qsv_options options = {1, 1, 1, 1, QSV_SCOPE_ANY};
    char* json = NULL;
    if (qsv_recognize_file(sdk, "car.jpg", &options, NULL, NULL, &json) == QSV_OK) {
        puts(json);
        qsv_free_string(json);
    } else {
        fprintf(stderr, "%s\n", qsv_get_last_error());
    }
    qsv_release(sdk);
    return 0;
}
```

| Function | Purpose |
| --- | --- |
| `qsv_get_machine_id` | The ID to request a license for. Needs no license. |
| `qsv_activate_license` | Activate a license for the process. |
| `qsv_initialize` | Load the models. |
| `qsv_recognize` | Recognize pixels in memory. |
| `qsv_recognize_file` | Recognize a JPG, PNG or BMP file. |
| `qsv_free_string` | Free a result. |
| `qsv_release` | Release the handle. |
| `qsv_get_last_error` | Details of the last failure on this thread. |
| `qsv_get_api_version` | The API version, 1. |

`options`, `thresholds` and `region` may be `NULL`. With `NULL` options, all optional outputs are
**off**. Calls on one handle run one at a time. `qsv_initialize(NULL, ...)` uses the `models` folder
beside `bin` and up to 8 CPU threads; pass a `qsv_config` to change either.

| Status | Value | Meaning |
|---|---:|---|
| `QSV_OK` | 0 | Success |
| `QSV_INVALID_ARGUMENT` | 1 | A missing pointer, or an invalid image, threshold, region or option |
| `QSV_BUFFER_TOO_SMALL` | 4 | The machine ID buffer is too small |
| `QSV_MODEL_ERROR` | 5 | The models are missing or failed to load |
| `QSV_PROCESSING_ERROR` | 8 | Processing failed |
| `QSV_LICENSE_REQUIRED` | 9 | No license is active |
| `QSV_LICENSE_INVALID` | 10 | The license format or signature is invalid |
| `QSV_LICENSE_EXPIRED` | 11 | The license has expired |
| `QSV_LICENSE_PRODUCT_MISMATCH` | 12 | The license is for another product |
| `QSV_LICENSE_PLATFORM_MISMATCH` | 13 | The license is for another platform |
| `QSV_LICENSE_MACHINE_MISMATCH` | 14 | The license is for another computer |

### Python

Copy `demo/python/qsv_alprsdk.py` into your project. Images in memory are BGR NumPy arrays, as
`cv2.imread` returns.

```python
from pathlib import Path
from qsv_alprsdk import ALPRSDK, qsv_activate_license

license_text = Path("license.txt").read_text(encoding="utf-8-sig")
qsv_activate_license(license_text, root="C:/path/to/sdk")
with ALPRSDK(root="C:/path/to/sdk") as sdk:
    result = sdk.qsv_recognize_file("car.jpg")      # or sdk.qsv_recognize(bgr_array)
    for plate in result["plates"]:
        print(plate["text"], plate["country"])
```

Keyword arguments: `color`, `make_model`, `body_style`, `country`, `in_vehicle`, `score`, `iou`,
`min_recognition_score`, `region=(left, top, right, bottom)`. A failed call raises `SDKError`.

## Results

```json
{"width": 1464, "height": 983, "processingMs": 64,
 "vehicles": [
   {"bbox": {"left": 394, "top": 292, "right": 1102, "bottom": 637}, "score": 0.908,
    "color": {"label": "yellow", "score": 0.902},
    "makeModel": {"make": "...", "model": "...", "score": 0.597},
    "bodyStyle": {"label": "hatchback", "score": 0.749}}],
 "plates": [
   {"bbox": {"left": 439, "top": 524, "right": 522, "bottom": 571}, "score": 0.833,
    "text": "9487NFH", "recognitionScore": 0.998, "meanCharScore": 1.0, "minCharScore": 0.999,
    "country": "Spain", "region": null, "needsReview": false}]}
```

The example is shortened; each item also carries `modelScores` and class IDs.

- Coordinates are pixels from the top left. `right` and `bottom` are exclusive.
- Fields for outputs that are off are `null`. `country` is also `null` when the SDK is not confident.
- `needsReview` marks a plate with a character read with low confidence.
- With a region, only vehicles touching it are kept, and plates are read only inside them.
- **Plates recognized as from China are not reported.** Their vehicles still are.
- One image reports at most 100 vehicles and 100 plates, the highest scores first.

Scores describe the SDK's confidence, not guaranteed probabilities. Plate text, make and model can be
wrong. Test with images from your own cameras before relying on the results.

## Performance

Measured on an AMD Ryzen 7 5800X running Windows 11 with OpenVINO 2025.2.0.
The benchmark called `qsv_recognize` through the Python wrapper with images already decoded in memory.
Each average covers 180 calls (9 sample images × 20 runs each), excluding warm-up, file loading and decoding.
FPS is 1,000 divided by the average time in milliseconds.

| Recognition mode | Average time per image | FPS |
|---|---:|---:|
| Full recognition | 111.87 ms | 8.94 |
| Without optional attributes | 69.98 ms | 14.29 |

Both modes detect vehicles and license plates and read plate text (OCR). Full recognition also
identifies vehicle color, make, model and body style, plus the plate's country or region.

SDK initialization took 1,062 ms in one separate measurement. After the first recognition call,
the benchmark process used 519 MiB of RAM (working set), including the decoded images.

### Full recognition by sample image

Each time is the average of 20 full recognition calls for that image. Vehicle and plate counts
are the detections returned by the SDK.

| Sample | Vehicles | Plates | Average time |
|---|---:|---:|---:|
| `armenia.jpg` | 5 | 4 | 105.96 ms |
| `australia.jpg` | 14 | 9 | 237.94 ms |
| `france.jpg` | 4 | 2 | 82.33 ms |
| `indonesia.jpg` | 3 | 3 | 75.34 ms |
| `norway.jpg` | 2 | 2 | 61.22 ms |
| `portugal.jpg` | 7 | 2 | 122.81 ms |
| `spain.jpg` | 1 | 1 | 39.66 ms |
| `turkey.jpg` | 14 | 6 | 232.40 ms |
| `usa_texas.jpg` | 2 | 1 | 49.16 ms |

## Troubleshooting

| Problem | What to check |
| --- | --- |
| A program does not start, or a DLL is missing | Run `install_runtime.ps1`. Keep all files of `bin/` together. |
| Checksum mismatch | Extract a fresh copy of the complete package. |
| Models fail to load | Keep `models/` from the same package as `bin/`. |
| The license is rejected | Check the Machine ID and the expiry date of the license. |
| A demo port is already in use | Stop the earlier demo, or pass `-Port 0` to the C++, Python or Web API launcher. |
| Python reports a missing module | Close the demos and run `install_runtime.ps1` again. |
| A plate is missed | Lower the detection threshold, or use a sharper, closer image. |
