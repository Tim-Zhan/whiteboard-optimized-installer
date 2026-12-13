# Whiteboard 优化版 一键安装

基于官方 **Microsoft Whiteboard 20.11214.5532.0**（x64 / UWP）重打包的一键安装程序。

## 下载

[`dist/Whiteboard优化版-一键安装.exe`](dist/Whiteboard优化版-一键安装.exe) — 53 MB，单文件，安装内容已内嵌，不用解压。

## 安装

1. 双击 exe（会弹 UAC，需要管理员）；
2. 菜单选 **1 全部安装**，或 **2 只装 Whiteboard 优化版**；
3. 装完在开始菜单搜索 “Whiteboard Optimized” 或 “Whiteboard”。

## 安装器做了什么

- 信任重打包证书 `WhiteboardRepack.cer`（本机 受信任人），打开旁加载；
- 备份并卸载已有的 `Microsoft.Whiteboard`（同一包身份不能共存），装完自动把 `LocalState` 还原回去；
- 安装优化包：leveldb 写缓冲/块大小/文件上限调优、关闭遥测上报、`MaxVersionTested` 提到 10.0.22621.0、显示名改为 Whiteboard Optimized；
- 写性能配置：GPU 偏好、DWM `OverlayTestMode=5`、关闭电源节流、`WhiteboardWRT.exe` 进程优先级、高性能电源方案 — **重启一次后生效**。

## 要求与注意

- Windows 10 1809 (17763) 及以上，x64。
- 依赖 `Microsoft.VCLibs.140.00`、`Microsoft.NET.Native.Framework.2.2`、`Microsoft.NET.Native.Runtime.2.2`，一般已随其它商店应用存在。
- 这是个人用途的重打包，**不是微软官方发布**；包身份仍是官方的，因此会顶掉商店版。
- 白板数据在 `%LOCALAPPDATA%\Packages\Microsoft.Whiteboard_8wekyb3d8bbwe\LocalState`，安装前的备份在 `%LOCALAPPDATA%\Whiteboard-Backup-<时间戳>`。
- 想换回商店版：卸载本包 → 商店重装 → 把备份目录内容拷回 `LocalState`。

## 结构

```
dist/Whiteboard优化版-一键安装.exe   安装程序（单文件）
```
