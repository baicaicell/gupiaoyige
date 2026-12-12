# 股票一哥 · 静态页

博主帖子观察页（静态资源）。完整监控与行情刷新需在本机运行上级目录的 `serve.py`。

## 本地预览

```bash
python -m http.server 8800
```

浏览器打开 http://127.0.0.1:8800/

## GitHub Pages

推送到 `main` 后，Actions 会自动发布到 GitHub Pages。

> 纯静态托管不含后端：无 SSE，`data.json` / `quotes.json` 需在本地执行同步后再提交更新。