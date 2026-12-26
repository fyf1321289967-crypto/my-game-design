---
{"dg-publish":true,"permalink":"/05-prompts/enemies-and-bosses/","title":"👑 提示词工坊 03 · 敌人族谱与 5 具名 Boss 3D 建模提示词","tags":["prompts","modeling","enemy","boss"],"dg-note-properties":{"tags":["prompts","modeling","enemy","boss"]}}
---

# 👑 提示词工坊 03 · 敌人族谱与 5 具名 Boss 3D 建模提示词

> 所有敌人与 Boss 模型均须保证：**① 纯黑剪影 1 秒可辨；② 明确预留发光头部/核心弱点（供 `EnemyHitboxZone3D` 做 `1.6×` 暴击）；③ 法线统一朝外以适配背面挤出粗墨描边**。  
> 关联页面：[[03_敌人与Boss图鉴/敌人数值与3D造型总表\|敌人数值与3D造型总表]] · [[03_敌人与Boss图鉴/5具名Boss详细战报\|5具名Boss详细战报]] · [[05_提示词工坊/01_角色武器与场景建模提示词\|01_角色武器与场景建模提示词]]

---

## 一、普通杂兵 & 5 种章节怪建模提示词（每只 `≤ 12,000 tris`）

### 1. `normalenemy` · Harlequin 荷官小丑家族（扩展变体）
```text
请用 Blender 4.5 Python（bpy/bmesh）在既有 Harlequin.fbx 小丑面具风格基础上，制作【普通杂兵 Harlequin_Dealer（悬浮小丑荷官）】完整 3D 美漫模型，严格遵守通用工程契约。

【造型】总高 1.75m（脚底贴地，身体悬浮离地 0.25m）：
- 头部（弱点区）：多面体瓷白小丑面具（Bone），深黑锯齿咧嘴与黑框眼洞内嵌发光洋红眼（Black + Vita），头顶三叉酒红/紫黑铃铛帽（Bordeaux + Nappa + Gilt 金铃）。
- 躯干：破损高领燕尾服空壳斗篷（Oxblood + Obsidian 锐利锯齿下摆），胸前斜挂鎏金扑克肩带（Gilt），无实腿呈暗紫能量收尖悬浮。
- 导出：三角面 ≤ 10,000，带 BasisX/Y/Z 导出 Enemy_Harlequin.fbx。
```

### 2. 五大章节怪建模提示词（可单条复制逐只生成）

```text
【章节怪 1：coinmonster · 拇指硬币怪】（三角面 ≤ 10,000，导出 Enemy_CoinMonster.fbx）
用 Blender 4.5 Python 制作高 1.6m 的巨型立体古铜硬币怪（CoinGold 主体 + Antique 齿轮厚边）：
- 整体呈厚实圆盘直立悬浮，正面硬边雕刻夸张裂口大嘴（Black 口腔 + Bone 尖牙）与额头一枚发光洋红菱形弱点眼（Vita + Gilt 框）；
- 底部带重型金属砸击棱边，凸显“高空跳砸”的重量感；带 BasisX/Y/Z 导出。
```

```text
【章节怪 2：dicemonster · 食指色子怪】（三角面 ≤ 9,000，导出 Enemy_DiceMonster.fbx）
用 Blender 4.5 Python 制作边长 1.35m 的硬边切角巨型立方骰子怪（原点在几何中心方便翻滚）：
- 象牙瓷白本体（DiceIvory）+ 粗厚墨黑斜切棱框（Obsidian）+ 鎏金八角护角（Gilt）；
- 六个面严格按标准骰子分布（对面之和=7）深凹雕刻 1–6 点数洞，1 点与 6 点内嵌高亮洋红发光芯（Vita），其余点数深黑（Black），让玩家 3D 走位时一眼看清当前防御倍率面；带 BasisX/Y/Z 导出。
```

```text
【章节怪 3：slotmachine monster · 中指老虎机怪】（三角面 ≤ 10,000，导出 Enemy_SlotMonster.fbx）
用 Blender 4.5 Python 制作高 1.45m 的迷你三联拉霸机傀儡（用于 3 只成组刷怪）：
- 莓紫红金属机箱（SlotBerry）+ 鎏金装饰拱顶与侧边巨型红球拉杆（Gilt + Bordeaux）；
- 正面三格透明视窗（弱点区）内嵌三枚立体滚筒（Bone 底 + Black/Vita 符号），底部两只短粗机械弹簧脚（Silver + Obsidian）；带 BasisX/Y/Z 导出。
```

