# Artemo OpenAI Backend (Lazy Init, MIME patched)

- 惰性初始化 OpenAI 客户端（缺 Key 不会导致启动失败）
- /analyze 支持前端传入图片 MIME（jpg/png）

## 部署步骤
1) 上传到 GitHub 仓库根目录（包含 app.py / requirements.txt / Procfile / railway.json）
2) Railway → New Project → Deploy from GitHub Repo
3) Variables → 新增 OPENAI_API_KEY=sk-...
4) Settings → Domains 复制域名，浏览器访问 / 应返回健康检查 JSON
