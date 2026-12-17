# Xiaomi Civi 1S (zijin) — HakiOS 移植

**upstream/common 基线 · Darwin 27.2 (24B119) · 15-feature 完整设备包**

| | |
| --- | --- |
| Device | Xiaomi Civi 1S (zijin), 2109119BC |
| SoC | Qualcomm Snapdragon 778G+ (SM7325-AE, "Yupik") — 同 redwood (POCO X5 Pro 5G) |
| GPU | Adreno 642L, 同 redwood 的 chip-id/gmu/gpucc/GMEM 布局, **fuse/zap 需真机校准** |
| RAM | 8 / 12 GB LPDDR5X |
| Display | 1080×2400 AMOLED, 120 Hz; DTBO 列出 **19 种 panel**,真机 bootargs `msm_drm.dsi_display0=` 锁定 |
| Storage | UFS 2.2 |
| Boot | BootImg header v3（Civi 1S 有独立 vendor_boot, redwood 是 v1） |
| **HakiOS 基线** | **upstream/common 2026-12-14 (e0a081ab)** |
| **Darwin** | **27.2 (24B119)** — Apple 2026-10-13 iOS 27 beta 4 内核 |
| GPU 引擎 | 内核侧 **Arcturus Engine** + userland **HakiosMetalCA** 插件,两条可同开 |

## 本分支做了什么

参考 redwood（同 SM7325, 已能 home screen + GPU partial + modem-sm7325 驱动结构）把 **15 个 feature 段** 完整移植为 zijin 版本:

`cpufreq-epss / ddr-rpmh / battery-uefi / buttons-pmic / adsp / touch-goodix (GPIO 81/105 DTBO 已验证) / speaker-aw88261 / haptic-aw86927 / torch-pm8350c / wifi-wcn6750 / mic-wcd938x / modem-sm7325 / bluetooth-wcn6750 / gpu-a660 (完整结构, fuse/zap redwood 占位) / display-scan`

`tools/boards.py check: 4 boards, 3 SoCs: ok`

## 真机前能做到什么程度

**结构上完整移植**（同 redwood 抄, 不依赖真机读数）: 上面全部 15 个 feature, 其中 adsp/touch/PMIC/torch/wifi/modem/gpu 驱动代码 upstream/common 里都已写好, board.dts 里只是填寄存器值。

**真机前必须校准**（结构留占位, 开机后从 /proc /sys 拿实际值）:

| 项 | 在哪里找 |
| --- | --- |
| GPU fuses (chip-id/speed-fuse/gaming-fuse/highest-bank-bit/speeds-khz — 12 字段) | `/sys/kernel/debug/kgsl/fuse` |
| Panel 型号 | `/proc/cmdline` grep `msm_drm.dsi_display0=` |
| Storage GPT (type-guid/unique-guid/first-lba/last-lba) | `parted /dev/block/sda unit b print` |
| Loader fb-base | `bench` 首跑 "display W x H at 0x..." |
| Camera sensors | 真机 Android DT → `dtc -I dtb -O dts /sys/firmware/fdt` |

**保守 bootargs（真机首启, GPU 校准后再加 gpu=1）**:

```
bootcpu=7 cpufreq=1 ddr=2 touchscreen=1 buttons=1 battery=1 backlight=2
wifi=0 adsp=1 sensors=1 bt=2 ufs_native=1 speaker_probe=0 sound=0 cam=0
cam_stream_test=0 launchd_unsecure_cache=1 loader_return_after=0 arcturus=1
```

GPU 校准后追加:

```
gpu=1 metal=1 metal_procs=iconservicesagent,SpringBoard,backboardd
```

## Lunch target / 构建

```bash
git fetch upstream common
source ./envsetup.sh
lunch hakios_zijin-userdebug
mka bootimage
```

## 关于新闻站 / B 站视频里说的 K90 / Lahaina

- Lahaina / SM8550 设备仓库 upstream 不存在（搜索 `hakios lahaina` 0 结果）
- 新闻站 2026-11 说 K90 "Wi-Fi/相机能用, cellular 还没通", 不是 upstream 当前状态
- B 站声称 "K90 + iOS26.6 + 电话短信上网" — 极可能是本地 hack, 不是主线
- **先把 SM7325 (zijin) 这条完整跑通**: redwood 已验证 modem-sm7325 驱动, zijin 同 SoC 直接复用

## 换电脑后续接

```bash
git clone https://github.com/lynnhou/hakios-xnu-kernel.git
cd hakios-xnu-kernel
git fetch upstream common
git checkout port/zijin-upstream
git rebase upstream/common     # 把文件内容对齐到 upstream/common 完整上下文
log --oneline -5                # 应看到 e0a081ab
source ./envsetup.sh && lunch hakios_zijin-userdebug
```

## 真机到手后清单

1. 解锁 bootloader
2. `adb shell su -c 'cat /sys/kernel/debug/kgsl/fuse'` — 对照 redwood 的 12 字段校准 gpu { }
3. `adb shell cat /proc/cmdline` — 锁定 panel, 改 backlight { }
4. 首启保守 bootargs 进 launchd → home screen
5. 逐项 feature 开: 按 Documentation/porting.md step 5, 先 gpu=1 再 touch/speaker/wifi/bt
6. Storage LBA: `adb shell su -c 'parted /dev/block/sda unit b print'`
7. Camera: phone.dts 里搜 cam-sensor 节点
8. GPU hang 抓 log: 关 gpu=1 先, 加 `kgsl_pwrctrl=1` 等调试 bootargs

## 参考资料

- upstream/common: https://github.com/oosexgang/hakios-xnu-kernel/tree/common
- redwood 设备包: https://github.com/oosexgang/hakios-sm7325
- Darwin 启动: Documentation/darwin26-boot.md
- 驱动综述: Documentation/drivers.md
- GPU/Metal: Documentation/metal-plugin.md
- zijin 官方内核: MiCode/Xiaomi_Kernel_OpenSource zijin-s-oss 分支
- zijin 固件 dump: gm-stuffs/xiaomi_zijin_dump (DTBO 确认 panel)
