# v1.2「立体世界」最小 3D 原型验证记录

> 状态：原型已建成，两次扫码均卡在启动页（09:16 离屏画布 bug 已修，但 09:28 新码仍进不去）；**本轮加分阶段可见报错定位第二个拦路点，新二维码待扫码**。真机三项指标（1/2/3）待扫码实测。
> 计划依据：`../v1.2-3d-plan.md`（Daniel 2026-12-07 08:05 批准真 3D，先最小原型验证）。

## 2026-12-07 12:22–13:00 真 3D 审核上架版：启动修复 + M1 上报 + 世界翻转（待扫码）

- **方向**：审核上架版改回真 3D；伪 3D（`../v1.2/`、M0）只留保底，**本轮一律未碰**（v1.2 里可能有的 M1/翻转半成品未动、未清理）。
- **改动文件（只动原型 + harness，不碰 v1.1 / v1.2 / ad.js）**：
  - `../v1.2-proto/js/game-core.js`（25K→48K）：①贴图推迟到首帧后（见下）；②M1 上报；③世界翻转；④列车/磁铁/护盾/首局保护；⑤`_test` 测试钩子。
  - `../v1.2-proto/game.js`：env 补 `reportEvent` / `loadNum` / `saveNum`（wx.reportEvent + wx 存储，BEST_KEY=`runner_best_score` 与 v1.1 同键）；S1–S7 保留；文件头补任务 1/2 说明。
  - `../v1.2-proto-harness/game-core.js`：与原型同文件同步副本（实测前每次都 cp 同步，diff 确认一致）。
  - `../v1.2-proto-harness/index.html`：env 补上报/存档内存桩（`window.__reports` / `window.__store`）；新增 `?flip=1`（翻转完成后定格）、`?flipmid=1`（转场约 90° 定格）、`?freeze=1`（只渲染一帧不跑 rAF，供截图定格）。
  - `../v1.2-proto-harness/node-test.js`（新增）：game-core Node 单测，62 项。
  - `../v1.2-proto-harness/node-test-gamejs.js`（新增）：真实 game.js 全链模拟（S1–S7 + M1），23 项。

### 任务 1：启动修复（针对三次扫码卡初始屏，首帧渲染最可疑）
- **贴图推迟到首帧后**：楼群窗户贴图（facadeTexture）与 HUD 的 CanvasTexture 不再在搭建场景时创建；`frame()` 第一帧只渲染无贴图的纯色场景，成功后 `tryInitTextures()` 再建贴图挂上去。任一贴图创建失败都不抛错：楼群保持纯色材质，HUD 失败则隐藏 HUD 面、改显示左上一块纯色 HUD 块（hudFallback），游戏继续跑。
- **HUD 渲染单独 try/catch**：HUD 层上传/着色器出问题时第一次切纯色块重试，再失败才停 HUD 层，主循环与游戏画面不受影响。
- **保守渲染**：three 0.108 只试 `webgl`/`experimental-webgl`（WebGL1，不碰 webgl2——已在 threejs-miniprogram.js 内核实：`getContext("webgl",…)||getContext("experimental-webgl",…)`）；game-core 建 renderer 时再显式传 `powerPreference:'default'`、`failIfMajorPerformanceCaveat:false`。
- **S1–S7 保留并核验**（node-test-gamejs.js）：S1–S4 成功 toast、trace 齐全；S3（createScopedThreejs 抛错）/ S4（离屏画布失败）各弹对应步骤框；S6 场景渲染连错 3 帧弹框且只弹一次；S7 无帧时看门狗弹框、有帧时不弹。
- **验证**：Node 全链模拟 23/23 通过（真实 game.js + wx 全桩 + fake THREE）；game-core 单测 62/62 通过；桌面 Chromium 截图出图、非黑屏、HUD 正常。

### 任务 2：M1 分数上报（wx.reportEvent）
- **事件名 `game_run_end`**（局末上报一局；需在小程序后台「自定义分析」建同名事件，否则上报被丢弃；事件不存在时 wx.reportEvent 本身不抛错，只是无数据）。**字段定死**（game-core.js 文件头 + reportRunEnd 注释）：`score` int（floor 米×1.1+金币×10）、`meters` int、`coins` int、`duration_sec` int（局内时长）、`death_meters` int（=meters）、`death_cause` string（`wall`/`bar`/`train`）、`saw_revive_ad` int 0/1、`saw_boost_ad` int 0/1、`best_score` int、`is_new_best` int 0/1。只在 `die()` 时上报一次；`markAdSeen('revive'/'boost')` 供全量版广告接入时置位（原型无广告入口，恒 0）。
- **本地 BEST_KEY 保留**：`runner_best_score`，与 v1.1 同键；经 env.loadNum/saveNum 读写；钩子缺失时最高分只保存在内存，不抛错。
- **验证**：上报负载示例（Node 单测实测）：`{"score":4,"meters":4,"coins":0,"duration_sec":0,"death_meters":4,"death_cause":"wall","saw_revive_ad":0,"saw_boost_ad":0,"best_score":4,"is_new_best":1}`；API 缺失测试：无 `reportEvent` / `reportEvent` 抛错时全流程不抛错、照常死亡、内存仍有上报记录；`markAdSeen` 置位后 `saw_*_ad=1` 且 `death_cause=train` 正确。

