# OpenClaw Personalizer

一个用于引导用户通过对话方式配置 OpenClaw agent 身份层与运行层的 skill。

English version: [README.md](README.md)

## 它能做什么

这个 skill 会引导用户创建或更新让 OpenClaw agent 更像“自己团队成员”的配置文件：

- `USER.md`：用户画像、偏好与上下文
- `SOUL.md`：agent 的核心身份与人格设定
- `IDENTITY.md`：agent 的速查卡片
- `AGENTS.md`：行为规则、记忆方式与安全边界
- `HEARTBEAT.md`：可选的健康检查文件，通常在真实使用一段时间后再加入

它的核心目标不是一次性把配置写“完美”，而是建立一个可以随着使用不断演化的配置系统。

## 安装

将本仓库放到你的本地 skills 目录中，并保持文件夹名为 `openclaw-personalizer`。

如果你的环境支持通过 git 安装 skill，也可以直接克隆：

```bash
git clone https://github.com/menghao01/openclaw-personalizer.git
```

## 使用方式

下面这些请求都很适合触发这个 skill：

- “帮我配置一下 OpenClaw agent”
- “我想重新定义 agent 的人格和风格”
- “帮我新增一个专门做研究的子 agent”
- “把我的写作偏好更新到 USER.md 里”

触发后，skill 会通过分阶段的对话，引导用户构建或更新配置。

## 工作方式

### 第一层：身份层

定义 agent 是谁，以及它服务的是谁，包括：

- 用户的背景与偏好
- agent 的名字、角色和人格
- 工作原则与协作关系

### 第二层：运行层

定义 agent 应该如何工作、如何避免重复犯错，包括：

- 每次会话开始时要做什么
- 如何记录记忆和纠正
- 有哪些安全边界
- 如何把纠正沉淀为长期配置

### 核心理念

模型本身不会自动变聪明，但围绕模型的上下文会越来越丰富。

只要每次纠正都能沉淀到配置文件里，同类错误在未来重复发生的概率就会越来越低。

## 附带参考资料

| 文件 | 用途 |
|------|------|
| `references/personalities.md` | 角色人格映射，帮助用户给 agent 找到合适的气质参考 |
| `references/principles.md` | 常见 agent 角色的原则模板 |
| `references/preferences.md` | 用户偏好、写作风格与禁忌项清单 |
| `references/examples.md` | 真实配置示例 |

## Evals

`evals/evals.json` 包含了一些示例提示词和期望行为，可用于做基础验证。

## 仓库结构

```text
openclaw-personalizer/
|-- SKILL.md
|-- README.md
|-- README.zh-CN.md
|-- evals/
|   `-- evals.json
`-- references/
    |-- examples.md
    |-- personalities.md
    |-- preferences.md
    `-- principles.md
```

## 说明

- 这个 skill 强调渐进式配置，而不是第一天就把一切定死。
- 它更倾向于保留已有配置，只修改用户明确提出要调整的部分。
- 它支持按用户语言生成内容，同时保持配置结构稳定。
