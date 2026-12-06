# RX 6800 XT 爆音、鼠标卡顿与 101 ms 的显卡中断

2026 年 12 月 5 日发布，12 月 7 日补充复测 · Windows 11 26H2

我的电脑有时会突然爆一声，同时鼠标卡一下。视频快进或暂停是比较容易遇到的场景。我用 Windows Performance Recorder（WPR）抓到了几次故障，看到 AMD 驱动在提交 MPO 画面时有约 **101 ms 的 DPC 等待**，音频错误紧跟着出现。

**我这台在保持 PCIe 最大电源节省、关闭 MPO 并重启后，之前会爆音的场景里已经听不到爆音了。** 单独改 PCIe 省电时，爆音先明显减少。12 月 7 日复测确认，同样的场景现在偶尔还有轻微画面掉帧，声音能正常继续。全程保持 165 Hz。

## 测试环境

| 项目 | 配置 |
| --- | --- |
| 显卡 | AMD Radeon RX 6800 XT |
| 显卡驱动 | Adrenalin 26.11.2，Windows 驱动版本 `32.0.21045.29003` |
| 系统 | Windows 11 26H2（内部版本 `26300.9711`） |
| CPU | Intel Core i5-14600KF |
| 显示器连接 | DisplayPort，1920 × 1080，165 Hz |
| 接电电源计划 | Bitsum Highest Performance |

## 我是怎么定位的

一开始我用轻量脚本记录 CPU、DPC/ISR 和线程唤醒延迟，主要用它圈定事件时间。之后用 WPR 抓音频和系统事件，在出现爆音后保存记录。第一轮有三次音频故障紧跟在约 101 ms 的图形 DPC 后面。第二轮我加了 GPU 活动和 CPU 采样调用栈，用来确定时间花在了哪一步。

第二轮用 WPR 的 `Audio.light` 与 `GPU.light` 配置在内存中录制。跟踪覆盖约 8 分 27 秒，摘要显示丢失事件与缓冲区均为 0。四次长 DPC 都运行在逻辑 CPU 0 上，之后约 **1–2 ms** 内出现首条 Windows 音频故障事件。下面的时间来自同一份跟踪，采用 UTC+8。

| DPC 开始时间（12 月 4 日） | DPC 耗时 | DPC 结束至首条音频故障事件 |
| --- | ---: | ---: |
| 21:32:15.3988 | 101.2055 ms | 0.9812 ms |
| 21:32:15.8962 | 101.2475 ms | 1.6862 ms |
| 21:32:17.2656 | 101.2414 ms | 1.0148 ms |
| 21:32:19.8470 | 101.1945 ms | 1.7097 ms |

下面是其中一次调用栈，由外层到内层，省略了中间部分帧。

```text
dxgkrnl.sys!DpiFdoDpcForIsr
  → dxgmms2.sys!VidSchiSubmitIndependentFlip
  → dxgmms2.sys!VidSchiExecuteMmIoFlipMultiPlaneOverlayAtISR3
  → dxgkrnl.sys!ADAPTER_DISPLAY_DdiSetVidPnSourceAddressWithMultiPlaneOverlay3
  → amdkmdag.sys+0x312ead
  → ntoskrnl.exe!KeStallExecutionProcessor
```

对照这版 AMD 驱动的本机二进制，采样地址附近是一段反复尝试获取锁的循环。获取失败后每次等待 10 微秒，累计等待上限约 100 ms，与跟踪里的耗时接近。`0x312ead` 是此版驱动的模块偏移，报告问题时要和版本号一起看。

