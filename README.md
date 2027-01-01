# 一加计算器彩蛋 · ColorOS 17

在一加计算器输入 `1+`，再按 `=`，即可触发 Never Settle 彩蛋。

## 要求

- 一加系统计算器 `com.coloros.calculator`：**17.2.14 / 17.2.16 / 17.3.2 / 17.4.4**。17.4.4 需要模块 0.4.0。其他计算器版本暂不启用彩蛋。
- Android API 30 及以上，使用支持 **现代 libxposed API 101–102** 的 LSPosed 或兼容框架。

## 安装

1. 从 [Releases](https://github.com/Xposed-Modules-Repo/io.github.cheng343.calculator.easteregg/releases) 下载 APK。0.3.0 用户可以直接覆盖安装 0.4.0。
2. 在框架管理器启用“一加计算器彩蛋”，作用域勾选计算器 `com.coloros.calculator`。
3. 完全关闭计算器再打开。若框架要求重启，请按提示操作。
4. 输入 `1+`，再按 `=`。输入栏会立即清空并开始播放动画。播放结束后，按任意计算器按键即可退出彩蛋并继续输入。

## 功能

- 根据旧版计算器 **16.4.2** 的实现恢复入场、背景变化、播放和退出流程。
- 按系统条件选择经典或 OOS16 分支及深浅色资源。
- 模块自带三份动画 JSON，使用独立 Lottie 渲染，仅在模块副本不可用时回退到计算器内置资源。
- 播放期间屏蔽计算器按键，结束后恢复输入。

## 隐藏桌面图标

打开本模块，勾选 **隐藏桌面图标**。隐藏后可从 LSPosed 模块页面打开设置，取消勾选即可恢复。

若仍显示图标，请关闭 LSPosed 设置中的 **强制显示桌面图标**。若框架提供“允许隐藏桌面图标”，则应开启。

## 版本 0.4.0

修复系统计算器升级到 **17.4.4** 后 `1+=` 无反应的问题，更新根视图定位和清除输入的调用方式。已在 ColorOS 17、计算器 17.4.4、现代 API 102 环境真机确认彩蛋可触发。保留前三个版本的适配，旧版映射已通过模拟测试。

## 版本 0.3.0

适配计算器 **17.3.2**，更新根视图和清除输入的映射，已在该版本真机验证。

## 版本 0.2.0

适配 **17.2.16**，继续支持 17.2.14。由于 17.2.16 删除了 Never Settle 资源，模块自带与 16.4.2 / 17.2.14 逐字节相同的三份 JSON。改用平台 API 判断动画分支，不再依赖已删除的 `c3.i1.H0()`。按下 `=` 时立即清空输入栏，不再等待动画解析完成。

## 版本 0.1.0

首次正式发布，提供彩蛋与图标隐藏选项。使用 R8、资源裁剪和 DEX 压缩，将此前约 7.71 MB 的调试包缩减至 411,295 字节。

## 构建与验证

GitHub Actions 分别使用现代 API 101、102 编译，并执行 release lint、签名和模块元数据检查。API 101 框架环境仍待真机验证。

## 反馈

请在[问题反馈](https://github.com/cheng343/oneplus-calculator-easter-egg/issues)提供计算器、系统和框架版本及复现步骤。可附 `OnePlusEasterEgg` 日志和录屏。模块不记录计算表达式。

## 第三方组件

[Lottie Android 6.7.1](https://github.com/airbnb/lottie-android) · [libxposed API](https://central.sonatype.com/artifact/io.github.libxposed/api/102.0.0) · [第三方许可](https://github.com/Xposed-Modules-Repo/io.github.cheng343.calculator.easteregg/blob/main/THIRD_PARTY_NOTICES.txt)

## 源码

[完整 Android 工程和 GitHub Actions](https://github.com/cheng343/oneplus-calculator-easter-egg)

---

Type `1+`, then press `=` in the OnePlus calculator. Supported versions: **17.2.14 / 17.2.16 / 17.3.2 / 17.4.4**. Enable the module for `com.coloros.calculator` in a modern libxposed API 101–102 framework and restart the calculator. The launcher icon can be restored from the module settings in LSPosed. Version 0.4.0 was tested on Calculator 17.4.4 with API 102. API 101 on-device validation is pending.
