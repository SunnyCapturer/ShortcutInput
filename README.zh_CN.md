# ShortcutInput

[![Qt](https://img.shields.io/badge/Qt-5.15%20%7C%206.8-41CD52?logo=qt&logoColor=white)](https://www.qt.io/)
[![C++](https://img.shields.io/badge/C%2B%2B-17-00599C?logo=cplusplus&logoColor=white)](https://isocpp.org/)
![Platform](https://img.shields.io/badge/platform-Windows%20%7C%20macOS%20%7C%20Linux-4B5563)
[![License](https://img.shields.io/badge/license-MIT-3DA639?logo=opensourceinitiative&logoColor=white)](LICENSE)

[English](README.md) | **简体中文**

用纯 Qt Widgets 实现快捷键输入框的两种方法（分别派生自 `QKeySequenceEdit` 与 `QLineEdit`），并附一个可直接运行的对比示例。跨平台，无第三方依赖。

<img src="https://fastly.jsdelivr.net/gh/XMuli/xmuliPic@pic/2024/202409211232700.png" width="50%"/>

## 内容组成

- **`XKeySequenceEdit`** — `QKeySequenceEdit` 的轻量子类：只接受一个键组合，变更时发出 `sigKeySeqChanged`；同时修掉了按下相同组合后编辑框变空白的上游问题，`Delete` / `Backspace` 用于清空。
- **`ShortcutLineEdit`** — 只读、居中的 `QLineEdit`，占位文字为 `Press shortcut`，直接接管 `keyPressEvent`：单独按下修饰键不记录，按 `QKeySequence::NativeText` 显示，`Delete` / `Backspace` 清空，每次变化发出 `keySequenceChanged`。
- **Windows 下的 PrintScreen** — 系统把 <kbd>PrtSc</kbd> 留给了自带截图工具，Qt 收不到该按键；控件在获得焦点时安装 `WH_KEYBOARD_LL` 底层键盘钩子（析构时释放），把 `VK_SNAPSHOT` 转成 `Qt::Key_Print`。
- **同窗对比示例** — 示例窗口并排放置 `XKeySequenceEdit`、原生 `QKeySequenceEdit`、三个 `ShortcutLineEdit` 与一个普通 `QLineEdit`，行为差异一目了然。
- **可移植** — 除 PrintScreen 钩子外全部是纯 Qt 代码，且以 `Q_OS_WIN` 隔离，同样可在 macOS 与 Linux 上编译。

## 构建

依赖：CMake ≥ 3.16、Qt 5.15 或 Qt 6.8（Widgets）、支持 C++17 的编译器。

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build -j
./build/ShortcutInput          # Windows 下为 bin/ShortcutInput.exe
```

## 使用

把 `shortcutlineedit.h/.cpp` 或 `xkeysequenceedit.h/.cpp` 复制进工程即可：

```cpp
auto edit = new ShortcutLineEdit(this);
connect(edit, &ShortcutLineEdit::keySequenceChanged, this, [](const QKeySequence &seq) {
    // ... 处理新的快捷键
});
```

## 相关链接

- 同样用于 **Sunny Capturer**：[sunny.xmuli.tech](https://sunny.xmuli.tech)
- 相关项目：[AcrylicWindow](https://github.com/SunnyCapturer/AcrylicWindow) — Qt 窗口透明磨砂

## 许可

[MIT](LICENSE) © 2023-2025 Wengeng Zhang
