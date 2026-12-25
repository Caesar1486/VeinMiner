# VeinMiner 1.0.2

下载：[VeinMiner-1.0.2.zip](https://github.com/Caesar1486/VeinMiner/releases/latest)

适用核心：Nukkit-MOT 2026-12-25 快照（api 1.0.0 / 1.0.9 / 1.0.23 / 1.0.24 / 1.0.25）

## 功能
- BFS 连锁挖掘，GUI 选择可连锁方块（矿石/原木/石类/土类）
- 潜行 / 常开 / 开关三种触发模式

## 命令
| 命令 | 说明 |
|---|---|
| `/vein gui` | 打开方块选择 GUI |
| `/vein toggle` | 切换开/关 |
| `/vein all` / `none` | 全选 / 全不选 |
| `/vein status` | 查看当前模式与上限 |

别名：`/veinminer`、`/chain`　权限：`veinminer.admin`（默认 OP）

## 配置
`mode`（sneak/always/toggle）、`max-blocks`（默认 64）、`require-tool`、`damage-tool`、`categories`

## 安装
1. 把 `VeinMiner-1.0.2.jar` 放进 `plugins/`
2. 重启，日志出现 `Enabling VeinMiner v1.0.2`
3. 改 `config.yml` 后重启生效

## 更新记录

### 1.0.2
1. 适配 Nukkit-MOT 2026-12-25 快照（git-9f7f41f），重新编译并通过服务端启动验证

### 1.0.1
1. BFS 硬上限从 4096 压到 64 块，避免一次连锁卡死主线程
2. 排除基岩、屏障、命令块、结构块、拼图块、传送门框
3. 创造模式连锁不再掉落物品（原先可刷物品）
4. 连锁破坏补回经验掉落，挖矿不再丢 XP
5. 耐久消耗按耐久附魔计算，工具不再成倍磨损

## 已知限制
- **未实现“他人领地”判断**：当前工程没有接入 Land/LandUI 领地 API，插件不会阻止在他人领地内连锁，请配合领地插件限制
- 单次最多 64 块，超出部分不会继续