```text
【章节怪 4：stockmonster · 无名指股市怪】（三角面 ≤ 10,000，导出 Enemy_StockMonster.fbx）
用 Blender 4.5 Python 制作高 1.7m 的红绿 K 线缠绕霓虹体：
- 躯干由多根错落竖立的硬边柱状 K 线晶体拼成（StockJade 翡翠绿主柱 + Bordeaux 猩红柱 + Obsidian 细影线），胸口悬浮一颗破碎金牛角核心（Gilt + Vita 弱点）；
- 周身缠绕 2 条锯齿状折线行情走势带（BladeCyan / StockJade），极具赛博华尔街邪典感；带 BasisX/Y/Z 导出。
```

```text
【章节怪 5：pachinkomonster · 小指弹珠怪】（三角面 ≤ 10,000，导出 Enemy_PachinkoMonster.fbx）
用 Blender 4.5 Python 制作高 1.65m 的悬浮金属钢珠发射傀儡：
- 主体为八棱银汞机械圆筒（Silver + PinOrange 霓虹橙装甲环 + Obsidian 缝线），胸口一枚大口径炮管（内嵌 Vita 发光蓄弹芯 = 弱点区），两侧延伸弧形弹珠导轨与三枚悬浮待发银珠；带 BasisX/Y/Z 导出。
```

---

## 二、五具名 Boss 建模提示词（每只 `≤ 25,000 tris`，高 `2.6–3.2 m`）

### 1. 拇指 Boss · Atalas（硬币领主 + 独立空中可射巨币）
```text
请用 Blender 4.5 Python（bpy/bmesh）制作【拇指 Boss · Atalas】与他抛向空中的【可射击巨型金币】，分别导出 Boss_Atalas.fbx 与 Prop_AtalasCoin.fbx，严格遵守通用工程契约。

1. Boss_Atalas.fbx（身高 2.8m，脚底贴地）：
   - 威严厚重的 Art Deco 硬币骑士：身躯由层叠错落的鎏金/古铜巨盾硬币甲片拼接而成（CoinGold + Antique + Obsidian 暗部接缝）；
   - 头部为无面垂直裂隙金盔，裂隙中央燃烧洋红动能独眼（Vita + Core = 头部弱点），背后环绕一轮半碎裂的巨型金轮光环；右臂持巨型硬币战锤。
2. Prop_AtalasCoin.fbx（直径 1.4m，独立原点居中）：
   - 供玩家在 3D 战斗中瞄准射击强行打翻的巨型金币——正面雕鎏金皇冠（CoinGold + Gilt），反面雕洋红发光裂纹骷髅（Black + Vita），两面颜色对比极大，15 米外 0.1 秒可辨正反！
```

### 2. 食指 Boss · Legion（色子舞者 + 悬浮巨骰形态）
```text
请用 Blender 4.5 Python（bpy/bmesh）制作【食指 Boss · Legion（操纵色子的舞者）】，导出 Boss_Legion.fbx，严格遵守通用工程契约。

【造型】总高 2.7m，华丽诡谲的高挑舞者剪影：
- 头戴不对称双面黑金假面（Bone + Obsidian + Vita 发光眼 = 弱点），高耸礼服领与尖锐燕尾披风（Nappa + Bordeaux + Gilt 金穗）；
- 周身呈斜轨悬浮环绕 6 枚锋利切角象牙色子甲片（DiceIvory + Black 点数 + Gilt 镶边），胸膛正中嵌有一枚大型立体六面体核心骰（方便 Unity 切换“巨骰形态”时高亮旋转顶面点数）。
- 三角面 ≤ 24,000，带 BasisX/Y/Z 导出。
```

### 3. 中指 Boss · Goliath（拉霸机重装巨人）
```text
请用 Blender 4.5 Python（bpy/bmesh）制作【中指 Boss · Goliath（拉霸机重装巨人）】，导出 Boss_Goliath.fbx，严格遵守通用工程契约。

【造型】身高 3.1m，极具压迫感的宽肩重装机甲巨兽：
- 躯干即是一座巍峨的 Art Deco 巨型老虎机堡垒（SlotBerry + Oxblood 装甲 + Obsidian 重型框架 + Gilt 铆钉）；
- 胸口嵌入宽大三联滚筒视窗（Bone 滚筒 + Vita/Gilt 浮雕符号，同时作为“三同破盾”后的暴击弱点）；
- 右肩伸出巨型鎏金摇杆炮臂，左臂为厚重赌桌挡盾，头颅为嵌满霓虹小灯的冠冕金属面罩。三角面 ≤ 25,000，带 BasisX/Y/Z 导出。
```

