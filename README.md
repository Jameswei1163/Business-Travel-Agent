# Business Travel Agent · 差旅出行助手

用对话安排商务出行。输入会议时间、出发地和预算，助手会比较交通方案、检查日程冲突，并把每天的安排整理成带地图的行程手册。

[运行指南](文档/如何运行.md) · [系统架构图](文档/assets/architecture.png) · [关键代码说明](文档/关键代码说明.md) · [评测用例](tests/eval/cases.json)

![行程手册中的每日时间轴](文档/assets/frontend_images/行程手册_每日时间轴.png)

## 从一场会议开始

> 下周三从上海去北京出差两天，下午两点要到国贸开会，周四晚上回上海。交通和住宿一共 3000 元，帮我安排行程。

拿到初版行程后，可以在同一段对话里继续调整。

| 接着问 | 可以查看的结果 |
| --- | --- |
| 如果去程改坐高铁，能赶上会议吗？ | 交通方案对比、到达时间与会议安排的冲突 |
| 会议提前到下午一点，其他安排不变。 | 按新时间重新排出的日程和地图路线 |
| 酒店每晚 650 元，符合公司的住宿标准吗？ | 从已导入的差旅制度中检索到的住宿标准和适用条件 |

| 行程路线 | 方案比价 |
| --- | --- |
| ![按天查看地点和路线](文档/assets/frontend_images/行程手册_地图路线.png) | ![对比不同出行方案](文档/assets/frontend_images/洞察_方案比价卡.png) |

仓库附带[示例制度](skills/ask-question/data/documents/)。用于企业内部时，请替换为本单位的制度并重建索引。票价与费用估算仅供规划参考，实际价格和余票以预订平台为准。

## 快速开始

以下命令使用 Bash，按 Python 3.13 和 Node.js 22.19+ 编写。先准备 DeepSeek API 密钥。

### 1. 安装依赖

```bash
git clone https://github.com/Jameswei1163/Business-Travel-Agent.git
cd Business-Travel-Agent
python3.13 -m venv venv
source venv/bin/activate
python -m pip install -r requirements.txt
```

设置环境变量 `DEEPSEEK_API_KEY`，或在项目根目录创建 `.deepseek-key`，文件中只写入密钥。请勿将密钥写入源码或提交到 Git。

### 2. 选择入口

**命令行**适合快速试用。在当前终端运行 `python cli.py`，输入用户 ID 后即可提问。

**Web 界面**支持地图、时间轴和费用图表。在当前终端启动 API。

```bash
python -m uvicorn server:app --host 127.0.0.1 --port 8000
```

在项目根目录打开第二个终端，启动前端。

```bash
cd web-next
npm ci
npm run dev
```

打开 [localhost:3000](http://localhost:3000) 开始对话。也可以通过 [FastAPI 文档](http://127.0.0.1:8000/docs) 查看接口。

### 3. 按需启用服务

- **制度问答**需要本地 BGE-M3 模型和 Milvus Lite 索引。首次使用前请按[运行指南](文档/如何运行.md)初始化知识库。
- **会话记忆**支持 PostgreSQL 和 Redis。服务不可用时，长期记忆保存在本地 JSON 文件中，短期记忆保存在进程内。
- **任务恢复**由可选的 pi-durable 服务提供。未启动该服务时，Python 在本地调度任务。

## 行程是怎样排出来的？

模型从对话中提取约束，例如“下午两点必须到国贸”和“总预算 3000 元”。[排程求解器](skills/plan-trip/script/solver.py) 使用 OR-Tools CP-SAT 处理时间窗、预算和必去事项。模型再根据求解结果组织回答。

| 模块 | 实现 |
| --- | --- |
| [意图识别与调度](agents/) | 结合历史对话选择技能，缺少关键行程信息时先追问 |
| [12 个差旅技能](skills/) | 按依赖关系执行信息检索、方案比较、行程规划和冲突检查 |
| [任务执行与恢复](services/pi-durable/) | 用 SQLite 保存任务检查点，支持中断后恢复 |
| [Web 前端](web-next/src/) | 使用 Next.js、React 和 MapLibre 展示行程与历史足迹 |
| [评测](tests/eval/) | 检查意图路由、回答质量、会话隔离及预算与冲突校验 |

更多实现细节见[关键代码说明](文档/关键代码说明.md)。运行 `python tests/eval/run_eval.py` 可生成评测报告，结果保存在 `tests/results/`。完整评测会调用模型，可能产生费用。
