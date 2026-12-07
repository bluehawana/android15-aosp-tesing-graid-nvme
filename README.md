# Android 15 AOSP build performance: NVMe vs GRAID

Benchmarks and scripts from tuning on-premise build servers for Android 15 (AOSP) clean builds. The goal was to find the storage and filesystem setup that gives the fastest build, and to compare the result with a large Azure VM.

The best clean build measured was **7 minutes 47 seconds** on a Dell PowerEdge R7625 with a GRAID (GPU-accelerated RAID) array, down from about 28 minutes on a single NVMe drive with default settings.

## Results

### Clean build times (Android 15)

| Date | Storage | Filesystem | Build time | vs single-NVMe baseline |
|------|---------|------------|------------|-------------------------|
| Aug 27, 2025 | Samsung PM1733 NVMe (single drive) | Default | 27:52 | Baseline |
| Aug 27, 2025 | GRAID card 0 (3x Samsung PM1735a) | ext4 | 28:03 | ext4 was the bottleneck |
| Aug 29, 2025 | GRAID card 1 (8x PM1733, RAID 0) | XFS + noatime | 9:53 | 64.5% faster |
| Sep 2025 | GRAID card 1 (8x PM1733, RAID 0) | XFS + further tuning | **7:47** | 72% faster |

### Comparison with Azure

| Platform | Configuration | Build time |
|----------|---------------|------------|
| Dell PowerEdge R7625 + GRAID | Tuned bare metal | **7:47** |
| Azure VM | 128 vCores, 468 GB RAM | 20:11 |

The tuned on-premise server finished the same clean build in about 39% of the Azure VM's time (2.6x faster).

### fio results, GRAID card 1 (XFS + noatime)

| Sequential read | Sequential write | Random 4K read | Random 4K write |
|-----------------|------------------|----------------|-----------------|
| 3,858 MB/s | 2,402 MB/s | 107 MB/s | 1,829 MB/s |

fio results for the other devices were not recorded in this repository.

## Test hardware

**Dell PowerEdge R7625**

| Component | Specification | Quantity | Total |
|-----------|---------------|----------|-------|
| CPU | AMD EPYC 9534, 32 cores | 2 | 64 cores / 128 threads |
| RAM | DDR5 ECC | - | 768 GB |
| System SSD | 480 GB SATA SSD | 2 | 960 GB (RAID 1) |
| NVMe | Samsung PM1735a 3.2 TB, PCIe 4.0 | 3 | 9.6 TB |
| NVMe | Samsung PM1733 3.84 TB, PCIe 4.0 | 21 | 80.64 TB |
| GRAID card 0 | 3x PM1735a | 1 | 9.6 TB (converted from ext4 to XFS) |
| GRAID card 1 | 8x PM1733, RAID 0 | 1 | 30.72 TB (XFS) |

GRAID offloads RAID calculations to a GPU, so the array can serve the many small, parallel reads and writes of an AOSP build without taking CPU time away from compilation.

## What was tuned

- **Filesystem:** XFS instead of ext4 on the build arrays.
- **Mount options:** `noatime`, `nodiratime`, and `discard` (TRIM) on NVMe.
- **I/O scheduler:** `none` or `mq-deadline` for NVMe, queue depth and read-ahead adjustments.
- **Build layout:** source, output and ccache placed on different storage tiers (see `config/storage_config.template`).

## Repository structure

```
.
├── scripts/
│   ├── 01_setup_environment.sh   # install fio, sysstat etc., create mount points
│   ├── 02_baseline_fio_test.sh   # fio baseline on NVMe and both GRAID arrays
│   ├── 03_apply_noatime.sh       # remount with noatime (backs up /etc/fstab)
│   ├── 04_optimized_fio_test.sh  # fio after tuning
│   ├── run_all_tests.sh          # runs the full suite with logging
│   └── setup_monitoring.sh       # Prometheus node exporter + Grafana
├── config/storage_config.template # devices, mount points and AOSP paths
├── build_aosp15.sh               # timed AOSP build with lunch target prompt
├── monitor_build.sh              # CPU, memory and disk I/O logging to CSV during a build
├── setup_aosp15_azure.sh         # Azure VM setup: NVMe RAID 0 + AOSP dependencies
├── track_azure_build.sh          # timed build on the Azure VM
├── challenge_build.sh            # full repo init/sync/build with timing
├── CHALLENGE.md                  # exact commands and rules for reproducing the build
├── manual/                       # manual commands and troubleshooting
└── aosptesting/                  # AOSP build configuration notes
```

## Running the tests

Requirements: Linux (Ubuntu 20.04 or later, or a yum-based distro), root access for mount operations, and an AOSP build environment.

```bash
git clone https://github.com/bluehawana/android15-aosp-tesing-graid-nvme.git
cd android15-aosp-tesing-graid-nvme
chmod +x scripts/*.sh

sudo ./scripts/01_setup_environment.sh
sudo ./scripts/run_all_tests.sh

# or step by step
./scripts/02_baseline_fio_test.sh
sudo ./scripts/03_apply_noatime.sh
./scripts/04_optimized_fio_test.sh
```

Edit the device names and mount points in `config/storage_config.template` to match your hardware first. Results are written to `results/`.

To reproduce the build timing, see [CHALLENGE.md](CHALLENGE.md). The reference build is `aosp_x86_64-eng` from `android-15.0.0_r1`, a clean build without ccache, timed from `m` to `build completed successfully`.

### fio method

- 1 GB test files, 60-second runs, 8 jobs
- Direct I/O to bypass the page cache
- 1M blocks for sequential, 4K blocks for random and mixed read/write tests
- Queue depth 32

## Monitoring

`scripts/setup_monitoring.sh` installs the Prometheus node exporter. Grafana dashboard **11173** shows per-device throughput, IOPS, queue depth and latency during a build, which makes it easy to see which device is the bottleneck and how ext4 and XFS differ.

## Notes

- Back up data before reformatting or remounting drives.
- Test changes on a non-production machine first.
- Monitor drive health with S.M.A.R.T. tools.

See also [manual/MANUAL_COMMANDS.md](manual/MANUAL_COMMANDS.md) and [manual/TROUBLESHOOTING.md](manual/TROUBLESHOOTING.md).

## References

- [AOSP: Build Android](https://source.android.com/docs/setup/build)
- [fio documentation](https://fio.readthedocs.io/en/latest/)
- [GRAID Technology](https://graidtech.com/technology/)
- [Samsung PM1733/PM1735 data sheet](https://semiconductor.samsung.com/resources/data-sheet/Samsung_PM1733_1735_NVMe_SSD_Data_Sheet_Rev2.0.pdf)
- [AMD EPYC 9534](https://www.amd.com/en/products/cpu/amd-epyc-9534)
- [Linux block layer documentation](https://www.kernel.org/doc/html/latest/block/index.html)

## License

This project is licensed under the Apache License 2.0.
