# 快速开始

## 环境要求

- Linux + Wayland 合成器（支持 wlr-layer-shell）：niri / sway / Hyprland / river 等
- PipeWire 音频（用于监听系统输出）
- Rust 1.86+（构建）

## 安装

```bash
git clone https://github.com/MEKCCK/pulse-ring.git
cd pulse-ring
cargo build --release
# 安装到 PATH
cp target/release/pulse-ring ~/.local/bin/
```

## 运行

```bash
pulse-ring
```

首次运行会自动读取 `~/.config/pulse-ring/pulse-ring.qml`（缺失时用内置默认值）。

## 退出

```bash
pkill pulse-ring
```

## niri 自启动

在 `~/.config/niri/config.kdl` 添加：

```kdl
// 等壁纸服务就绪后再启动
spawn-sh-at-startup "sleep 3 && pulse-ring"
```

## 音频说明

程序自动通过 `pactl` 解析默认输出（sink）的 monitor 并设置 `PIPEWIRE_NODE`，捕获实际播放的声音。如果无法捕获，会退化为"空闲呼吸"模式（`idleBreathe` 配置可调）。

## 配置文件位置

| 文件 | 说明 |
|---|---|
| `~/.config/pulse-ring/pulse-ring.qml` | 主配置（QML 语法） |
| `~/.config/pulse-ring/pulse-ring.lua` | 可选 Lua 脚本 |
| `PULSE_RING_CONFIG` 环境变量 | 指定其他 QML 配置路径 |
