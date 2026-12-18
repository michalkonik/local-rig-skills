---
name: amd-gpu-diagnostics
description: Diagnose AMD Radeon (ROCm / Vulkan) multi-GPU LLM rigs on Linux — map HIP vs Vulkan vs PCIe bus indices (catching iGPU traps), detect silent amdgpu VRAM-to-GTT eviction, verify Large BAR and kernel flags (iommu=pt, pcie_aspm=off, amdgpu.runpm=0), and check OverDrive clocks/thermals. Use when an AMD GPU rig is slow, hanging, or misbehaving during local LLM inference.
---

# AMD GPU Diagnostics (ROCm / Vulkan)

Run this read-only diagnostic checklist before changing any model or engine flags on a Linux AMD GPU host.

## 1. Check Kernel & CPU Baseline

```bash
cat /proc/cmdline
powerprofilesctl get 2>/dev/null || cat /sys/devices/system/cpu/cpu0/cpufreq/scaling_governor
sysctl vm.swappiness
```

Look for:
- `iommu=pt` (removes IOMMU page-table overhead on multi-GPU DMA)
- `pcie_aspm=off` and `amdgpu.runpm=0` (prevents PCIe link wakeup latency and D3 sleep)
- `amdgpu.ppfeaturemask=0xfff7ffff` (unlocks OverDrive fan curves, MCLK, and undervolt)
- CPU governor/EPP set to `performance`

## 2. Build the HIP ↔ Vulkan ↔ PCIe Truth Table

HIP (`amd-smi`) and Vulkan (`vulkaninfo`) often enumerate multi-GPU AMD cards in **different orders**, and Ryzen iGPUs appear as an extra device. Never guess index numbers.

```bash
amd-smi list
vulkaninfo 2>/dev/null | grep -E 'GPU[0-9]+:|deviceName|pciBus'
```

Verify every `HIP_VISIBLE_DEVICES` and `GGML_VK_VISIBLE_DEVICES` value in your serving config matches the intended discrete PCIe bus IDs — **never include an integrated GPU**.

## 3. Check for Silent `amdgpu` VRAM → GTT Eviction

Unlike CUDA OOM errors, `amdgpu` silently spills excess allocations over PCIe into system RAM (GTT), collapsing decode speed 3×–5×.

```bash
amd-smi metric -m | grep -E 'GPU:|USED_VRAM|USED_GTT'
```

- **Healthy:** `USED_GTT < 100 MB` on every discrete GPU under load.
- **Evicting:** `USED_GTT > 500 MB`. Increase `--reserve-mib` (e.g. `640`–`1024`), switch KV cache to `q8`/`i8`, or reduce staging ring size.

## 4. Verify Power Profile, Clocks, and Large BAR

```bash
for d in /sys/class/drm/card[0-9]*/device; do
  [ "$(cat "$d/vendor" 2>/dev/null)" = "0x1002" ] || continue
  echo "=== $(basename "$(dirname "$d")") ==="
  grep '\*' "$d/pp_power_profile_mode" 2>/dev/null || true
  cat "$d/hwmon/"*/power1_cap "$d/hwmon/"*/power1_average 2>/dev/null || true
done
```

Confirm discrete GPUs use the `COMPUTE` DPM profile and are not thermal-throttling on hotspot temperature.
