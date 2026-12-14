# 股票一哥 · 静态页

博主帖子观察页（静态资源）。行情由浏览器直连东财/腾讯公开接口刷新，线上也可实时看价。

## 本地预览

```bash
python -m http.server 8800
```

浏览器打开 http://127.0.0.1:8800/

完整帖子监控与 SSE 推送需在本机运行上级目录的 `serve.py`。

## GitHub Pages

推送到 `main` 后，Actions 会自动发布到 GitHub Pages。

> 纯静态托管无 SSE；帖子列表仍依赖提交时的 `data.json`。行情不再依赖仓库里的 `quotes.json` 快照。