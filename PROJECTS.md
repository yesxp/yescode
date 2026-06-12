# Codex 项目部署指南

## 环境总览

| 组件 | 值 |
|---|---|
| GitHub 仓库 | `yesxp/yescode`（monorepo） |
| Vercel 项目 | `yescode` → `yescode.vercel.app` |
| 项目访问 | `yescode.vercel.app/<项目名>/` |
| GitHub SSH | `~/.ssh/id_ed25519` |
| Vercel CLI | v54.12.0 |
| Codex CLI | v0.139.0 |
| 编码模型 | Agnes AI（via codeproxy:8787） |

## 部署架构

```
yescode.vercel.app/              ← 项目目录页（index.html）
yescode.vercel.app/musk-resume/  ← 马斯克简历
yescode.vercel.app/project-b/    ← 项目B
yescode.vercel.app/project-c/    ← 项目C
```

- **一个仓库**：`yesxp/yescode`
- **一个 Vercel 项目**：`yescode`
- **子目录即路径**：每个项目一个文件夹，访问时加子目录名
- **根 index.html**：项目目录页，列出所有项目卡片

## 项目列表

| 项目名 | 子目录 | 访问地址 | 技术栈 |
|---|---|---|---|
| 马斯克简历 | `musk-resume/` | `yescode.vercel.app/musk-resume/` | HTML/CSS/JS |

> 新增项目：1) 创建子目录 2) 更新 index.html 添加卡片 3) 推送即部署

## 本地目录

```
/tmp/yescode/                  ← monorepo 本地克隆
├── index.html                 ← 项目目录页
├── musk-resume/index.html     ← 马斯克简历
└── <新项目>/                  ← Codex 写在这里

/tmp/<项目名>/                 ← Codex 工作目录（可选）
└── ...
```

## 标准部署流程

```bash
# 1. Codex 在 /tmp/<项目名>/ 写代码
bash ~/.hermes/scripts/codex-run.sh /tmp/<项目名> "读取 TASK.md 执行"

# 2. 同步到 yescode 仓库并推送
bash ~/.hermes/scripts/deploy.sh /tmp/<项目名> <项目名>

# 3. Vercel 自动部署（1-2分钟）
# 访问: yescode.vercel.app/<项目名>/
```

## 新项目 Checklist

### 用户操作（零）
- 无需操作，Vercel 会自动部署

### Hermes 操作（自动）
- [ ] 创建 `/tmp/<项目名>/` 工作目录
- [ ] 写 TASK.md
- [ ] 启动 Codex + Agnes 执行
- [ ] 验收产出
- [ ] 运行 deploy.sh 同步到 monorepo
- [ ] 更新 index.html 添加项目卡片
- [ ] 推送到 GitHub
- [ ] 确认 Vercel 部署成功
- [ ] 交付预览 URL

## Vercel 配置

| 配置项 | 值 |
|---|---|
| Framework Preset | Other |
| Root Directory | `.` (根目录) |
| Build Command | 留空 |
| Output Directory | `.` |

## 技术约束

- 纯前端项目（HTML/CSS/JS/React/Vue/uni-app H5）
- uni-app 项目 Build Command: `npm run build:h5`，Output: `dist/build/h5`
- Vercel 免费版只支持 Public 仓库
- npm install 需加 `--legacy-peer-deps`（uni-app）

## uni-app 环境

| 组件 | 版本 |
|---|---|
| uni-app 编译器 | 4.66 (vue3) |
| Vue | 3.5.x |
| Vite | 6.3.x |
| TypeScript | 5.8.x |

### uni-app 部署到 yescode

```bash
# uni-app 项目构建后，将 dist/build/h5/ 内容复制到子目录
cd /tmp/<项目名>
npm run build:h5
cp -r dist/build/h5/* /tmp/yescode/<项目名>/
cd /tmp/yescode
git add -A && git commit -m "deploy: <项目名>" && git push
```
