# openclaw-skill-arch-review

系统架构设计评审。分析业务场景，输出 Trade-off 对比，给出明确推荐方案。

## 功能

- 方案对比：列出多个方案的优势/劣势/适用场景
- Trade-off 分析：多维度矩阵对比
- 明确推荐：不废话，给出唯一推荐 + 理由
- 落地步骤：具体可执行的操作步骤

## 安装

将 `SKILL.md` 复制到 OpenClaw skills 目录即可。

## 使用场景

- 架构评审 / architecture review
- 方案选型 / tech stack 决策
- 高并发设计 / 微服务拆分
- Trade-off 分析需求

## 技术栈参考

- 数据库选型：PostgreSQL / MySQL / ClickHouse
- 缓存策略：穿透/击穿/雪崩
- 服务拆分：先单体后拆，按业务边界
- 同步 vs 异步：强一致用同步，削峰用 MQ
