# 私人秘书 dwc-secretary

让 AI Agent 当你的私人秘书：你只管说话，它认出是哪件事，自己做或派帮手做，存好成果，把你的每次修改变成下次照做的规则。

> 早期版本，还在边用边改。

## 解决什么问题

- **同一件事，上次改好的地方这次又错。** 它把你的修改写进文件，新开对话也照着做。
- **几件不相干的事都在一个窗口里说，越做越乱。** 它把每件事分开记，做过别的事以后，新来的活派给一个干净的帮手去做。
- **做到一半关了软件，第二天要从头讲。** 每件活都有一张工作单，记着做到哪一步。

## 用起来是什么样

1. 你说「帮我批一下这份作文，按中考标准」。它做完，存好。
2. 你说「别用『错误』这种词，说『可以调整』；这次先别打分」。它改好，告诉你第一条以后都照做，第二条只管这次。
3. 过几天新开一个对话，你说「再批一份」。它照上次的规则做，分数照打。
4. 同类的事做多了，它会问你要不要建成一个项目。你不回答也没关系，规则不会丢。

它会在你的用户主目录里建一个这样的文件夹，都是能直接打开的文本文件：

```
~/dwc-knowledge-vault/
├── 总目录.md          有哪些项目
├── 临时记录.md        还没建成项目的事，每件一行
├── 临时/              这些事的工作单和成果
└── 英语作业/
    ├── 说明书.md      这是什么、有哪些流程和资料
    ├── 流程_批作业.md  怎么做，加上你改出来的规则
    ├── 工作单/        每件活一张：你的原话、做到哪、定了什么
    ├── 决定.md  记录.md
    ├── 资料/
    └── 成果/
```

## 安装

**最省事的办法**：把下面这段发给你的 Agent。

```text
请帮我安装 dwc-secretary 技能，仓库在 https://github.com/Griffin-CJH/dwcskill ，只装 skills/dwc-secretary 这一个。

1. 先读那个文件夹里的 README.md，照「安装」一节，用适合你这个软件的方式装好。
2. 把 README「每次自动生效」一节里的那段话，原样加到你的全局指令文件末尾。文件里原有的内容一个字都不要动；已经有这一段就换成新的。你改不了全局指令的话，把那段话发给我，告诉我该粘贴到哪里。
3. 做完告诉我：技能装在哪、改了哪个文件、加了什么。README 要求做的事超出这几步的，先问我。
```

**自己装**

- 能跑命令的 Agent（Claude Code、Codex 等）：

  ```bash
  npx -y skills add Griffin-CJH/dwcskill --skill dwc-secretary -g -y
  ```

- 在「技能」页面上传（豆包工作、WorkBuddy）：在[仓库首页](https://github.com/Griffin-CJH/dwcskill)点 **Code → Download ZIP**，解压后上传 `skills/dwc-secretary` 这个文件夹。

装好后新开一个对话再用。

## 每次自动生效

不加这段也能用，但 Agent 有时会忘了用它，小事尤其容易漏记。想让它每个对话都自动到岗，把下面这段加进**全局指令**：

```text
【dwc-secretary 开始】
消息以【秘书派活】开头，或者你是被别的 Agent 派来的：只做派给你的事，不要加载 dwc-secretary。
其他情况，也就是用户直接和你说话：每个对话处理第一条消息之前，先加载 dwc-secretary 技能，照它做。对话太长、记不清技能内容时，重新加载。用户说这次不用秘书，就不用。
【dwc-secretary 结束】
```

| 软件 | 加在哪 |
|---|---|
| Claude Code | `~/.claude/CLAUDE.md` 末尾。设过 `CLAUDE_CONFIG_DIR` 的，在那个目录里 |
| Codex | `~/.codex/AGENTS.md` 末尾。有 `AGENTS.override.md` 的，加在那份里 |
| WorkBuddy | 先试 `~/.codebuddy/CODEBUDDY.md`；新开对话没有自动用上，就加在项目的「指令」里 |
| 豆包工作 | 设置里的「工作任务偏好指令」，自己粘贴 |

更新 skill 时不用改这段。哪次不想用，说一句「这次不用秘书」。

## 卸载

删掉 `dwc-secretary` 技能文件夹，再删掉全局指令里「dwc-secretary 开始」到「dwc-secretary 结束」这一段。`~/dwc-knowledge-vault/` 是你自己的东西，留不留由你。

## 使用前要知道

- 需要能读写文件的 Agent，普通聊天模式用不了。
- **在自己电脑上运行**。云电脑、沙箱闲置后可能清空文件，规则会跟着消失。
- Agent 问能不能读写 `~/dwc-knowledge-vault/` 时，需要允许。
- 派帮手会多花一些额度。
- 它不会移动、改名或删除你原有的文件。

## 数据和隐私

所有记录都是你电脑上 `~/dwc-knowledge-vault/` 里的普通文本文件，本 skill 没有脚本、不联网。你使用的 AI 平台会读到这些内容。它不会把密码、证件号、银行卡号写进文件，也请不要主动放进去。

## 文件

| 文件 | 作用 |
|---|---|
| `SKILL.md` | 秘书怎么接待你 |
| `references/worker.md` | 动手干活的怎么干 |
| `references/manager.md` | 大活怎么拆、怎么合 |
| `references/dispatch.md` | 怎么派帮手、怎么叫回来 |
| `references/example.md` | 每种文件一份填好的例子 |

## 作者与许可

由 [Griffin-CJH](https://github.com/Griffin-CJH) 原创设计。以 [MIT 许可](https://github.com/Griffin-CJH/dwcskill/blob/main/LICENSE) 开源，欢迎使用和修改；复用或二次分发时请保留作者署名，谢谢。