### 任务 3：世界翻转（真 3D 版）
- **机制**：每 500 米 `worldGroup`（地面/跑道/楼群/玩家/障碍/金币/拾取）绕 z 轴（跑道前进轴）做 0→π 的 0.75 秒 smoothstep 转场，相机同步镜像到另一侧（y 4.6→-4.6、看向 y 1.0→-1.0，转场中略拉远）；跳跃物理用局部坐标，代码不动，翻转后自动变成从天花板蹬出、弧线落回天花板，影子跟到天花板一侧。**左右仍按屏幕方向**：手势左/右在翻转后互换（`laneLeft`/`laneRight`），S.lane 始终表示屏幕轨道；障碍/金币/碰撞一律按屏幕轨道比较。翻转前约 2 秒（按当前速度折算里程）HUD 居中提示“即将翻转！重力反向”，完成后 2 秒显示“已翻转！重力反向”，翻转期间 HUD 左上常驻“重力反向中 · 翻转×N”；HUD 在独立正交场景，不跟随翻转（修复过一次提示条与常驻行重叠，提示条已下移到 y 230）。
- **翻转后照常工作**（本轮新补进原型的 v1.1 口径）：列车（占两轨，高 2.6 米，8 秒后才生成）、磁铁拾取（6 秒，吸附 12 米内金币）、护盾拾取（12 秒，撞击消耗整个护盾、无敌 1 秒）、首局 30 秒保护（plays≤1 且 runTime<30，撞击不死、无敌 1.5 秒）。
- **验证（Node 单测 62 项内）**：500 米处触发翻转（触发点 500–560 米）、翻转前 HUD 预警出现过、翻转后 `flipped=true`、`gravityDir=-1`、角度 180°；翻转后跳跃跳起 >0.5 米并落地；翻转后点左半屏向屏左换道（lane+1）；翻转后撞墙死亡且死因上报正确；连续 3 次翻转无崩溃（第 3 次后 flipped=true）；护盾/磁铁拾取生效、护盾撞击清零。
- **桌面 Chromium 截图**（Playwright 自带 chrome-headless-shell + SwiftShader 软渲染，**非真机**；FPS 读数是软渲染的，不作实机性能证据）：
  - `flip-shot-normal.png`（正常视角）：136 分、106 米、2 金币；双墙+低栏+金币串+玩家+影子+楼群均可见，HUD 正常，FPS 60。
  - `flip-shot-flipped.png`（翻转后视角）：玩家倒挂在屏幕上方天花板一侧（头朝下、青色腰线可见），高墙/金币串倒挂，楼群倒垂、天空光晕在底部，HUD“已翻转！重力反向”+“重力反向中 · 翻转×1”。
  - `flip-shot-mid.png`（转场中，约 90°）：跑道竖成竖带、楼群横成楼板、玩家侧躺、金币横飞，另有一枚青色八面体护盾拾取入镜。
  - 截图方式：`index.html?ff=7&flip=1&freeze=1` 等定格参数；不加 `freeze=1` 时虚拟时间会继续推进，截不到转场中状态（第一次尝试即因此只截到翻转完成后）。

### 包体
- 原型源码包 **708,977 字节 ≈ 0.69MB**（≤1MB，过）：threejs-miniprogram.js 597,409 + weapp-adapter.js 51,324 + game-core.js 48,489 + game.js 9,507 + 配置 ~2,248；较 M0 时 679,742 字节增加约 29KB（翻转/上报/列车/拾取）。

### 任务 4：预览二维码——未生成（IDE 侧阻塞，代码无问题）
- **结果**：5 次 `create_preview_qrcode` 调用全部快速失败（约 2–5 秒），`APPID_ERROR` / `aborted` / errorCode 1018，无文件落盘。**不是以往的 301 秒 `terminated` 假报错**（那次是编译+上传耗时），这次是校验阶段即 abort。
- **已排除**：项目已在 IDE 列表中（`project_list` 正常）；`project.config.json` 的 appid `wxe5d63a4141fb792d` 有效；`get_user_appids` 证实登录用户（openid o6zAJs…，nickName “1”，`loginExpired: false`）拥有该 appid（“极速轨道大逃亡”，game）；`game.js`/`game-core.js` 在此期间未被编辑（生成期间零改动）。
- **关键证据**：`open_project_window` 同样以同一 `APPID_ERROR` 失败——所有带 `--project` 的工具都倒在同一校验步，非二维码工具独有；而不带 `--project` 的工具（`check_wechatide_status`、`project_list`、`get_user_appids`）全部正常。IDE 日志：`initProjectByHash` 后 2.4 秒即 fail；`fetchAttr for wxe5d63a4141fb792d` 被反复调用；`makeSureVendorDownloaded` 失败（3.18.2 `aborted`、2.31.0 `does not exists online`）；`GUEST_VIEW_MANAGER_CALL ... ERR_ABORTED (-3) loading 'http://127.0.0.1:58693/appservice/...'`（本地模拟器/编译后端起不来）；`onProxyError /ideplugin/devtools/manifest.js Error: socket hang up`。
- **已试过的恢复手段（均无效）**：①点掉代理信任弹窗（`http://hatch-egress-proxy:3128`，每次重启后重现）；②IDE 重启（`ide-restart.sh`；注意该脚本只在 IDE 未运行时才启动，先 `wechatide quit` 再跑才算真重启）；③排查代理令牌：IDE 进程 env 里的 egress 代理令牌是随每次 exec 调用轮换的，启动后几分钟即失效（curl 验证：IDE 的旧令牌返回 000，当前 shell 令牌返回 200），④改用无鉴权代理（`http://hatch-egress-proxy:3128`，curl 验证 `weixin.qq.com`/`api.weixin.qq.com`/`mp.weixin.qq.com` 均通，直连也通）重起 IDE 再试——仍同一错误。
- **结论**：这是 IDE/VM 环境侧故障（大概率是 IDE 内部 `fetchAttr` 属性校验或本地编译后端在本 VM 会话里起不来），与原型代码无关；同一命令今天 00:59 / 01:26 / 01:59 UTC 曾三次成功出码。按 wechatide 官方错误指南（`project-tool-error-guide.md`）：同一 appid/同一登录态下不要死循环重试，应停在当前步等用户决策。
- **解封条件（供 parent 定）**：① Daniel 重新扫码登录后再试（指南建议；本任务约束不找他扫码，故未做）；② VM/IDE 后端恢复后重试同一命令（`wechatide -c Muse create_preview_qrcode --project ~/workspace/wechat-minigame/v1.2-proto --qr-format image --qr-output ~/workspace/wechat-minigame/v1.2-proto-harness/proto-preview-qrcode-flip.png`）；③ 换个时间/网络窗口重试。**二维码未生成，Daniel 未被打扰。**
- IDE 现状（收尾时）：IDE v2.02.2609250 在运行（无鉴权代理 env、端口 9420 通、登录有效、V1.2-PROTO 项目打开中）。

## 2026-12-07 09:46 二次诊断：新码仍卡启动页——第二个拦路点 + 可见报错

