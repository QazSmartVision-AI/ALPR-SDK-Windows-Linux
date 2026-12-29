# Vehicle Recognition SDK - Ubuntu (GPU)

The SDK finds vehicles and license plates in a photo and reads the plate text. For each vehicle it can
also report color, make and model, and body style, and for each plate the country or region. It runs
on an NVIDIA GPU. No photo is sent anywhere.

The API documentation is in `docs/index.html`; it works offline.

## Requirements

- Ubuntu 24.04, x86-64. Ubuntu 24.04 under WSL2 on Windows also works.
- An NVIDIA GPU that supports CUDA 12, with a current NVIDIA driver: `nvidia-smi` must work. Under
  WSL2 the driver is installed in Windows only.
- About 5 GB of free disk space and, on the first start, an internet connection and `sudo` rights to
  install missing packages.

## Quick start

```bash
bash Start_CPP_Demo.sh       # C++ demo in your browser, port 8770
bash Start_Python_Demo.sh    # Python demo, port 8771
bash Start_WebAPI_Demo.sh    # Web API demo, port 8772
bash Start_CSharp_Demo.sh    # C# demo, a desktop window (no port)
```

The first start downloads the GPU runtime, ONNX Runtime and the CUDA libraries (about 1.8 GB, once), into
`lib/`. To install everything
without starting a demo, run `bash install_runtime.sh`; `--check-only` only verifies the files.

The C# demo installs the .NET 8 runtime and WebKitGTK if they are missing. To rebuild it, install
`dotnet-sdk-8.0` and run `bash demo/csharp/build.sh`.

Add `--port 8780` to use another port for a browser demo.

## License

Each license covers one SDK edition, one operating system and one machine. Start a demo to see the
**Machine ID**, or run `bin/alpr_demo --machine-id`.

- **Free 30-day trial:** visit [lic.qazsmartvision.com](https://lic.qazsmartvision.com/), select
  **ALPR SDK** and **Linux**, paste the Machine ID and download the license file.
- **Perpetual license (paid):** email [info@qazsmartvision.com](mailto:info@qazsmartvision.com) with
  your company name, operating system, GPU edition and Machine ID.

The demos look for a license in the `ALPR_LICENSE_FILE` environment variable, then at the path saved in
`~/.config/QazSmartVision/AlprSDK/LinuxCPU/license-path.txt`.

## Command line

```bash
LD_LIBRARY_PATH=lib bin/alpr_demo /path/license.txt /path/car.jpg
```

## Integration

The C API (`include/qsv_alprsdk.h`, `lib/libqsv_alprsdk.so`), the Python wrapper
(`demo/python/qsv_alprsdk.py`), the REST API (`POST /recognize`) and the results are the same as in the
CPU edition. Run `bash install_runtime.sh` first, which puts the libraries the SDK needs into `lib/`. Keep the files of
`lib/` together, and add that folder to `LD_LIBRARY_PATH` for your
own programs:

```bash
g++ -std=c++17 app.cpp -Iinclude -Llib -lqsv_alprsdk -o app
LD_LIBRARY_PATH=lib ./app
```

The SDK uses the first NVIDIA GPU; set `CUDA_VISIBLE_DEVICES` to choose another one.

Plates recognized as from China are not reported.

## Performance

Measured on an NVIDIA GeForce RTX 3070 with an AMD Ryzen 7 5800X running Ubuntu 24.04
and ONNX Runtime 1.20.1.
The benchmark called `qsv_recognize` through the Python wrapper with images already decoded in memory.
Each average covers 180 calls (9 sample images × 20 runs each), excluding warm-up, file loading and decoding.
FPS is 1,000 divided by the average time in milliseconds.

| Recognition mode | Average time per image | FPS |
|---|---:|---:|
| Full recognition | 36.74 ms | 27.22 |
| Without optional attributes | 19.46 ms | 51.40 |

Both modes detect vehicles and license plates and read plate text (OCR). Full recognition also
identifies vehicle color, make, model and body style, plus the plate's country or region.

SDK initialization took 5,151 ms in one separate measurement. After the first recognition call,
the benchmark process used 960 MiB of GPU memory.

### Full recognition by sample image

Each time is the average of 20 full recognition calls for that image. Vehicle and plate counts
are the detections returned by the SDK.

| Sample | Vehicles | Plates | Average time |
|---|---:|---:|---:|
| `armenia.jpg` | 5 | 4 | 31.31 ms |
| `australia.jpg` | 14 | 9 | 61.63 ms |
| `france.jpg` | 4 | 2 | 30.44 ms |
| `indonesia.jpg` | 3 | 3 | 29.87 ms |
| `norway.jpg` | 2 | 2 | 28.25 ms |
| `portugal.jpg` | 7 | 2 | 32.83 ms |
| `spain.jpg` | 1 | 1 | 27.23 ms |
| `turkey.jpg` | 14 | 6 | 61.03 ms |
| `usa_texas.jpg` | 2 | 1 | 28.08 ms |
