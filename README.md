# book-chugongjihua

基于马伯庸《楚弓计划》（上海文化出版社）生成的 Agent 技能，使用 [book-to-skill](https://github.com/virgiliojr94/book-to-skill) 提取全书框架、心智模型、叙事/推理模式与章节索引，供创作、分析与查阅使用。

## 安装

在支持 Agent Skills 的宿主中安装：

```bash
npx skills add git@github.com:Huauauaa/book-chugongjihua.git --skill book-chugongjihua
```

也可直接克隆到对应技能目录（如 `~/.workbuddy/skills/`），根目录下的 `SKILL.md` 可被各宿主直接识别。

## 用法

- 加载技能后直接提问，即可读取 `SKILL.md` 中的六大核心框架与主题索引
- 按主题查询：`六出四散`、`三重遮掩`、`版本辨伪`、`驱虎吞狼`、`闲子反转`
- 按章节查询：`ch12` 对应第十二章·三重遮掩，`ch14` 对应后记·考据与史实边界
- 需要逐字核对原文时，检索 `corpus.txt`

## 文件清单

| 文件 | 内容 |
|---|---|
| `SKILL.md` | 六大核心框架与心智模型、章节索引、主题索引、使用说明 |
| `chapters/` | 15 个 study 深度章节摘要（`ch00` 序 ~ `ch14` 后记），含每章 Worked Example |
| `glossary.md` | 人物、版本、典故与关键概念释义 |
| `patterns.md` | 10 个可复用的叙事与推理模式 |
| `cheatsheet.md` | 决策规则、误导识别树、版本辨伪速查表、人物动机表 |
| `corpus.txt` | 从 EPUB 提取的全书纯文本语料（约 492 KB），不含 EPUB 原文件 |

## 核心框架概览

1. **价值轴线**：楚弓楚得 vs 老聃至公 vs "只爱书不爱人"
2. **结构引擎**：六出四散（弃子局）与三重遮掩、壁虎断尾
3. **博弈法则**：驱虎吞狼、需求定价、密钥分离
4. **推理手法**：版本学式破案（祖本、避讳、刻工、牌记四重证伪）与否定前提
5. **人物与主题**：创伤分配、恨有着落、闲子成为胜负手、毁灭的增生效应
6. **创作方法论**：三角取材法、史实考据校正与虚构隔离边界

## 版权说明

`chapters/`、`glossary.md`、`patterns.md`、`cheatsheet.md` 为综合提炼的摘要与结构化分析，非原书文本；`corpus.txt` 为第三方版权作品的全文提取文本。本仓库仅限个人学习与研究使用，应保持 private，不得公开或再分发原书内容。
