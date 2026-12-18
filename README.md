# 九号TFT仪表025c系列测试固件

当前版本：V22

> [!CAUTION]
> **未经实车测试。仅完成部分 QEMU 模拟验证，请勿将本测试包视为可安全刷入的正式固件。**
> 画面来自 QEMU 模拟器，车速、功率和故障使用模拟输入。开关演示版不会控制车辆 ABS、TCS 或陡坡缓降。刷写失败可能导致仪表无法启动。行驶中不要操作刷写或主题设置。

## 下载

- `Ninebot_025C_V22_40FPS_QEMU_ONLY.bin`：V22，当前版本。
- `Ninebot_025C_V21_Dashboard_QEMU_ONLY.bin`：V21 展示版。
- `Ninebot_025C_V21_DEMO_Dashboard_QEMU_ONLY.bin`：V21 独立开关演示版，仅用于模拟器；开关只改变本地显示，重启后重置，不控制车辆。

以上 BIN 均未经实车刷写验证，文件名中的 QEMU_ONLY 表示模拟器用途。SHA-256 见仓库根目录 `SHA256.txt`，也可以直接在 Releases 页面下载。

## V22 更新内容

- 在 V21 版本的基础上大幅增加刷新率。

## V21 更新内容

- 挡位切换时，旧字母虚化下滑，新字母从侧边进入。速度白条短暂跟随挡位颜色变化，修正 F 字号。
- 二级菜单增加展开与收起动画。歌词字号增大，音乐页左右操作用于切歌，音量调整提供界面反馈。
- 显示 R、H 挡及定速巡航提示，原先氮气百分比区域改为功率百分比。
- 视频版保留原厂顶栏显示路径，处理故障提示重复显示和导航投屏退出问题。
- 优化光轨和隧道绘制。此前离线 ARM 基准中，普通和高功率场景渲染耗时分别下降约 18% 和 13%。实车帧率尚未测量。
- V21 提供独立的开关界面演示版。对照 025C 和 MiOS 2.5.15，已找到 ABS、TCS、陡坡缓降状态读取引用；尚未确认车辆控制写入、限制条件和回读流程。MiOS NTM 手册说明主题可绘制设置页面，设置交互由宿主固件处理，不能据此认定 025C 已接入控制接口。
- 后期作者会尽可能尝试加入正确并且有效、经过实测的 ABS 等控制开关。

## 模拟器实录

**画面来自模拟器模拟，可能与实际有些不同，请以实际为准。**

GIF 从 V21 展示版模拟器帧缓冲连续采样，保留采样帧顺序和近似显示时长，未绘制补间帧。模拟器运行速度、采样频率和 GIF 调色会影响观看效果，不能据此推断实车帧率。

### 挡位切换
![挡位切换](demos/01-gear-shift.gif)

### 功率与光轨
![功率与光轨](demos/02-power-lighttrail.gif)

### 二级菜单展开
![二级菜单展开](demos/03-submenu.gif)

### 故障提示与详情
![故障提示与详情](demos/04-fault.gif)

### 主题切换
![主题切换](demos/05-theme-switch.gif)

## 验证范围

QEMU 中检查了挡位切换、功率与光轨、二级菜单、故障提示与详情、主题切换。实车刷写、实际导航视频流、全部故障、性能及车辆控制均未验证。

## 历史版本

### V21

- `Ninebot_025C_V21_Dashboard_QEMU_ONLY.bin`、`Ninebot_025C_V21_DEMO_Dashboard_QEMU_ONLY.bin`（仓库根目录及 [v21 Release](https://github.com/li15010509952-max/Ninebot-TFT-025C-Test-Firmware/releases/tag/v21) 均可下载）
- V21 的更新内容与模拟器实录见上方「V21 更新内容」和「模拟器实录」部分。

### V18

- `Ninebot_025C_V18_Dashboard_QEMU_ONLY.bin`（仓库根目录及 [v18 Release](https://github.com/li15010509952-max/Ninebot-TFT-025C-Test-Firmware/releases/tag/v18) 均可下载，SHA-256 `4F74AB790A8FA8EE6B1D60A1400F87C1FC64B69E4ACF1F33135BEB269993F661`）
- V18 的模拟器截图在 `screenshots/` 文件夹。
- V18 刷入 M395C MAX 上，系统正常开机，但有不少的 bug，建议您更新至最新版本。

## 参考与致谢

界面设计参考 [MiOS 米系固件仓库](https://github.com/ampm801031-ux/ninebot-tft-miui-firmware)，仓库作者为 ampm801031-ux。EVA 与 KTM 的设计参考来自该仓库。NTM 工具链由 [shaun071212-cell](https://github.com/shaun071212-cell/MiOS-NTM-Theme-Design) 开源。

本项目的 025C 适配独立开发，未获得原作者对本测试包的验证或背书。
