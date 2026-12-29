# 陶墨 · Claude 风格主题

[English](README.md) | 中文

**Paper** 用暖白纸色搭配陶橙，**Ink** 用炭灰搭配杏橙。两套主题都覆盖对话气泡、侧栏、输入框、代码高亮和终端的 16 色 ANSI 调色板。

![浅色 Paper 和深色 Ink 的配色示意](pro.mira/cover.png)

上图为配色示意。字体和布局沿用 Mira 的设置。

## 安装与切换

1. 上架后，在 Mira 的「设置 → 插件」中搜索「陶墨」并安装。也可以下载 [v1.0.0 压缩包](https://github.com/huaisu17/clay-ink/archive/refs/tags/v1.0.0.zip)，解压后在插件页选择「添加自己的 → 从本地文件夹添加」，选中含有 `plugin.json` 的文件夹。
2. 打开「设置 → 外观与语言」，选择 **Clay & Ink · Paper**（浅色）或 **Clay & Ink · Ink**（深色）。
3. 想恢复原配色时，选回之前的主题即可。之后可以在插件页卸载陶墨。

## 权限与验证

插件仅含主题数据和图像，无需权限，不执行脚本，不联网，也不调用模型。

两套配色的 JSON 文件在 [pro.mira/themes](pro.mira/themes) 中。可在仓库根目录运行 `mirasim-publish plugin check .` 校验插件。两套主题均通过 Mira 的 13 项文字对比度检查。

这是独立的社区作品，与 Anthropic 和 Mira 官方无关联。未包含 Claude 标志或字体文件。采用 [MIT 许可](LICENSE)。
