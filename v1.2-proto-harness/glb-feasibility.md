# GLB 真实角色模型导入可行性（调研，2026-12-07）

> 只调研、不改原型文件。背景：Daniel 18:03 看精细化截图说“还是太卡通风了”，并行在做去卡通化一轮；本报告评估程序化建模达不到写实效果时的 GLB 备用路线。

## 结论

- **放包里：NO-GO。** 最小的写实候选模型也要 757KB，而包体到 1MB 上限只剩 141,893 字节；再加 loader 文件更不够。
- **走 CDN：有条件 GO。** 技术上可行（加载器有现成方案、核心类齐全、社区有成功先例），但要过四道关：域名白名单 + ICP 备案、真机贴图加载实测、首帧 ≤3 秒、≤300KB 增量规则重谈。
- **最佳候选：Vinish.dev 的 Casual Man**（男、便装、跑步动画自带，CC BY 4.0，757KB–1.2MB 档）；Runner（女、跑步装）为备选。两者都不是快递员——背包、帽子要以后挂道具或改贴图的方式补。
- **最大的一张牌不在 GLB 身上：** v1.2 的“包体增量 ≤300KB”规则，Three.js 库本身（597,409 字节）就已经超了约 2 倍。无论走不走 GLB，这条规则都要找 Daniel 重谈，否则真 3D 版永远过不了验收。

## 1. 加载器：有没有、能不能加

- 现状：`js/libs/threejs-miniprogram.js` 是 **THREE r108**（2019 年版，`REVISION="108"`），597,409 字节；**没有 GLTFLoader**（grep 0 处）。
- 能加上：官方 threejs-miniprogram 仓库自带 `example/loaders/gltf-loader.js`，用法是复制该文件进项目、`registerGLTFLoader(THREE)`，然后 `new THREE.GLTFLoader()`。三篇独立社区文章（掘金、华为云、博客园）都是同一写法，且与 r108 版本匹配，不存在版本错位。
- 核心类已齐全：`SkinnedMesh`、`AnimationMixer`、`Skeleton`、`Bone`、`TextureLoader`、`FileLoader`、`ImageLoader` 均在库里，骨骼动画的运行底座是现成的。
- 加载方式：`loader.load(url, …)` 走 URL；或本地文件用 `wx.getFileSystemManager().readFile` 读 ArrayBuffer 后 `loader.parse()`。当前原型里没有任何文件读取代码，需新写。
- 注意：loader 文件本身也要进包，大小待实施时实测（估计数十 KB）。

## 2. 候选模型（免费、可商用、写实风格，不要卡通）

| 候选 | 来源 / 授权 | 大小 / 面数 | 动画 | 备注 |
|---|---|---|---|---|
| **Casual Man（首选）** | Vinish.dev，CC BY 4.0（需署名） | 757KB–1.2MB（全包 8 个模型档位，未公布单模型精确值）；13,372–15,884 三角 | Idle / Walk / Run 三段已内置于 GLB | 男，海军蓝 T 恤 + 牛仔裤 + 白运动鞋；17 根骨骼；真身高 1.67–1.82m；免登录直接下载。离快递员只差背包和帽子两个道具 |
| **Runner（备选）** | Vinish.dev，CC BY 4.0 | 同上档位 | Idle / Walk / Run 内置 | 女，珊瑚色 T 恤 + 黑紧身裤 + 跑鞋，丸子头；跑步身份最贴，但性别和造型离快递员更远 |
| **Mixamo 角色（备选）** | Adobe Mixamo，免版税、可商用（含游戏），禁原文件再分发 | FBX 下载约 1–3MB；转 GLB 后带 2048 贴图约 2–5MB，降质后约 400–800KB | 动画库极大（跑、跳等任选） | 只出 FBX，不出 GLB，需 Blender 转制；**Adobe FAQ 称不对中国区账号开放**，Daniel 的账号可能受限；写实比例的人形角色 |
| **Just man（Sketchfab）** | Sketchfab @vrimen，CC-BY（需署名） | 面数 44.8k 三角 / 22.7k 顶点；GLB 大小未公布（带 2048 贴图，估计 3–8MB） | 9 段：idle×3、walk、run、jump、attack、reaction、death | 皮夹克现代男青年，最像真人；但面数太高，低端安卓帧率风险大 |

