# GWR Requiem 完整简体中文汉化（GWR_Requiem_CN）

《The New OrdeR: Göring's Wild Ride · 戈林的狂野之旅》（GWR Requiem）的**完整简体中文覆盖式汉化模组**，适用于《钢铁雄心 IV》1.20.*。
以「后加载整文件替换」方式工作：**不改动源模组任何文件**，所有内容都在本模组目录内独立提供。

- 游戏版本：HOI4 1.20.*
- 对应源模组版本：GWR 1.1.1g / TNO Requiem 1.8.0d
- 模组类型：Translation（本地化覆盖）+ 可选玩法强化
- 汉化语言：简体中文（另附加强内容的英文文本，供英文界面显示）

> 本模组**默认就是纯汉化、原版数值**。附带的玩法强化完全可选——新开局有一次二选一事件，由你自己决定选「加强」还是「原版」；不选加强不会生效任何强化，想玩原版手感无需停用本模组。

---

## 一、必需依赖与加载顺序

本模组是覆盖层，必须放在依赖之后加载。`descriptor.mod` 已写好 `dependencies`，正常启用即可。

| 顺序 | 模组 | Steam 创意工坊 ID |
|---|---|---|
| 1 | TNO Requiem | 2980739000 |
| 2 | The New OrdeR: Göring's Wild Ride | 3540271527 |
| 3 | 新秩序：安魂曲 汉化版 TNO: Requiem CN.Ver | 2989705802 |
| 4 | **GWR Requiem 完整简体中文汉化（本模组）** | 3861701614 |

可选模组（不影响本汉化）：

| 模组 | 说明 |
|---|---|
| Radio Requiem（3535686157） | 电台音乐扩展，启用与否均可 |

**注意加载顺序**：HOI4 按 `mod\*.mod` 描述符文件名的 UTF-8 升序加载，后加载覆盖先加载。若手动放置本模组导致加载顺序被排到依赖之前，会出现汉化不生效或被原版英文盖回去的情况。建议通过启动器启用，或确保本模组排在最后。

---

## 二、安装

### 方式 A：Steam 创意工坊（推荐）

订阅本模组（创意工坊 ID `3861701614`），在启动器中按上表顺序启用即可。

### 方式 B：从 GitHub 手动安装

