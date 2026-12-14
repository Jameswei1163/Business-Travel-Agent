# 差旅出行助手

通过对话规划差旅行程、查询差旅制度，并在地图和每日时间轴上查看行程。支持 Web 和命令行两种入口。

## 本地运行

按 [运行指南](文档和视频/如何运行.md) 安装 Python 依赖并配置模型密钥。启动 Web 版时，在两个终端分别运行以下命令。

**后端**

```bash
python -m uvicorn server:app --host 127.0.0.1 --port 8000
```

**前端**

```bash
cd web-next
npm ci
npm run dev
```

打开 [localhost:3000](http://localhost:3000)。仅使用命令行时，运行 `python cli.py`。

## 架构

[关键代码说明](文档和视频/关键代码说明.md) 介绍了各模块的职责。仓库不包含本地模型、运行记录和讲解视频。默认数据库密码和服务令牌仅供本地开发使用。

![系统架构](文档和视频/assets/architecture.png)
