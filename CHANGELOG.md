# 磁吸分屏 (SnapDeck) · 内部版本记录 (Changelog)

> 版本规范：采用 `主版本.次版本.修订号-beta.N` + 递增构建号 `BUILD`，由项目根目录 [VERSION](./VERSION) 统一维护，`build.sh` 与 `package_dmg.sh` 自动读取并写入 `Info.plist`。

---

## v1.0.0-beta.8 (Build 8) · 2026-12-16
**定位：彻底消除第三方软件繁忙时菜单栏插件无反应 + 刚体贴合防撕裂**

### 修复（Bug Fixes）
- **根治 Gemini 等应用主线程繁忙时点击菜单栏图标无反应**：
  - `PillAnchorResolver.detectFreeTitleBarX` 遍历标题栏 `AXChildren` 子节点时原未单独设置短超时（macOS 子节点不继承父窗口超时，默认卡 6 秒），现强制每个子节点 40ms 硬超时并严格受 10ms 预算熔断；
  - 悬浮条锚点定位 `resolveAnchorSlot` 与周期巡检 `pruneDeadSessions` 均改为优先走内核级 WindowServer（`CGWindowListCopyWindowInfo`，< 0.5ms 零阻塞），彻底避免被繁忙的前台应用拖死本应用主线程。
- **刚体相对偏移贴合**：同屏拖动或撞屏幕边界时按标准刚体间距驱动兄弟窗口，放宽非边缘尺寸微调误取消。

---

## v1.0.0-beta.7 (Build 7) · 2026-12-15
**定位：彻底根治跨屏拖移 Gemini 时被误判关闭导致整组拖散的顽疾**

### 修复（Bug Fixes）
- **根治 `pruneDeadSessions()` 误杀跨屏/重排中的 Gemini 槽位**：
  - 日志实锤跨屏瞬间 Gemini 客户端 AX 树短暂不可读时，旧版 `pruneDeadSessions()` 立即将其清空为「自由栏位」，导致连体拖移彻底脱钩、甚至整组被误判“所有窗口已关闭”直接销毁；
  - 现新增 3 道防误杀铁闸：① 拖动中及布局/重排后 2.5 秒保护期内跳过清理；② 引入 WindowServer (`CGWindowListCopyWindowInfo`) 存活窗口兜底，只要进程仍有常规窗口绝不误杀；③ 进程存活时需连续 3 次巡检确认无窗才释放槽位，并记录 `[Prune]` 日志。

---

## v1.0.0-beta.6 (Build 6) · 2026-12-15
**定位：拦截 Gemini 拖动中途假 mouseUp 脱钩 + 补充连体拖移诊断日志**

### 修复（Bug Fixes）
- **拦截 `performWindowDrag` 中途伪造 `leftMouseUp`**：在连体拖移期间收到全局 `leftMouseUp` 时校验 HID 物理左键状态，若物理左键仍按住则忽略假松手事件，避免同伴窗口移动几十像素后半路脱钩。
- **补充连体拖移起止日志**：记录开始/结束连体拖移的应用名、触发源与位移差，便于后续极速定位特殊客户端适配问题。

---

## v1.0.0-beta.5 (Build 5) · 2026-12-15
**定位：单拖 Gemini 客户端连体跟手度专项优化**

### 修复（Bug Fixes）
- **修复单拖 Gemini 客户端偶发完全不联动**：
  - `handleMouseDown` 命中活跃分屏组槽位时，若首次 AX 句柄失效自动 `forceRefresh` 并以 WindowServer 实时 `cgFrame` 直接锁定候选，避免落入 35ms 延迟焦点盲区；
  - `handleDragPollTick` 松手检测升级为 HID 底层 `CGEventSource.buttonState(.combinedSessionState, button: .left)`，杜绝 `performWindowDrag` 期间 `NSEvent.pressedMouseButtons` 偶发闪 0 提前脱手。
- **修复单拖 Gemini 时同伴窗口慢半拍/一顿一顿**：进入 `.linkedGroupMove` 后记录鼠标相对窗口抓手偏移（`grabOffsetAX`），当 `CGWindowBounds` 更新滞后超过 `6pt` 时，直接以 120Hz 实时鼠标坐标预测驱动兄弟窗口同步移动，实现丝滑跟手。

---

## v1.0.0-beta.4 (Build 4) · 2026-12-15
**定位：深色模式浅色桌面透底发灰修复**

### 修复（Bug Fixes）
- **修复引导窗与浮层在浅色桌面/白色窗口上深色底板透底发灰**：将 `OnboardingGuideWindowController` 与 `PrismMotionOverlay` 的着色层（`surfaceTint`）从 `NSVisualEffectView` 底层移至上层叠加（与主面板 `PrismSurfaceContainer` 一致），彻底解决浅色背景下深色主题变灰、副标题与分区标题对比度不足的问题。

