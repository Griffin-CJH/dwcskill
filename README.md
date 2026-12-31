# dwcskill

大碗菜 Griffin 的开源 Skill 合集。装到豆包、WorkBuddy、Claude Code、Codex 等支持 Skill 的 Agent 里，直接用大白话说要做什么就行。

## 有哪些 Skill

| Skill | 能帮你做什么 |
|---|---|
| [`dwc-secretary`](./skills/dwc-secretary/) 私人秘书 | 你只管说话，它认出是哪件事，自己做或派帮手做，把你的每次修改变成下次照做的规则 |

## 安装

**能跑命令的 Agent**（Claude Code、Codex、豆包办公模式等）：

```bash
npx -y skills add Griffin-CJH/dwcskill -g --all
```

只装其中一个，把名字换成你要的：

```bash
npx -y skills add Griffin-CJH/dwcskill --skill dwc-secretary -g -y
```

**在「技能」页面上传**（豆包工作、WorkBuddy）：点 **Code → Download ZIP**，解压后，上传 `skills/` 里你要的那个文件夹。

装好后新开一个对话再用。

## 作者与许可

由 [Griffin-CJH](https://github.com/Griffin-CJH) 原创设计。以 [MIT 许可](./LICENSE) 开源，欢迎使用和修改；复用或二次分发时请保留作者署名，谢谢。
