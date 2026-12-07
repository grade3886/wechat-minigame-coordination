# GLB 人物分支验证报告（v1.2-proto-glb）

日期：2026-12-07 · 分支：`~/workspace/wechat-minigame/v1.2-proto-glb/`（原目录 `v1.2-proto/` 未动）
参考图：`~/workspace/wechat-minigame/style-refs/03-未来极简白城.png` · 目标：实机效果 90%

## 结论（先说）

**GLB 人物在分支里跑通了，人物短板基本补上；整体仍不到 90%。**
人物从程序化关节人换成真人模型 + 快递员道具（棒球帽 + 背包），背面看是真人跑姿，
Run 动画、翻转、护盾都跟得上。诚实评估：**人物约 75–80%，环境仍约 60–65%，
整体约 65–70%**。差在环境密度/细节和人物取景大小，不在人物本身。
真机（纹理/FPS/首帧）尚未验证——桌面截图只是 SwiftShader 软渲染。

## 1. 模型来源与大小

| 项 | 值 |
|---|---|
| 模型 | Vinish.dev Casual Man（男，藏青 T 恤、牛仔裤、白球鞋） |
| 来源 | https://models.vinish.dev/people/casual-man.glb |
| 授权 | CC BY 4.0，**需署名**（已写进 game-core.js 头注释；游戏内署名页仍待做） |
| 大小 | **890,320 字节（869KB）**，2026-12-07 实测下载 HTTP 200，1.05s |
| 结构 | glTF 2.0，无扩展；1 网格，9 图元，**13,816 三角面**；1 蒙皮，17 骨骼；动画 Idle / Walk / Run；9 张内嵌 JPEG 贴图 |
| 身高 | 1.608m（Y 0.072–1.680）；运行时 Box3 实测 1.79m，缩放后屏上高 2.0 单位，与程序化人物一致 |
| 朝向 | 模型面朝 +Z，赛道朝 -Z，运行时 group 绕 Y 轴转 π（背面朝相机，正确） |

外置贴图版（真机避坑用）：`casual-man-ext/casual-man-ext.glb` 662,416 字节 + 9 张 JPEG（约 228KB），
总下载量与原版相同，但**不走 `URL.createObjectURL`**（见 §5）。

## 2. 接线（只动分支）

- `js/libs/gltf-loader.js`：r108 GLTFLoader（`registerGLTFLoader(THREE)`），90,294 字节，
  同一文件双环境导出（小游戏 CommonJS + 浏览器 script）。
- `game.js`：S3b 阶段注册 GLTFLoader（失败只记日志，不阻塞启动）；`env.glbUrl`
  默认 Vinish CDN。
- `game-core.js`（255,354 字节，+9,159）：首帧渲染成功后异步加载 GLB；程序化人物做
  首帧占位和加载失败兜底；加载成功后隐藏 6 个程序化部件组（不删除，可回落）；
  AnimationMixer + Run 动画（死亡切 Idle，0.25s 淡入淡出）；lane lean 与翻转留在
  `player` 根节点，GLB 组挂在同一根节点下，逻辑零改动。
- 快递员道具：程序化背包挂 Chest 骨、棒球帽挂 Head 骨（Vinish 模型本身无背包/帽子），
  跟随骨骼动画；任一步失败不影响 GLB 本体。道具在强光下偏浅灰蓝（本想哑色深灰），
  可读、身份明确。
- 未动：世界翻转、首局不翻门控、M1 `game_run_end` + 10 字段、S1–S7、libVersion 3.18.1。

## 3. 测试（全过）

| 套件 | 结果 |
|---|---|
| `node-test.js` | **126 / 126 通过，0 失败**（原 106 + T5 新增 20：无加载器跳过、加载成功、加载失败回落、死亡切 Idle、翻转、默认 URL、道具挂接 T5h） |
| `node-test-gamejs.js` | **34 / 34 通过，0 失败**（原 23 + H/I 新增 11：S3b 注册、首帧后加载、Ready→Run 切片、注册失败不弹框/照常启动） |
| 合计 | **160 / 160** |

运行：`~/workspace/wechat-minigame/v1.2-proto-glb-harness/run-tests.sh`。

## 4. 包体（≤1MB，模型走 CDN 不进包）

| 文件 | 字节 |
|---|---|
| js/libs/threejs-miniprogram.js | 597,409 |
| js/game-core.js | 255,354 |
| js/libs/gltf-loader.js | 90,294 |
| js/libs/weapp-adapter.js | 51,324 |
| game.js | 10,445 |
| 配置（game.json / project.config.json / project.private.config.json） | 2,248 |
| **合计** | **1,007,074 字节（0.96MB）** |
| 1MiB 上限余量 | **41,502 字节（约 4.0%）** |

模型 890,320 字节不进包（CDN 加载）。余量很薄：再加功能就超——需注意。
（另：v1.2「包体增量 ≤300KB 相对 v1.1.0 提交包」规则已被 Three.js 库本身 597,409 字节打破，
待晚上取官方分母后找 Daniel 重谈，与本分支无关。）

## 5. 真机风险（已发现 + 已备缓解）

