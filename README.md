# AOTC-NG · BlissOS 16.9.7 适配分支

在 **BlissOS 16.9.7（Android 13，x86_64）** 上运行 ARM64 应用的 native bridge 转译层，
基于上游 [AOTC-NG](https://github.com/YHYxxc/AOTC-NG)（GPL-3.0）。

## 定位

- 上游 AOTC-NG 仅在 Android 16 QPR2 / 17 上验证，本分支目标 **Android 13**；
- 把 AOTC-NG（ScarletNX AOT 静态预编译 + JIT 补编）适配到 BlissOS 16.9.7；
- 使用 A13 guest 库（237 个）替代上游 guest 库，并补齐 SELinux 标签（`libaotc.so` 与 `aotc/guest/`）。

## 为什么需要

BlissOS 16.9.7 是 x86_64 的 Android 13，官方不含可用的 ARM64 转译层。
本分支让第三方 arm64 应用（闲鱼 / 红果短剧 / 小红书 / 微软三件套等）在该系统上运行。

## 许可证

**GPL-3.0-or-later**（继承自 AOTC-NG 与 ScarletNX）。
本分支所有修改同样以 GPL-3.0-or-later 分发。

## 上游

- [AOTC-NG](https://github.com/YHYxxc/AOTC-NG)（YHYxxc）
- [ScarletNX](https://github.com/ScarletNX)
