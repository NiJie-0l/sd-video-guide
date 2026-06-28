# SD 视频生成教程

Stable Diffusion 视频生成实操指南。涵盖基础概念、完整工作流、参数调优、问题排查。

## 内容

| 章节 | 说明 |
|------|------|
| [基础教程](docs/basics.md) | SD 视频生成核心概念与入门 |
| [实操 SOP](docs/sop.md) | 从提示词到成片的完整流程 |
| [经验沉淀](docs/tips.md) | 参数调优、踩坑记录、检索技巧 |
| [版本更新](docs/changelog.md) | 版本变更记录 |
| [推荐资源](docs/resources.md) | 工具、模型、预设 |

## 下载

素材与预设文件托管在腾讯 COS，页面内直接跳转下载。

## 部署

GitHub Pages 静态站点，无需服务器。

```bash
# 本地预览
python3 -m http.server 8000 -d docs/

# 部署：push 到 main 分支，GitHub Actions 自动发布
git push
```

## 许可

MIT