已排除：Quaternius、Kenney（CC0 但都是卡通低多边形风，不合写实要求）；Vuena blocky 角色（方块卡通）；1DesignTool Park Jogger（290KB 很小、Mixamo 骨骼，但低多边形风格且无内置动画，仅作尺寸参照）；MetaHuman（780k 三角，离谱）。

来源：
- https://vinish.dev/free-3d-models/people
- https://sketchfab.com/3d-models/just-man-e77a26778dc14b3c8f4838fe6a827dc3
- https://starterloot.com/guides/how-to-animate-a-3d-character-for-free/ （Mixamo 条款与格式）

## 3. 包体账

实测（2026-12-07，本地文件）：

| 项 | 字节 | 说明 |
|---|---|---|
| 当前原型总包体 | 906,683（≈0.86MB） | 其中 Three.js 库 597,409、game-core.js 246,195（含 AI 贴图 base64 150,116）、weapp-adapter 51,324、game.js 9,507 |
| 到 1MB 上限余量 | **141,893** | 1MiB − 906,683 |
| v1.1 本地文件合计 | 82,194 | game.js + ad.js + game.json + 两个 config + sitemap（不含 CHANGELOG 与 .bak）；若提审包含后两者则为 150,181 |
| 当前增量（相对 v1.1） | **+662,566**（按 82,194 算；按 150,181 算为 +594,579） | v1.2 验收要求 ≤300KB，**已超约 2.2 倍** |
| Three.js 库 vs 增量预算 | 597,409 ≈ 预算的 2 倍 | 光是库本身就超了增量预算，GLB 不是超预算的主因 |

加模型后的账：

- Vinish 最小档 757KB 进包 → 总包约 1.58MB（含 loader），超 1MB 上限约 0.5MB。**不行。**
- Mixamo 降质后 400–800KB 进包 → 同样超。**不行。**
- 即使把写实模型压到 200–300KB（减面 + 贴图降到 512/1024），加上 loader 也要约 280–380KB，仍超 141,893 余量，且画质损失大。**进包这条路基本走不通。**
- 走 CDN：包体只加 loader（数十 KB），约 825KB，仍在 1MB 内；模型 757KB–1.2MB 不占包体。**只有 CDN 能让 GLB 路线成立。**
- 增量规则：官方分母（v1.1.0 提审包体数）仍待晚上进后台取；但按本地文件算，无论分母取 82KB 还是 150KB，增量都已超 300KB 预算约 2 倍——**这条规则需找 Daniel 重谈，与 GLB 无关**。

## 4. 动画：能不能沿用现有程序化跑动动画

现状（`js/game-core.js`）：人物是 `player` Group（第 646 行），内含 bodyG/headG 与左右臂腿；`update()` 里用正弦摆动驱动 10 个命名关节——肩 ×2、肘 ×2、髋 ×2、膝 ×2，外加躯干前倾、跑动起伏、跳起收腿固定姿态；变道倾斜和跳跃高度作用在 `player` 根节点（`rotation.z = -tilt`、`position.y = jumpY`）；`player` 在 worldGroup 内，随世界一起翻转。

