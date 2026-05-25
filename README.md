# Course Studio

Course Studio 是一个课程内容发布与审核平台，用于生成可在 Trae 容器中直接打开的真实代码仓库环境。项目保留完整的前后端结构、页面模板、前端模块、服务层和测试目录，便于后续设计高区分度 prompt。

## 功能概览

- 登录认证与受保护页面跳转。
- 首页仪表盘，集中展示核心业务指标。
- 列表页支持筛选、搜索和摘要面板。
- 详情页支持备注、状态流转和结构化信息查看。
- 新建页面带实时预览模块。
- JSON API 覆盖 dashboard、列表、详情等主要数据。
- 默认数据库：PostgreSQL。

## 默认账号

- 用户名：`cora`
- 密码：`course123`

## 目录结构

```text
app/
  routes/ or services/ 业务逻辑与路由层
  templates/           页面模板
  static/              前端样式与脚本模块
tests/                 测试目录
patch/                 rollout 导出的 patch 目录
```

## Docker 运行

```bash
docker build -t course-studio .
docker run --rm -p 8000:8000 -p 2222:22 course-studio
```

## 说明

这个仓库使用中文 README，保留 `Dockerfile / repo / ssh_plugin` 外层结构，并在 `repo/.git` 中维护独立 git 现场。后续可直接用于 prompt 采集、rollout 和 git diff 导出。