### 4. 无名指 Boss · Vesper（牛熊双相股市魔神）
```text
请用 Blender 4.5 Python（bpy/bmesh）制作【无名指 Boss · Vesper（牛熊双相股市魔神）】，导出 Boss_Vesper.fbx，严格遵守通用工程契约。

【造型】身高 2.9m，融合“华尔街铜牛”与“猩红狂熊”的不对称双相魔神：
- 头部：左半为高扬锐利巨型翡翠发光牛角与铜牛面甲（Gilt + StockJade），右半为狰狞裂口熊首面具与猩红眼芒（Obsidian + Bordeaux + Vita = 弱点）；
- 躯干与披风：身披剪裁凌厉的黑金大衣与悬浮锯齿 K 线披风（StockJade 涨势棱条与 Bordeaux 跌势棱条交错），左臂为重锤巨蹄、右臂为撕裂巨爪，极具双形态辨识度。三角面 ≤ 25,000，带 BasisX/Y/Z 导出。
```

### 5. 小指 Boss · Mercury（银汞弹珠枪手）
```text
请用 Blender 4.5 Python（bpy/bmesh）制作【小指 Boss · Mercury（银汞弹珠枪手）】，导出 Boss_Mercury.fbx，严格遵守通用工程契约。

【造型】身高 2.6m，高速流线型金属弹幕刺客：
- 液态感多面体银汞装甲（Silver 主甲 + Obsidian 关节缝 + PinOrange 霓虹橙高速导流条），背部展开如孔雀尾羽般的**八向环形弹珠发射翼**（清晰呼应“向立体八方连发 10 枚弹丸”的招式）；
- 头部为锐利流线型无面飞翼头盔，面罩正中一道发光洋红/霓虹橙横向目镜（Vita/PinOrange = 弱点），双手为双联转轮钢珠发射臂。三角面 ≤ 24,000，带 BasisX/Y/Z 导出。
```

---

## 三、幕后反派 · 神秘庄家 Chaos（赌场大厅 / 终章过场核心 NPC）

```text
请一次性输出一份完整的 Blender 4.5 Python（bpy/bmesh）脚本，在固定目录 r"D:\GameDev\Models\Chaos" 生成【反派 · 神秘庄家 Chaos（NPC_Chaos.fbx）】3D 美漫雕塑模型。

【通用硬性契约】
- 风格：3D 美漫硬边剪影 + Art Deco 邪典赌神质感；米制单位，总高 2.15m（比主角高出一头极具压迫感），脚底贴 Z=0，面向 -Y。
- 法线闭合水密朝外；材质槽仅使用：Obsidian, Black, Midnight, Bordeaux, Oxblood, Bone, Gilt, Antique, Vita, Core。
- 同级创建 BasisX/Y/Z 三个 Empty；导出 FBX（axis_forward='-Z', axis_up='Y', apply_unit_scale=True, add_leaf_bones=False, use_selection=True, mesh_smooth_type='OFF'），总三角面 ≤ 22,000。

【造型设计：剥夺十指的宇宙荷官】
1. 头部与面具：戴一顶高耸锐利的 Art Deco 暗墨礼帽（Black + Gilt 金带 + 帽檐斜插一枚发光洋红王牌 Vita），面部是一副完全光滑无口鼻的**象牙白裂纹半面具（Bone + Black 裂痕）**，眼眶深黑，只浮现一只居中的**发光洋红独眼菱瞳（Vita + Core）**。
2. 礼服与披风：修长夸张的高垫肩燕尾礼服（Midnight/Obsidian 主体 + Bordeaux 暗红翻领 + 胸口三枚鎏金黑桃排扣 Gilt），下摆与长披风做成硬朗锐利的折角撕裂状，仿佛漂浮在暗紫虚空中。
3. 标志细节“十指收藏环”：背后斜浮着一圈由**纯黑能量与鎏金爪托（Black + Gilt）**组成的环形轮盘，环上规则悬浮着 5 枚发光金色/洋红手指剪影圣物（Gilt + Vita）与 6 张环绕旋转的悬空扑克牌（Bone + Vita）。
4. 双手：修长戴白手套的荷官之手（Bone + Obsidian 缝线），右手优雅捏牌、左手微摊呈“请君入局”姿态。

【输出验收】
- 保存 Chaos.blend 与 NPC_Chaos.fbx 至 D:\GameDev\Models\Chaos\，渲染 Front.png、ThreeQuarter.png、Back.png 三张 1024×1024 EEVEE 验收图并打印面数与材质清单。
```
