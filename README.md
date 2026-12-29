<div align="center">

<img src="https://github.com/user-attachments/assets/68c41b0f-2298-420b-b847-31165faaa502" alt="QazSmartVision.ai" width="480">

# Vehicle Recognition SDK — Windows & Linux

**License plate and vehicle recognition for Windows and Linux.**<br>
Detect vehicles and plates, read plate text, and identify vehicle color, make, model and body style locally on a CPU or NVIDIA GPU.

![Windows x64](https://img.shields.io/badge/Windows-x64-0078D4)
![Linux x86-64](https://img.shields.io/badge/Linux-x86--64-24292F?logo=linux&logoColor=white)


[Downloads and guides](#downloads-and-guides) · [Getting started](#getting-started) · [Get a license](#get-a-license) · [Windows](#windows) · [Linux](#linux)

</div>

Each package includes a C API for C/C++, a Python wrapper, an HTTP service and browser demos. The SDK detects vehicles and license plates, reads the plate text, and reports vehicle color, make, model and body style, plus the plate's country or region.

## Demo

| Analyze Image |
|:---:|
| [![Demo screen showing detected vehicles and license plates, with plate text, detection and reading scores](assets/demo.png)](assets/demo.png) |
| Vehicle and plate detection, plate reading, vehicle color, make, model, body style and plate country |

The SDK runs on your own computer. The demos in the download packages process photos locally; no photo is sent anywhere.

## Downloads and guides

Choose **CPU** for inference without a dedicated GPU. Choose **GPU** for a supported NVIDIA GPU with a compatible driver. Check the platform guide for runtime requirements before downloading.

| Platform | Inference | Setup and API guide | Download |
|---|---|---|---|
| Windows | CPU | [Windows CPU guide](Windows%28CPU%29/README.md) | [ALPRSDK-Windows-CPU.zip](https://pub-ab4b5f79332547e19c6be94f8c3fc876.r2.dev/ALPRSDK-Windows-CPU.zip) |
| Windows | GPU | [Windows GPU guide](Windows%28GPU%29/README.md) | [ALPRSDK-Windows-GPU.zip](https://pub-ab4b5f79332547e19c6be94f8c3fc876.r2.dev/ALPRSDK-Windows-GPU.zip) |
| Linux | CPU | [Linux CPU guide](Linux%28CPU%29/README.md) | [ALPRSDK-Ubuntu-CPU.tar.xz](https://pub-ab4b5f79332547e19c6be94f8c3fc876.r2.dev/ALPRSDK-Ubuntu-CPU.tar.xz) |
| Linux | GPU | [Linux GPU guide](Linux%28GPU%29/README.md) | [ALPRSDK-Ubuntu-GPU.tar.xz](https://pub-ab4b5f79332547e19c6be94f8c3fc876.r2.dev/ALPRSDK-Ubuntu-GPU.tar.xz) |

## Getting started

1. Extract the complete package into a new folder. Keep the binaries, models and examples from the same release together.
2. Open a terminal in the extracted folder and run the runtime installer for your platform.
3. [Get a license](#get-a-license) and follow **License activation** in your platform guide. Then recognize a sample photo.

### Windows

Run in 64-bit PowerShell.

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\install_runtime.ps1
```

After activation, recognize a sample photo.

```powershell
.\bin\alpr_demo.exe license.txt demo\samples\spain.jpg
```

### Linux

```bash
bash install_runtime.sh
```

After activation, recognize a sample photo.

```bash
bin/alpr_demo license.txt demo/samples/spain.jpg
```

## Get a license

Each license covers one SDK edition, one operating system and one machine. Get the **Machine ID** on the computer where you plan to run the SDK.

1. Open a demo using the instructions in your [platform guide](#downloads-and-guides). If the demo cannot find a valid license, it opens the activation dialog.
2. Click **Copy** beside **Machine ID**. You can also run the `--machine-id` command under **License activation** in your platform guide.

**Free 30-day trial (self-service)**

1. Visit [lic.qazsmartvision.com](https://lic.qazsmartvision.com/). Register with your company name and work email, then sign in with the code sent to your inbox.
2. Under **SDK**, select **ALPR SDK**.
3. Under **Operating system**, select **Windows** or **Linux** to match your installation.
4. Paste the ID into **Machine ID**.
5. Click **Generate trial license** and download the `.txt` file. You can use it without renaming it.

**Perpetual license (paid)**

Email [info@qazsmartvision.com](mailto:info@qazsmartvision.com) with your company name, operating system, CPU or GPU edition and Machine ID. Specify that you need a perpetual license.
