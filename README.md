# AI 售后助手（ai-after-sales-assistant）

> 一句话目标：做一个能查订单、查退货政策、按规则判断资格、证据不足时明确说“不确定”、**不擅自提交退货申请**的售后问答 Agent。

一个基于 **Spring Boot + Spring AI Alibaba + AgentScope Java** 的 RAG + Agent 项目，同时是 Java 后端转 AI 应用方向的 24 周学习主线。

## 当前状态

- 阶段：**L01（准备与定位）**，已有最小 Spring Boot 工程与 `/api/health`
- 计划开工：2026-12-28 ｜ 计划收尾：2027-06-27
- 最新里程碑：无

## 项目要解决什么

用户问：“我上周买的耳机还能退吗？”

系统需要：

1. 查订单签收时间（工具调用查业务接口，不塞进向量库）
2. 检索退货政策（RAG，保留条款号、版本、生效期等元数据）
3. 按确定性规则判断是否满足退货条件（LLM 只负责解释，不负责算资格）
4. 证据不足时明确说“不确定”，不瞎编
5. 提交退货申请前必须由用户显式确认，且幂等防重复

## 技术栈

| 类别 | 选型 |
|---|---|
| 语言 / 构建 | Java（目标 JDK 17+）、Maven |
| 后端框架 | Spring Boot |
| AI 框架 | Spring AI Alibaba、AgentScope Java |
| 数据存储 | MySQL、Redis、向量存储（待 ADR 确定） |
| 大模型 | OpenAI 兼容接口（DeepSeek / 通义等，密钥只放环境变量） |

## 工程重点

权限校验 ｜ 超时预算 ｜ 有限重试 ｜ 降级开关与熔断 ｜ 限流 ｜ 幂等 ｜ 人工确认 ｜ 调用审计 ｜ token 成本统计 ｜ 敏感信息脱敏

## 里程碑

| 标签 | 内容 | 状态 |
|---|---|---|
| `v0.1-chat` | 直接调用模型、`/ai/chat`、超时/重试/降级/成本台账 | 未开始 |
| `v0.2-rag` | 解析、切分、向量检索、元数据过滤、引用与拒答、评估集 | 未开始 |
| `v0.3-agent` | 工具调用、单 Agent、会话状态、人工确认、幂等提交 | 未开始 |
| `v0.4-hardened` | 截止时间、限流、安全、审计、费用预算 | 未开始 |
| `v1.0.0` | 可运行项目、完整 README、演示 | 未开始 |

## 如何启动

环境要求：JDK 17+（`JAVA_HOME` 必须指向 JDK 17，不要指向 JDK 8）、Maven（直接用项目自带的 Maven Wrapper `mvnw`，版本 3.10.2）、Git、IDEA；后续需要 Docker 或本地 MySQL/Redis。

```bash
cd backend
./mvnw test        # 运行测试（Windows CMD/PowerShell 用 mvnw.cmd test）
./mvnw spring-boot:run
curl http://localhost:8578/api/health
# {"status":"UP","timestamp":"..."}
```

## 目录规划

```text
ai-after-sales-assistant/
├── README.md
├── .gitignore
├── .env.example          # 环境变量样例（不含真实密钥）
├── docs/                 # 设计文档、学习日志、周复盘、面试题库
├── kb/policies/          # 自造售后政策语料（示例数据）
├── eval/                 # RAG / Agent 评估集与报告
└── backend/              # Spring Boot 后端（Maven 工程，包名 com.yaohuweiwin.aftersales）
```

## 文档

- [24 周总计划](./java-to-ai-plan.md)
- [24 周逐日学习计划](./java-to-ai-daily-plan.md)

## 数据与合规

只使用自写笔记、公开资料、自造的售后政策文档和假订单数据；不提交公司机密、真实客户信息或真实密钥。
