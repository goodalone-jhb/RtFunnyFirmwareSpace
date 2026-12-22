# RtFunnyFirmwareSpace

固件项目空间：一个分支对应一个项目的一套状态（稳定/开发），工程内容放在仓库根目录下与项目同名的子文件夹中，各分支历史互不干扰。

## 项目索引

| 分支 | 角色 | 目录 | 项目简介 |
| --- | --- | --- | --- |
| `Super_cap/stable` | 稳定分支 | `Super_cap/` | 超级电容充电控制固件（STM32G431CBT6，四开关 Buck-Boost，3S 锂电池输入，CAN 通信） |
| `Super_cap/dev` | 开发分支 | `Super_cap/` | 同上，日常开发提交在此分支，测试成熟后合并到 `Super_cap/stable` |

## 使用方式

```bash
git clone https://github.com/goodalone-jhb/RtFunnyFirmwareSpace.git
cd RtFunnyFirmwareSpace
git switch Super_cap/dev       # 日常开发
# git switch Super_cap/stable  # 稳定版本
cd Super_cap                   # 工程内容都在 Super_cap/ 子文件夹
```

项目说明、构建和烧录方法见 `Super_cap/README.md`。
