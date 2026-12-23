# let-c-free
一个减小C盘压力的Codex技能

## 用途

让 Codex 把临时文件、提取内容、渲染检查和编译缓存放到当前项目或结果目录的 `buffer/` 中，减少 Windows C 盘的临时空间占用。任务结束前检查本次产生的 C 盘临时文件，只迁移或清理属于本次任务的内容。

## 安装

```bash
git clone https://github.com/ErenYeager-LJS/let-c-free.git
```

把仓库目录作为 `let-c-free` 文件夹安装到 Codex 的 skills 目录，通常是 `%USERPROFILE%\.codex\skills\`。已有同名 skill 时先保留原文件，再决定是否替换。

## 使用

在 Codex 中选择 `$let-c-free`，例如输入以下请求。

> 使用 $let-c-free，处理文件时把所有临时产物放在当前项目的 buffer 目录，并在结束前检查 C 盘临时文件。

推荐目录如下。

```text
<project_or_result>/buffer/
  temp/
  render_checks/
  extraction/
  compile/
```

具体规则见 [SKILL.md](SKILL.md)，界面配置在 [agents/openai.yaml](agents/openai.yaml)。本仓库只包含 skill 定义与配置，不包含磁盘清理程序。

## 来源

由 [ErenYeager-LJS](https://github.com/ErenYeager-LJS) 整理发布。此版本从本机已安装的同名 skill 原样同步，安装说明另行补充。
