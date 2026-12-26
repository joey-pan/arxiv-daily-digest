# arXiv Daily Digest

[阅读最新一期](https://joey-pan.github.io/arxiv-daily-digest/) · [按日期浏览往期](https://joey-pan.github.io/arxiv-daily-digest/archive.html)

一份面向视觉生成与设计研究的中文论文日报。每天从 arXiv 选出最多 5 篇此前未推荐过的论文，重点关注图像生成、版面布局与视觉设计。

每篇导读概括研究贡献、方法和主要发现。可以展开英文摘要对照阅读，也可以直接打开 arXiv 页面或 PDF。导读由模型根据标题和摘要生成，实验细节请以论文原文为准。

## 论文怎么选

1. 从计算机视觉（cs.CV）、图形学（cs.GR）和多媒体（cs.MM）三个分类中获取最近提交的最多 300 篇论文，只考虑近 30 天首次提交的论文。
2. 根据预设的研究兴趣，对照标题、作者和摘要给出 0–100 分的相关性评分。分数反映论文与选题的匹配程度，不代表论文质量。
3. 按相关性排序，跳过已推荐的论文，为入选论文生成中文导读。所有读者看到同一期日报。

[每日任务](.github/workflows/daily-update.yml) 计划于北京时间 10:00 运行，更新后通过 GitHub Pages 发布。配置 Server 酱后，还可通过微信接收当期链接。

## 按自己的研究兴趣生成日报

在 [config.yaml](config.yaml) 中修改 `categories`、`preference.profile` 和 `max_papers_per_day`。如果研究方向与视觉设计相差较大，还需调整 [评分提示词](scripts/fetch_papers.py) 中的 `RANK_PROMPT_TEMPLATE`。已缓存的评分和已推荐记录会在后续运行中复用。

使用 Python 3.11，在本地设置环境变量 `DEEPSEEK_API_KEY` 后，从仓库根目录运行以下命令。首次运行可能需要为较多候选论文评分，会产生 API 费用。

```bash
python -m pip install -r requirements.txt
python scripts/run_all.py
```

打开 `public/index.html` 查看结果。上述命令会更新本地数据和网页，不会发布到 GitHub Pages 或发送微信通知。

如需自动发布，可 Fork 仓库，在 GitHub Pages 中选择 GitHub Actions，设置自己的 `site.base_url`，并在 Actions Secrets 中添加 `DEEPSEEK_API_KEY`。微信通知另需 `SERVERCHAN_KEY`。启用工作流后可先用 **Run workflow** 手动运行一次。