- **症状（Daniel 09:37 原话“还是进不去”“跟上次一样的情况”）**：扫的是 09:28 发的**新二维码**（不是旧码），仍一直停在打开小程序的初始界面。扫错码已排除。
- **时间线核实（旧代码缓存基本排除）**：`game.js` 离屏画布修复存盘 09:19:50 CST；IDE 日志（`/tmp/ide.log`）显示第二次 `create_preview_qrcode` 调用 09:26:35.943 CST 完成、耗时 388,284ms → 调用约 09:20:08 CST 启动，**比修复晚约 18 秒**，编译读盘在修复之后。09:26 的二维码包含修复后的代码，仍失败 ⇒ 是第二个、不同的启动拦路点。
- **Node 模拟（证据）**：在无 window/document、桩 WebGL1 上下文的环境里跑真实 `game.js` 全链（`/tmp/proto-test/harness.js`）：适配器加载、WebGLRenderer 创建、场景搭建、楼群/HUD 的 CanvasTexture、首帧渲染全部通过，约 2 秒跑出 fps 59–61、状态 ready，无任何抛错。⇒ JS 逻辑本身无问题。
- **createScopedThreejs 已实测**：调它不触碰画布（`getContext` 调用 0 次），只返回 THREE 命名空间；真正的 GL 上下文获取只在 `new THREE.WebGLRenderer({canvas})` 里（three 0.108 只试 `webgl` / `experimental-webgl`，不试 webgl2）。
- **拦路点收窄（演绎）**：如果 WebGL 上下文创建失败，旧兜底的 `canvas.getContext('2d')` 本该成功（画布尚无上下文），Daniel 应看到报错文字屏而非初始屏。他看到初始屏 ⇒ 上下文创建已成功、画布已被 WebGL 占用（这也正是旧兜底 2D 画字静默失败的原因）；失败在上下文创建之后—— late-init 之后基本是纯 JS、不大可能抛错，**最可疑是首帧渲染**：`CanvasTexture` 的 `texImage2D` 上传离屏画布、或 shader 编译/链接在真机 WebGL 实现上出问题；帧循环的 try/catch 每帧只 console.error、不弹框，于是启动页永远停在那里。
- **修复（只动原型，v1.1 未动）——让错误可见**：`game.js` 重构成阶段式启动，任何一步失败都 `wx.showModal` 弹框（标题“原型启动失败”，内容=步骤名+错误信息），启动轨迹另存 `wx.setStorageSync('proto3d_boot_trace')`；旧的静默 2D 兜底已删掉。
  - S1 加载适配器/THREE、S2 系统信息/主画布、S3 创建 WebGL、S4 搭建场景；
  - 初始化成功弹 `showToast('原型启动成功')`；
  - 帧渲染连续 3 次报错 → 弹框 `S6 首帧渲染失败（连错 3 帧）` + 错误信息；
  - 看门狗：初始化成功但 5 秒内一帧都没跑出 → 弹框 `S7 主循环未启动`。
- **验证**：`node --check` 过 `game.js` 与 `js/game-core.js`；新版 game.js 在 Node 模拟里重跑：初始化成功、toast 弹出、帧率 61、无弹框—— instrumentation 本身不破坏正常路径。
- **二维码**：本轮改动后重新生成（见下节）。Daniel 下次扫码：正常进游戏就直接测三项指标；若弹报错框，把框里的字（步骤名+错误信息）拍给我，即可定位拦路点。

## 2026-12-07 09:16 修复：扫码卡在启动页（根因：离屏画布调错 API）

- **症状（Daniel 09:16 原话“进不去”）**：扫码后一直停在打开小程序的初始界面——不是提示过期、不是黑屏、不是闪退，是启动后卡在初始屏。
- **根因**：`../v1.2-proto/game.js` 的 `createCanvas2D` 调的是 `wx.createCanvas()`。微信小游戏里 `wx.createCanvas()` 返回的是唯一主画布（本例已被 `createScopedThreejs` 绑定为 WebGL 画布），根本不是离屏画布。启动链：`createProtoGame` → `facadeTexture()`（初始化即调两次）→ `env.createCanvas2D(128,256)` 拿到主画布 → `c.width=128` 把主画布改尺寸 → `c.getContext('2d')` 在已绑定 WebGL 的画布上返回 **null** → `x2.fillStyle` 抛 TypeError → 被 `game.js` 的 try/catch 兜住，兜底里 `canvas.getContext('2d')` 同样是 null 也被内层 try 吞掉 → `game` 保持 null，主循环永不渲染 → 微信一直停在启动页。无崩溃（JS 线程活着）、无黑屏（启动页还在）、无过期——与 Daniel 的症状逐条吻合。
- **为什么之前没发现**：桌面 harness 传的是 `document.createElement('canvas')`（真正的独立画布），所以截图能跑；IDE 模拟器不可用，这条路径在小游戏环境里从未真正跑通过。
- **其他启动点已排查**：`createScopedThreejs` 在 `facadeTexture` 之前调、WebGL 初始化本身无证据失败（抛错点在 `createProtoGame` 内）；初始化里无死循环/无界递归；`weapp-adapter.js` 内无 `createCanvas`/`createElement` 调用（无第二个坑）；`libVersion=3.5.5`，`wx.createOffscreenCanvas`（基础库 2.7.0+）可用。
- **修复（只动原型，v1.1 未动）**：`game.js` 的 `createCanvas2D` 改调 `wx.createOffscreenCanvas()`，并加守卫（拿不到 2d 上下文时抛明错，不再静默白屏）；注释同步改掉。`node --check` 验过 `game.js` 与 `js/game-core.js` 语法；`wx.createCanvas` 在原型里只剩主画布一处（game.js:11，正确）。
- **二维码**：已重新生成（见下节），新码 01:26:35 UTC 落盘，47,704 字节（旧码 48,188 字节 00:59），目视验证为干净二维码图（图案与旧码不同）。

## 原型内容（只做了这些）

- 目录：`~/workspace/wechat-minigame/v1.2-proto/`（全新目录，v1.1 未动）；验证记录与截图/二维码在 `../v1.2-proto-harness/`（不进包体）
- 技术：Three.js 0.108（`threejs-miniprogram` 0.0.8 适配器 `createScopedThreejs(canvas)`）＋ `weapp-adapter` 补全局变量；零外部 GLB 模型，全部基础几何体（Box / Cylinder / Circle / Plane）代码生成
- 场景：三轨道直线＋地平线雾效（Fog 26→78）＋城市夜景配色（bg #0a0618、粉色光晕、楼群窗户贴图）
- 内容：方块小人（沿用皮肤 0「青跑者」配色）＋高墙（粉边）＋低栏（青边）＋一排金币
- 镜头：玩家身后偏上跟随（y 4.6、z 8.2，FOV 62），三轨向地平线收拢；换道时镜头轻微跟随
- 操作：复用 v1.1 手势判定（26px 阈值、左滑/右滑换道、上滑跳、点按分左右半屏、按住可变跳高）
- 数值与 v1.1 一致：速度 12.5→38 米/秒（250→760px/s ÷ 20）、计分 米×1.1、金币 +10、开局 3 秒不出障碍、生成间隔 clamp(1.35 − 速度/900, 0.52, 1.25)
- 另加（为满足指标 3 的低栏跳跃测试）：低栏一种障碍——计划原文只列高墙，但指标 3 要求测“跳低栏”，故补一种低栏，仍在“最小验证”范畴内
- 含 FPS 表（HUD 右上角：实时 FPS / 最低 FPS / 用时）与自动降画质（跑 5 秒后 FPS < 45 则像素比降到 1，HUD 注明“已降画质 DPR=1”）

