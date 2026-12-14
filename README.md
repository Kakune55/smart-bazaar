# skill-bazaar 🛒

个人 Agent Skills 集市。每个小写连字符命名的子目录 = 一个标准 skill(含 `SKILL.md`),路过随便拿。

## 清单

| skill | 触发 | 用途 |
|---|---|---|
| `gitea-pr-review` | 仅 `/skill:gitea-pr-review <PR/分支> [模式]` | Gitea PR 三强度审核(快速/均衡/严格),会执行 git 操作,故仅显式调用 |
| `hexo-blog-writer` | 仅 `/skill:hexo-blog-writer <选题/指令>` | 个人技术博客写作,原则型风格法,无例句无模板 |
| `ste-writing-zh` | 仅 `/skill:ste-writing-zh` 自动触发 | 中文技术文档改写为简练技术中文(README/PR/报错等受控文体) |