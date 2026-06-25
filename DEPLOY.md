# 部署说明：MPF 胸鳍行波拟合页面

把 `run-mpf/index.html` 通过 **Gitee → Cloudflare Pages** 部署到 `run-mpf.qianjiancheng.tech`。

---

## 一次性配置 Cloudflare Pages

### 1. 创建 Pages 项目

1. 打开 https://dash.cloudflare.com/ ，右上角语言切到 **中文**（如果还没切）
2. 左侧菜单点 **Workers 和 Pages**（Workers & Pages）
3. 点右上角 **创建应用程序**（Create application）
4. 选 **Pages** 标签卡 → 点 **导入现有 Git 存储库**（Connect to Git）
5. 选 **Gitee**（首次需要 OAuth 授权，授权 `runmpfonline` 仓库）
6. 选仓库：**qian-jiancheng/runmpfonline**
7. 点 **初步设置**（Begin setup）

### 2. 构建配置

| 字段（中文界面） | 字段（英文界面） | 填写 |
|---|---|---|
| 项目名称 | Project name | `runmpfonline`（决定默认域名 `runmpfonline.pages.dev`） |
| 生产分支 | Production branch | `main` |
| 框架预设 | Framework preset | **无**（None）或 **静态**（Static） |
| 构建命令 | Build command | **留空** |
| 构建输出目录 | Build output directory | **留空**（如果必填，填 `/`） |
| 根目录（高级） | Root directory | **留空** |
| 环境变量 | Environment variables | 不需要 |

点 **保存并部署**（Save and Deploy）。首次会跑一次部署，纯静态约 1-2 分钟完成。

### 3. 绑定自定义域名

1. Pages 项目页 → 顶部 **自定义域**（Custom domains）标签 → 点 **设置自定义域**（Set up a custom domain）
2. 输入：`run-mpf.qianjiancheng.tech`
3. 点 **继续**（Continue）
4. Cloudflare 会自动在 `qianjiancheng.tech` 下添加 CNAME 记录（`run-mpf → runmpfonline.pages.dev`）
5. 等待状态变成 **有效**（Active），通常 1-2 分钟，SSL 证书会自动签发

完成后访问 `https://run-mpf.qianjiancheng.tech/` 即可看到页面。

---

## 更新内容

本地修改后：

```bash
git add .
git commit -m "更新 MPF 页面"
git push gitee main
```

Cloudflare Pages 会自动检测到 Gitee 仓库的 push（默认有 webhook），触发重新部署，约 30 秒到 2 分钟生效。

> 如果 webhook 没触发：
> - Pages 项目 → **设置**（Settings）→ **构建**（Builds）→ **配置 hooks**（Configure hooks）→ 复制 Webhook URL
> - 到 Gitee 仓库 **管理 → Webhook** → 添加该 URL

---

## 目录约定

```
webonline/
├── RUN_MPF.html          # 原始文件，保留作备份，不发布
├── run-mpf/
│   └── index.html        # 实际部署的入口（必须是 index.html）
└── DEPLOY.md             # 本文件
```

将来添加新页面，照这个模式建子目录 + `index.html` 即可，每个子目录可绑定一个子域名（如 `other.qianjiancheng.tech`）。

---

## 故障排查

| 现象 | 原因 | 处理 |
|---|---|---|
| 访问 404 | Cloudflare Pages 还在构建 | 等 1-3 分钟，或在 Pages → **部署**（Deployments）看构建日志 |
| 域名 SSL 报错 | 自定义域还未激活 | **自定义域** 页看状态，等待变成 **有效**（Active） |
| push 后没自动部署 | Gitee webhook 没接好 | 见上方"更新内容"段 |
| 页面打开后 JS 报错 | 浏览器缓存了旧版 | Ctrl+F5 强刷，或 Pages → **部署** → 最新部署 → **重试部署**（Retry deployment） |