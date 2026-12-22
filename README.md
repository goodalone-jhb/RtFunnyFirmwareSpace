# RtFunnyFirmwareSpace

固件项目空间：一个分支对应一个独立项目，切换到分支后文件即在仓库根目录，各分支历史互不干扰。

## 项目索引

| 分支 | 角色 | 项目简介 |
| --- | --- | --- |
| `Super_cap` | 稳定分支 | 超级电容充电控制固件（STM32G431CBT6，四开关 Buck-Boost，3S 锂电池输入，CAN 通信） |
| `Super_cap-dev` | 开发分支 | 同上，日常开发提交在此分支，测试成熟后合并到 `Super_cap` |

## 使用方式

```bash
git clone https://github.com/goodalone-jhb/RtFunnyFirmwareSpace.git
cd RtFunnyFirmwareSpace
git switch Super_cap-dev  # 日常开发；切到 Super_cap 为稳定版本，工程文件均在仓库根目录
```

项目说明、构建和烧录方法见各分支根目录的 `README.md`。
