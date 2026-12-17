# Xiaomi Civi 1S (zijin) (`zijin`)

| | |
| --- | --- |
| Device | Xiaomi Civi 1S (zijin), 2109119BC |
| SoC | Qualcomm Snapdragon 778G+ (SM7325-AE, "Yupik") — same SoC as POCO X5 Pro 5G (redwood) |
| GPU | Adreno 642L, same GPUCC/GMEM layout as redwood but fuse/zap values unconfirmed |
| RAM | 8/12 GB LPDDR5 |
| Display | 1080×2400 AMOLED, 120 Hz |
| Storage | UFS 2.2 |
| Status | 空板启动基线建立。`tools/boards.py check` 通过。无 feature 启用，不碰 GPU/触摸/音频等硬件驱动 |

`tools/boards.py status zijin` 列出了所有可启用的 feature 及其前置条件。

## 首启策略（安全空板）

手机不在手边，第一轮移植只做静态设备包，**不启用任何会写硬件的 feature**。首启只验证：

1. Loader 能否从 OpenCore/OpenDuet 进 HakiOS kernel
2. Kernel 能否读取 SoC 寄存器（IO 基址、GIC、CPU 拓扑）并停在 `/sbin/launchd` 前
3. UFS 只读路径能否工作（`ufs=2` 开只读，`ufs_native=1` 暂不开）

bootargs（保守版，空板启动）：

```
-v console_screen=1 console_scale=2 launchd_unsecure_cache=1 cpufreq=1 buttons=1 backlight=1 thermal=2 th_trip=800 th_clear=740 ufs=2 bootcpu=7 fb_scan=1
```

真机验证顺序（按 `Documentation/porting.md` step 5）：

1. **空板启动**（上面的 bootargs） → 确认 kernel 进 launchd
2. **GPU 安全尝试** → 验证 fuse/zap/频率表，开 `gpu=1 metal=1`
3. **显示扫描** → `fb_scan=1`（默认开）
4. **其他 feature** → 触摸、音频、摄像头、Wi-Fi、蓝牙，每次开一个

## 与 redwood 的差异（同 SoC，同 adreno 642L）

| 项 | redwood | zijin | 来源 |
| --- | --- | --- | --- |
| Panel | M20 AMOLED (120Hz, video mode, DCS 0x51) | **待确认**。DTBO 里有 19 种 panel node | `gm-stuffs/xiaomi_zijin_dump` 的 DTBO 覆盖里 `0x34` 项 |
| Brightness | DCS 命令 (`type="dcs"`) | **overlay 报 `type="soft"`** — 需真机确认 | boards.py compare vs zijin.dts |
| Touch | Goodix GT9916（SPI，中断 81） | 同样 Goodix，中断/复位 GPIO 相同 (81/105) | boards.py compare |
| PMIC | PMK8350（PON 0x13，RTC periph 0x061，torch flash 0x2ee） | 相同 | boards.py compare |
| GPU fuse/zap | 完整配置 | **未移植**。zijin GPU revision 未知，必须真机 `/sys/kernel/debug/kgsl/fuse` | 真机调试 |
| Loader fb-base | `0xe1000000` | **未填**。等 bench 首跑 | 真机调试 |

## SoC 寄存器来源

`soc.dtsi` 直接复用 redwood 的（同 SM7325），来源：Linux 内核 gcc-yupik.c / dispcc-yupik.c、yupik-idp.dtsi、qcom,kgsl-3d0 / qcom,gmu、yupik-camera.dtsi。

## 真机到手后的步骤

1. 解锁 bootloader，`fastboot boot boot.img` 测试 UEFI
2. 从 Android 里 `cat /proc/cmdline`、`/sys/firmware/fdt` 导出完整 device tree
3. `dtc -I dtb -O dts /sys/firmware/fdt > zijin-full.dts` → `tools/boards.py new zijin --soc sm7325 --dts zijin-full.dts --panel <panel-node>`
4. 开 GPU 前先 `cat /sys/kernel/debug/kgsl/fuse`、抓 kgsl logcat，对照 redwood board 里的 `gpu { }` 段改
5. 真机跑 `bench`，记录 loader fb-base、扫描面板参数
6. 补全 `loader { }` / `gpu { }` / `uefi { }` / `boot { }` / `panel { }` 段到 board.dts
7. 逐个启用 feature 验证
