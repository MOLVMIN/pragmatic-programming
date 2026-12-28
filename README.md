# Pragmatic Programming · 务实编程

A coding agent skill for finding the smallest change that fixes the bug **and** preserves the behavior other callers rely on. Written in Chinese. Works with Codex and tools that read [Agent Skills](https://agentskills.io/specification).

[安装](#安装) · [试一试](#试一试) · [English quick start](#english-quick-start) · [阅读技能正文](skills/pragmatic-programming/SKILL.md)

## 一个容易改错的分页问题

网页上点「第 1 页」，导出文件里却是第 2 页的数据。共享服务用 `offset = page * size` 计算偏移量。改成 `(page - 1) * size` 看起来只要一行，却会让传入 `0` 的移动端拿到负偏移量。

先找出两端各自承诺的行为。假设项目已有 `from_display_page`，负责校验正整数并把显示页码转换为从零开始的索引。修复就留在网页导出的入口。

```diff
 def export(page, size):
-    return read_page(page, size)
+    return read_page(from_display_page(page), size)
```

用固定顺序的五条记录、每页两条来验收。

| 调用 | 预期结果 |
| --- | --- |
| 网页导出第 1 页 | 第 1、2 条 |
| 网页导出第 3 页 | 第 5 条 |
| 网页传入 0 | 拒绝非法页码 |
| 移动端传入 0 | 仍然返回第 1、2 条 |

这就是技能希望助手养成的习惯。先找出应该改变的例子，再找出必须保持原样的例子。两者一起决定在哪儿改，以及哪些代码可以省掉。

## 安装

在 Codex 中发送下面这条指令。已安装同名技能时，先确认要保留哪一份。

```text
请用 $skill-installer 安装 https://github.com/MOLVMIN/pragmatic-programming/tree/main/skills/pragmatic-programming
```

也可以[下载源码](https://github.com/MOLVMIN/pragmatic-programming/archive/refs/heads/main.zip)，解压后把整个 [`skills/pragmatic-programming`](skills/pragmatic-programming) 文件夹放到目标项目的 `.agents/skills/` 下。两种安装方式选一种即可。若技能没有出现，重启 Codex 后再检查[技能列表](https://developers.openai.com/codex/skills/)。

技能本身只有一份 Markdown 指令和一份 Codex 界面配置，没有脚本、后台进程或运行时依赖。项目原有的授权和交付规则仍然有效。

## 试一试

**修复缺陷**

```text
用 $pragmatic-programming 排查导出分页偏移。先复现，再找一个不应改变的调用方，
复用项目现有的页码转换，修复后验证两个入口。
```

**审查改动**

```text
用 $pragmatic-programming 只读审查当前 diff。这个重试逻辑在进程重启后
会不会重复发货？给出触发顺序，检查下游幂等能力，把可选的简化建议单独列出。
```

**评估依赖**

```text
用 $pragmatic-programming 评估这个 CSV 导出是否值得引入新库。
先核对现有组件如何处理引号、换行和大文件，再说明每种方案的限制。
```

## English quick start

Ask Codex to install the skill using the command below, or copy [the skill folder](skills/pragmatic-programming) into `.agents/skills/` in your project. Pick one installation method to avoid duplicate entries.

```text
Use $skill-installer to install https://github.com/MOLVMIN/pragmatic-programming/tree/main/skills/pragmatic-programming
```

Try a read-only review in English.

```text
Use $pragmatic-programming to review this diff in English. Trace one failing input
and one caller whose behavior must stay unchanged. Show where an existing helper
could replace new code. Explain the consequences of each defect. Do not edit files.
```

## 致谢与许可

实现取舍受 [Ponytail](https://github.com/DietrichGebert/ponytail) 启发。这里的指令独立编写，可以单独使用。

[MIT License](LICENSE) © 2026 MOLVMIN