---

## v1.0.0-beta.3 (Build 3) · 2026-12-15
**定位：macOS 14 兼容热修复 + 场景化一键诊断**

### 修复（Bug Fixes）
- **修复 macOS 14.3（Sonoma）启动瞬间 `trace trap` 闪退**：`VisualLayoutCanvasView.layout()` 原直接调用 `rebuildSlotViews()` 执行 `removeFromSuperview()`，在 macOS 14 `NSDisplayCycle` 下会触发 `_postWindowNeedsUpdateConstraintsUnlessPostingDisabled` 异常；现改为仅尺寸变更时通过主队列异步防抖重建，并核查全工程其余 7 处 `layout()` 均无视图层级修改。
- **加固全工程 CoreGraphics / AppKit 跨版本断言防护**：
  - 全工程 4 处 `CGPath(roundedRect:)` 与按钮 `draw(_:)` 增加尺寸校验及圆角半径安全夹紧（防 `2 * r > width/height` 异常）；
  - 动态色读取 `alphaComponent` 前统一转 `.sRGB` 色彩空间；
  - 引导窗 `NSScrollView` 文档视图补齐 `contentView` 的 `top/leading/width` 约束，`CATextLayer.font` 显式转为 `CTFont`；
  - 默认示例预设构建改用去重字典构造，避免重复 Bundle ID 触发异常。
- **外发包改用 `MacOSX14.5.sdk` 编译**：消除高版本 SDK 行为分支差异，更好兼容 macOS 13/14/15/26。

### 新增（Features）
- **软件内「一键复制诊断报告」**：设置页「数据与维护 → 问题排查与诊断」区分问题场景：
  - 分屏异常 / 快捷键失灵 / 窗口错位 → 点「复制诊断报告」（自动汇总系统版本、芯片架构、权限、台前调度、屏幕分辨率、最近 40 行日志与最新 `.ips` 崩溃 `asi`/调用栈到剪贴板）；
  - 查看完整明细 → 点「打开日志文件」。
- **安装包内新增 `打不开点我诊断.command`**：双击自动清理微信下载隔离属性、抓取系统版本与最新崩溃原因/堆栈并自动复制到剪贴板，同步更新 `内测安装说明.txt` 为“对号入座”场景指引。
- **启动兜底异常落盘**：接入 `NSSetUncaughtExceptionHandler`，捕获到未处理 Objective-C 异常时自动写入 `SnapDeck.log`。

---

## v1.0.0-beta.2 (Build 2) · 2026-12-15
**定位：外发通用包签名隔离与启动日志增强**

### 修复与调整
- **外发 DMG 签名隔离**：`package_dmg.sh` 由私有本机证书改为标准 `codesign --force --deep --sign -`（Ad-Hoc），避免他机缺少私有根证书链触发异常；本地开发 `build.sh` 保持固定证书 `PrismTile Local Signer`。
- **首行启动初始化日志**：`applicationDidFinishLaunching` 首行记录系统版本、Bundle 路径、辅助功能授权状态与引导完成状态。
- **外部拖入替换防误触**：新增三档设置（默认「按住 Option (⌥) 拖入替换」、直接拖入替换、关闭）；新增 `isTargetSlotExposedForDrop` 阻止下层被遮挡分屏组穿透误吸；新增 `pruneDeadSessions` 自动清理失效空会话。

---

## v1.0.0-beta.1 (Build 1) · 2026-12-14 ~ 2026-12-15
**定位：品牌独立（SnapDeck / 磁吸分屏）与首个好友内测通用包**

### 核心里程碑
- **品牌与工程彻底独立**：目录、Bundle ID（`com.snapdeck.app`）、配置/日志/缓存目录全面迁至 `SnapDeck`，支持首次从旧 `PrismTile` 配置自动平滑迁移。
- **视觉精修与双窗动态磁吸图标**：「石墨暗夜」与「云雾晨白」双主题对比度精调、卡片降噪、菜单栏重绘双窗磁吸图标与 `0.22s` 吸合/弹回动效。
- **6 道极限场景安全护栏**：6 栏硬上限（5~6 栏强制 `3×2` 网格）、预设名 32 字上限、比例 `20%~80%`、竖屏 2~3 栏自动上下堆叠、2 栏最小宽度让步（WPS/浏览器等）、拔屏防飞屏还原且动效落点对齐、缺软件跳过提示与热同步补齐、小屏窗口高度自适应、台前调度提醒。
- **轻量体验优化**：微信/QQ/飞书/钉钉/Telegram/Slack/Discord 加入多窗口标题匹配白名单；新增系统保留热键冲突提示；修复组内互换触发“需要同步预设”误判。
- **通用架构打包脚本**：新增 `package_dmg.sh`，交叉编译 `arm64 + x86_64` 双架构并用 `lipo` 合成通用二进制。