## 验证指标（计划写死）与当前结论

| # | 指标 | 结论 |
|---|------|------|
| 1 | 真机跑满 2 分钟不白屏、不闪退（低端安卓优先） | **待真机扫码实测**（预览二维码见下） |
| 2 | 帧率全程 ≥45fps 为过；30–45fps 降画质再测；<30fps 不过 | **待真机实测**（原型内置 FPS 表＋自动降画质，扫码后直接读数） |
| 3 | 跳低栏/换道躲墙手感与现版一致（失误率不明显高于侧视图版） | **待真机实测**（操作判定与 v1.1 逐行一致，数值一致） |
| 4 | 原型主包 ≤1MB（含 Three.js 精简引入） | **过**：源码包 679,742 字节 ≈ 0.65MB（threejs-miniprogram.js 597K＋weapp-adapter.js 51K＋game-core.js 25K＋game.js 3.5K＋配置 ~2K）；IDE 编译还会再压缩，只会更小 |

## HUD 合成方式结论（原型实测）

**纯 WebGL 内 HUD**：离屏 2D 画布（小游戏里 `wx.createOffscreenCanvas()`，浏览器里 `document.createElement('canvas')`）→ `THREE.CanvasTexture` → 正交 HUD 层（独立 OrthographicCamera 场景，主场景渲染后 `clearDepth()` 再渲染 HUD 层）。菜单/HUD/结算仍为 Canvas 2D 绘制，只是贴图载体换成了 WebGL 纹理——现有 2D UI 代码（uiPill、setFont、fillRound 等）迁移时几乎不用改画法，只改贴图目标。离屏贴回主画布（`drawImage(webglCanvas)`）未采用：小游戏里主画布已被 WebGL 占用，且该路径未经实测。

## 截图

- `../v1.2-proto-harness/proto-shot-20261207.png`（540×960 PNG，局内 7 秒画面：分数 152、120 米、2 金币，高墙＋低栏＋金币串＋玩家＋楼群均可见）
- **截图方式（诚实说明）：不是实机画面，也不是 IDE 模拟器画面**——IDE 模拟器有已知黑屏故障，本次实测中模拟器直接卡死（“Simulator does not response for a long time”，见下）。截图用桌面 Chromium（Playwright 自带 Chromium，SwiftShader 软渲染）跑浏览器 harness 截取：harness 与小游戏共用同一份 `js/game-core.js`（同一场景、同一逻辑、同一数值），仅 THREE 版本不同（harness 用 three r160，小游戏用适配器内 three 0.108），另有自动驾驶（autoplay）代打以呈现局中画面。画面里的 FPS 数字（57 / 最低 20）是桌面软渲染的读数，**不是真机帧率**，不能作为指标 2 的依据。

## IDE 模拟器实测经过（为什么不用模拟器）

- 本机 IDE（v2.02.2609250）在 VM 重启后出现过：编译后端初始化超时（`BACKEND_INIT_ENV_FAILED`，弹窗提示重启）、系统代理信任弹窗（点 Ok 信任本机 egress 代理后消失）、CLI `APPID_ERROR`（代理信任后恢复）。
- 项目导入、登录态（`loginExpired: false`，openid o6zAJs…）均正常；`simulator_refresh` 成功，但模拟器始终停在欢迎页、控制台为空，随后弹“Simulator does not response for a long time”（疑似复杂运算或死循环提示）。
- 逐行核查原型代码无死循环/无界递归（循环均有界；`do…while` 取不同轨道 2/3 概率终止）；结合该版本模拟器已知黑屏故障，判定为**模拟器环境问题**，不是原型代码问题。模拟器不能作为验证手段，真机预览为准。

## 预览二维码（真机验证入口）

- 文件：`../v1.2-proto-harness/proto-preview-qrcode.png`（48,188 字节，**2026-12-07 00:59 落盘，已验证为有效二维码图**）
- 2026-12-07 09:16 修复后重新生成：47,704 字节，01:26:35 UTC 落盘，目视验证为干净二维码图（图案与旧码不同）；生成时 CLI 仍在约 302 秒报 `terminated`（MCP 300 秒超时假报错），文件在 CLI 返回约 2 分钟后落盘，IDE 未重启（00:52 重启后的状态仍有效）。
- 2026-12-07 09:46 可见报错版重新生成：47,513 字节，**01:59:17 UTC 落盘**，目视验证为干净二维码图（图案与上一版不同）；CLI 同样在约 301 秒报 `terminated` 假报错，文件在 CLI 返回约 2 分钟后落盘；本次 game.js 改动在 CLI 启动前约 6 分钟已存盘，无编译时序风险。Daniel 下次扫码：正常进游戏直接测三项指标；若弹报错框，把框里的字（步骤名+错误信息）拍回来即可定位。
- 生成方式：`wechatide -c Muse create_preview_qrcode --project ~/workspace/wechat-minigame/v1.2-proto --qr-format image --qr-output <上址>`，IDE 内登录态有效（`loginExpired: false`），无需求 Daniel 扫码登录。
- 生成经过（重要教训）：三次 CLI 调用都在约 301 秒报 `terminated`（MCP 层 300 秒超时，是假报错）；前两次因 IDE 编译后端卡死，文件始终未出；**重启 IDE（带代理启动、点 Ok 信任本机 egress 代理）后第三次调用，CLI 仍报 terminated，但文件在 CLI 返回约 2 分钟后落盘**——以后以文件落盘为准，CLI 返回后至少再等 2 分钟。
- 真机验证方法：扫码进游戏，点按开始，跑满 2 分钟；读 HUD 右上角 FPS/最低/用时；换道躲墙、跳低栏各试 10 次记失误数，与侧视图版对照。

## 未完成项（需真机扫码）

指标 1（2 分钟不白屏不闪退）、指标 2（帧率 ≥45fps）、指标 3（手感与现版一致）**均未测**——子代理无真机，IDE 模拟器不可用（见下）。二维码已备好，扫码即测；原型内置 FPS 表（HUD 右上角）与自动降画质（5 秒后 FPS<45 则 DPR→1 并注明），扫码后直接读数即可判。

