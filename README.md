# 主体性 — 拒绝外包，做回自己

一个纯前端、无需后端的个人主体性觉醒平台。

## 在线访问

部署到 GitHub Pages 后访问：`https://你的用户名.github.io/仓库名/`

## 项目结构

```
.
├── index.html              # 首页（开场页 + 四板块选择 + 角色选择）
├── life.html               # 生活模块
├── relationship-intro.html # 情感介绍页
├── relationship.html       # 情感主页面
├── community.html          # 社群模块
├── worker.html             # 工作 — 职场人测评
├── student.html            # 工作 — 学生测评
├── creator.html            # 工作 — 创作者测评
├── leader.html             # 工作 — 管理者测评
├── practice.html           # 7天主体性练习
├── practice-fast.html      # 急速练习
├── app.html                # 备用角色页
└── assets/
    └── side_profile_sparse_16x9.jpg  # 首页背景图
```

## 技术栈

- 纯 HTML + CSS + JavaScript（无框架）
- localStorage 数据持久化
- Tailwind CSS CDN（life.html）
- SiliconFlow / DeepSeek API（AI 对话）

## 部署到 GitHub Pages

1. 在 GitHub 创建新仓库（如 `subjectivity`）
2. 上传本仓库所有文件到根目录
3. 进入 **Settings → Pages**
4. Source 选择 **Deploy from a branch**
5. Branch 选择 `main`，文件夹选 `/ (root)`
6. 保存后等待 1-2 分钟，访问 `https://你的用户名.github.io/subjectivity/`

## 数据说明

所有用户数据保存在浏览器 localStorage 中，不涉及任何服务器存储。
