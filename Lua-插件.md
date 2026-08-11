# Lua 插件（怎么工作）

pulse-ring 的架构分工：**QML 管静态样式，Lua 管所有动态行为**。

## 分工总览

| 项目 | 控制方 |
|---|---|
| 形状/颜色/大小/位置/widget 布局 | QML |
| 粒子（轨道/速度/数量） | Lua |
| 音频条幅度（barHeight） | Lua |
| 主环/内环/中环运动幅度 | Lua |
| 衰减/平滑/灵敏度 | Lua |
| 自转速度 | Lua |
| 空闲呼吸 | Lua |
| 夜间模式/条件逻辑 | Lua |
| 频段变换（transformBands） | Lua |
| 启动动画参数 | Lua |

## 全局变量

| 变量 | 说明 |
|---|---|
| `config` | 所有配置项可读写（**立即生效**）：baseRadius, growth, alpha, particles, spawnEffect... |
| `bands` | 当前 128 个频段值（1-indexed，0~1） |
| `music` | music.title / music.artist / music.album（MPRIS） |
| `time` | time.hour / time.min / time.sec / time.elapsed |

## 回调

### onUpdate(dt)

每帧调用。在此修改 config 立即生效：

```lua
function onUpdate(dt)
    -- 整体能量（低通平滑）
    local energy = 0
    for i = 1, 128 do energy = energy + (bands[i] or 0) end
    energy = energy / 128
    ring_amp = ring_amp * 0.92 + energy * 0.08

    -- 粒子：统一轨道/速度（Lua 生成，QML 不配置）
    config.particleMode = "ring"
    local ps = {}
    for i = 1, 15 do
        ps[i] = { x = 0.012, angle = (i-1)*24, speed = 26,
                  size = 0.006, color = "#D0BCFF", life = 60 }
    end
    config.particles = ps

    -- 主环运动幅度跟随能量
    config.growth = 0.14 + ring_amp * 0.12
    config.sensitivity = 1.0 + ring_amp * 0.8
end
```

### transformBands(bands)

每帧调用，返回修改后的 128 值数组（自定义频段处理）。

## Widget 动态控制

```lua
pulse.addWidget(type, x, y)       -- 运行时创建，返回 id
pulse.removeWidget(id)
pulse.getWidget(id)               -- {x, y, size, alpha, rotate}
pulse.setWidget(id, key, value)   -- x/y/size/alpha/rotate/barHeight/barCount/barGap/fontSize/borderWidth/coverGrowth
```

## 完整示例

见 `~/.config/pulse-ring/pulse-ring.lua`（首次运行自动生成）。
