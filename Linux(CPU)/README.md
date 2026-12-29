# Vehicle Recognition SDK - Ubuntu (CPU)

The SDK finds vehicles and license plates in a photo and reads the plate text. For each vehicle it can
also report color, make and model, and body style, and for each plate the country or region. It runs on
the CPU. No photo is sent anywhere.

The API documentation is in `docs/index.html`; it works offline.

## Requirements

- Ubuntu 24.04, x86-64.
- On the first start, an internet connection to download the OpenVINO libraries (about 60 MB, once, into
  `lib/`), and `sudo` rights to install missing packages.

## Quick start

```bash
bash Start_CPP_Demo.sh       # C++ demo in your browser, port 8770
bash Start_Python_Demo.sh    # Python demo, port 8771
bash Start_WebAPI_Demo.sh    # Web API demo, port 8772
bash Start_CSharp_Demo.sh    # C# demo, a desktop window (no port)
```

The C# demo installs the .NET 8 runtime and WebKitGTK if they are missing. To rebuild it, install
`dotnet-sdk-8.0` and run `bash demo/csharp/build.sh`.

Add `--port 8780` to use another port for a browser demo. `bash install_runtime.sh` installs the libraries without
starting a demo, and `--check-only` only verifies the files.

## License

Each license covers one SDK edition, one operating system and one machine. Start a demo to see the
**Machine ID**, or run `bin/alpr_demo --machine-id`.

- **Free 30-day trial:** visit [lic.qazsmartvision.com](https://lic.qazsmartvision.com/), select
  **ALPR SDK** and **Linux**, paste the Machine ID and download the license file.
- **Perpetual license (paid):** email [info@qazsmartvision.com](mailto:info@qazsmartvision.com) with
  your company name, operating system, CPU edition and Machine ID.

The demos look for a license in the `ALPR_LICENSE_FILE` environment variable, then at the path saved in
`~/.config/QazSmartVision/AlprSDK/LinuxCPU/license-path.txt`.

## Command line

```bash
bin/alpr_demo /path/license.txt /path/car.jpg
```

## Integration

The C API (`include/qsv_alprsdk.h`, `lib/libqsv_alprsdk.so`), the Python wrapper
(`demo/python/qsv_alprsdk.py`), the REST API (`POST /recognize`) and the results are the same as in the
Windows edition. Run `bash install_runtime.sh` first, which puts the libraries the SDK needs into `lib/`. Keep the files of
`lib/` together, and add that folder to `LD_LIBRARY_PATH` for your
own programs:

```bash
g++ -std=c++17 app.cpp -Iinclude -Llib -lqsv_alprsdk -o app
LD_LIBRARY_PATH=lib ./app
```

Plates recognized as from China are not reported.

## Performance

Measured on an AMD Ryzen 7 5800X (8 cores, 16 threads) running Ubuntu 24.04 and OpenVINO 2025.2.
The benchmark called `qsv_recognize` through the Python wrapper with images already decoded in memory.
Each average covers 180 calls (9 sample images × 20 runs each), excluding warm-up, file loading and decoding.
FPS is 1,000 divided by the average time in milliseconds.

| Recognition mode | Average time per image | FPS |
|---|---:|---:|
| Full recognition | 96.31 ms | 10.38 |
| Without optional attributes | 46.63 ms | 21.45 |

Both modes detect vehicles and license plates and read plate text (OCR). Full recognition also
identifies vehicle color, make, model and body style, plus the plate's country or region.

SDK initialization took 834.76 ms in one separate measurement.

### Full recognition by sample image

Each time is the average of 20 full recognition calls for that image. Vehicle and plate counts
are the detections returned by the SDK.

| Sample | Vehicles | Plates | Average time |
|---|---:|---:|---:|
| `armenia.jpg` | 5 | 4 | 87.63 ms |
| `australia.jpg` | 14 | 9 | 215.58 ms |
| `france.jpg` | 4 | 2 | 72.63 ms |
| `indonesia.jpg` | 3 | 3 | 63.33 ms |
| `norway.jpg` | 2 | 2 | 47.58 ms |
| `portugal.jpg` | 7 | 2 | 101.47 ms |
| `spain.jpg` | 1 | 1 | 30.63 ms |
| `turkey.jpg` | 14 | 6 | 207.74 ms |
| `usa_texas.jpg` | 2 | 1 | 40.20 ms |
