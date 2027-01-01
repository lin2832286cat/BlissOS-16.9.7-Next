# 第三方组件声明

本仓库（BlissOS 16.9.7 Next）的定制脚本与文档采用 GPL-3.0。定制版本基于以下第三方组件，
它们保留各自的许可证：

| 组件 | 许可证 | 用途 | 说明 |
|---|---|---|---|
| BlissOS / Android-x86 | GPL v3 | 系统宿主（16.9.7，Android 13） | 官方 ISO `Bliss-v16.9.7-x86_64-OFFICIAL-gapps-20241011` 为基础 |
| AOSP | Apache-2.0 | 底层系统组件 | BlissOS 继承 |
| Android-Generic Project | GPL-2.0 | 部分系统组件 | BlissOS 引用 |
| Mesa | MIT | GPU 驱动（26.0.8） | 交叉编译 |
| busybox | GPL-2.0 | initrd 用户态工具 | 底座脚本依赖 |
| AIC8800 驱动 | 厂商许可 | WiFi/蓝牙驱动 | 含闭源固件 |
| **libndk_translation** | **Google 专有（闭源）** | ARM 转译引擎（0.2.3） | **仅限个人使用，未获商业许可不得公开/商用分发** |
| libndk_fixer | 见上游 | ARM 转译桥（Slappy826/libndk-fixer 改造） | 包名白名单 + SIGSEGV 拦截 + 32 位透明版 |

## 重要合规提示

- 本仓库**只分发定制脚本与文档**，不含系统镜像与闭源二进制；
- **`libndk_translation`（Native Bridge）是 Google 专有再分发组件**，BlissOS 官方许可页
  （`blissos.org/licensing.html`）明确："Shipping images that include Native Bridge without a
  commercial license from Navotpala Tech is not permitted"；
- 完整 ISO 含 `libndk_translation`，**仅供个人使用，禁止公开/商用分发**。
