# Lua 插件

pulse-ring 内置 Lua 脚本支持（mlua，Lua 5.4）。适合放置 QML 难以表达的复杂逻辑：条件分支、动态调参、自定义音频算法、运行时管理 widget。

## 启用

在 QML 配置中添加：

```qml
luaScript: "~/.config/pulse-ring/pulse-ring.lua"
```

## 全局变量

| 变量 | 说明 |
|---|---|
| `config` | 所有配置项可读可写（**立即生效**）：`baseRadius`, `growth`, `alpha`, `ringWidth`, `colors`... |
| `bands` | 当前 128 个频段值（1-indexed，0~1） |
| `music` | `music.title` / `music.artist` / `music.album`（MPRIS 实时） |
| `time` | `time.hour` / `time.min` / `time.sec` / `time.elapsed`（运行秒数） |

## 回调

### onUpdate(dt)

每帧调用（约 60 次/秒），`dt` 为距上一帧的秒数。在此可修改 `config`，改动立即作用于渲染。

```lua
function onUpdate(dt)
    -- 夜间降低亮度
    if time.hour >= 22 or time.hour < 6 then
        config.alpha = 0.6
    else
        config.alpha = 1.0
    end

    -- 根据歌名调参
    if string.find(music.title or "", "摇滚") then
        config.growth = 0.25
    end
end
```

### transformBands(bands)

每帧调用，返回修改后的 128 值数组。适合自定义频段处理。

```lua
function transformBands(bands)
    local out = {}
    for i = 1, 128 do
        local v = bands[i]
        if i <= 32 then
            v = v * 1.3      -- 低频增强
        elseif i >= 96 then
            v = v * 0.8      -- 高频衰减
        end
        out[i] = v
    end
    return out
end
```

## 动态 Widget 管理

### pulse.addWidget(type, x, y) → id

运行时创建 widget，返回其编号（从 1 开始）。

```lua
local id = pulse.addWidget("analog", 0.15, 0.2)
```

类型：`"ring"` / `"clock"` / `"analog"` / `"image"` / `"bars"` / `"cover"`

### pulse.removeWidget(id)

删除 widget。

### pulse.getWidget(id) → table | nil

```lua
local w = pulse.getWidget(id)
-- w.x, w.y, w.size, w.alpha, w.rotate
```

### pulse.setWidget(id, key, value)

```lua
pulse.setWidget(id, "x", 0.5)
pulse.setWidget(id, "size", 0.3)
pulse.setWidget(id, "alpha", 0.5)
pulse.setWidget(id, "rotate", 45)
```

## 完整示例

```lua
-- 启动 3 秒后动态添加模拟时钟并让它旋转
local t = 0
local clock_id = nil

function onUpdate(dt)
    t = t + dt

    if not clock_id and t > 3 then
        clock_id = pulse.addWidget("analog", 0.15, 0.2)
        pulse.setWidget(clock_id, "size", 0.18)
        log("添加了模拟时钟 #" .. clock_id)
    end

    if clock_id then
        local w = pulse.getWidget(clock_id)
        if w then
            pulse.setWidget(clock_id, "rotate", (w.rotate or 0) + dt * 10)
        end
    end
end
```

## 注意事项

- 脚本出错会**禁用 Lua**（日志警告），不会崩溃
- 避免每帧调用 `playerctl` 等外部命令（会造成卡顿）——内置的 `music` 表已自动更新
- `config` 的改动每帧同步，量大时注意性能