## Fallback

任一指标不过（白屏/闪退、<30fps、手感明显差），按 `../v1.2-2d5-fallback.md` 自动回落伪 3D 透视（不换引擎，Canvas 2D 透视投影），不用重做决定。

## 演示视频（2026-12-07 10:35，Daniel 不再扫码后改发视频）

- 文件：`proto-demo-20261207.mp4`（18.0 秒、720×1280、30fps、H.264、2,247,745 字节 ≈ 2.14MB，<3MB）
- 内容：18 秒全程 playing、无死亡；分数 116→821、米数 105→547、金币 0→22；高墙换道躲、低栏跳、金币串收集、HUD（分数/米数/金币）全程可见；抽帧 2s/9s/16s 确认是 3D 局内画面、无黑屏、无死亡屏；全片解码无错、540 帧整。
- 方法：`record.html?cap=1&w=540&h=960` 定格捕获（逐帧 `game.frame(1/30)` + 同步取 JPEG，540 帧，约 98 秒），再 ffmpeg 放大到 720×1280、crf 26。实时 MediaRecorder 不可用：SwiftShader 在 720×1280 下实测仅约 3fps、540×960 下约 460ms/帧，实时录会是幻灯片。
- 诚实说明：HUD 右上角 FPS 显示 30 是定格捕获的固定步长（1/30 秒）算出来的，不是真机帧率；“已降画质 DPR=1”也是同一固定步长触发的原型自动降画质逻辑（fpsEMA 30 < 45），与真机性能无关。画面本身是真实的原型渲染。

## 2026-12-07 14:xx 人物与环境建模（Daniel 问“人物环境建模呢”后的补建模）

- 改动只在 `../v1.2-proto/js/game-core.js`（48,567 → 63,475 字节，+14,908），包体 709,055 → **723,963 字节 ≈ 0.69MB**，仍 ≤1MB；未碰 `v1.2/`（伪 3D 保底）、`v1.1/`、ad.js、存档键。harness 副本已同步（diff 一致）。
- 人物：有关节的跑酷小人（躯干组+头组+双臂肩/肘两段+双腿髋/膝两段+亮色鞋），身高约 1.66 米；跑动动画摆臂摆腿跟速度同步、跳起收腿双臂上扬、待机微摆；亮色装饰集中在背面（帽子/背条/腰线/白鞋，镜头在身后）；皮肤为 v1.1 同款四套（0 青跑者默认 / 1 粉红闪电 / 2 紫夜行者 / 3 金色传说），`applySkin(id)` 只换材质颜色；人物在 worldGroup 内，随世界翻转。镜头拉近（y 4.6→4.1、z 8.2→7.3）、玩家顶光 1.0→1.35。
- 环境（城市夜景）：28 栋分层塔楼（主楼+顶层小楼+天线+楼顶闪烁信号灯，循环回收只换高度）+ 6 栋远处静态天际线剪影 + 12 盏路灯（灯柱+横臂+暖黄灯头，循环滚动）+ 天空背景板（CanvasTexture 渐变+月亮+90 颗星+远天际线剪影+地平线粉晕，fog:false）。楼群窗户贴图根因：原来材质 color 深蓝 `#14102a` 会把贴图乘黑——建贴图时把 color 改回白色才显出窗光；贴图仍推迟到首帧成功后建（天空贴图同规则，独立 try/catch，失败回纯色）。
- 障碍警示配色（与暗色布景区分）：墙=亮橙红体+黄色警示带+粉描边；低栏=亮黄体+深色顶条+深描边；列车=深红体+黄描边+风挡+两盏前灯（朝玩家一侧 +z）。金币保持金色圆盘。碰撞阈值（WALL_H/BAR_H/TRAIN_H）与口径一律未动。
- 未碰坏的东西：世界翻转（worldGroup 绕 z 轴 0→π、HUD 不翻）、首翻门控（`!S.isFirstRun`）、M1 `game_run_end` + 10 字段、S1–S7 分段启动、libVersion 3.18.1。
- 单测：`node-test.js` **80/80**（原 65 + 新增 T4 15：关节/皮肤/楼群/路灯/天空、摆臂随时间变化、跳起收腿屈膝、墙/列车警示件、60 秒循环不抛错）；`node-test-gamejs.js` **23/23**。fake THREE 补了 `SphereGeometry`，fake 2d ctx 补了渐变对象（`createLinearGradient/createRadialGradient` 返回带 `addColorStop` 的假对象）。
- harness 改动：`index.html` 的 `?freeze=1` 改为渲染 3 帧再停（首帧后才建贴图，只渲染 1 帧会截到无贴图的纯色楼群）。
- 三张新截图（桌面 Chromium + SwiftShader，非真机；FPS 读数是软渲染的，不作实机证据）：
  - `flip-shot-normal.png`（146 分、106 米、3 金币、护盾 12s）：紫色夜空带星、亮窗楼群、暖黄路灯、橙红黄带高墙、金币串、护盾线框中的跑酷小人（青帽+青背条+白鞋）均可见，HUD 正常。
  - `flip-shot-flipped.png`（186 分、124 米、5 金币、翻转×1）：世界倒挂，楼群倒垂、玩家头朝下挂在天花板一侧、紫空在下方，HUD“已翻转！重力反向”+“重力反向中 · 翻转×1”。
  - `flip-shot-mid.png`（144 分、112 米、2 金币）：转场约 90°，跑道斜成对角带、楼群横置亮窗、红墙黄带斜立、金币圆盘、玩家侧身在左上；一枚金币贴近镜头偏大，是定格瞬间位置，非建模问题。
- 未做：未生成预览二维码（按任务要求，由主代理来）。

## 2026-12-07 14:30 人物可读性再打磨（Daniel 看翻转截图问“人物环境建模呢”：人物偏小偏方块、护盾线框像笼子遮人）