- **直接沿用正弦代码：不推荐。** GLB 骨骼的骨骼名（如 Vinish 的 `UpperArm_L`、`LowerLeg_R`）和静姿（A-pose/T-pose）与现有程序化关节的命名、局部坐标系都不同；要做骨骼映射 + 轴向换算，调出来通常也不自然，属于“能跑但不好看”的硬套。
- **正路：用模型自带的骨骼动画 + `THREE.AnimationMixer`。** Vinish 模型自带 Idle/Walk/Run 三段；Mixamo 可任选跑、跳片段。游戏状态机（跑 → 跳 → 死亡）对应片段交叉淡入淡出；变道倾斜、翻转仍作用在模型根节点，与现在完全一样，不用改。
- **改动量级（只讲思路）：中。** 替换 `buildPlayer` 一带（`makeArm`/`makeLeg`/皮肤换色约 200 行）为“加载器 + mixer + 片段状态机”；`S.laneX`、`S.jumpY`、`S.tilt`、`S.flipAngle`、死亡与 M1 上报逻辑不动；加载改为异步（首帧后再下模型，失败时回退到现有程序化人物，游戏不能因此开不了局）。
- **皮肤变体变贵了：** 现在 4 套皮肤是程序化材质的免费换色；GLB 的皮肤要改贴图或对材质做 tint，4 套等于 4 份贴图工作（或接受只保留 1 套）。
- **尺寸与朝向：** Vinish 模型真身高、面朝 +Z、脚在原点；我们的赛道朝 −Z，需绕 Y 转 π，缩放约 1.0（现有程序化人物高约 1.66m、scale 1.2）。

## 5. 风险

1. **贴图加载是头号未知。** 小程序里没有 `URL.createObjectURL`，社区有 GLB 贴图加载失败的报告（`Cannot read property 'URL' of undefined`）；也有 RobotExpressive 走 CDN 能显示的成功先例。结论：必须拿真实候选模型在真机上测，桌面端测不出来。
2. **CDN 要 Daniel 配合。** 模型域名需进小程序后台“服务器域名 → downloadFile 合法域名”（另加 request 合法域名），域名须 HTTPS + ICP 备案；不加白名单，CDN 路线直接堵死。
3. **首帧 ≤3 秒。** 757KB–1.2MB 的模型在 4G 下下载 + 解析 + 贴图上传要数秒；必须首帧后再异步加载（沿用现有 `tryInitTextures` 的推迟思路），加载完成前用程序化人物顶着，并给加载状态；否则验收第 4 条（首帧 ≤3 秒）必挂。
4. **r108 太老。** 只认 plain glTF 2.0；Draco / Meshopt 压缩、KHR_materials_* 等扩展一律不支持，导出时必须关掉。
5. **真机验证通道本身是堵的。** 开发者工具“真机调试”不显示 3D 模型，只能走预览扫码；而预览码目前卡在 IDE token 失效，等晚上 Daniel 重登后才能出。GLB 的真机结论要等那次扫码。
6. **帧率。** Vinish 约 14k 三角一般没问题；Sketchfab Just man 44.8k 三角在中低端安卓上有风险；都要按 ≥45fps 的验收标准实测。
7. **没有现成的快递员。** 免费写实模型里没有“快递员”这个职业造型；背包、帽子、制服色都要后挂（Vinish 的骨骼名是公开的，可把道具挂到 `Chest`/`Head` 骨骼上跟随动画）或改贴图。
8. **授权署名。** Vinish / Sketchfab 都是 CC BY，需在游戏内某处（鸣谢或关于页）署名；Mixamo 免署名但禁原文件再分发、且中国区账号可能开不了。

## 建议下一步（按顺序）

1. 先等去卡通化一轮的结果：如果程序化能做到 Daniel 接受的写实感，GLB 路线直接封存，不用动。
2. 若仍需 GLB：做一个分支 spike——加 `gltf-loader.js` + Vinish Casual Man 走 CDN（域名先找 Daniel 加白名单），保留程序化人物作加载失败回退；晚上扫码时在真机上验证贴图、帧率、首帧三项，再决定是否转正。
3. 无论如何，v1.2“增量 ≤300KB”这条验收要找 Daniel 重谈——Three.js 库本身已超，GLB 背不了这个锅。
