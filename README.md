## 你好，我是 Husky

做 **Agent 开发** 和 **后端开发**。

最近的两个项目是配套的：**平台**管数据标注和模型训练；平台出了问题，由 **Agent** 去查，指出是哪次提交、哪一行代码。

```mermaid
flowchart LR
    U(["“我的任务一直在等待”"]) --> A["故障排查 Agent"]
    A <--> G["MCP 工具网关<br/>找工具 · 限流熔断<br/>写操作审批 · 核对引用"]
    G <--> S["日志 · 数据<br/>服务状态 · 提交和代码"]
    S --- P["标注与训练平台<br/>多人标注 · 模型画框<br/>显卡调度 · 断线恢复"]
```

## [MCP 工具网关与故障排查 Agent](https://github.com/Husky8080/mcp-tool-router)

`Java 21` `Spring Boot` `Python` `FastAPI` `MCP` `RAG`

| 遇到的问题 | 怎么做 | 结果 |
|---|---|---|
| 525 个工具的说明占满上下文 | 只给模型“检索”和“调用”两个工具；BM25 + 向量检索，再重排 | 每次固定携带的工具定义 10.7 万 → **419** token |
| 省了 token，会不会选错工具 | 94 个任务的多轮闭环评测，再按轨迹改进 | 输入 token 少 **22 倍**，召回无显著下降（0.61）；附带相关工具后召回 **0.72**，少 13 倍 |
| Agent 编造依据 | 结论只能写证据编号，由网关核对并填入原文；再用程序核对数字 | 自造的 25 种故障，原因正确率 **95%**；公开基准 [RCAEval](https://github.com/phamquiluan/RCAEval) 的 198 个新案例，找对 **197** 个故障服务，“错了还写已确认”从 54 次降到 **12** 次 |
| 工具里藏恶意指令，或靠描述抢排名 | 规则 + LLM 复核 + 哈希锁定；上架前审计检索暴露度 | 28 个恶意定义全部检出；抢排名攻击的成功率降低 **72%** |
| 上游变慢、崩溃 | 限流、超时、熔断、分级降级 | 故障演练中，等待从 60.5 秒降到 **3.9 秒** |
| 模型推理慢 | 动态合批；定位到老显卡上 FP16 注意力的瓶颈 | 16 并发吞吐 **1.9 倍**；Qwen3-4B 长输入预填充 20 → **4.8 秒** |

**没有做到的**：判断故障类型还不够准；多 Agent 分工多花八成、没有更准，所以默认关闭。

直接看：[架构](https://github.com/Husky8080/mcp-tool-router#架构) · [闭环评测](https://github.com/Husky8080/mcp-tool-router#4-多轮-agent-闭环评测) · [上线演练](https://github.com/Husky8080/mcp-tool-router#8-上线演练真的上线会出什么问题) · [故障排查 Agent](https://github.com/Husky8080/mcp-tool-router/blob/main/ops/README.md) · [局限](https://github.com/Husky8080/mcp-tool-router#局限)

## [标注与训练平台](https://github.com/Husky8080/gpu-task-platform)

`Java 21` `Spring Boot` `MyBatis` `MySQL` `Redis` `RabbitMQ` `Vue 3` `SAM2`

给几个人共用几张显卡的小团队用：多人标注、模型帮忙画框、发布数据版本、排队训练、比较结果。

| 遇到的问题 | 怎么做 | 结果 |
|---|---|---|
| 很多人同时领标注 | `SKIP LOCKED` 领取，唯一索引防重复，版本号防旧页面覆盖 | 200 名模拟标注员并发，不重不丢 |
| 点一下就要出框 | 同一帧的特征只算一次，多人点击合批，队列有界 | 合批吞吐 **2.2 倍**；一张显卡支持 50 人同时标（模拟点击），P95 **343 毫秒** |
| 标注和训练抢显卡 | 标注优先；训练借空卡，要用时先存检查点再让出 | 约 **16 秒**后可以画框，训练之后接着跑 |
| 机器断线、平台重启 | 条件更新 + 执行次数 + 租约 | 5000 个任务不丢不重；平台或 MySQL 停 35 秒，真实训练不中断 |
| 结果存了，通知丢了 | 待发消息和结果写进同一个事务，发送确认，消费去重 | RabbitMQ 停机不丢消息，恢复后只通知一次 |
| 数据多了变慢 | 改写 SQL 和索引 | 100 万行下，任务列表 P50 3.8 秒 → **5 毫秒**，领取任务 491 → **53 毫秒** |

**没有做到的**：没有真实用户，多机是模拟的，只在一张真实显卡上验证过。

直接看：[架构](https://github.com/Husky8080/gpu-task-platform#架构) · [关键问题和做法](https://github.com/Husky8080/gpu-task-platform#关键问题和做法) · [压测](https://github.com/Husky8080/gpu-task-platform#压测) · [故障演练](https://github.com/Husky8080/gpu-task-platform#故障演练) · [没做到的](https://github.com/Husky8080/gpu-task-platform#没做到的)

## 其他项目

| 项目 | 做了什么 | 结果 |
|---|---|---|
| [Java 代码风险审查 Agent](https://github.com/Husky8080/java-risk-agent) | 规则召回 → 检测 Agent → 证据校验 → 验证 Agent，可以只审 PR 的改动 | 63 条候选上精确率 0.65 → **1.00**；202 个构造的 PR 检出 **89%** |
| [真实日志上的生成式召回与排序](https://github.com/Husky8080/genrec-kuairec) | 在 KuaiRecV2 上做语义 ID 生成式召回、业务约束解码、多路召回融合和粗排 | 约束解码 HR@10 **+14%**，单请求 p99 约 22 毫秒 |

## 技能

- **Agent 开发**：Function Calling、MCP、RAG、长期记忆、上下文工程、人在回路、Agent 评测、提示注入防护
- **后端开发**：Java / Spring Boot、MySQL、Redis、RabbitMQ、Python / FastAPI；做过限流熔断、压测与故障演练
- **其他**：PyTorch / DDP、Optuna、Qwen3 本地部署

以上数字都来自各仓库里的实验记录，测试条件、对照和局限也写在里面。
