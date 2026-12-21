# XC2 NS2 3.0.1 Cheats (US/EU)

金手指（Atmosphère 格式）for **Xenoblade Chronicles 2: Nintendo Switch 2 Edition 3.0.1** — 美/欧版，用于 [weile10000/xc2-ns2-recomp](https://github.com/weile10000/xc2-ns2-recomp)（0.5.0+）的启动器 Mods 页。

| 项 | 值 |
|---|---|
| Title ID | `0100E95004038000` |
| main Build ID | `8BEF68ED1EEBC24B`（完整 `8BEF68ED1EEBC24BF7278040E63B83F6E417E2E2`） |
| 文件 | `XC2-NS2-Cheats/cheats/8BEF68ED1EEBC24B.txt` |
| 解析器 | `xc2-ns2-recomp` 安装内的 `app/tools/mods/exefs_patch.py`（已跑通 dry-run） |

> 公开渠道基本只有 NS1 的 2.x 金手指和 NS2 **日版** 3.0.1（`0100F3400332C000` / `FEEE7AFA8A1541BD`）。NS2 3.0.1 美/欧版 `main` 是独立编译，NS1 / 日版偏移都不能直接搬，本仓库是按函数重新定位的移植结果。

## 安装

1. 把 `XC2-NS2-Cheats` 整个文件夹复制到 `<游戏目录>\mods\`（如 `F:\newXC2\mods\XC2-NS2-Cheats\`）。
2. 启动器 → **Mods** 页 → Refresh → 勾选要用的条目 → **Save** → **Set up**（代码型补丁在这里编译进 `xc2_boot.exe`）→ **Play**。

注意：

- `04000000` 代码型条目的开关在 **Set up** 时生效，改完勾选必须重跑一次 Set up；内存型条目进游戏即生效。
- 同一组的多档条目只能选一个（得分 4/8/16 三选一；以太 4/8/16/64/128 五选一；移速 1.5/2.0 二选一）。
- `Restore 老虎机` 会把老虎机三个地址还原成原指令，不要和得分/以太/受击不掉宝箱同时勾。
- 启动器把多个改 `exefs/main` 的条目/Mod 报成「冲突」只是文件级提示，地址不重叠时会同时生效。
- **穿墙**是常开静态版（原版热键切换做不到）：全局关闭碰撞判定，过场/事件触发/掉出地图的风险自负，建议只在探索时临时勾选，需要过剧情、进战斗或存档前取消并重跑 Set up。
- 原版金手指里的**热键**（按住 `L+←`、`R+Y` 等）在 recomp 里做不到：recomp 的 `04` 码是 Set up 阶段写进已编译 exe 的静态补丁，运行时内存金手指改不了代码段。所以时间暂停、移速倍率做成了**常开静态版**，取消勾选 + Set up 即恢复。

## 条目列表

### 已由社区在同一 Build ID 上实机验证

| 条目 | 类型 | 说明 |
|---|---|---|
| 老虎机 得分 4 / 8 / 16倍 | 代码 `0x7471D0` | 16 倍为 1pat23 实机验证；4/8 倍为同址推导 |
| 老虎机 以太结晶 4 / 8 / 16 / 64 / 128倍 | 代码 `0x7460DC` | 128 倍为 1pat23 实机验证；其余同址推导 |
| 老虎机 无限空气 | 内存 | 指针 `0x11BF148` + `0x340C` 置 `0xFF` |
| 老虎机 受击不掉宝箱 | 代码 `0x747D7C` | `bl 0x746b00` → `mov x0, xzr`；与无限空气同开才是真无敌（单开无限空气不会坏结算宝箱） |
| 999,999,999 GP | 内存 | 指针 `0xF2D2C0` + `0x20`；读档进入游戏后再开 |

### 本次按函数移植（已编译通过，实机待验证）

| 条目 | 补丁地址 | 原指令 → 新指令 |
|---|---|---|
| 道具掉落率 100% | `0x35768` + 常量槽 `0x3538C` | `fmov s1,#1.0` → `ldr s1,[0x3538c]`（该槽原先为 `udf #0` 填充，写入 `100.0f`） |
| 调谐必出稀有异刃 | `0x2EFB50`、`0x2EFB6C` | 两条 `b.lt 0x2efa60` → `nop`（候选筛选恒加入） |
| 打捞简易化 | `0x433E38`、`0x433E98`、`0x433E9C`、`0x435454` | `b.ne` → `nop`；`mov w8,wzr` → `mov w8,#1`；`lsr w20,w9,#1` → `mov w20,wzr`；`fmov s1,#30.0` → `fmov s1,#16.0` |
| 直接显示队员喜好 | `0x52F684` | `mov w8,#1` → `mov w8,wzr` |
| 无视场景技能要求 | `0x33B94C` | `mov w0,w26` → `mov w0,#1`（检查函数 `0x33B6D0` 恒返回成功） |
| 收纳包道具时间无限 | `0x362AE4` | `fsub s0,s1,s0` → `fmov s0,s1`（剩余时间恒为总时长） |
| 佣兵团任务瞬间返回 | `0x2D5F44` | `orr w0,w9,w8` → `mov w0,wzr`（打包时间相减恒为 0） |
| 时间暂停（常开静态版） | `0x2D58A8`、`0x2D5A74` | `fadd s0,s0,s1` → `fmov s0,s1`（世界时钟两个累加器冻结） |
| 移速倍率 1.5倍 / 2.0倍（常开静态版，二选一） | `0x5D9C34`、`0x5D9C3C`、`0x5D9F44`、`0x5D9F4C` + 常量槽 `0x5B9EE8` | `fmov s1,#1.0` → `ldr s1,[槽]`；`fadd s0,s0,s1` → `fmadd s0,s0,s1,s1`；常量槽写 `1.5f` / `2.0f` |
| 佣兵团无视技能要求 | `0x3A69F4` | `b.ne 0x3a6a18` → `b.ne 0x3a6a4c`（条件类型非 #4 时走 `mov w0,#1` 的收尾，直接判通过） |
| 穿墙（常开静态版） | `0x8F6400`、`0x8F6404` | 碰撞检查函数入口 `pacibsp; stp x29,x30,[sp,#-0x60]!` → `mov w0,#1; ret` |
| 采集获得最大奖励 | `0x68D158`、`0x68D168`、`0x68D16C` | 跳过概率门 `b.mi` → `nop`；档位判定 `subs w8,w8,w22` → `ldrh w8,[sp,#0x40]`（恒取第 1 档 ColleTable）；`b.mi` → `b` 到公共写回 |
| 打捞/宝箱获得最大奖励 | `0x68D3F8`、`0x68D408`、`0x68D40C` | 同上，作用于 TresureTable 奖励块 |
| 普通异刃必出满配四星（部分移植：5/7 处） | `0x2F1DD8`、`0x2F23E0`、`0x2F3A08`、`0x2F3A0C`、`0x2F3BA0`、`0x2F3BA4` | 品质字段 `[x19+0xA54]` 由 1 改 0xF（`mov w8,#0xf`），并把跳回该赋值的 `b` 改到 `mov` 上；档位选择循环首 `mov w0,#0x64; bl rand` → `mov w8,#5; b 0x2f3ae0`，恒取最高档 5；第二技能段（`0x2F3B90` 起的随机 0~3 个技能计算）改成 `mov w25,#3; b 0x2f3bfc`，恒分配 3 个技能 |

逐条依据（上下文、原始字节、同构函数对照）见 [PORTING.md](PORTING.md)。

### 配套 Mod（不在本仓库内，来自社区）

- [lxb007981/xc2-recomp-mods](https://github.com/lxb007981/xc2-recomp-mods) 的 **AutoLoot**（自动拾取 1000 单位内的普通掉落）与 **CollectibleRadar**（地图标记未开宝箱/采集点/打捞点），同样是 3.0.1 美/欧版 `8BEF68ED1EEBC24B`，放进 `mods\` 即可。

### 尚未移植

需要更重逆向（缺少 NS1 同构参照或需代码洞）的条目：

- 跳过场景技能展示
- 自动完成已开放牵绊圆环节点
- 跳跃时按 ZL+B 增加高度

## 参考与致谢

- [weile10000/xc2-ns2-recomp](https://github.com/weile10000/xc2-ns2-recomp) — 运行时与 `docs/MODS.md`
- GitHub issue #75：1pat23（老虎机 3.0.1 地址）、squallwind（GP 指针）
- [lxb007981/xc2-recomp-mods](https://github.com/lxb007981/xc2-recomp-mods) — AutoLoot / CollectibleRadar
- GBAtemp *Xenoblade Chronicles 2 v2.1.0 cheats* 帖、[Switch-Cheats-DB](https://github.com/HamletDuFromage/switch-cheats-db) — NS1 2.x 原版金手指语义参照

## 免责声明

- 本仓库只包含文本补丁（金手指代码）与分析笔记，**不包含**任何游戏本体文件、密钥或存档。
- 仅供个人学习、研究与离线单机使用；请确保你拥有游戏正版。因使用补丁导致的存档损坏、崩溃或其他问题，作者不承担责任——启用前请自行备份 `save\`。

## License

MIT（见 [LICENSE](LICENSE)）。社区验证条目（老虎机/GP）归 1pat23、squallwind 等原作者；其余移植以 MIT 发布。
