# Table of Contents
1. [Vendor CPU Support](#vendor-cpu-support)
2. [Vendor GPU Support](#vendor-gpu-support)
    - [AMD - APUs/GPU Support](#amd---apugpu-support)
    - [NVIDIA - GPU Support](#nvidia---gpu-support)
    - [Intel - GPU Support](#intel---gpu-support)

$`{{\color{Darkorange}{\large \textsf{Note 1: Supported architectures are alphabetically listed.}}}}`\$ <br>
$`{{\color{Darkorange}{\large \textsf{Note 2: Architectures listed have been tested or verified by the PAPI team.}}}}`\$

# Vendor CPU Support
|             | `perf_event`/`perf_event_uncore`| `topdown` |
|-------------|-------------| -------------|
| AMD Architectures | Athlon, Family 10h - Family 1Ah, Opteron | ❌ |
| ARM Architectures | ARM64, Cavium ThunderX, Cortex | ❌ |
| IBM Architectures | Blue Gene L, Blue Gene P, Blue Gene Q, Power 5 - 10 | ❌ |
| Intel Architectures | Broadwell (H/DE/EP), CascadeLake, Haswell (EP), IceLake, <br> Ivy Bridge (EP), Kabylake, Knights Corner, Knights Landing, <br> Knights Mill, Nehalem, Nehalem-EX, Sandy Bridge (EP), <br> SkyLake, Westmere, Westmere-EX| SapphireRapids  |

# Vendor GPU Support
## AMD - APU/GPU Support
|             | `amd_smi` | `rocp_sdk` | `rocm_smi` | `rocm` |
|-------------|-------------|-------------|-------------|-------------|
| Supported Architectures | CDNA2, CDNA3, GCN 5.1 | CDNA2, CDNA3, GCN 5.1  | CDNA, GCN 5.1 | CDNA, GCN 5.1 |
| Notable Devices | MI210, MI250X, MI300A, Vega 20 | MI210, MI250X, MI300A, Vega 20 | MI100, Vega 20 | MI100, Vega 20 |

For further information on the `amd_smi` and `rocp_sdk` components please visit the GitHub Wiki pages [Hardware and Software Support - AMD_SMI Component](https://github.com/icl-utk-edu/papi/wiki/Hardware-and-Software-Support-%E2%80%90-AMD_SMI-Component) and [Hardware and Software Support - ROCP_SDK Component](https://github.com/icl-utk-edu/papi/wiki/Hardware-and-Software-Support-%E2%80%90-ROCP_SDK-Component) respectively.

## NVIDIA - GPU Support

|             | `cuda` |
|-------------|-------------|
| Supported Architectures | Kepler, Maxwell, Pascal, Volta, Ampere, Hopper, Blackwell |
| Notable Devices | K80, M40, P100, V100, A100, H100, RTX 5080 |

For further information on the `cuda` component please visit the GitHub Wiki Page [Hardware and Software Support - Cuda Component](https://github.com/icl-utk-edu/papi/wiki/Hardware-and-Software-Support-%E2%80%90-Cuda-Component).

## Intel - GPU Support
|             | `intel_gpu` |
|-------------|-------------|
| Supported Architectures | Xe HPG, Xe2 |
| Notable Devices | A770, B580 |