1. 把本仓库整个目录放到 `文档\Paradox Interactive\Hearts of Iron IV\mod\GWR_Requiem_CN\`；
2. 在 `mod\` 目录下新建 `GWR_Requiem_CN.mod`，内容可参考仓库内的 `descriptor.mod`（把 `path=` 改成本机实际路径，并把 `descriptor.mod` 里的 `remote_file_id` 去掉）；
3. 启动器里按「依赖 → 本模组」顺序启用。

---

## 三、汉化内容

全模组文本已全部中文化：事件、国策、决议、GUI、外交弹窗、游戏规则、结局、制作名单、经济与战争计划等。

- **100% 文本覆盖**：覆盖原版 32 个本地化文件、8434 个 key（其中 58 个为英文原文本身即为空的占位项）。
- **逐条精校**：8376 条译文逐条精校，统一文风，修正错译、漏译与语序问题。
- **术语统一**：党卫队、武装党卫队、战争海军、国防军、专员辖区、最高统帅部、自由国家组织、大德意志科学创新委员会、督战营等全部规范化。
- **深度校对**：修正机翻造成的否定颠倒、人物关系错乱、部队番号与国名机构名错误；战后内容（`GWR_post_GCW` 等）做过二次润色。
- **格式规范**：中文引号“”与‘’、颜色标签闭合、占位符与脚本表达式完整保留。
- 仓库内共 **37 份简体中文 localisation 文件**（覆盖 `common/decisions`、`common/national_focus`、`events`、GUI 等全部文本来源）与 **5 份英文 localisation 文件**（自建加强内容的英文文本）。

### 主要覆盖的文本文件

| 文件 | 内容 |
|---|---|
| `TNO_Germany_Base_l_simp_chinese.yml` | 德国本体、内战国策与事件 |
| `Z_Goering_l_simp_chinese.yml`、`GWR_post_GCW_l_simp_chinese.yml` | 戈林线、内战后国策与胜选后剧情 |
| `GWR_WP0 / WPA / WPB / WPC_l_simp_chinese.yml` | 战后「战争计划树」与相关文本 |
| `GWR_SAW_l_simp_chinese.yml`、`GWR_ARC_l_simp_chinese.yml`、`GWR_military_tree_l_simp_chinese.yml`、`GWR_science_tree_l_simp_chinese.yml`、`GWR_Goringnomics_l_simp_chinese.yml` | 南非战争、军事树、科研树、戈林经济学等子系统 |
| `GWR_Burgerkrieg_l_simp_chinese.yml` | 内战相关文本 |
| `TNO_Norway_l_simp_chinese.yml`、`TNO_FactionStatus_l_simp_chinese.yml` 等 | 挪威事件、阵营状态、外交弹窗等 |
| `GWR_CN_*_l_simp_chinese.yml` / `localisation\english\GWR_CN_*_l_english.yml` | 本模组自建内容（加强模式理念、国策、事件）的中英文文本 |

> 仓库根目录下的 5 个 `润色对照示例_*.html` 是汉化润色时的对照样例页，仅供浏览器查看，游戏不会读取。

---

## 四、可选玩法强化

本模组在完整汉化之外附带一组**可选**的玩法强化，全部挂在全局开关 `gwr_cn_proxy_buff` 之下。

### 开启方式

新开局（`on_startup` 第 1 天）会给德国弹一次二选一事件「特别授权：代理人战争加码方案」（`gwr_cn_proxy_buff.1`）：

- **特别授权：加强** → 设置 `gwr_cn_proxy_buff`，下方全部强化生效；
- **照旧：原版** → 不设任何 flag，所有数值与机制与原版逐项一致（纯汉化体验）。

AI 德国的权重恒选「原版」，所以你不选加强时世界局势与原版一致。强化需要新开局触发，旧存档不受影响。

### 1. 代理战争加强

| 模块 | 内容 |
|---|---|
| 南非战争（SAW）决议 | 政治点 / 指挥点花费减半，所需天数减半；战争参与度翻倍；赠送装备、人力与军官派遣翻倍；平民抗议清零；「为帝国而战」进攻加成 90 → 180 天 |
| 通用代理人战争机制 | 对代理人的反轰炸援助效果翻倍；德国派出的军事顾问、技术援助与破坏行动收益翻倍 |
| 普拉塔港（PPI）/ 牙买加决议 | 33 + 4 条：花费减半、天数减半、宣传/破坏/暗杀/贿赂等效果翻倍、技术援助与情报共享时长翻倍、送出装备与扣减敌军装备翻倍 |
| 其余海外决议组 | 刚果内战、伊比利亚战争、突厥斯坦、马达加斯加、非洲卡巴尔、哥伦比亚、法国光复、冰岛、巴基斯坦行动、英吉利海峡危机、次大陆危机等 11 组 128 条：花费减半、收益上调、所需天数减半；法国光复 5 条决议在加强模式使用独立的 `_gwr_cn` 决议承接加强后的 `targeted_modifier`；未涉及的决议逐字未动 |
| 决议时长 | 18 个 `days_remove` 变量化，统一减半 |

### 2. 戈林线加强

| 模块 | 内容 |
|---|---|
| 德国内战开局 | 开战即获得理念「戈林的豪赌」（陆攻/陆防 +10%、org 恢复 +0.25、计划速度 +15%，胜选后移除），立即到账 2 个步兵师、2500 步兵装备、250 支援装备 |
| 原版内战国策 21 个 | 工期缩短一周，装备、人力、稳定等奖励上调，负面代价略减 |
| 加强模式专属内战国策 6 个 | 航空部的旧部 / 接管军械库 / 向全国广播 / 高射炮放平 / 瓦砾防线 / 寸草不留（顶替原版彩蛋国策「局势渐趋纷乱」，原版模式保留原国策），只在加强模式显示，奖励与理念全面强化 |
| 原版内战国策追加理念 17 个 | 军事线 11 个 + 军工线 6 个，加强模式下完成时各获得专属强化理念，内战结束自动移除；「装甲洪流」（原「拖拉机改坦克」）重做，多送 1050 辆现代主战坦克（与原版合计 1500） |
| 配套事件 | `gwr_cn_proxy_buff.2` 高射炮放平、`.3` 寸草不留（对应国策完成后 4 天触发）；「秋后算账」事件重写并改为活事件；「致命泄密」新增一周后续事件 |
| 内战后国策树 | 13 条分支、771 个国策全方位加强：奖励数值 +50%、负面代价 −25%，军事动态修正变量放大 50%、科研与经费补量 50%、经济与 GDP 系统同步上调；每完成一个国策额外 +5 政治点、+3 指挥点、+0.5% 稳定度与战争支持度 |
| 战后战争计划树 | WAR PLAN 0/A/B/C 共 144 个国策专项加强 |

### 3. 平衡原则

- 只加强戈林德国，不做「德国必胜」；
- 未选加强时（无 `gwr_cn_proxy_buff`）所有分支与源模组数值逐项等价；
- AI 恒选原版，不影响原版平衡与观感。

---

## 五、目录结构

```
GWR_Requiem_CN/
├─ descriptor.mod                         # 模组描述符（名称、依赖、版本）
├─ thumbnail.png                          # 创意工坊缩略图
├─ common/
│  ├─ decisions/
│  │  ├─ GWR_fopo_decisions.txt           # 南非战争决议（加强分支）
│  │  ├─ TNO_forpol_GER.txt               # 德国海外决议（加强分支）
│  ├─ ideas/
│  │  ├─ GWR_CN_goring_buff_ideas.txt     # 21 个加强模式专属理念
│  │  ├─ TNO_generic_proxy_war_ideas.txt  # 代理战争理念加强
│  ├─ national_focus/
│  │  ├─ GWR_goering_shared.txt           # 戈林线国策树
│  │  ├─ GWR_goering.txt
│  ├─ on_actions/
│  │  └─ GWR_CN_proxy_buff_on_actions.txt # 开局二选一事件调度
│  ├─ scripted_effects/
│  │  ├─ GWR_SAW_effects.txt
│  │  ├─ TNO_GER_Germany_GCW_scripted_effects.txt
│  │  ├─ TNO_proxy_war_effects.txt
│  ├─ game_rules/
│  │  └─ TNO_game_rules.txt
├─ events/
│  ├─ GWR_burgerkrieg.txt
│  ├─ GWR_CN_photographer_events.txt      # 致命泄密后续
│  ├─ GWR_CN_proxy_buff_events.txt        # 加强模式事件（.2 高射炮放平 / .3 寸草不留）
│  ├─ GWR_epilogue.txt
├─ localisation/
│  ├─ simp_chinese/replace/               # 37 份简体中文文本（含自建加强内容）
│  └─ english/                            # 5 份加强内容英文文本
└─ 润色对照示例_*.html                     # 汉化润色对照样例（游戏不读取）
```

（`localisation\simp_chinese\replace\` 下的 `.bak` 文件为本地备份，已通过 `.gitignore` 排除，不在仓库内。）

---

## 六、注意事项与已知问题

- **本模组只替换本地化文本并追加可选强化**，不修改源模组文件；因此必须放在所有依赖之后加载。
- 强化内容需要**新开局**才会弹出选择事件，旧存档不会补弹。
- 若源模组（TNO Requiem / GWR）更新导致 key 变动或新增文本，可能需要跟进适配，欢迎提 Issue 反馈。
- 如同时启用其他会覆盖同名 `localisation` 文件的模组，可能互相覆盖，请自行确认加载顺序。
- 建议游戏语言设为简体中文；英文界面下可选强化文本也提供了英文版本。

---

## 七、致谢

- 原模组 **GWR（The New OrdeR: Göring's Wild Ride）** 开发团队
- **TNO Requiem** 制作组
- **TNO Requiem 汉化版** 译者
- GWR 完整汉化的校译、润色与整合：**Rin**

---

## 八、版权与许可

本汉化为免费同人汉化作品，请勿用于商业用途；转载请注明 **Rin** 署名并保留出处。
原模组相关版权归各自作者所有。

---

## English Summary

**GWR_Requiem_CN** is a full Simplified Chinese localisation overlay for *The New OrdeR: Göring's Wild Ride* (GWR Requiem) for Hearts of Iron IV 1.20.*, built on TNO Requiem 1.8.0d / GWR 1.1.1g.

- **Dependencies (load order):** TNO Requiem (2980739000) → The New OrdeR: Göring's Wild Ride (3540271527) → 新秩序：安魂曲 汉化版 TNO: Requiem CN.Ver (2989705802) → this mod (3861701614).
- **Pure translation by default:** the mod is a complete Chinese localisation with vanilla numbers unless you opt in.
- **Optional gameplay buffs:** on a new game, a one-time event lets the player choose between the buffed mode and vanilla («原版»). Choosing vanilla makes every value equivalent to the source mods. AI always chooses vanilla. Buffs cover the proxy-war decisions (South Africa, PPI/Jamaica, 11 other overseas decision groups), Göring's civil-war start, 21 civil-war focuses, 6 buff-only GCW focuses, 17 hidden ideas for vanilla civil-war focuses, the «装甲洪流» focus rework, 2 story events, the post-GCW focus tree (13 branches, 771 focuses) and the post-war War Plan tree (144 focuses).
- **License:** free fan translation, non-commercial; please credit **Rin** and link back when reposting.