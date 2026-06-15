# 纯小白 (chunxiaobai) — 产品开发引导教练

> 一个 Qoder / Claude Code Skill，通过 3 阶段 9 轮结构化对话，引导非技术背景用户从模糊想法输出 AI 可直接执行的开发规格。

## 它能做什么？

很多人想用 AI 编程助手做产品，但不知道产品文档怎么写、服务器是什么、小程序和 App 有什么区别。

**纯小白** 就像一位经验丰富的产品教练，用聊天的方式帮你把想法变成一份清晰的开发方案——然后你把这份方案交给 AI 开发助手，它就能按规划帮你把产品做出来。

## 对话流程

```
阶段一：发现（Discovery）— 搞清楚要做什么
  R1  想法与痛点        → 一句话定位 + 现有痛点
  R2  现实与平台        → 平台/服务器/合规概念科普
  R3  可行性验证        → ROI 评估（含 Kill Switch）

阶段二：定义（Define）— 搞清楚怎么做
  R4  用户、功能与隐私   → 用户画像 + MVP 功能清单 + 隐私方案
  R5  设计方向          → 视觉风格 + 参考产品
  R6  技术方案          → 技术栈 + AI 选型 + 成本预估

阶段三：交付（Deliver）— 输出开发规格
  R7  装备检查          → 开发环境 + 开发者账号 + 服务器 + 安全
  R8  规范守护          → 自动抓取平台文档生成规则文件
  R9  输出与启动        → 生成 7 个开发规格文件
```

## 输出文件

完成全部对话后，自动生成：

```
chunxiaobai-output/
├── PRD.md                 # 产品需求文档
├── SPEC.md                # 技术规格（数据模型/API/路由）
├── MVP-checklist.md       # MVP 功能清单 + 验收标准
├── roadmap.md             # 开发路线图 + 里程碑
├── cost-estimate.md       # 成本预估表
├── platform-rules.md      # 平台开发规则（AI 的"宪法"）
└── privacy.md             # 隐私方案说明
```

## 安装

### 方式一：Qoder

将本仓库克隆到 `~/.qoder/skills/` 目录下：

```bash
git clone https://github.com/13261356410-a11y/chunxiaobai-skill.git ~/.qoder/skills/chunxiaobai
```

### 方式二：Claude Code

将本仓库克隆到项目目录下的 `.claude/skills/` 中：

```bash
mkdir -p .claude/skills
git clone https://github.com/13261356410-a11y/chunxiaobai-skill.git .claude/skills/chunxiaobai
```

## 使用

在对话中说出以下任一触发词即可启动：

- "我有一个想法"
- "帮我规划产品"
- "我想做一个 App"
- "产品需求"
- "纯小白"
- "产品开发引导"

也可以直接使用斜杠命令：

```
/chunxiaobai
```

## 核心特性

| 特性 | 说明 |
|------|------|
| **三级兜底机制** | 答不出来？降维选择题 → AI 推荐确认 → 标记待定 |
| **现实认知校准** | 平台/服务器/备案概念用生活类比解释 |
| **ROI 验证** | 5 问评估投入产出比，不合适就换方向 |
| **隐私检查点** | 自动检测敏感数据需求，选择存储方案 |
| **平台规范守护** | 自动抓取官方文档生成开发规则，防止跨平台编码错误 |
| **会话恢复** | 中断后说"恢复进度"即可续接 |
| **安全清单** | 根据产品类型自动确定安全等级 |

## 适用平台

- Web 网站（Next.js / Vue / React）
- 微信小程序 / uni-app
- iOS（SwiftUI）
- Android
- HarmonyOS / ArkTS

## 文件结构

```
chunxiaobai/
├── SKILL.md                              # 主文件：对话协议 + 流程定义
├── references/                           # 参考知识库
│   ├── reality-check.md                  # 现实认知校准（平台/服务器/合规）
│   ├── roi-framework.md                  # ROI 验证框架 + Kill Switch
│   ├── fallback-protocol.md              # 三级兜底机制
│   ├── privacy-checkpoint.md             # 隐私检查点
│   ├── sharing-guide.md                  # 分享功能子问卷
│   ├── platform-registry.md              # 平台文档搜索索引
│   ├── dev-environment.md                # 开发环境与工具链
│   ├── developer-account.md              # 开发者账号与变现路径
│   ├── security-basics.md                # 应用安全基础清单
│   └── server-guide.md                   # 服务器选购指南
└── templates/                            # 输出模板
    ├── prd-template.md                   # PRD 模板
    ├── output-templates.md               # SPEC / MVP / 路线图 / 成本模板
    └── platform-rules-template.md        # 平台规则文件模板
```

## 许可证

MIT License