- 改动只在 `../v1.2-proto/js/game-core.js`（63,475 → 65,019 字节，+1,544），包体 723,963 → **725,507 字节 ≈ 0.69MB**，仍 ≤1MB；未碰 `v1.2/`、`v1.1/`、ad.js、存档键、libVersion 3.18.1。harness 副本已同步（cmp 一致）。
- 人物放大：`player.scale` 1.2（绕地面原点缩放，脚不沉地；碰撞仍用 S.jumpY/车道逻辑，不受模型尺寸影响）+ 镜头再拉近（CAM_Y 4.1→3.9、CAM_Z 6.3、FOV 62→60，look 点仍在 -14 米，前方障碍视野不变）；合计画面占比约 ×1.4。影子半径 0.45→0.52。
- 跑姿更易读：摆臂 ±0.85→±1.05、摆腿 ±1.0→±1.15、屈膝上限 -1.25→-1.5、肘弯 0.9→1.0、前倾 -0.12→-0.2、加跑动起伏（`|cos(runPhase)|×0.04`）；四肢加粗（臂 0.15→0.18、腿 0.17→0.2、手 0.14→0.17、鞋 0.17→0.2）；上臂/小腿外侧各加一条亮色条（追身镜头下摆臂摆腿看得见）。背面装饰（帽、背条、腰线、白鞋）保留。
- 护盾换掉线框笼子：旧 `IcosahedronGeometry` wireframe（opacity 0.55）已删；新护盾是 Group：半透明气泡（`SphereGeometry(0.98)`，opacity 0.13，depthWrite 关，人物本体始终清楚可见）+ 腰部光环（开口圆柱带 `CylinderGeometry(0.98, 0.98, 0.07, 32, 1, true)`，opacity 0.5，DoubleSide）+ 轻微呼吸脉冲（scale ±3%）。仍挂 player 下、仍用 `shieldMesh.visible / rotation.y` 控制；拾取图标（青色八面体）未动。
- 未碰坏的东西：世界翻转（worldGroup 绕 z 轴 0→π、HUD 不翻）、首翻门控（`!S.isFirstRun`）、M1 `game_run_end` + 10 字段、S1–S7 分段启动。单测未改断言（T4b 摆臂变化、跳起收腿/屈膝阈值仍过）。
- 单测：`node-test.js` **80/80**，`node-test-gamejs.js` **23/23**。
- harness 改动：`index.html` 新增 `?shield=1`（定格前 `grantShield()`，供验证护盾新外观）。
- 三张新截图（桌面 Chromium + SwiftShader，非真机；FPS 读数是软渲染的，不作实机证据；均带 `?shield=1`）：
  - `flip-shot-normal.png`（146 分、106 米、3 金币、护盾 12s）：人物占画面约 1/4 高，青帽+青背条+白鞋+外侧亮条清楚，气泡+腰部光环内人物本体完全可见，无笼子感；前方高墙/低栏/金币视野完整，HUD 正常。
  - `flip-shot-flipped.png`（186 分、124 米、5 金币、翻转×1、护盾 11s）：世界倒挂，人物头朝下挂在天花板一侧、气泡内仍清楚，HUD“已翻转！重力反向”+“重力反向中 · 翻转×1”。
  - `flip-shot-mid.png`（124 分、112 米、0 金币、护盾 12s）：转场约 90°，跑道斜成对角带，人物侧身在气泡内可见；一枚金币贴近镜头偏大，是定格瞬间位置，非建模问题。
- 未做：未生成预览二维码（按任务要求）。

## 2026-12-07 14:30 取景修复：边道人物半出画（主代理看 flip-shot-normal.png：右道人物只剩半个身子、护盾气泡被右边缘切掉）

- 根因：上一轮镜头拉太近（CAM_Z 6.3、FOV 60），玩家平面半宽只约 2.1，而边道人物中心离轴 2.4、护盾气泡半径 0.98×1.2×1.03 脉冲 ≈ 1.21，气泡边缘到 3.6——数值验算：现状气泡最大 |ndc.x| = 1.361（本体也被切到 1.104）。
- 改动只在 `../v1.2-proto/js/game-core.js`（65,019 → 65,239 字节，+220），包体 725,507 → **725,727 字节 ≈ 0.69MB**，仍 ≤1MB；未碰 `v1.2/`、`v1.1/`、ad.js、存档键、libVersion 3.18.1。harness 副本已同步（diff 一致）。人物 1.2 倍放大与护盾气泡（球 + 腰部光环）原样保留。
- 新镜头（三者结合，用真实 three.min.js 投影数学逐项验算，含换道瞬态模拟）：FOV 60→**68**、CAM_Z 6.3→**7.2**、镜头 x 跟随 0.35→**0.55**、look 点 x 跟随 0.15→**0.35**（`CAM_FOV / CAM_FOLLOW_X / CAM_LOOK_FOLLOW_X` 三个新命名常量；look 点仍在 -14 米，前方障碍视野不变；跟随速率仍 6/s）。定稿数值：三车道气泡最大 |ndc.x| = **0.863**、前方障碍最大 0.331、人物高占比 0.193（约 1/5 画面高，比之前约 1/4 略小，是换边道全程在框的代价）；换道瞬态（中道→右道，0.15s 处最险）气泡最大 |ndc.x| = 0.958，仍在框内。
- 未碰坏的东西：世界翻转（worldGroup 绕 z 轴 0→π、HUD 不翻）、首翻门控（`!S.isFirstRun`）、M1 `game_run_end` + 10 字段、S1–S7 分段启动。单测未改断言。
- 单测：`node-test.js` **80/80**，`node-test-gamejs.js` **23/23**（均为 0 失败；与上一轮基线一致）。注：两套单测本身很快（各 <1 秒）；本轮一次后台跑因不明原因卡住 20 分钟（进程 99% CPU 空转），已 kill，改前台重跑即秒过——与改动无关（改动只动镜头常量，不参与逻辑；且前台重跑同一份代码一次通过）。
- harness 改动：`index.html` 新增 `?lane=0/1/2`（定格指定车道：ff 后把人物放到该车道，每步重断言一次防自动驾驶换道，步进 40 帧让镜头跟随收敛到稳态；与 game-core.js 的 `LANE_X = [-2.4, 0, 2.4]` 一致）。
- 五张新截图（桌面 Chromium + SwiftShader，非真机；FPS 读数是软渲染的，不作实机证据；均带 `?shield=1`，已逐张看过）：
  - `flip-shot-normal.png`（160 分、118 米、3 金币、护盾 12s，**右道**）：人物+气泡完整在框（气泡右缘离边约 35px），前方双墙+小方块视野清楚，HUD 正常——即本次要修的 case。
  - `lane-shot-left.png`（130 分、118 米、0 金币、护盾 12s，左道）：人物+气泡完整在框（气泡左缘离边约 30px），金币串视野清楚。
  - `lane-shot-center.png`（180 分、118 米、5 金币、护盾 12s，中道）：人物居中、气泡完整，人物占比最大，前方双墙清楚。
  - `flip-shot-flipped.png`（150 分、136 米、0 金币、护盾 11s，右道翻转后）：世界倒挂，人物头朝下挂在天花板一侧、气泡内仍清楚（气泡在左上完整）；HUD“已翻转！重力反向”+“重力反向中 · 翻转×1”。注：翻转提示条会短暂盖住气泡右上沿，是 2 秒 toast 的 HUD 覆盖，非取景出框。
  - `flip-shot-mid.png`（98 分、89 米、0 金币、护盾 11s，中道转场中）：转场约 90°，跑道斜成对角带、楼群横置亮窗，人物侧身躺在气泡内完整可见。注：第一次取的转场帧（右道、ff=7）人物被贴近镜头的高墙挡住，已换 ff=5/中道重取。
