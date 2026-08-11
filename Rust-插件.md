# Rust 插件（C ABI）

插件系统允许用户用 Rust 编写动态库（`.so`）扩展 pulse-ring，实现任何自定义功能（特效、文字渲染、数据可视化等）。

## 安装插件

```bash
# 编译插件（cdylib）
cd plugins/example-text
cargo build --release
# 复制到插件目录
cp target/release/libpulse_ring_text_plugin.so ~/.config/pulse-ring/plugins/
```

重启 pulse-ring 自动加载。日志会显示 `plugin: loaded <name>`。

## 插件接口

插件必须导出 `pulse_plugin_v1` 符号：

```rust
#[repr(C)]
pub struct PulsePluginV1 {
    pub name: *const c_char,       // 插件名（QML 里用）
    pub version: u32,              // 必须为 1
    pub on_load: Option<extern "C" fn(ctx: *mut PluginCtx)>,           // 加载时
    pub on_update: Option<extern "C" fn(ctx: *mut PluginCtx, dt: f32)>, // 每帧
    pub transform_bands: Option<extern "C" fn(ctx: *mut PluginCtx, in: *const f32, out: *mut f32)>, // 频段变换
    pub render_texture: Option<extern "C" fn(ctx: *mut PluginCtx, req: *mut RenderRequest)>, // 渲染纹理
    pub on_unload: Option<extern "C" fn(ctx: *mut PluginCtx)>,
}
```

## Host 回调（PluginCtx）

插件通过 ctx 里的函数指针访问主程序：

| 回调 | 说明 |
|---|---|
| `get_config_f32(key)` | 读配置（baseRadius/growth/alpha/sensitivity/...） |
| `set_config_f32(key, val)` | 写配置（立即生效） |
| `get_band(idx)` | 读频段值（0..128） |
| `log(msg)` | 写日志 |
| `get_time_hms(&mut [i32;3])` | 读时分秒 |

## 渲染纹理（render_texture）

插件每帧渲染 RGBA 到主程序提供的 buffer，主程序上传为纹理，QML 里用 `type: "plugin"` 显示：

```qml
Widget { type: "plugin"; plugin: "example-text"; x: 0.15; y: 0.8; size: 0.12 }
```

```rust
#[repr(C)]
pub struct RenderRequest {
    pub slot: u32,       // 纹理槽位
    pub buf_len: usize,
    pub buf: *mut u8,    // RGBA buffer（插件填充）
    pub update: bool,    // 置 true 请求上传
    pub width: u32,      // 内容宽度
    pub height: u32,
    pub screen_w: u32,   // 屏幕分辨率（供缩放）
    pub screen_h: u32,
}
```

## 完整示例

见 `plugins/example-text/`（渐变圆 + 随低频膨胀的圆环）。

## 注意事项

- 插件运行在主线程（与渲染同步），避免长时间阻塞
- `transform_bands` 输出会被主程序强低通平滑（防止抖动）；不要修改 `self.bands` 本身（transform 只作用于渲染副本）
- 插件崩溃会拖垮主程序，请确保无 unwrap 在回调中
