# VeinMiner

连锁采集。挖掉一个方块，连在一起的同类方块一并挖掉，单次最多 64 块。

用 BFS 从被挖的方块向外扩，只走同一个方块 ID、且在已启用分类表里的方块；基岩、屏障、命令块、结构块、拼图块、传送门框直接跳过。分类在 `/vein gui` 里勾选（矿石 / 原木 / 石类 / 土类），触发方式三选一：潜行挖、一直连锁、用 `/vein toggle` 手动开关。

创造模式连锁只破坏方块不掉物品；生存模式补回经验掉落；耐久消耗按耐久附魔折算，不会成倍磨损工具。

## English

**VeinMiner — one block mined, the whole vein comes out, capped at 64 blocks.**

BFS walks only blocks of the same id inside the enabled categories, and skips bedrock, barriers, command blocks, structure blocks, jigsaw blocks and portal frames. Requires a matching tool, applies Unbreaking-aware durability, restores XP drops, and drops nothing in creative mode.

[![Release](https://img.shields.io/github/v/release/Caesar1486/VeinMiner)](https://github.com/Caesar1486/VeinMiner/releases)
![Nukkit-MOT](https://img.shields.io/badge/Nukkit--MOT-2026--12--25%20snapshot-blue)
![Java](https://img.shields.io/badge/Java-17%2B-orange)

## 安装

1. 把 `VeinMiner-1.0.2.jar` 放进服务端 `plugins/`
2. 重启服务端，日志出现 `Enabling VeinMiner v1.0.2`
3. 按需改 `plugins/VeinMiner/config.yml`，改完重启

Linux 服务端一条命令：

```bash
cd /path/to/server && curl -fL -o /tmp/VeinMiner.zip https://github.com/Caesar1486/VeinMiner/releases/latest/download/VeinMiner-1.0.2.zip && unzip -o /tmp/VeinMiner.zip '*.jar' -d plugins/ && rm /tmp/VeinMiner.zip
```

## 环境要求

| 项 | 要求 |
| --- | --- |
| 服务端 | Nukkit-MOT（2026-12-25 快照实测，git 9f7f41f） |
| plugin api | 1.0.0 / 1.0.9 / 1.0.13 / 1.0.14 / 1.0.15 |
| Java | 17+ |
| 前置 | 无 |

## 命令

| 命令 | 说明 |
| --- | --- |
| `/vein gui` | 打开分类选择界面 |
| `/vein toggle` | 切换开关（`toggle` 模式用） |
| `/vein all` / `none` | 全部类别开启 / 关闭 |
| `/vein status` | 查看当前模式与上限 |

别名 `/veinminer`、`/chain`，权限 `veinminer.admin`（默认 OP）。

## 配置

文件在 `plugins/VeinMiner/config.yml`。

| 键 | 默认 | 说明 |
| --- | --- | --- |
| `mode` | `sneak` | `sneak` 潜行触发 / `always` 一直触发 / `toggle` 命令开关 |
| `max-blocks` | `64` | 单次连锁上限，超出部分不挖 |
| `require-tool` | `true` | 是否要求手持对应工具 |
| `damage-tool` | `true` | 连锁是否消耗工具耐久 |
| `categories` | 矿石 / 原木 / 石类 / 土类 | 每个分类有 `name`、`tool`（`pickaxe`/`axe`/`shovel`/`hoe`/`any`）、`blocks`（方块 ID 列表） |

## 更新记录

### 1.0.2
1. 适配 Nukkit-MOT 2026-12-25 快照（git 9f7f41f），重新编译并实测启动

### 1.0.1
1. BFS 硬上限从 4096 压到 64 块，避免一次连锁卡死主线程
2. 排除基岩、屏障、命令块、结构块、拼图块、传送门框
3. 创造模式连锁不再掉落物品
4. 连锁破坏补回经验掉落
5. 耐久消耗按耐久附魔计算

## 已知限制

- 没有接入 Land / LandUI 领地 API，不会判断他人领地，请配合领地插件限制
- 单次最多 64 块，超出部分不会继续

## 许可

闭源发布。下载的压缩包可自由用于自己的服务器，不要二次分发或转卖。