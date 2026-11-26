# ShortcutInput

[![Qt](https://img.shields.io/badge/Qt-5.15%20%7C%206.8-41CD52?logo=qt&logoColor=white)](https://www.qt.io/)
[![C++](https://img.shields.io/badge/C%2B%2B-17-00599C?logo=cplusplus&logoColor=white)](https://isocpp.org/)
![Platform](https://img.shields.io/badge/platform-Windows%20%7C%20macOS%20%7C%20Linux-4B5563)
[![License](https://img.shields.io/badge/license-MIT-3DA639?logo=opensourceinitiative&logoColor=white)](LICENSE)

**English** | [简体中文](README.zh_CN.md)

Two ways to build a shortcut/hotkey input box with plain Qt Widgets — one derived from `QKeySequenceEdit`, one from `QLineEdit` — packaged as a runnable comparison demo. Cross-platform, no third-party dependency.

<img src="https://fastly.jsdelivr.net/gh/XMuli/xmuliPic@pic/2024/202409211232700.png" width="50%"/>

## What you get

- **`XKeySequenceEdit`** — a thin `QKeySequenceEdit` subclass that accepts exactly one key combination, emits `sigKeySeqChanged`, and fixes the upstream annoyance where re-pressing the same combination blanks the field; `Delete` / `Backspace` clears it.
- **`ShortcutLineEdit`** — a read-only, centre-aligned `QLineEdit` that renders `Press shortcut` as a placeholder and captures `keyPressEvent` directly: modifier-only presses are ignored, the sequence is displayed with `QKeySequence::NativeText`, `Delete` / `Backspace` clears it, and `keySequenceChanged` is emitted on every change.
- **PrintScreen support on Windows** — Windows reserves <kbd>PrtSc</kbd> for the system snipping tool, so Qt never receives it. The widget installs a `WH_KEYBOARD_LL` hook (only while an instance has focus, released in the destructor) and turns `VK_SNAPSHOT` into `Qt::Key_Print`.
- **Side-by-side demo** — the example window puts `XKeySequenceEdit`, the stock `QKeySequenceEdit`, three `ShortcutLineEdit` instances and a plain `QLineEdit` next to each other, so the behavioural differences are easy to compare.
- **Portable** — everything except the PrintScreen hook is plain Qt, guarded by `Q_OS_WIN`; the same widgets build on macOS and Linux.

## Build

Requirements: CMake ≥ 3.16, Qt 5.15 or Qt 6.8 (Widgets), a C++17 compiler.

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build -j
./build/ShortcutInput          # bin/ShortcutInput.exe on Windows
```

## Usage

Drop `shortcutlineedit.h/.cpp` or `xkeysequenceedit.h/.cpp` into your project, then:

```cpp
auto edit = new ShortcutLineEdit(this);
connect(edit, &ShortcutLineEdit::keySequenceChanged, this, [](const QKeySequence &seq) {
    // ... react to the new shortcut
});
```

## Links

- Also used by **Sunny Capturer**: [sunny.xmuli.tech](https://sunny.xmuli.tech)
- Related project: [AcrylicWindow](https://github.com/SunnyCapturer/AcrylicWindow) — frosted-glass Qt windows

## License

[MIT](LICENSE) © 2023-2025 Wengeng Zhang