**原版 GLB 在真机上会整包加载失败（不是缺贴图，是加载直接失败）。**
`gltf-loader.js` 用 `URL.createObjectURL(blob)` 解内嵌贴图；小游戏适配器里
`window.URL` 是空对象 `{}`，`Blob` 也不存在。原版 9 张贴图全内嵌，第一张就抛错，
整个 `loader.load` 失败——程序化兜底会接管（游戏不崩），但 GLB 人物永远出不来。
**缓解已备好**：外置贴图版 `casual-man-ext/`（GLB 662,416 字节 + 9 张 JPEG，
贴图走普通 URL 加载，不碰 `createObjectURL`）。桌面 harness 已验证外置版渲染与
原版**肉眼无差别**（见 §6）。真机上仍需扫码确认。

另：`models.vinish.dev` 只回 `Access-Control-Allow-Origin: https://vinish.dev`；
浏览器跨域 fetch 不通，但小游戏 `wx.request` / `wx.downloadFile` 不走 CORS，
真机路径不受影响。桌面 harness 用本地同源服务绕过。

## 6. 截图（桌面 harness：Playwright chrome-headless-shell + SwiftShader，非真机）

路径：`~/workspace/wechat-minigame/v1.2-proto-glb-harness/`

| 截图 | 内容 | 自看结论 |
|---|---|---|
| `glb-shot-normal.png` | 正常帧（ff=7，护盾） | 真人背面跑姿，藏青 T 恤/牛仔裤/白球鞋，背包+帽子可见，护盾气泡包住人物，HUD 可读 |
| `glb-shot-center.png` | 中道（lane=1） | 同上，中道取景；人物居中，左右障碍对称 |
| `glb-shot-flipped.png` | 翻转帧（flip=1） | 人物倒挂天花板，背包+帽子跟翻转走；「已翻转！重力反向」横幅会遮住人物上半身（横幅短暂出现，小问题） |
| `glb-shot-normal-ext.png` | 正常帧·外置贴图版 | 与原版肉眼无差别——外置贴图路线桌面验证通过 |
| `glb-shot-live.png` | live 探针帧 | 同上 |

四张截图均确认：人物是真人模型非程序化；背面（非脸朝相机）；Run 姿势迈步中；
人物大小与程序化版一致；无黑屏、无灰模（贴图齐全）；AI 环境贴图 6/6 齐全。

## 7. FPS / 首帧（桌面 SwiftShader，仅供参考，非真机证据）

| 指标 | 数值 |
|---|---|
| 首帧渲染耗时 firstFrameMs | 82–109ms（暖机后；冷启动一次 234.7ms） |
| 脚本起 → 首帧呈现 firstFrameAtMs | 132–297ms（冷启动一次 727ms） |
| GLB 加载耗时 loadMs | 暖机 82–195ms；冷启动 1,284ms（本地文件） |
| live 6 秒探针 FPS | EMA 53–62；单帧最低 20（GLB 解析/上传帧）；第一轮曾触发一次自动降级（fpsEMA 44 → DPR 1） |

说明：首帧是程序化占位人物（GLB 首帧后才到，0.1–1.3s 后出现），首帧 ≤3s 目标不受影响。
SwiftShader 是软件渲染，比任何真机 GPU 都慢，**桌面 FPS 不能当真机 ≥45fps 的证据**；
GLB 只加 13,816 三角面 + 蒙皮，理论增量小，但真机帧率仍需晚上扫码实测。

## 8. 诚实差距（对 90%）

- 人物：约 75–80%。真人比例/贴图/跑动动画已到位，快递员身份（帽+包）已补。
  欠：① 道具是程序化几何、偏浅色，无发光 V 纹等品牌感；② 人物在画面中偏小
  （约 15% 帧高，参考图约 1/3——相机距离问题，拉近会牺牲障碍物视野，需取舍）；
  ③ 背面看不到面部细节（设计如此）。
- 环境：仍约 60–65%（未变）。中远景空旷、楼体仍是白盒+贴图、列车本轮截图未入镜。
- 整体：**约 65–70%，不到 90%。** 再往上要靠环境加密/细节 + 人物取景调整，
  不是换人物能解决的。

## 9. 真机验证待办（需 Daniel / 晚上扫码）

1. **CDN 域名白名单 + ICP 备案**：`models.vinish.dev`（或自有 CDN）需进小游戏后台
   request/download 白名单；域名需 ICP 备案。**需 Daniel 办/确认**，无白名单真机拉不到模型。
2. **真机扫码验证**（预览二维码仍被 IDE token 问题卡住，需 Daniel 晚上重新登录扫码）：
   外置贴图版人物是否出现、贴图是否齐全、首帧 ≤3s、连续跑 3 分钟帧率 ≥45fps、
   翻转是否正常、加载失败是否回落程序化人物。
3. **CC BY 署名**：Vinish Casual Man 需在游戏内署名（关于页/致谢），上线前补。
4. **包体余量**：1,007,074 字节，余 41,502 字节；再加功能前先算账。
5. 翻转横幅遮人物上半身：横幅位置/时长可微调（小问题，不拦路）。
