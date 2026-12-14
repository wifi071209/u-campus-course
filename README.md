# U 校园课程处理 Skill

把 U 校园/Unipus 单元处理中容易遗漏的操作、核验和安全边界整理成可复用的 Agent Skill。适用于 Codex，也可复制到 Claude Code 等支持 `SKILL.md` 的技能目录。

> 本项目为非官方项目，与 U 校园、Unipus 及其运营方无隶属关系。网页自动化可能违反平台规则或影响学习记录；请只在获得账号和课程持有人明确同意的情况下使用，不用于绕过学习要求。使用者自行承担风险。

## 覆盖内容

- 教程、单元和必修项目盘点
- 视频、Discussion、词卡和阅读页面处理
- 选择题、填空题、句型题、翻译和单元测试
- 真实鼠标/键盘输入、提交前后的值校验
- 截止日期、弹窗、多标签页和登录失效处理
- 成绩、目录完成状态和主观题自动评分说明
- 词汇、句子翻译、Markdown 和可打印 DOCX 的整理规范

Skill 不包含任何账号、密码、Cookie、课程 ID、历史答案或特定单元答案。

## 文件结构

```text
u-campus-course/
|-- SKILL.md
|-- agents/openai.yaml
`-- references/
    |-- course-workflow.md
    |-- browser-automation.md
    `-- deliverables.md
```

## 安装

### Codex

把整个目录放到下列任一位置：

```text
~/.codex/skills/u-campus-course
<项目>/.agents/skills/u-campus-course
```

新开一个对话后，可以显式调用：

```text
使用 $u-campus-course 处理 U 校园 Unit X 的必修项目
```

### Claude Code

把整个目录放到：

```text
<项目>/.claude/skills/u-campus-course
```

然后在新对话中通过 `/u-campus-course` 调用。

## 使用原则

- 只处理用户指定教程、单元和范围内的必修内容。
- 登录、验证码、录音和个人经历由用户处理；不读取或保存登录凭据。
- Discussion 发布前取得用户对最终文本的明确同意。
- 书面题使用真实键盘输入，提交前逐项核对输入值。
- 不伪造学习时长、完成记录、提交结果或人工审阅结论。
- 遇到无法确定的答案、页面异常或平台限制时停止并说明。

## 维护

平台页面和课程结构会变化，脚本选择器和旧答案不能直接复用。修改前应检查当前页面，并同步更新 `SKILL.md` 及其引用文件。

## License

[MIT](LICENSE)
