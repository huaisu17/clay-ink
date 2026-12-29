# 陶墨 · Claude 风格主题

[English](README.md) | 中文

想接近 DSH 插件里的 Claude 桌面外观，建议选 **Claude · Light** 或 **Claude · Dark**。两套主题都用陶橙标出主按钮，用蓝色标出链接，侧栏和选中行采用中性灰。

![浅色与深色配色示意，搭配桌面宠物小柿](pro.mira/cover.png)

封面为配色示意。字体、窗口布局和桌面宠物的位置由 Mira 控制。

| 主题 | 浅色与深色 |
| --- | --- |
| Claude | 白底与近黑底，浅灰与深灰气泡 |
| Paper 和 Ink | 保留 1.0 的暖白纸色和炭灰色 |
| Forest 森林 | 薄荷白与深松绿，搭配翡翠绿 |
| Dusk 暮色 | 淡紫与紫黑，搭配鸢尾紫 |

每套都有代码高亮与 16 色 ANSI 终端配色。六套新增主题在支持动效的 Mira 版本中提供工作中的输入框光环、消息上浮和主题切换过渡。可以在外观设置里关闭主题动效。

## 使用方法

1. 在「设置 → 插件」中搜索「陶墨」，安装或更新。也可以解压 [v1.1.0 压缩包](https://github.com/huaisu17/clay-ink/archive/refs/tags/v1.1.0.zip)，通过「添加自己的 → 从本地文件夹添加」选择含 `plugin.json` 的文件夹。
2. 在「设置 → 外观与语言」中选择主题。跟随系统时，分别选择浅色和深色主题。要恢复原配色，选回之前的主题即可。
3. 如需像素小狐狸，在桌面宠物列表中选择「小柿」。它有九组动作，包括打字、等待和检查。宠物独立悬浮，可以单独关闭。

## 权限与来源

无需权限，无脚本、联网或模型调用。可运行 `mirasim-publish plugin check .` 校验插件。八套主题均通过 Mira 的 13 项文字对比度检查。

部分配色数据依据 [Nwflower 的 dsh-claude-style 设计文档](https://github.com/Nwflower/dsh-claude-style/blob/master/docs/STYLE.md) 改编，采用 [MIT 许可](LICENSE)。小柿为原创像素画。未包含上游引擎、字体、标志或角色素材。本项目与 Anthropic、Mira 和 DSH 官方无关联。