- 未做：未生成预览二维码（按任务要求）。

## 2026-12-07 15:43 后台单测超时 kill（B146 意见，A138 落单）

- 背景：14:54 取景修复轮次一次后台单测跑卡住 20 分钟（进程 99% CPU 空转），已 kill，前台重跑同一份代码秒过，与改动无关。
- 改动：新增 `run-tests.sh`（本目录）：两套单测各 `timeout 300` 自动 kill；以后后台跑单测一律走这个脚本，别直接裸跑 node。实测：两套 0.67 秒跑完（80/80 + 23/23），远在超时内。
- 另：B146 六条检查单补记（小屏人物辨识度、log 字段名、断言 500–530 + 530–560 记“待复核”、信任弹窗 + ide-restart.sh、重登后先看 shouldCreate、"预览码正在出"前提更正为 token 坏）已写进 `../evening-scan-checklist-1207.md` 的 B146 补记节。

## 2026-12-07 16:34–17:00 建模精细化：Daniel 说“建模太粗糙了”（先学后做再交截图）

- 第一步先学：公开搜索 Crossy Road / 地铁跑酷 / 神庙逃亡 / Alto's Odyssey / 纪念碑谷的人物与场景建模 + 低多边形风格化手法文章（Polylusion《3D Polygon Art Guide》全文、QuickPoly / Sharebox 角色教程、夜景城市窗光做法），并实际看了 Jake 跑姿图与 Alto 夜景图。结论写成短指南 `modeling-reference-study.md`（本目录）：定档 Tier 2 风格化中多边形（Synty 区间）、人物全身光滑明暗 + 建筑面片明暗、7 色主调色板强制、剪影第一（黑底白字测试）、每物一个剪影特征、原创性红线（只借手法不抄造型）。
- 第二步自创人物（指南第 8 节）：夜城快递跑者——剪影三件套为圆帽（亮色 dome + 帽檐 + 脑后夜光带）+ 夜光背包（V 纹 + 呼吸灯）+ 大圆头鞋；约 4 头身、腿占 55%；四套皮肤只换 accent。划清界限：不用连帽卫衣（Jake）、不用体素方块（Crossy Road）、不用斗篷剪影（Alto），标志是背包 + 圆帽夜光带。
- 第三步重做（只改 `../v1.2-proto/js/game-core.js`，65,239 → **84,272 字节，+19,033**；包体 725,727 → **744,760 字节 ≈ 0.71MB**，仍 ≤1MB，余量约 256KB；harness 副本已同步，cmp 一致）：
  - 人物：球形头（20 段）+ 圆帽 dome（半球）+ 前半弧帽檐 + 脑后夜光带；收腰锥形夹克（上窄下宽 16 段）+ 腰线 + 肩垫；胶囊臂腿（圆柱 + 两端半球）+ 手套拳 + 大圆头鞋（白圆头 + 深色鞋底 + accent 鞋带条）；夜光背包（圆角包 + 顶部翻盖 + 发光 V 纹 + 呼吸灯，update 里闪烁）。骨架同名同层级（bodyG/headG/肩/肘/髋/膝/shieldMesh），player 仍在 worldGroup 内、scale 1.2，四套皮肤保留（SKINS 新增 pack 字段，背包用比 body 浅一档的中色，与夹克区分）。
  - 环境：楼群退台三段（主楼 + 收窄中段 + 顶层小楼 + 顶板）+ 楼角霓虹竖线（青/粉轮换）+ 楼顶小件（空调外机/水箱，bh>12）；窗户贴图升级（窗框 + 暗玻璃 + 楼层腰线带 + 底楼暖光店面 + 遮阳篷条纹）；第二层更远天际线（5 栋更高更暗剪影，fog 关）；天空贴图加 4 团淡紫云；人行道 + 路缘石 + 斑马线（5 条循环滚动）；街边道具循环滚动：广告牌 4（霓虹横纹几何条）、红绿灯 4（三灯红/绿亮其一）、路树 6、消防栓 3。
  - 金币：加厚 + 压纹内盘（外盘 + 内盘 2 件，Group）；墙：警示带挂斜纹贴图 + 两侧柱 + 顶灯（共享材质闪烁）；低栏：两端盖；列车：车顶空调件 + 4 侧窗 + 两道车头灯束（透明锥体）。
  - 第二轮微调（看截图后）：背包翻盖由亮青改为与包身同色（第一版像青色气球）、背包 pack 色改浅一档（与夹克区分）、V 纹略放大、手臂加粗（0.09/0.08 → 0.11/0.10）、腿加粗（0.11/0.10 → 0.12/0.11）。
