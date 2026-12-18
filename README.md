# Ninebot 025C 仪表 V18

> [!CAUTION]
> 目前已知部分界面有少量bug，暂不影响正常骑行，预计2日内修复部分已知问题（包括但不限于音乐无法切歌等）

## 文件

`Ninebot_025C_V18_Dashboard_QEMU_ONLY.bin`

SHA-256

`4F74AB790A8FA8EE6B1D60A1400F87C1FC64B69E4ACF1F33135BEB269993F661`

## 更新内容

- 视频主题移除 NOS 字样，保留对应数值和百分比。
- 缩小左侧选择栏，增大电池右侧预计续航字体并调整间距。
- 视频主题顶部复用原厂状态栏，故障提示出现时停止更新顶部缓存，减少原厂提示与自绘提示叠加的情况。
- 导航视频状态激活时优先交由原厂渲染路径处理，真实视频流尚未验证。
- 自定义主题切换时重新显示对应启动展示。此过程不重启硬件，原厂主题的真实开机动画尚未验证。
- 保留视频、米系风格、原厂和 EVA 风格四个已有选项。米系与 EVA 在 025C 上为适配实现，尚未完整复现 MiOS 原版。

## 验证范围

QEMU 中检查了驻车、解锁、行驶、功率特效、回收及 C4005 故障提示。此前候选版本也测试了现有四套主题的页面切换。实车刷写、实际导航视频流、全部故障及性能尚未验证。急加速特效仍依据功率估算。

KTM 赛道动态主题尚未加入。其 NTM1 程序依赖 MiOS 引擎，当前 025C 版本没有该运行环境，现有 XIP 分区余量也不足以直接放入整个包。

## 模拟器截图

以下为 V18 QEMU 测试截图，使用模拟输入。

### 驻车
![驻车](screenshots/park.png)

### 行驶
![行驶](screenshots/moving.png)

### 高功率
![高功率](screenshots/boost.png)

### 回收
![回收](screenshots/regen.png)

### 故障提示
![故障提示](screenshots/fault.png)

## 参考与致谢

界面设计参考 [MiOS 米系固件仓库](https://github.com/ampm801031-ux/ninebot-tft-miui-firmware)，仓库作者为 ampm801031-ux。EVA 与 KTM 的设计参考来自该仓库。NTM 工具链由 [shaun071212-cell](https://github.com/shaun071212-cell/MiOS-NTM-Theme-Design) 开源。

本项目的 025C 适配独立开发，未获得原作者对本测试包的验证或背书。
