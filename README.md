# 《末路回声》(Highway Echoes) · V2.6 爱心体力生存与返家版

> “姐，你先别关尾灯。我这条路上，只看得见你那一点红。”

基于《末路回声》末日公路跑酷与搜打撤策划案构建的 **Unity 6000.0.66f1 (URP)** 竖屏单手可玩原型工程（V2.6 重构**五颗心连续爱心体力条生存主法则（掉光前必须回家，归零直接力竭倒地）+ 三种回家途径抉择**，融合碰箱渐进分格搜出与自主挑选装包、0 耗弹直接近身挥砍/红光破招战斗，以及《边境之旅》营火制作站与流浪者拍卖驿站）。

## 工程目录与产物

- **公网在线试玩链接（手机/电脑直开）**：https://genwaygenway.github.io/highway-echoes-demo/
- **Unity 工程目录**：`D:\testidea\HighwayEchoes`（主场景：`Assets/Scenes/HighwayEchoes.unity`）
- **策划案归档**：`Docs/Highway_Echoes_GDD_V2.1.docx`
- **Windows 独立试玩版**：`D:\testidea\HighwayEchoes-Play\HighwayEchoes.exe`
- **WebGL 浏览器/手机局域网试玩版**：`D:\testidea\HighwayEchoes-Browser\`（运行 `python scripts/play_web.py --lan` 可供同 Wi-Fi 手机触屏试玩）

## 已实现的核心玩法

1. **❤️ 五颗心爱心体力条生存循环 & 三种回家抉择（掉光前必须回家）**
   - **唯一核心生存标尺（`❤️❤️❤️❤️❤️ 100/100`，1 颗心 = 20 体力）**：取消免费缓行回体保底！赶路负重（随背包物理总重动态递增，穿【行者铆钉靴】减耗 30%）、停车搜箱挑选、冲刺加速及未格挡受击均真实消耗爱心体力；体力低于 `26 ❤️` 触发红框心跳警报，**回家前掉到 `0 ❤️` 立即力竭倒地失败**，丢失本趟未入库物资（仅保留基础失败保险，车库已有车辆与库存安全）。
   - **补给自救续命**：路边绿圈浆果/肉干点按即吃、箱内搜出食物点【🍎直接吃】、吃包内水/熟食罐/草药膏、打绷带（`+28 ❤️`）、斩杀怪物肾上腺素回复，或停靠营地篝火喘息（`+15 ❤️` 且在站内暂停掉体力）。
   - **三种回家途径**：
     1. **绿灯回家站（`400m / 850m / 1350m 🏠 绿灯回家口`）**：左/中道越线平安回家入库并获全额回家奖励（`+8 / +18 / +36 废料 + 齿轮`）；`400m / 850m` 前主动右划右道可选择**不回家继续远行**，但必须自行承担后续体力耗尽风险。
     2. **营地班车回家（`142m~1108m 🔨制作站 / ⚖️拍卖点` 右上角【🏠 营地回家】）**：合成或拍卖后可随时搭营地顺风车带整包物资平安返家（`+4 废料` 补贴）。
     3. **途中折返回家（右上角【🏠 折返回家 · 耗18❤️】 / 快捷键 `H`）**：体力 **`≥ 18 ❤️`**（约 1 颗心）时可随时消耗返程体力原路折返保货到家（无前方站点奖励；`> 42 ❤️` 需二次点按防误触，`18~42 ❤️` 一键秒撤）；若贪搜贪跑跌破 **`< 18 ❤️`** 则红锁禁折返，只能吃食物自救或拼死冲向前方营地/回家口！
2. **60Hz 确定性逻辑模拟与二维敞口刚体物理背包 (`BagPhysics2D` + `HighwaySim`)**
   - 独立二维厘米级刚体碰撞求解（圆件齿轮滚动、箱件旋转堆叠、重心偏移、休眠与抽底坍塌）。
   - 换道反向侧向惯性、撞障向上颠簸、露出包沿琥珀描边预警、滑出侧壁 **`0.6s` 单次伸手捞回**、两条绑带扣沿锁定。
3. **碰箱渐进分格搜箱、自主取舍装包与 0 耗弹直接近身破招战斗**
   - 同道碰箱（或跨道点箱自动切入）进入逐格揭盲搜箱（`0.55s → 0.75s → 0.95s`），物资陈列在**箱内托盘**绝不强行塞包；玩家自主拖入背包排位/旋转、点【🍎直接吃】或点【✓ 关箱出发】弃置杂物离开。
   - **直接点击或手指划砍怪物**挥出 0 耗弹扳手刃三连斩（第 3 击重劈 `×2`），怪物最后 `0.65s` 红光蓄力时挥击触发 **⚡破招打断 ×2**；配合 ~36m 节制物资波次、🔨营火制作站与⚖️流浪者双向拍卖点。

## 命令行构建与验收测试

```powershell
# 1. 运行全部 15 项边界、确定性回放与 V2.2~V2.6 玩法验收测试
"C:\Program Files\Unity\Hub\Editor\6000.0.66f1\Editor\Unity.exe" -batchmode -nographics -quit -projectPath D:\testidea\HighwayEchoes -executeMethod EchoAcceptanceTests.RunAll -logFile D:\testidea\HighwayEchoes\logs\tests.log

# 2. 构建 Windows 与 WebGL 试玩包
"C:\Program Files\Unity\Hub\Editor\6000.0.66f1\Editor\Unity.exe" -batchmode -nographics -quit -projectPath D:\testidea\HighwayEchoes -executeMethod EchoBuild.Windows -logFile D:\testidea\HighwayEchoes\logs\build_win.log
"C:\Program Files\Unity\Hub\Editor\6000.0.66f1\Editor\Unity.exe" -batchmode -nographics -quit -projectPath D:\testidea\HighwayEchoes -executeMethod EchoBuild.Browser -logFile D:\testidea\HighwayEchoes\logs\build_web.log
```
