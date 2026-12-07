# TH155-MOD

东方凭依华（Antinomy of Common Flowers / th155，1.21b）的**回滚联机 + 平衡改造版**。

只需要**两个文件**，不需要 `Netcode.dll`、`th155r.exe`、`netcode.ini`，也不需要任何插件脚本。

| 文件 | 大小 | 作用 |
|---|---|---|
| **`th155h.exe`** | 2.9 MB | 启动器：**回滚联机**、训练帧数条、录像回退与接管、跳过胜利演出 |
| **`th155b.pak`** | 91.8 MB | 平衡包：伤害 / 投技 / LW / 12 名角色的数值与判定 |

全部改动见 **[CHANGES.md](CHANGES.md)**。

## 下载

| 文件 | 首选（OSS 直链） | 备用 |
|---|---|---|
| `th155h.exe` | [下载](https://kkhhtahk.oss-cn-hongkong.aliyuncs.com/th155h.exe) | [Releases](https://github.com/KKHTAKOISHI/TH155-MOD/releases/tag/pak-files) |
| `th155b.pak` | [下载](https://kkhhtahk.oss-cn-hongkong.aliyuncs.com/th155b.pak) | [Releases](https://github.com/KKHTAKOISHI/TH155-MOD/releases/tag/pak-files) |

网页版说明：<https://kkhta.space/>

`th155.pak`（约 1 GB）**保持原版不动**。

## 安装

1. 进游戏目录，把原有的 `th155b.pak` 改名备份（例如 `th155b.pak.bak`）。
2. 把 `th155h.exe` 和 `th155b.pak` 放进游戏目录，与 `th155.exe`、`th155.pak` 同级。
3. 双击 **`th155h.exe`** 启动。不要用 `th155.exe` 启动——那样只有数值改动，没有联机与练习工具。

> 首次启动会在游戏目录下生成 `.th155h\` 缓存目录，那是启动器自己解出来的，不要手动修改。
> 换版本时先删掉整个 `.th155h\` 再放新的 exe，避免沿用上一版的解包结果。

## 校验

| 文件 | 大小（B） | SHA256 |
|---|---|---|
| `th155h.exe` | 3004928 | `83678b635a70b17f2cdebc762a929d508718a64d77293f30a1be32f260c1e832` |
| `th155b.pak` | 96291705 | `cacc5ddc68385621c51a73a7956f1b82d86541c45c208a11a2e9b002f3755c4a` |

Windows 下核对：

```
certutil -hashfile th155h.exe SHA256
certutil -hashfile th155b.pak SHA256
```

## 联机

从标题菜单进入 **NETWORK**，开房或加入，选主从角色与符卡、选场地即可开打。

- **双方必须使用完全一致的 `th155h.exe` 与 `th155b.pak`**（大小相同不代表一致，比 SHA256）
- 战斗会预测远端输入，收到不同输入时恢复快照重算；带自适应输入缓冲与缺帧补发
- 回滚后按顺序重放起手、命中、扣血与特效，避免画面跳变

## 按键

### 训练（PRACTICE）

进入练习模式自动显示 **P1 / P2 双轨帧数条**，无需额外设置。

| 颜色 | 含义 |
|---|---|
| 黄 | 发生 |
| 红 | 攻击判定 |
| 粉 | 收招 / 命中 / 打防硬直 |
| 灰 | 命中停顿（双方冻结，不计入招式帧数） |

条上同时显示 **发生 / 全体 / 硬直差**。

### 录像（Replay）

| 按键 | 功能 |
|---|---|
| `←` / `→` | 快退 / 快进 5 秒 |
| `F2` | 暂停 / 继续 |
| `F1` / `F3` | 后退 / 前进一帧（暂停时） |
| `F5` / `F6` | 接管 P1 / P2 |
| `F7` | 从接管点重试 |
| `F8` | 回到原录像 |

快进是瞬时的；**快退要从第 0 帧重新模拟**，越靠录像后段越慢，补算期间保留当前画面、不会中途闪黑。
接管与逐帧适用于本地双人对战录像；缺少 CPU 输入的旧录像无法忠实接管。

### 本地对战

胜利动作开始后按 `Esc`：画面淡黑，直接切到下一回合或结算，再淡回来。

## 还原

- `th155b.pak` 的改动都是 **pak 内等长原地替换**：不重打包、不改 exe，用备份覆盖回去即可完全还原。
- `th155h.exe` 是**独立启动器**，不修改 `th155.exe`。删掉它和 `.th155h\` 目录即回到原版。
- 不想用平衡改动时，只保留 `th155h.exe`、把 `th155b.pak.bak` 还原回去也可以——联机与练习工具仍然可用。

## 说明

- 本仓库只提供修改后的启动器与归档文件，**不提供游戏本体**。
- 游戏本体资源版权归 Twilight Frontier 所有，请自行持有正版游戏。
- 早期版本的 `Netcode.dll` / `th155r.exe` / `netcode.ini` 已不再需要，相关说明见 [CHANGES.md](CHANGES.md) 末尾的迁移说明。
