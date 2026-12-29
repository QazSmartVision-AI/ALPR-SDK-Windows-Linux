# Vehicle Recognition SDK - Windows (GPU)

The SDK finds vehicles and license plates in a photo and reads the plate text. For each vehicle it can
also report color, make and model, and body style, and for each plate the country or region. It runs
on an NVIDIA GPU. No photo is sent anywhere.

The API documentation is in `docs/index.html`; it works offline.

## Requirements

- Windows 10 or 11, 64-bit.
- An NVIDIA GPU that supports CUDA 12, with a current NVIDIA driver.
- About 3 GB of free disk space and, on the first start, an internet connection.

## Quick start

Extract the complete package to a folder you can write to, then double-click a launcher. The first
start installs what is missing, including the GPU runtime (ONNX Runtime and CUDA, about 2 GB).

| Launcher | Opens |
| --- | --- |
| `Start_CPP_Demo.cmd` | C++ demo in your browser on port 8770 |
| `Start_CSharp_Demo.cmd` | C# desktop demo |
| `Start_Python_Demo.cmd` | Python demo in your browser on port 8771 |
| `Start_WebAPI_Demo.cmd` | Web API demo in your browser on port 8772 |

To install everything without starting a demo:

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\install_runtime.ps1
```

## License

Each license covers one SDK edition, one operating system and one machine. Start a demo: the
activation window shows the **Machine ID**. You can also run `.\bin\alpr_demo.exe --machine-id`.

- **Free 30-day trial:** visit [lic.qazsmartvision.com](https://lic.qazsmartvision.com/), select
  **ALPR SDK** and **Windows**, paste the Machine ID and download the license file.
- **Perpetual license (paid):** email [info@qazsmartvision.com](mailto:info@qazsmartvision.com) with
  your company name, operating system, GPU edition and Machine ID.

## Integration

The C API (`include/qsv_alprsdk.h`, `lib/qsv_alprsdk.lib`), the Python wrapper
(`demo/python/qsv_alprsdk.py`), the REST API (`POST /recognize`) and the results are the same as in the
CPU edition. Keep the files of `bin/` together. The SDK uses the first NVIDIA GPU; set
`CUDA_VISIBLE_DEVICES` to choose another one.

Plates recognized as from China are not reported.

## Performance

Measured on an NVIDIA GeForce RTX 3070 with an AMD Ryzen 7 5800X running Windows 11
and ONNX Runtime 1.20.1.
The benchmark called `qsv_recognize` through the Python wrapper with images already decoded in memory.
Each average covers 180 calls (9 sample images × 20 runs each), excluding warm-up, file loading and decoding.
FPS is 1,000 divided by the average time in milliseconds.

| Recognition mode | Average time per image | FPS |
|---|---:|---:|
| Full recognition | 57.34 ms | 17.44 |
| Without optional attributes | 33.46 ms | 29.89 |

Both modes detect vehicles and license plates and read plate text (OCR). Full recognition also
identifies vehicle color, make, model and body style, plus the plate's country or region.

SDK initialization took 26,294 ms in one separate measurement. After the first recognition call,
the benchmark process used 924 MiB of dedicated GPU memory.

### Full recognition by sample image

Each time is the average of 20 full recognition calls for that image. Vehicle and plate counts
are the detections returned by the SDK.

| Sample | Vehicles | Plates | Average time |
|---|---:|---:|---:|
| `armenia.jpg` | 5 | 4 | 48.52 ms |
| `australia.jpg` | 14 | 9 | 92.92 ms |
| `france.jpg` | 4 | 2 | 48.64 ms |
| `indonesia.jpg` | 3 | 3 | 47.84 ms |
| `norway.jpg` | 2 | 2 | 45.49 ms |
| `portugal.jpg` | 7 | 2 | 51.79 ms |
| `spain.jpg` | 1 | 1 | 44.50 ms |
| `turkey.jpg` | 14 | 6 | 91.98 ms |
| `usa_texas.jpg` | 2 | 1 | 44.39 ms |
