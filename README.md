![Windows Timer Resolution Tool](assets/banner.png)

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
![Platform: Windows](https://img.shields.io/badge/Platform-Windows-blue)
![Language: C++](https://img.shields.io/badge/Language-C%2B%2B-blue)

**A Windows timer resolution utility for requesting higher clock interrupt frequencies and measuring the precision of `Sleep()` intervals.** Includes command-line tools for timer configuration, sleep measurement, and performance benchmarking.

## Installation

**Download the Windows application**

1. Open the repository's [Releases](../../releases) page.
2. Download the latest release archive **`Windows Timer Resolution Tool 4.0.4.zip`**.
3. Extract the archive into a folder of your choice.
4. Keep **`Windows Timer Resolution Tool 4.0.4.exe`** and `libvlc.dll` together in that folder.
5. Double-click **`Windows Timer Resolution Tool 4.0.4.exe`** to launch the application.


## Features

- **Timer resolution control:** Request a specific Windows timer resolution through the native `NtSetTimerResolution` API.
- **Sleep precision measurement:** Run repeated `Sleep(n)` measurements to examine actual sleep durations.
- **Statistical reporting:** Calculate average sleep deltas and standard deviation across a defined sample set.
- **Continuous measurement:** Keep measuring sleep intervals in a loop to observe timing behaviour over time.
- **Headless execution:** Run timer resolution requests without displaying a console window.
- **Startup automation:** Use Windows Task Scheduler to launch the utility automatically.
- **Benchmark support:** Use the included PowerShell script to compare timer precision at different resolution settings.

## Overview

![Features](assets/features.png)

The project contains two primary executables with different purposes:

| Executable | Purpose |
|---|---|
| `SetTimerResolution.exe` | Requests a specified Windows timer resolution. |
| `MeasureSleep.exe` | Measures the precision of Windows sleep intervals. |

The timer adjustment utility uses `NtSetTimerResolution` to submit a resolution request. The requested interval is expressed in 100-nanosecond units.

For example, a request of `5000` corresponds to 0.5 milliseconds.

A timer resolution request does not guarantee that every sleep operation will complete at the requested interval. Actual timing depends on Windows scheduling, system configuration, hardware, and other running processes.

## Usage

### Adjust Windows timer resolution

Run `SetTimerResolution.exe` from PowerShell or Command Prompt:

```powershell
.\SetTimerResolution.exe --resolution 5000
```

This requests a timer resolution of 0.5 ms.

### Measure Sleep precision

Run the measurement utility:

```powershell
.\MeasureSleep.exe
```

By default, the program continuously measures sleep intervals and reports their timing differences.

### Collect a fixed number of samples

Use `--samples` to collect a finite measurement set and calculate statistical results:

```powershell
.\MeasureSleep.exe --samples 1000
```

The output includes average and standard deviation metrics for the measured sleep deltas.

### Run without a console window

To launch the timer resolution utility without displaying a console:

```powershell
.\SetTimerResolution.exe --resolution 5000 --no-console
```

This mode is useful when configuring an automated Windows startup task.

### Automate execution

To request a timer resolution at Windows startup:

1. Place `SetTimerResolution.exe` in a stable directory.
2. Open Windows Task Scheduler.
3. Create a scheduled task with the required startup trigger.
4. Configure the executable as the program to run.
5. Add the desired command-line arguments, such as `--resolution 5000 --no-console`.

The task runs under the configured Windows account and permissions.

## Benchmarking

The included `micro-adjust-benchmark.ps1` script automates measurements across different timer resolution settings.

The script can be used to examine the relationship between requested resolution and measured sleep precision.

Benchmark results can be exported for visualization with Plotly Chart Studio.

Keep benchmark conditions consistent when comparing results. Background processes, CPU load, power settings, and Windows scheduling behaviour can affect measurements.

## Security

The application interacts with Windows timer facilities through the native system API. It does not need to upload measurement results to perform its core functions.

Only run executable files obtained from sources you trust. Timer resolution requests can affect system timing behaviour and power consumption, so use appropriate settings for your workload.

Report suspected bugs or unexpected behaviour through the GitHub issue tracker, including the Windows version, command-line arguments, and relevant measurement output.

## License

MIT License.