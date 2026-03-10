# Table of Contents
1. [Vendor CPU Support](#vendor-cpu-support)
2. [Vendor GPU Support](#vendor-gpu-support)
    -  [AMD - APUs/GPUs Support](#amd---apusgpus-support)
    -  [NVIDIA - GPUs Support](#nvidia---gpus-support)

# Vendor CPU Support
|             | `perf_event` | `perf_event_uncore` |
|-------------|:-------------:|:-------------:|
| AMD Architectures | Zen 5 | Zen 5 |
| Intel Architectures | IceLake, SkyLake | IceLake, SkyLake  |

# Vendor GPU Support
## AMD - APUs/GPUs Support
|             | `amd_smi` | `rocp_sdk` |
|-------------|-------------|-------------|
| Supported Architectures | CDNA2, CDNA3 | CDNA3  |
| Notable Devices | MI210, MI250X, MI300A | MI210, MI250X, MI300A |


## NVIDIA - GPUs Support

|             | `cuda` |
|-------------|-------------|
| Supported Architectures | Kepler, Maxwell, Pascal, Volta, Ampere, Hopper, Blackwell |
| Notable Devices | K80, M40, P100, V100, A100, H100, RTX 5080 |

### Relavant Info
 - An important note to consider is that depending on your compute capability (cc) you will have an earliest Cuda Toolkit version that will be supported. Therefore, even though we have a lower bound of 11.4 that does not mean the architecture you are running on will successfully work with it. For example, for a cc of 9.0 the earliest Cuda Toolkit version that is supported is 11.8. For more on this topic, see the following post on the [NVIDIA Developers Forum](https://forums.developer.nvidia.com/t/minimum-required-cuda-version-by-gpu/276955).
