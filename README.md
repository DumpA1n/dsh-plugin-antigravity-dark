# Antigravity 暗色

把 DSH 暗色模式的色值 1:1 映射到本机 Antigravity 当前暗色主题（2.41.3，`theme-preset-dark = Legacy Dark`，标准对比度）的实际运行时颜色。只覆盖主题变量与一条 Markdown 行内代码文字色规则；不改 DSH 安装文件，也不改字体、字号、布局或亮色模式。

## 取自 Antigravity 的实际色值

| Antigravity 角色 / 变量 | 色值 |
| --- | --- |
| `--shell`：窗口外壳、侧栏 | `#0A0A0A` |
| `--background`：主画布 | `#101010` |
| `--muted`：代码块 / 行内代码底 | `#161616` |
| `--card`：卡片 / 输入区 / 用户气泡 | `#1C1C1C` |
| `--secondary`：次级填充 / 表头 / 悬停 | `#2D2D2D` |
| `--sidebar-secondary`：选中态 / 新会话按钮 | `#323232` |
| `--foreground`：主文字 | `#CCCCCC` |
| `--secondary-foreground`：辅助文字 | `#9D9D9D` |
| `--muted-foreground`：弱化文字 | `#6E6E6E` |
| `--placeholder`：占位 / 更弱文字 | `#484848` |
| `--primary`：主强调色 | `#007ACC` |
| `--link`：链接 | `#6A9FCB` |
| `--success` | `#7AAE66` |
| `--warning` | `#F3C949` |
| `--error` | `#DE5555` |
| `--code-foreground`：行内代码文字 | `#D7BA7D` |
| `--card-border` / `--border` | `#252525` / `rgba(255,255,255,0.05)` |

`theme-preset-dark = Legacy Dark` 对应的语法主题是 **Default Dark**（Okaidia 色系）：

| 语法角色 | 色值 |
| --- | --- |
| 注释 comment | `#8292A2` |
| 关键字 keyword | `#66D9EF` |
| 常量 / 属性 constant / property | `#F92672` |
| 数字 number | `#AE81FF` |
| 字符串 string / 新增 inserted | `#A6E22E` |
| 函数 function / 属性值 attr-value | `#E6DB74` |
| 参数 parameter / 正则 regex | `#FD971F` |
| 标点 punctuation | `#F8F8F2` |

DSH 里没有直接对应的状态色（悬停、选中描边、半透明提示底等）由上述色值做透明度或 `color-mix` 派生，例如文档选区用主色 40% 透明、`state-business-tertiary` 用主色 16% 透明；不引入额外色相。Diff 的暗色底取自 Antigravity legacy editor 的 inserted / removed 色值。悬停卡在暗色下映射为 `--card` / `--foreground` / `--secondary-foreground` / `--muted-foreground`。

## 与 DSH 的映射要点

- `bg-base` → `--background`，`bg-layer-1` → `--muted`，`bg-layer-2` → `--card`，`bg-layer-3` → `--secondary`。
- `specific-sidebar-fill` → `--shell`；`button-elevated-fill` 和 `sidebar-nav-item-active` → `--sidebar-secondary`。
- `label-primary/secondary/tertiary` → `--foreground / --secondary-foreground / --muted-foreground`。
- 发送按钮和浅色主按钮继续使用 Antigravity 的 `--foreground` 灰色填充，文字用 `--background` 深色，避免白底白字。
- Markdown 行内代码底色 → `--muted`，文字通过仅暗色生效的作用域规则变为 `--code-foreground`（`#D7BA7D`）。代码块背景 → `--muted`。
- Shiki 语法变量 → 上述 Default Dark 调色板。Default Dark 没有单独的 parameter 角色，DSH 的 `--shiki-token-parameter` 复用调色板中的 regex 橙 `#FD971F`；`--shiki-token-link` 用界面 `--link`。Antigravity 截图里整段绿色代码是 bash 把多行单引号内容当作 string 高亮；关键字、数字、函数等实际会分别显示对应语法色。
- 表里的 `--card-border` / `--border` 仅作 Antigravity 参考：DSH 的 `border-l1`～`border-l4` 保留原生透明度边框；被覆盖的是 `border-selected`、`appearance-selected-border` 等语义选中边框（→ `--primary`）。

## 还原优先的取舍

这套色值按 Antigravity 的原始值保留，不为了对比度改灰阶：`#6E6E6E` 弱化文字在 `#101010` 上约 3.7:1，主色 `#007ACC` 作为小号选中文字时约 4.2:1，`#484848` 只用于占位/禁用级信息。如果之后更看重小字可读性，可以再单独调亮这些层级；当前版本优先保持 1:1 还原。

## 使用与撤销

插件已安装并在当前 desktop profile 启用；覆盖在客户端立即生效，无需重启 DSH。打开「插件」页禁用或卸载 **Antigravity 暗色**，主题覆盖层和作用域样式会一并移除，立即恢复原生暗色。

亮色模式完全不变：131 个覆盖项各自的 `light` 值均来自 DSH 已安装样式表的原值。改色参考仅用于本地个性化，与 Google 无关。
