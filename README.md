# Dsh-Plugins

个人收集与自研的 **DeepSeek Harness（DSH）** 插件归档与分享仓库。所有插件均打包为标准 `.tgz` 格式，支持直接通过链接一键安装到 DSH 桌面端或 Web 端。

## 插件列表

### `frontend/` — 界面与视觉增强

| 插件 | 版本 | 简介 | 文件 |
| --- | --- | --- | --- |
| **dsh-plugin-seasonal-effects** | `1.1.0` | **四季轮转氛围特效**：默认随自然月份自动轮转（冬霜雪 · 春落樱 · 夏流萤 · 秋枫叶），含输入框内部四季角景、顶缘立体雪脊与微粒动画，兼容 DSH 桌面端与开源 Web 版、浅色/深色双主题 | [dsh-plugin-seasonal-effects-1.1.0.tgz](./frontend/dsh-plugin-seasonal-effects-1.1.0.tgz) |

## 快速安装

### 方式一：直接通过 GitHub 链接安装（推荐）

```bash
# 安装到 DSH 桌面端
dsh plugin --profile desktop add https://raw.githubusercontent.com/raingossamer/Dsh-Plugins/main/frontend/dsh-plugin-seasonal-effects-1.1.0.tgz

# 安装到 DSH Web 端
dsh plugin --profile web add https://raw.githubusercontent.com/raingossamer/Dsh-Plugins/main/frontend/dsh-plugin-seasonal-effects-1.1.0.tgz
```

### 方式二：下载 `.tgz` 本地安装

先点击上方表格中的 `.tgz` 文件下载到本地，再运行：

```bash
dsh plugin --profile desktop add ./dsh-plugin-seasonal-effects-1.1.0.tgz
```

> **提示**：如果 Windows 终端尚未将 `dsh` 加入 `PATH`，可使用 DeepSeek Harness 安装目录下的 `resources\runtime\cli\bin\dsh.cmd` 替代上述命令中的 `dsh`。安装完成后**重启 DeepSeek Harness 客户端**（或重启刷新 Web 端）即可生效。

## 插件设置与卸载

- **设置位置**：打开 DSH **设置 → 通用设置 → 四季氛围特效**（支持总开关、自动轮转 / 手动锁季、消息框区域 / 全屏氛围、粒子密度调节）。
- **快捷交互**：鼠标悬停在消息输入框右上角外缘可呼出快捷胶囊，一键预览下一季节或隐藏特效。
- **卸载命令**：
  ```bash
  dsh plugin --profile desktop remove dsh-plugin-seasonal-effects
  dsh plugin --profile web remove dsh-plugin-seasonal-effects
  ```