MPO 是 Windows 的多平面叠加功能，允许显卡的显示硬件在输出时把桌面、视频等图层合在一起。跟踪把卡点定位到了 **AMD 驱动的 MPO 提交路径**。至于当时是谁占着锁、哪一个应用提交的帧触发了等待，现有调用栈还无法确认。[微软的 MPO 文档](https://learn.microsoft.com/en-us/windows-hardware/drivers/display/multiplane-overlay-support)

## 改动与实际表现

| 阶段 | 接电时 PCIe ASPM | MPO | 观察到的现象 |
| --- | --- | --- | --- |
| WPR 抓到故障时 | 关闭（`0`） | 开启 | 爆音伴随鼠标卡顿，多次留下约 101 ms 的图形 DPC 和随后的音频故障 |
| 当场应用电源设置后 | 最大电源节省（`2`） | 开启 | 未重启，视频快进、暂停时的爆音明显减少 |
| 12 月 5 日 16:30 重启后 | 最大电源节省（`2`） | 关闭 | 当天日常使用中没有再听到爆音 |
| 12 月 7 日复测反馈 | 最大电源节省（`2`） | 关闭 | 以前会爆音的同类操作只出现轻微画面掉帧，没有听到爆音 |

我在两个故障跟踪里都查到了改动前的接电设置值，重启后也核对了活动电源计划和 `OverlayTestMode=5`。ASPM 单独改动有可观察到的改善。关闭 MPO 后的结果来自两项设置一起用，单独关 MPO 的效果没测过。

### 关闭 MPO 后的本地记录

轻量脚本从 12 月 5 日 **21:23:54** 记录到 12 月 6 日 **01:47:48**（UTC+8），覆盖约 **4 小时 24 分钟**，共写入 **63,130 条系统采样**。这段期间记录器线程最长一次唤醒延后为 **66.8 ms**，没有达到 100 ms 的记录。脚本按约 250 ms 采样性能计数器，线程唤醒延后是另一项调度指标。复测中「没有听到爆音」来自实际使用，尚无重启后的 WPR 音频事件或逐次 DPC 对照。

12 月 6 日重启后脚本没有自动启动，直到 12 月 7 日 **01:24:53** 才续录。期间的使用反馈和脚本采样覆盖范围分别以各自的时间为准。

ASPM 控制链路空闲时是否尝试进入低功耗状态。它可能改变了显卡操作的时序，让长等待更难触发。跟踪没有记录实际 PCIe 链路状态，因此目前只能把这当作假设。[微软的 PCIe 链接状态电源管理说明](https://learn.microsoft.com/en-us/windows-hardware/customize/power-settings/pci-express-settings-link-state-power-management)

## 遇到类似现象可以怎么查

1. 记下爆音和鼠标卡顿同时发生的时间。尽量找一个能重复观察的场景，例如同一个视频、同一种快进或暂停操作。能用 WPR 时，可以抓音频、GPU 活动和 CPU 调用栈，并在故障后尽快保存，便于在 Windows Performance Analyzer 中把音频故障跟 DPC 时段对齐。
2. 先查看当前电源计划和 PCIe 省电值。若接电设置是「关闭」，可以记下原值后，在「控制面板 → 电源选项 → 更改计划设置 → 更改高级电源设置 → PCI Express → 链接状态电源管理」里试「最大电源节省」。切换电源计划后记得重查，设置是按计划保存的。优先保持刷新率和其他配置一致，再试同一个场景。
3. 如果一样复发，而且跟踪也指向 MPO，可以再试关闭 MPO 并重启。记录下这一步改动，方便作对照；需要恢复时可用同页面提供的恢复文件并重启。[NVIDIA 提供的 MPO 对照与恢复方法](https://nvidia.custhelp.com/app/answers/detail/a_id/5157)

这两条 PowerShell 命令只读取电源计划和设置。台式机主要看输出里的「当前交流电源设置索引」。

```powershell
powercfg /getactivescheme
powercfg /query SCHEME_CURRENT SUB_PCIEXPRESS ASPM
```

若要提交驱动问题，建议带上显卡型号、驱动和 Windows 版本、触发动作、WPR 调用栈摘要，以及每次改设置后的表现。[AMD Bug Report Tool](https://www.amd.com/en/resources/support-articles/faqs/AMDBRT.html) · [Windows Performance Recorder 文档](https://learn.microsoft.com/en-us/windows-hardware/test/wpt/windows-performance-recorder)

社区里也有 RX 6650 XT 用户记录了浏览器内的爆音和鼠标卡顿。两个案例的症状相似，可以参考对方的复现场景和解决经过。[r/AMDHelp 的 RX 6000 系列讨论](https://www.reddit.com/r/AMDHelp/comments/1u2tfym/bug_rx_6000_series_mouse_cursor_stutters_and/)

## English summary

On an RX 6800 XT (Adrenalin 26.11.2, Windows 11 26H2, DisplayPort at 165 Hz), audio crackles sometimes coincided with a brief mouse freeze, with video seeks and pauses among the observed triggers. WPR captured four ~101 ms DPCs in the AMD driver's MPO flip path in the second trace, each followed by audio glitch events. Switching PCIe Link State Power Management from **Off** to **Maximum power savings** reduced the glitches before reboot. After rebooting with MPO disabled and that PCIe setting retained, I could repeat the previously problematic activity with only a slight video frame drop and **no audible crackle**, as of the December 7 follow-up. The display stayed at 165 Hz. The lightweight logger recorded about 4 hours 24 minutes after the change, with a maximum observed thread wake delay of 66.8 ms. It did not monitor audio. MPO disabled with ASPM off was not tested.
