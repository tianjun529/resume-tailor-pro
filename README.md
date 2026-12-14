# resume-tailor-pro

> 智能简历定向重构与 Word 生成专家 —— 面向多方向求职者的 Agent Skill。

## 它能做什么

- 解析旧简历（PDF / Word / 图片 / 文本），自动提取证件照
- 联网调研目标岗位的真实工作痛点
- 提供交互式改写尺度选择：**严格保真版** / **适度延展版**
- 输出贴合 JD 的带照片单页 Word（.docx）
- 选择「适度延展版」时，额外附《简历润色对照与面试防穿帮指南》

## 适用环境

兼容豆包（Doubao）、Coze、Claude Code 等具备以下能力的 Agent：

- 文件解析（简历、JD 截图）
- 联网搜索
- Python 代码执行（`python-docx`）
- 文件下载 / 交付

> 只能聊天、无法执行 Python 或写出文件的环境，无法直接产出 `.docx`。

## 目录结构

```text
resume-tailor-pro/
└── SKILL.md
```

## 安装

### 豆包（Doubao）

1. 下载本仓库或 Clone 到本地。
2. 将 `resume-tailor-pro` 文件夹（内含 `SKILL.md`）打包为 zip。确保 zip 内只有一个顶层目录，且该目录下直接是 `SKILL.md`。
3. 在豆包工作（电脑版）中导入 / 新建该技能，使用工作模式并选择「本地电脑」（或支持 Python 的云沙箱）。
4. 新建任务，上传旧简历 + JD，按技能提示完成。

### Claude Code

```bash
git clone https://github.com/tianjun529/resume-tailor-pro.git ~/.claude/skills/resume-tailor-pro
```

重新打开会话即可触发。

### Coze / 其他平台

将 `SKILL.md` 作为技能或提示词接入，并确保平台启用文件解析、联网搜索与 Python 代码执行能力。若平台只支持提示词，则按文中 SOP 手动执行。

## 使用步骤

1. 上传【过往简历】（PDF / Word / 图片 / 文本）和【目标岗位 JD】（文本 / 截图）。
2. 可选：上传【参考简历模板（.docx）】或【单独证件照】。
3. 查看《岗位痛点洞察》，回复 `1` 或 `2` 选择改写尺度。
4. 获取 `姓名_目标岗位名称_简历初稿.docx`，按交付说明替换 `[待补充：xxx]` 占位符。

## 依赖

- Python 3.9+
- `python-docx`
- `PyMuPDF`（`fitz`，仅旧简历为 PDF 且需要提取照片时）
- 联网搜索工具
- 可用字体：微软雅黑 / 黑体 / 宋体（缺失时建议在 Word / WPS 中调整）

```bash
pip install python-docx pymupdf
```

## 注意事项

- 占位符（如 `[待补充：政治面貌]`）生成后请在 Word 中双击替换。
- 生成后建议打开确认排版为 1 页。
- 选择选项 2 时会额外生成《简历润色对照与面试防穿帮提示》，建议保留用于面试准备。
- 照片优先级：单独上传的证件照 → 旧简历内嵌照片 → 占位符边框。
