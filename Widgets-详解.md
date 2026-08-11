# Widgets 详解

Widget 系统允许在壁纸层上自由放置多种元素，最多 32 个。每个 widget 有独立的**位置/大小/透明度/旋转**。

## 通用属性

```qml
widgets: [
    Widget {
        type: "clock"       // 类型（见下）
        x: 0.5              // 位置：屏幕比例 (0.5=中心, 0=左/上, 1=右/下)
        y: 0.5
        size: 0.12          // 大小（含义因类型而异）
        alpha: 0.95         // 透明度 0~1
        rotate: 0.0         // 旋转（度）
    }
]
```

## 类型一览

| type | 说明 | size 含义 | 特有属性 |
|---|---|---|---|
| `clock` | 数字时钟（时间+日期） | 宽度占短边比例 | `fontSize`, `color` |
| `analog` | 指针式时钟 | 直径占短边比例 | `color`(指针), `tickCount`, `dialBorder` |
| `image` | 静态图片 | 宽度占短边比例 | `source` |
| `ring` | 独立圆环 | 缩放倍数 | 全部形状属性（见下） |
| `bars` | 条形频谱 | 总宽度占短边比例 | `bars`, `barHeight`, `barGap`, `mirror`, `bandMode` |
| `cover` | 专辑封面 | 宽度占短边比例 | `color`(包边), `borderWidth`, `coverGrowth`, `bandMode` |

## 数字时钟

```qml
Widget {
    type: "clock"; x: 0.5; y: 0.5
    fontSize: 52        // 字号（3x 超采样渲染，边缘锐利）
    color: "#EADDFF"    // 文字颜色
}
```

显示两行：`HH:MM` + `MM-DD`（系统本地时区）。

## 指针时钟

```qml
Widget {
    type: "analog"; x: 0.22; y: 0.5; size: 0.24
    color: "#EADDFF"    // 指针/刻度/边框颜色
    tickCount: 12       // 刻度数
    dialBorder: 0.004   // 表盘边框宽度
}
```

纯矢量 SDF 渲染（刻度/指针全抗锯齿），秒针为红色细针。

## 图片

```qml
Widget {
    type: "image"; x: 0.12; y: 0.12; size: 0.18
    source: "~/Pictures/logo.png"   // PNG/JPEG，自动缩放适配图集槽位
}
```

## 独立圆环

每个 ring widget 完全独立，不共享全局样式：

```qml
Widget {
    type: "ring"; x: 0.25; y: 0.7; size: 0.55; alpha: 0.8
    shape: "square"          // 独立形状
    colorMode: "solid"       // 独立配色
    color: "#4CAF50"
    ringWidth: 4
    baseRadius: 0.16
    growth: 0.12
    dashCount: 8             // 虚线
    dashRatio: 0.6
    haloStrength: 0.1
    bandMode: "bass"         // 频段响应（见下）
}
```

### bandMode（频段响应）

| 值 | 效果 |
|---|---|
| `"full"` | 全频段按角度映射（默认） |
| `"bass"` | 只响应低频（鼓点） |
| `"mid"` | 中频 |
| `"treble"` | 只响应高频（高音） |
| `"energy"` | 整体能量均匀呼吸（功率表式） |

## 条形频谱

```qml
Widget {
    type: "bars"; x: 0.5; y: 0.9
    size: 0.6           // 总宽度
    bars: 40            // 条数 2~64
    barHeight: 0.12     // 最大高度
    barGap: 0.15        // 条间距
    mirror: false       // true=从中心向上下对称
    bandMode: "full"    // 频段范围
    colorMode: "gradient"
    colors: ["#4CAF50", "#FFD740", "#FF6E40", "#FF4081"]
}
```

## 专辑封面

```qml
Widget {
    type: "cover"; x: 0.85; y: 0.2; size: 0.18
    color: "#6750A4"        // 包边颜色
    borderWidth: 0.006      // 包边宽度
    coverGrowth: 0.1        // 随音乐伸缩幅度（0=静止）
    bandMode: "energy"      // 伸缩跟随频段
}
```

- 通过 `playerctl`/MPRIS 实时读取当前播放歌曲封面（每 2 秒轮询）
- 切歌自动更新
- 封面随频段能量平滑缩放（时间域低通，不抽搐）

## 完整示例

```qml
widgets: [
    Widget { type: "clock";  x: 0.5;  y: 0.5;  fontSize: 52; color: "#EADDFF" },
    Widget { type: "clock";  x: 0.86; y: 0.85; fontSize: 24; color: "#D0BCFF"; alpha: 0.55 },
    Widget { type: "analog"; x: 0.22; y: 0.5;  size: 0.24;  color: "#EADDFF" },
    Widget { type: "cover";  x: 0.85; y: 0.2;  size: 0.18;  color: "#6750A4" },
    Widget { type: "image";  x: 0.12; y: 0.12; size: 0.18;  source: "~/logo.png" },
    Widget { type: "bars";   x: 0.5;  y: 0.9;  size: 0.6;   bars: 40 },
    Widget {
        type: "ring"; x: 0.25; y: 0.7; size: 0.55
        shape: "square"; colorMode: "solid"; color: "#4CAF50"
        ringWidth: 4; baseRadius: 0.16; growth: 0.12
        dashCount: 8; dashRatio: 0.6; bandMode: "bass"
    }
]
```
