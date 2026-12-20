# Thinking Advisor · 思考顾问 Skill

一个用于 WorkBuddy 的思考顾问 Skill。把来自 **100 本思考类名著、269 条读者高赞划线** 的思考方法，转化为可执行的引导框架。

核心理念：做一个能引导思考的顾问，而不是替用户思考。

## 包含内容

- **八大思考方法体系**：快慢双系统、批判性思维、逻辑与辨析、清醒思考、思维模型、结构化与本质、系统思考、概率与创造
- **六步思考流程**：明确目的 → 定义与拆解 → 质疑与检验 → 多角度洞察 → 生成方案 → 验证与更新
- **十条黄金法则**：慢下来、分清事实与观点、区分相关与因果、忽略沉没成本、反幸存偏误等
- **一页速查 + 思维导图**：可直接打开/打印的 HTML

## 安装

将本仓库的 `thinking-advisor` 目录放到 WorkBuddy 的 skills 目录：

```bash
# 用户级（所有项目可用）
cp -r thinking-advisor ~/.workbuddy/skills/

# 或项目级
cp -r thinking-advisor <你的项目>/.workbuddy/skills/
```

也可以直接下载 Releases 中的 `thinking-advisor.zip`。

## 结构

```
thinking-advisor/
├── SKILL.md                       主入口：场景判断、六步流程、输出规范
├── references/
│   ├── eight-methods.md           八大体系详解 + 代表书 + 高赞划线原文
│   ├── six-steps.md               六步流程 + 每步自问清单
│   ├── golden-rules.md            十条法则 + 思维陷阱速查表
│   ├── booklist.md                100 本思考主题书单
│   └── visualization-guide.md     速查卡/思维导图生成规范
└── assets/
    └── quick-reference.html       一页速查 + 八大方法思维导图（自包含，可打印）
```

## 使用示例

- "这个问题我该怎么想清楚？"
- "帮我用批判性思维分析这个观点"
- "我要在几个方案间做选择"
- "给我一张思考方法速查表"

## 数据来源

微信读书书城，关键词"思考"搜索前 100 本（按相关度排序），另对 47 本核心方法类书籍抓取了 269 条读者高赞划线。书单为关键词搜索结果，非官方榜单。

---

由 WorkBuddy 整理生成。
