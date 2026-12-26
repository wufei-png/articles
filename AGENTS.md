# 文章与个人主页

这里是公开仓库。个人主页从本仓库的 main 分支读取 `publish.json`。
已登记的文章和图片一旦推送就会进入下一次主页构建。未推送的内容不会同步。
清单只控制主页收录，不能让已经推到 GitHub 的草稿保密。

## 写作与发布

- 先看 Git 状态，保留已有改动。私密笔记、未授权素材、聊天记录和凭据不能提交。
- 修改已登记的文章时直接编辑原文。保留原 slug 和首发日期，必要时同步英文标题与摘要。
- 新文默认先写草稿。用户要求发布或明确是成稿时，在 `publish.json` 新增一项。不要按文件名或目录批量收录。
- 每个键是稳定的英文短名，例如 `agent-notes`，对应主页的 `/wufei-png/writing/agent-notes/`。
  值包含 `source`（如 `agent-notes/article.md`）、`english`、`summary` 和 `date`（YYYY-MM-DD）。
  同一天可用整数 `order` 控制顺序，大的在前。`part` 只用于现有五篇系列。
- 正文第一行是唯一的一级标题。用标准 Markdown 和相对路径引用同目录 assets 下的 PNG、JPEG 或 WebP。
  路径有空格时写作 `![说明](<assets/图 A.png>)`。不要嵌脚本、HTML 或使用本地绝对路径。
- 仅在明确要求下架时移除对应条目。改 slug 会改变公开链接。删除条目不会删除原文或 Git 历史。

## 验证

在两个仓库同级时，从主页仓库执行 `ARTICLES_DIR=../articles npm run build` 和
`python3 scripts/check_site.py`，检查正文、配图、列表和 RSS。
只暂存本次文章、实际引用的素材和清单变更，检查 `git diff --cached --check`。
仅在已获推送授权时推送。主页约每半小时检查一次，有更新时重建。
如需立即发布且已获授权，可运行
`gh workflow run publish-portfolio.yml -R wufei-png/wufei-png --ref main`。
最后查看 Pages 工作流结果和线上文章，未完成时如实说明。
