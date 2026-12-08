# 演示页版本切换说明

## 现在是什么

- `demo/index.html`：当前线上页，**一页往下滚到底的滚动版** —— 255 行、4 个 section、无翻页逻辑。2026-12-08 按需求从备份恢复。
- `demo/scroll.html`：滚动版原始备份，`bf632f1` 提交前的最后一版（含抖音提示词视频参考链接）。
- `demo/deck.html`：恢复前的 **9 页 PPT 翻页版**完整备份 —— 封面 / 01 成果 / 02 工作流四页 / 03 提示词 / 04 避坑 / 收尾，含公司 logo 与水印、已删除全部页面导语，对应提交 `cc3e1b2`。
- 线上地址：
  - 当前滚动版 https://fss520.github.io/ai-showcase/demo/
  - 翻页版 https://fss520.github.io/ai-showcase/demo/deck.html
  - 滚动版备份 https://fss520.github.io/ai-showcase/demo/scroll.html

## 版本对照（已核对）

| 提交 | 内容 |
| --- | --- |
| `bf632f1` | 翻页前的滚动版最后一版：提示词模块新增抖音视频参考链接 |
| `29c9614` | 首次改成 PPT 翻页版，17 页，并备份出 `scroll.html` |
| `1d62f36` 起 | 翻页版 5 页 → 加公司 logo 与放宽布局 → 6 页（「使用思想」单独成页）→ 7 页（06/07 单独成页）→ 9 页（首尾各加一页） |
| `cc3e1b2` | 翻页版最终版：按截图删除全部 7 条 `.lead` 导语 |
| 2026-12-08 恢复提交 | `index.html` 换回滚动版；翻页版另存为 `deck.html` |

核对结论：`bf632f1:demo/index.html` 与 `demo/scroll.html` **内容完全一致**，仅 CRLF / LF 行尾差异。两者均为 255 行，标题为 `AI 使用演示 · 我的工作流与成果`。

## 切换版本

在仓库根目录执行（二选一），改完都要 commit + push：

```bash
# 切到滚动版（当前状态）
cp demo/scroll.html demo/index.html
# 或：git show bf632f1:demo/index.html > demo/index.html

# 切回 9 页翻页版
cp demo/deck.html demo/index.html
# 或：git show cc3e1b2:demo/index.html > demo/index.html

git add demo/index.html
git commit -m "切换演示页版本"
git push origin main
```

推送后 GitHub Pages 会自动重建，约 1 分钟内打开 https://fss520.github.io/ai-showcase/demo/ 验证。
浏览器可能缓存旧页面，验证时按 Ctrl+F5 强制刷新。

翻页版若还要改页数，注意页码由 `pageLabels` 完整文本数组决定：封面显示「封面」、收尾显示「结束」，中间七页按**章节**显示 `01 / 04`～`04 / 04`，不是物理页数。增删页时必须同步改这个数组。

## 校验备份是否还是原版

```bash
git show bf632f1:demo/index.html > /tmp/old_demo.html
diff -q <(tr -d '\r' < /tmp/old_demo.html) <(tr -d '\r' < demo/scroll.html)
# 无输出 = 一致；直接 diff 会因 CRLF/LF 显示全部行不同，属正常现象
```

## 注意

- 三个页面都在 `demo/` 目录下，`../assets/jiamian-logo.png` 等相对路径才有效；**不要移到别的目录**，否则 logo 加载不出来。
- `.workbuddy/` 在 `.gitignore` 里，本地工作日志不进仓库，clone 后不会恢复。
- 每次重新 `git clone` 后要补一次提交身份，否则 commit 会报 `no email was given`：
  ```bash
  git config user.name "fss520"
  git config user.email "fss520@users.noreply.github.com"
  ```
- 仓库：`https://github.com/fss520/ai-showcase.git`，Pages 发布源为 `main /`（站点根目录）。
