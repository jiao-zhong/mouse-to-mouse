# Mouse to Mouse / 鼠标变鼠器

**English** — *Mouse to Mouse* turns the Windows cursor into a grey mouse, with an orange kitten forever chasing behind it. Free Windows desktop toy, single-file installer, no dependencies, system tray menu, Windows 7–11.

- **Two interaction modes**: *pounce* (the kitten chases, crouches, then swipes — claw marks, the mouse tips over) and *gentle* (the kitten only follows and naps beside the cursor).
- **Download v1.2.0**: <https://github.com/jiao-zhong/mouse-to-mouse/releases/tag/v1.2.0>
- **Install**: run the installer (silent switch `/S`). Files go to `%LOCALAPPDATA%\Programs\鼠标变鼠器`; the pet script goes to `%LOCALAPPDATA%\MouseCatPet`. Uninstall with `卸载.exe /S`.
- **Requirements**: Windows 7+ x64. No .NET download needed, no admin rights, no service, no network access.
- **Pro (optional)**: one-time purchase, unlocks five coat colours, custom sprite, four sliders and idle stroll. Free version stays free forever.

---

# 鼠标变鼠器

一只灰色小老鼠代替你的鼠标指针，身后总有一只追不上的小橘猫。桌面上的小工具，装上就有猫。

## 下载

最新版 **v1.2.0**（Windows 7 / 10 / 11，64 位）：

**安装版（推荐）**：[⬇ MouseToMouse_Setup_1.2.0.exe](https://github.com/jiao-zhong/mouse-to-mouse/releases/download/v1.2.0/MouseToMouse_Setup_1.2.0.exe)

- 文件大小：2,100,224 字节
- SHA256：`E5129615D90C06E58CF76367A8B191D8FDA4863E6F0FB71752D488F7A04830CE`

**便携版（解压即用）**：[⬇ MouseToMousePortable_1.2.0.zip](https://github.com/jiao-zhong/mouse-to-mouse/releases/download/v1.2.0/MouseToMousePortable_1.2.0.zip)

- 文件大小：1,326,623 字节
- SHA256：`40F32F74651BAACB72F27E256FD8873684748836988479CF0786D083FFCC2F48`

备用下载：

- Gitee Release：<https://gitee.com/jiaozhong/mouse-to-mouse/releases/tag/v1.2.0>
- AtomGit 发行版：<https://gitcode.com/gcw_Hne6A2K0/mouse-to-mouse/releases/tag/v1.2.0>
- Scoop（自建桶）：`scoop bucket add jiaozhong https://gitee.com/jiaozhong/scoop-bucket` 然后 `scoop install mousetomouse`

## 它是什么

把系统鼠标指针换成一只灰色小老鼠；鼠标一动，橘猫就从后面追上来，鼠标停下它就伏地蓄力，再动就扑上来挥爪。不挡图标，不抢焦点，只在屏幕最上层画一层透明动画，全屏游戏时自动隐身。

## 功能（免费版）

- **灰鼠光标**：圆胖灰鼠造型，拖尾跟随，比系统箭头更好找
- **互动方式二选一**：主界面和托盘都能切换，改完立刻生效
  - 捕食模式：鼠标停稳后猫扑上来挠老鼠，带爪痕、老鼠倒地与血泊
  - 温和模式：猫只跟着跑，鼠标一停就趴旁边睡，不扑不挠
- **爪痕特效**：单次挥爪，三道白色抓痕渐隐
- **猫的日常**：扑空后趴下打盹，隔一阵子自己醒
- **纯本地运行**：不联网、不上传任何数据、不需要管理员权限

## Pro 版（一次性买断）

免费版永久免费，Pro 只是把「好看」和「好玩」的部分打开，不是订阅制：

- **五种毛色**：橘、黑、白、灰、奶咖，全部本地生成，不联网
- **自定义形象**：导入自己的 PNG 当猫
- **四个滑条**：体型 / 跟随距离 / 速度 / 不透明度
- **屏保散步**：鼠标长时间不动，猫自己起来溜达，一碰鼠标立刻回来追

激活方式：打开 设置 → 关于，复制 16 位机器码，发到作者私信换激活码；离线校验，永久有效，一人一码。

正式价 ¥12，首发 ¥6（限量）。

👉 **获取 Pro / 支持作者**：<https://afdian.com/a/mousetomouse>

## 安装

1. 下载 `MouseToMouse_Setup_1.2.0.exe`
2. 双击安装，默认装到 `%LOCALAPPDATA%\Programs\鼠标变鼠器`，不需要管理员权限
3. 装完自动启动，托盘图标可退出 / 开机自启

静默安装（批量部署用）：

```powershell
MouseToMouse_Setup_1.2.0.exe /S
```

卸载：运行安装目录下的 `卸载.exe`，或「设置 → 应用」里卸载。

## 系统要求

- Windows 7 / 10 / 11（64 位）
- 无需额外 .NET 运行时
- 屏幕分辨率 1280×720 以上体验更佳

## 版本历史

### v1.2.0
- 新增 Pro 版：五种毛色、自定义形象、体型/距离/速度/透明度滑条、屏保散步
- 修复：同一桌面偶发出现两只猫（改为全局单实例锁并自动清理残留进程）
- 修复：猫追到光标后原地抖动（身距固定 90 像素）
- 修复：闲置散步分支不触发

### v1.1.9
- 修复：程序运行中覆盖安装会静默失败（安装前先结束旧进程）
- 版本号统一到 1.1.9（界面、注册表、安装向导）

### v1.1.8
- 修复：两只猫、追到光标后抖动（单实例锁 + 身距固定）
- 安装界面与注册表版本标签修正

### v1.1.6
- 修复：其他程序抢占置顶时猫被压到后面看不见（每 0.5 秒拉回最上层）

### v1.1.5
- 新增「互动方式」二选一：捕食模式 / 温和模式

### v1.1.4
- 新增扑击爪痕特效、老鼠倒地血迹、猫睡姿动画

### v1.0
- 首个版本：灰鼠光标 + 橘猫桌宠