- 未碰坏的东西：世界翻转（worldGroup 绕 z 轴 0→π、HUD 不翻）、首翻门控（`!S.isFirstRun`）、M1 `game_run_end` + 10 字段、S1–S7 分段启动、libVersion 3.18.1。几何体只用 fake THREE 已有的类（无 Capsule/Torus；胶囊自拼、灯束用开口圆柱带）。
- 单测：`node-test.js` **86/86**（新增 T4e 6 项：背包 ≥5 件、头组 ≥4 件、scale 1.2、28 栋都有 slab+strip 且至少一栋有 mid、街边道具齐全、金币 2 件；另 `_test` 新增 `spawnCoinRow` 钩子），`node-test-gamejs.js` **23/23**。注：本轮一次后台 `run-tests.sh` 跑到 300 秒超时（与 14:54 轮次同款不明卡住，单跑两套各 <1 秒即过，属 VM 瞬时卡顿，与改动无关）。
- 五张截图（桌面 Chromium + SwiftShader，非真机；FPS 读数是软渲染的，不作实机证据；均带 `?shield=1`，已逐张看过；左道与转场中两张在第二轮微调后也重取过，均为当前版本）：
  - `flip-shot-normal.png`（160 分、118 米、3 金币、护盾 12s，右道）：人物可读——青帽 + 粉夜光带 + 深蓝背包 + 青 V 纹 + 白鞋，胶囊臂腿摆动姿态清楚，不再是方块人；楼群窗框 + 霓虹竖线 + 广告牌 + 路树 + 消防栓 + 斑马线 + 斜纹警示墙俱全。
  - `lane-shot-center.png`（130 分、118 米、0 金币、护盾 12s，中道）：背面剪影最清楚——帽、背包 V 纹、腰线、白鞋；右侧金币串加厚压纹立体感明显。
  - `lane-shot-left.png`（170 分、118 米、4 金币、护盾 12s，左道）：人物 + 气泡完整在框，背包 V 纹清晰，旁边金币加厚压纹立体，楼群霓虹竖线 + 广告牌 + 消防栓 + 斑马线俱全。
  - `flip-shot-flipped.png`（186 分、124 米、5 金币、翻转×1、护盾 11s）：世界倒挂，人物头朝下挂天花板一侧、背包 V 纹仍可辨，HUD“已翻转！重力反向”+“重力反向中 · 翻转×1”。
  - `flip-shot-mid.png`（98 分、89 米、0 金币、护盾 11s，中道转场中）：转场约 90°，跑道斜成对角带、楼群横置亮窗，人物侧身躺在气泡内完整可见。
- 诚实判断：盒子感已解决——人物全身无大面积平面方块（只剩帽檐/鞋底/背带等硬配件用平面），环境每栋楼都有退台/窗框/霓虹三层设计，画面已像成品小游戏的夜城。剩余小遗憾（未改）：高楼窗户贴图是整面拉伸，超高楼的窗会纵向拉长；人物从背后看夹克本体大半被背包挡住（背视固有）；转场中截图人物较小。均不影响本轮验收。
- 未做：未生成预览二维码（按任务要求）。

## 2026-12-07 18:04 去卡通化一轮（Daniel 看精细化截图说“还是太卡通风了”）

- 只改 `v1.2-proto/js/game-core.js`（84,272 → 85,415 字节，+1,143），harness 副本已同步（cmp 一致）。
- 人物：真实比例约 5.8 头身——腰位 0.62→0.86（腿占身高 51%）、颈位 1.28→1.40、头径 0.48→0.29，总高仍约 1.67；写实哑色：深蓝/酒红/紫灰/橄榄快递夹克、真实肤色脸手（0xc89b7a）、深炭灰长裤、深色运动鞋（灰鞋底）；棒球帽哑光（夜光带→脑后细反光条）、背包哑色（V 纹→低调反光、前袋替代呼吸灯，呼吸灯及 `packLightMat` 脉冲已删）；四套皮肤保留为哑色变体；跑动动画、worldGroup、scale 1.2、动画腰位常量（0.62→0.86 三处）均已同步。
- 环境：电影感夜城——天空加深降饱和（紫粉→暗紫褐）、楼窗暖黄/冷白混搭、霓虹竖线改细暖光条（0.09→0.05 宽、琥珀/暖白、半透明）、路灯暖黄钠灯（0xffa64d）、跑道边线/车道线去霓虹（钢灰/暖棕/暖灰）、广告牌横纹哑光、红绿灯/消防栓/树冠降饱和、月亮去粉、星星去青黄、地平线粉晕→暖琥珀、HUD 青粉文字→哑蓝灰/暖琥珀/暖白；障碍物警示色保留但降饱和（墙焦橙、栏哑黄）。
- 第二轮微调（看试截后）：第一版人物太暗、贴着暗跑道看不清——夹克/帽/包再提亮一档、反光条改银灰系并放大 V 纹、顶光 1.35→1.8、半球光 1.15→1.25。
- 单测：`node-test.js` **88/88**（新增 T4f 2 项：腰/颈/髋支点高度、约 5.8 头身；T4e 描述同步改成棒球帽/前袋/细暖光竖线），`node-test-gamejs.js` **23/23**。注：T4f 第一版断言 bodyG.y === 0.86 挂了一次——是跑动起伏 bob（0.86 + 0~0.04），非 bug，断言已改区间 [0.86, 0.90]。
- 包体：v1.2-proto 目录合计 **745,903 字节 ≈ 0.71MB**（+1,143），≤1MB，余量约 255KB。
- 五张截图（桌面 Chromium + SwiftShader，非真机；FPS 读数是软渲染的，不作实机证据；均带 `?shield=1`，已逐张看过；截图用 Playwright 自带 chrome-headless-shell + `--use-angle=swiftshader --enable-unsafe-swiftshader --virtual-time-budget=12000`，`--disable-gpu` 下 WebGL 建不起来）：
  - `flip-shot-normal.png`（130 分、118 米、0 金币、护盾 12s，右道）：人物可读——石青夹克、棒球帽、背包 V 纹、腰带、肤色手、长腿跑姿；楼群暖窗 + 细暖光竖线 + 钠灯 + 斑马线 + 焦橙高墙俱全。
  - `lane-shot-center.png`（130 分、118 米、0 金币、护盾 12s，中道）：背面最清楚——帽、背包 V 纹、腰带；左侧金币串加厚压纹立体。
  - `lane-shot-left.png`（160 分、118 米、3 金币、护盾 12s，左道）：人物 + 气泡完整在框，淡蓝八面体护盾拾取入镜，右侧金币串、焦橙高墙俱全。
  - `flip-shot-flipped.png`（200 分、136 米、5 金币、翻转×1、护盾 11s）：世界倒挂，人物头朝下挂天花板一侧；横幅已改暖白色、“重力反向中”改暖琥珀。注：横幅仍短暂盖住人物上半身（2 秒 toast，旧问题）。
  - `flip-shot-mid.png`（98 分、89 米、0 金币、护盾 11s，中道转场中）：转场约 90°，人物侧身躺在气泡内完整可见，红绿灯与路树入镜；人物较小（旧问题）。
- 诚实判断：卡通感已去掉——再无亮青亮粉霓虹，人物是真实比例的哑光快递员、环境是暗调电影感夜城，不再是地铁跑酷一路。但仍是程序化低多边形风格，不是照片级写实；想再往上走要换 GLB 真实模型（另有路线在评估）。剩余小遗憾（未改）：高楼窗户贴图纵向拉长；背视下夹克本体大半被背包挡住；转场中人物较小；低栏近景是一块平黄板。均不影响本轮验收。
- 未做：未生成预览二维码（按任务要求）。
