# 🧰 AgentBox 中文 — 智能体工具箱

> 中文优先的 AI Agent Skill 合集，为中文用户场景深度优化。

## 🎯 简介

AgentBox 中文是一套专为中文场景打造的 OpenClaw Agent Skills 集合。覆盖投资信号扫描、小红书运营、记忆管理、生态分析等高频需求，开箱即用。

## 📦 Skills 列表

| Skill | 说明 |
|-------|------|
| 📈 **invest-signal-scanner** | A 股全市场信号扫描 — 涨停/跌停/异动/北向资金等多维度监控 |
| 📊 **skill-marketplace-analyzer** | Skill 生态分析 — 分析 OpenClaw SkillHub 趋势与热门技能 |
| 🧠 **memory-auto-review** | 记忆自动审查 — 定期清理过期/冗余记忆，保持 Agent 记忆健康 |
| 📱 **xhs-trend-scanner** | 小红书热点扫描 — 实时追踪小红书热门话题与趋势 |
| 🛍️ **xhs-product-picker** | 小红书选品 — 基于数据的爆款商品发现与推荐 |
| ✍️ **xhs-content-creator** | 小红书商笔创作 — AI 辅助生成高转化小红书图文内容 |

## 🚀 安装指南

```bash
# 安装单个 skill
openclaw skills install <skill-name>

# 例如安装 A 股信号扫描
openclaw skills install invest-signal-scanner
```

或克隆本仓库后手动复制到 `~/.openclaw/workspace/skills/` 目录：

```bash
git clone https://github.com/emilywudreamer/agentbox-cn.git
cp -r agentbox-cn/skills/<skill-name> ~/.openclaw/workspace/skills/
```

## 🤝 贡献指南

欢迎贡献新的中文 Skill！

1. Fork 本仓库
2. 创建 skill 目录，包含 `SKILL.md` 和必要配置
3. 确保 skill 描述和文档以中文为主
4. 提交 PR，附上使用示例

### Skill 规范

- `SKILL.md` 必须包含清晰的功能说明和使用方式
- 优先支持中文场景和中文数据源
- 建议附带示例输出

## 📄 License

MIT
