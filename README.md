# Lake View 语言包（Language Packs）

Lake View 的界面语言包集合，采用 `.lag` 扩展格式（ZIP 容器），**可独立更新**——
改一处译法不必重新发布主程序，装好即生效（重启程序）。

主程序：[Lake-View](https://github.com/OuyangQiuliHub-CN/Lake-View)

---

## 包含的语言

| 文件 | 代码 | 语言 | 词条 |
|---|---|---|---|
| `zh-CN.lag` | `zh-CN` | 简体中文（内置，源语言） | — |
| `zh-TW.lag` | `zh-TW` | 繁體中文 | 156 |
| `en-US.lag` | `en-US` | English (US) | 216 |
| `en-GB.lag` | `en-GB` | English (UK) | 216 |

`index.json` 是索引（含每个包的 `sha256` / `size` / `version`），主程序
「设置 → 更新 → 检查语言包更新」读它来比对版本、校验下载内容。

---

## 安装方式（三选一）

1. **程序内**：设置 → 通用 → 语言包 →「从 GitHub 获取…」→ 选择语言 → 安装
2. **双击 `.lag`**：下载后用 Lake View 打开，弹出「Lake View 扩展包安装器」（含许可条款确认）
3. **程序内导入**：设置 → 通用 → 语言包 →「从文件导入…」

安装后会出现一条 Windows 通知，询问是否**立即切换**到该语言（点「应用」可直接重启生效）。
语言包可以随时卸载；**简体中文是内置包，不可卸载**（保证至少保留一个语言）。

---

## 文件格式

`.lag` 是 ZIP，内含三个文件：

```
<code>.lag
├── manifest.json   标识、语言代码、名称、作者、版本、是否内置
├── lang.json       { "table": { "简体中文原文": "译文", ... } }
└── EULA.txt        安装器展示的许可条款
```

完整字段、校验规则与验收标准见主程序仓库的
[`docs/语言包格式.md`](https://github.com/OuyangQiuliHub-CN/Lake-View/blob/main/docs/语言包格式.md)。

**关键约束**：

- `code` 用 **BCP-47**（`en-US` / `en-GB` / `zh-TW` / `ja-JP` / `pt-BR` …），文件名大小写不敏感
- `table` 的 key 是**简体中文原文**，value 是译文；单条 ≤ 2000 字符，总词条 ≤ 20000
- 包体积 ≤ 8 MB
- **必须**包含 4 个通知文案 key：`语言包已安装`、`是否立即切换界面语言？`、`应用`、`稍后`
  （否则安装后那条通知会退回简体显示）

---

## 想加一门新语言？

1. 在 `sources/` 下新建 `xx_YY.json`（结构同现有文件：`{"table": {...}}`）
2. 参考现有 `.lag` 的 `manifest.json`，把 `code` 改成新的 BCP-47 代码、`builtin` 置 `false`
3. 打包成 ZIP，扩展名 `.lag`，文件名用规范化后的代码（如 `ja-JP.lag`）
4. 测试：双击安装 → 重启 → 检查菜单/设置页是否为新语言
5. 提 PR，或直接把 `.lag` 发到 [Issues](https://github.com/OuyangQiuliHub-CN/Lake-View-LangPacks/issues)

翻译以「简体中文原文」为 key，**不需要改代码**。若某条未翻译，程序会自动显示简体原文，
不会出现空白或乱码。

---

## 许可

语言包随 Lake View 一并以 **GNU Affero General Public License v3 or later（AGPL-3.0-or-later）**
分发，详见 [`LICENSE`](LICENSE)。语言包只含文本数据，不包含可执行代码。
