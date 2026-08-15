# QML 配置

配置使用 QML 对象语法（仅字面量子集）：`PulseRing { key: value }`，支持 `//` 注释、数组、嵌套对象。未知属性会被忽略。

## 形状

```qml
shape: "ring"       // ring|square|diamond|hexagon|triangle|star|flower
corners: 5          // star/flower 的角数或瓣数
spikiness: 0.35     // 尖刺强度 0~1（star/flower 生效）
rotate: 0.0         // 静态旋转（度）
autoRotate: 4.0     // 自动旋转速度（度/秒，0=静止）
dashCount: 0        // 虚线分段数（0=实线）
dashRatio: 0.75     // 虚线占空比 0~1
```

## 三重环

```qml
// 外环
colorMode: "gradient"       // "hue"(彩虹) | "solid"(纯色) | "gradient"(渐变)
colors: ["#6750A4", "#7D5260", "#D0BCFF", "#EADDFF"]  // 渐变色（最多4色）
ringWidth: 7        // 外环线宽
baseRadius: 0.135   // 外环半径（屏幕短边比例）
growth: 0.18        // 音乐驱动的增长量
haloStrength: 0.18  // 辉光强度
haloSize: 0.12      // 辉光范围

// 中环（跟随整体能量呼吸）
midRing: true
midRadius: 0.78     // = baseRadius × 该值
midGrowth: 0.10
midWidth: 3.5
midColor: "#938F99"

// 内环（跟随低频 bass 呼吸）
innerRing: true
innerRadius: 0.58
innerGrowth: 0.08
innerWidth: 5
innerColor: "#EADDFF"
innerAlpha: 0.9
```

## 星环

```qml
saturnBand: 0.028   // 连续环带宽度（短边比例，0=关闭）
saturnAlpha: 0.30   // 环带透明度
saturnStripes: 0.35 // 同心条纹对比度
```

## 粒子

```qml
particleMode: "ring"   // "burst"(飞散) | "orbit"(环绕) | "ring"(星环) | "none"
particleLoop: true
particleShape: "circle" // circle|square|diamond|star

particles: [
    // 通用属性
    Particle {
        x: 0.010        // 起点偏移（短边比例）
        y: 0.0
        angle: 0        // 角度（度）
        speed: 26       // 速度（burst=边缘/秒, orbit/ring=度/秒）
        size: 0.007     // 粒子大小
        color: "#D0BCFF"
        life: 60        // 寿命（秒）
        delay: 0.0      // 延迟
        twinkle: 0.2    // 闪烁 0~1

        // burst 模式额外
        gravity: 0.05   // 重力（负值向上）
        drag: 0.0       // 阻力 0~1
        fadeIn: 0.3     // 淡入时间（秒）
        sizeEnd: 0.004  // 结束大小
        wave: 0.0       // 横向波动幅度
        spinSpeed: 90   // 自旋（度/秒）
    }
]
```

## 启动动画

```qml
spawnEffect: "expand"   // "expand" | "zoom" | "none"
spawnDuration: 1400     // 毫秒
spawnEase: "outCubic"   // "outCubic" | "outBack"(回弹) | "elastic" | "bounce"
```

## 全局

```qml
alpha: 1.0          // 整体透明度
idleBreathe: 0.06   // 无音频时呼吸幅度
sensitivity: 1.0    // 音频灵敏度
decay: 0.86         // 衰减（越高回落越慢）
smoothness: 1.0     // 频段平滑 0~1（越大外环越平滑）
xOffset: 0.0        // 主环偏移（短边比例）
yOffset: 0.0
```

## Lua 脚本

```qml
luaScript: "~/.config/pulse-ring/pulse-ring.lua"
```

详见 [Lua 插件](./Lua-插件)。


## 壁纸引擎配置

见 [壁纸引擎](./壁纸引擎)。

```qml
imageWallpaper: "~/Pictures/壁纸.jpg"
imageWallpaperMode: "cover"          // cover / contain / stretch
videoWallpaper: "~/Videos/壁纸.mp4"  // 视频壁纸
videoWallpaperAudio: true            // 视频是否出声
wallpapers: ["~/Pictures/壁纸.jpg", "~/Videos/壁纸.mp4"]  // 轮播（图/视频混排）
wallpaperInterval: 10                // 轮换间隔秒
wallpaperTransition: 1.5             // 过渡秒
wallpaperTransitionEffect: "crosszoom"  // 50+ 种过渡效果
```
