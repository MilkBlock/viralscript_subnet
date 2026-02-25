% ViralScript AI Subnet — 白皮书
% ViralScript Team
% 2026

# 项目愿景

- 基于 Bittensor 的结构化剧本生成子网
- 以 DAG 表示剧情依赖，提升逻辑清晰度
- 面向 AI 视频生产，降低上下文成本
- 支持多 Miner 协同，提升脚本质量

---

# 为什么是 DAG 剧本

- 传统模式：上下文堆叠，token 成本高
- ViralScript：Scene → 关键事件 → 角色任务
- 结构化拆分便于并行生成与评分
- 更适合 Production 平台的视频流水线

---

# 参与角色

- User：提出需求，签名 root，设定约束
- Validator：制定关键事件并进行评分
- Miner：生成 Scene 脚本并拆解角色 DAG
- Production：将 DAG 脚本转视频并公开发布
- Oracle：抓取传播数据，支持奖励结算

---

# 生命周期（Phase 1-2）

- Phase 1：User 定义事件/角色/场景并签名
- Phase 2：Miner 按 Validator 要求生成 Scene
- 多 Miner 可并行生成同一 Scene
- 系统基于多维度评分选择最佳脚本

---

# 生命周期（Phase 3-4）

- Phase 3：Validator 三层评分
- 结构完整度：因果、冲突、Hook、情绪曲线
- 可视化友好度：动作、对话、场景清晰度
- 传播潜力预测：AI 评估内容 virality
- Phase 4：Production 出片 + Oracle 采集传播数据

---

# 奖励机制：双池结构

- BasePool（60%）：结构奖励，立即结算
- ViralPool（40%）：传播奖励，延迟 30 天
- ViralPool 可与 Production 平台动态分成 70/30

---

# 核心公式

```text
BaseReward_i = ContextCost_i * 0.7 + UserFee_i

ViralScore_i = w1*log(views) + w2*like_ratio
             + w3*retention + w4*share_rate

ViralReward_i = (ViralScore_i / ΣViralScore_all) * ViralPool

AdjustedViralScore = ViralScore * exp(-anomaly_score)
```

---

# 抗女巫与公平性

- Stake 权重衰减抑制身份集群收益
- Commit-Reveal 防抄袭与抢跑
- Oracle 多源交叉验证传播真实性
- 异常流量惩罚防刷量套利

---

# 开放协议与增长飞轮

- DAG 协议开放给所有 Production 平台
- User root 签名提升创意归属与曝光
- 高质量剧本获得更高奖励
- 更多 Miner 参与推动内容质量上升
- 用户反馈持续提升评分模型精度

---

# 结语

ViralScript AI Subnet 通过

- 结构化 DAG 剧本
- 多 Miner 协作评分
- 真实传播驱动奖励

构建可持续的 AI 视频创作经济系统。
