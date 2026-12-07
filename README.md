# Chestnut Copy

帮你把零散想法、语音转写或已有草稿，整理成适合发布的文章或视频文案。

只有一个想法时，它会先和你判断讲给谁、为什么值得看，再一起搭结构、补真实素材、写稿。已经有稿时，可以只检查开头、逻辑和具体句子，保留你自己改过的内容。

## 例如，你可以这样问

> 我想讲“自由职业之后，反而更难下班了”，但现在只有一些零散想法。先帮我找一个值得讲的角度，别急着写成稿。

> 这是我改过的视频口播稿。帮我看看不认识我的人为什么会继续看，哪里听不懂。保留我的语气，只改有问题的地方。

## 最后会得到什么

你会得到与你当前阶段相符的结果：选题研究与方向建议、确认过的大纲、文案初稿，或针对现有稿件的局部改法。需要发布整套文案时，也可以一起做封面文字、标题和开头。

用的是你自己的经历和声音，不会把作者的人生故事套给你。文风说明是可选材料；不需要连接公众号，也不会自动上传或发布。

## 开始使用

这是给支持 Skills 的 AI 工具使用的一套工作方法。下载 ZIP 是文件包，需要交给能读取文件的 AI 或安装到支持 Skills 的工具中使用。

- [读取 Skill](SKILL.md)
- [下载完整 Skill ZIP](https://github.com/chestnutzoe/chestnut-copy-skill/releases/latest/download/chestnut-copy.zip)
- [全部 Chestnut Skills 与整包下载](https://github.com/chestnutzoe/chestnut-skills)

把 Skill 链接交给能读取 GitHub 的 AI，并说明要完成什么；需要安装时，下载完整 ZIP，解压后把 `chestnut-copy` 文件夹放入所用工具的 skills 目录，保留参考资料与脚本。

## 唯一维护源

内容在 [总仓库的 skills/chestnut-copy](https://github.com/chestnutzoe/chestnut-skills/tree/main/skills/chestnut-copy) 修改。本仓库由 GitHub Actions 自动发布，不手动维护第二份。修订请提交到总仓库；这里的 Issue 可以用来反馈此 Skill 的问题。

本次来源：[提交 f4a692e0f2be](https://github.com/chestnutzoe/chestnut-skills/commit/f4a692e0f2be76ff05601e375b4e5e05392e5984)。对应文件清单见 [source.json](source.json)。

## 旧用户兼容

原仓库地址、`chestnut@chestnut` 插件身份及 Copy 文件夹链接保留。更新后调用 `/chestnut:chestnut-copy`。独立插件入口 `chestnut-copy@chestnut` 同样保留，两者只安装一个。

Claude Code 首次安装：

```text
/plugin marketplace add https://github.com/chestnutzoe/chestnut-copy-skill
/plugin install chestnut@chestnut
```

Codex 首次安装：

```text
codex plugin marketplace add chestnutzoe/chestnut-copy-skill
codex plugin add chestnut@chestnut
```

旧名称与组合包迁移见 [MIGRATION.md](MIGRATION.md)。Copy 只负责文案。
