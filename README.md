# WhoBot AI Skills

WhoBot AI 官方 Agent Skills 仓库。Skill 以纯文本文件提供
（SKILL.md + 参考资料），适配 Claude Code、OpenClaw、WorkBuddy、
Cursor、Cline 等 Agent 工具。部分 skill 会调用官方 CLI，运行要求见对应说明。

## Skill 列表

| Skill | 说明 | 安装 |
|---|---|---|
| [clean-commits](skills/clean-commits) | 生成干净、跟随仓库既有风格的 commit message，零 AI 水印 | `npx skills add whobot-ai/skills@clean-commits -g -y` |
| [whobot-phonecall-skill](skills/whobot-phonecall-skill) | 呼波特 AI 电话数字员工：选型找标杆、标杆介绍、体验通话、个人助理代拨、创建与调优员工、员工状态管理、上传线索外呼与完成通知 | `npx skills add whobot-ai/skills@whobot-phonecall-skill -g -y` |
| [whobot-agentmail](skills/whobot-agentmail) | 了解如何给 WhoBot 官方 Agent 邮箱 `agentmail@whobot.com` 写信，或复用其开源配置自建团队邮箱。[配置仓库](https://github.com/whobot-com/agentmail) | `npx skills add whobot-ai/skills@whobot-agentmail -g -y` |

### 呼波特 AI 电话数字员工

用自然语言帮企业挑选、体验、创建、配置和调优会打电话的 AI 数字员工，适用于回访、邀约、通知、线索筛选、电话销售、热线接听等场景。

- 找标杆：按行业和电话目标推荐合适的数字员工；选中后先介绍它的简介、介绍视频、案例录音和对话，不需要登录。
- 体验：网页语音对话或真实来电通话；电话结束后展示摘要、完整文字对话和录音。呼入（接听类）标杆可直接拨打公开体验号码体验。
- 个人助理：替你给餐厅、门店打电话办事（如订位），确认后直接拨出；到点打电话提醒你或家人、同事；查询和充值个人助理分钟，退款与发票在管理平台个人空间办理。
- 创建与调优：支持多种方式创建、配置和优化自己的数字员工，调整音色、语速和业务属性。
- 员工状态：查看并调整上岗、开工、休息、下岗培训、解雇。
- 线索外呼：用自有员工正式联系客户，上传名单，查看线索包统计，导出指定包的拨打结果，暂停或恢复；宿主能在已登录 CLI 的环境中运行定时任务时，可经你同意跟进支持的线索包，处理完成后通知你。
- 账号：登录、退出、查询企业账户余额。
- 涉及费用或真实拨打的操作，都会先确认再执行。
- 运行依赖 Node.js >= 20（含 npm、npx）和官方 `@whobot/cli`；安装与使用流程见 [SKILL.md](skills/whobot-phonecall-skill/SKILL.md) 及其参考资料。

## 安装方式

**一句话安装（推荐）**：把这句话发给你的 AI Agent（WorkBuddy、Claude Code、Codex、OpenClaw、Cursor 等）：

```text
请帮我安装呼波特的电话 Skill https://github.com/whobot-com/openclaw-whobot-skill
```

电话 Skill 完整文档（各平台接入、使用指南）：<https://whobot-com.github.io/openclaw-whobot-skill/>

**通用（推荐）：**

```bash
npx skills add whobot-ai/skills@<skill-name> -g -y
```

**Claude Code（插件市场）：**

```
/plugin marketplace add whobot-ai/skills
/plugin install whobot-skills@whobot-skills
```

**Claude Code 手动安装：**

```bash
git clone https://github.com/whobot-ai/skills && cp -r skills/skills/<skill-name> ~/.claude/skills/
```

**OpenClaw（ClawHub，适用于已在该渠道发布的 skill）：**

```bash
clawhub install <skill-name>
```

**ModelScope 魔搭：**

```bash
npx skills add https://modelscope.cn/skills/WhoBot/whobot-phonecall-skill
```

**WorkBuddy：** 直接对它说「帮我安装 whobot-ai/skills@<skill-name>」，
或手动复制到 `~/.workbuddy/skills/`。

## 新增 Skill

见 [docs/PUBLISHING.md](docs/PUBLISHING.md)（内部发布手册）与
[docs/skill-template/](docs/skill-template/)（模板）。

## License

MIT © WhoBot AI
