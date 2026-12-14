# 鼠标变鼠器

一只灰色小老鼠代替你的鼠标指针，身后总有一只追不上的小橘猫。桌面上的小工具，装上就有猫。

## 下载

最新版 **v1.1.4**（Windows 10 / 11，64 位）：

**[⬇ MouseToMouse_Setup_1.1.4.exe](https://gitee.com/jiaozhong/mouse-to-mouse/releases/download/v1.1.4/MouseToMouse_Setup_1.1.4.exe)**

- 文件大小：1,473,024 字节
- SHA256：`636D0C5B17F2FC395C506E15CA4362DF9CD6736FA8CB19A1EAD07001A37C1564`

备用下载：

- GitHub Release：<https://github.com/jiao-zhong/mouse-to-mouse/releases/tag/v1.1.4>
- AtomGit 发行版：<https://gitcode.com/gcw_Hne6A2K0/mouse-to-mouse/releases>

## 它是什么

把系统鼠标指针换成一只灰色小老鼠；鼠标一动，橘猫就从后面追上来，鼠标停下它就伏地蓄力，再动就扑上来挥爪，挨了爪子的小老鼠翻倒、留一道血迹，猫也跟着趴下睡一会儿。

不占桌面，不挡图标，不抢焦点，只在屏幕最上层画一层透明动画。

## 功能

- **灰鼠光标**：圆胖灰鼠造型，拖尾跟随，比系统箭头更好找
- **追猎动画**：移动 → 猫追 → 停下伏地 → 挥爪 → 老鼠倒地
- **爪痕特效**：单次挥爪，三道白色抓痕渐隐
- **猫的日常**：扑空后趴下打盹，隔一阵子自己醒
- **纯本地运行**：不联网、不上传任何数据

## 安装

1. 下载 `MouseToMouse_Setup_1.1.4.exe`
2. 双击安装，默认装到 `%LOCALAPPDATA%\Programs\鼠标变鼠器`，不需要管理员权限
3. 装完自动启动，托盘图标可退出 / 开机自启

静默安装（批量部署用）：

```powershell
MouseToMouse_Setup_1.1.4.exe /S
```

卸载：运行安装目录下的 `卸载.exe`，或「设置 → 应用」里卸载。

## 系统要求

- Windows 10 / 11（64 位）
- .NET Framework 4.0 及以上（Win10 自带）
- 屏幕分辨率 1280×720 以上体验更佳

## 赞助

软件免费，没有广告，也不会加内购。如果这只猫让你笑了一下，可以请作者喝杯茶，完全自愿。

<p align="center">
  <img src="assets/donate-wechat.png" alt="微信赞赏码" width="360">
</p>

## 版本历史

### v1.1.4
- 新增扑击爪痕特效
- 新增老鼠倒地血迹表现
- 新增猫睡姿动画

### v1.1.x
- 追猎动作节奏调整，停下后伏地蓄力
- 光标跟随与拖尾优化

### v1.0
- 首个版本：灰鼠光标 + 橘猫桌宠