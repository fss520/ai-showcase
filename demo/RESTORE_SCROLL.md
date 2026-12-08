# 恢复「一页展示」的滚动版演示页

## 现在是什么

- `demo/index.html`：当前线上页，PPT 式翻页版，共 **9 页** —— 封面 / 01 演示成果 / 02 工作流四页（1 工具与习惯、2 使用思想、3 落地与上线、4 授权与长期）/ 03 提示词 / 04 避坑 / 收尾。页码由 `pageLabels` 完整文本数组决定：封面显示「封面」、收尾显示「结束」，中间七页按**章节**显示 `01 / 04`～`04 / 04`，不是物理页数。增删页时必须同步改这个数组。
- `demo/scroll.html`：上一版「一页往下滚到底」的版本，**这是要恢复时用的文件**。
- 线上地址：
  - 翻页版 https://fss520.github.io/ai-showcase/demo/
  - 滚动版备份 https://fss520.github.io/ai-showcase/demo/scroll.html

## 版本对照（已核对）

| 提交 | 内容 |
| --- | --- |
| `bf632f1` | 翻页前的滚动版最后一版：提示词模块新增抖音视频参考链接 |
| `29c9614` | 首次改成 PPT 翻页版，17 页，并备份出 `scroll.html` |
| `1d62f36` 起 | 翻页版 5 页 → 加公司 logo 与放宽布局 → 6 页（「使用思想」单独成页）→ 7 页（06/07 单独成页）→ 现为 9 页（首尾各加一页）；具体提交以 `git log --oneline -- demo/index.html` 为准 |

核对结论：`bf632f1:demo/index.html` 与 `demo/scroll.html` **内容完全一致**，仅 CRLF / LF 行尾差异。两者均为 255 行，标题为 `AI 使用演示 · 我的工作流与成果`。

## 恢复成滚动版（二选一）

在仓库根目录执行：

```bash
# 方式一：用备份文件（推荐）
cp demo/scroll.html demo/index.html

# 方式二：从历史提交取回
git show bf632f1:demo/index.html > demo/index.html

git add demo/index.html
git commit -m "恢复滚动版演示页"
git push origin main
```

推送后 GitHub Pages 会自动重建，约 1 分钟内打开 https://fss520.github.io/ai-showcase/demo/ 验证。
浏览器可能缓存旧页面，验证时按 Ctrl+F5 强制刷新。

## 校验备份是否还是原版

```bash
git show bf632f1:demo/index.html > /tmp/old_demo.html
diff -q <(tr -d '\r' < /tmp/old_demo.html) <(tr -d '\r' < demo/scroll.html)
# 无输出 = 一致；直接 diff 会因 CRLF/LF 显示全部行不同，属正常现象
```

## 反向：从滚动版切回翻页版

翻页版的完整代码在 `29c9614`（17 页）及之后各版提交里：

```bash
git log --oneline -- demo/index.html                # 查看翻页版各次提交号
git show 1d62f36:demo/index.html > demo/index.html  # 取某个翻页版提交（换成最新提交号即为当前版）
git add demo/index.html && git commit -m "切回翻页版" && git push origin main
```

## 注意

- `.workbuddy/` 在 `.gitignore` 里，本地工作日志不进仓库，clone 后不会恢复。
- 每次重新 `git clone` 后要补一次提交身份，否则 commit 会报 `no email was given`：
  ```bash
  git config user.name "fss520"
  git config user.email "fss520@users.noreply.github.com"
  ```
- 仓库：`https://github.com/fss520/ai-showcase.git`，Pages 发布源为 `main /`（站点根目录）。
