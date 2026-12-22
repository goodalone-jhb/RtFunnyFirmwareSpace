# RtFunnyFirmwareSpace

固件项目空间：一个分支对应一个独立项目，项目内容放在与分支同名的子目录中，各分支历史互不干扰。

## 项目索引

| 分支 | 子目录 | 项目简介 |
| --- | --- | --- |
| `Super_cap` | `Super_cap/` | 超级电容充电控制固件（STM32G431CBT6，四开关 Buck-Boost，3S 锂电池输入，CAN 通信） |

## 使用方式

```bash
git clone https://github.com/goodalone-jhb/RtFunnyFirmwareSpace.git
cd RtFunnyFirmwareSpace
git switch Super_cap      # 切换到对应项目分支
```

项目说明、构建和烧录方法见各分支内项目的 `README.md`。
