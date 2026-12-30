# my-skills

我收集和改编的 AI 技能（Agent Skills）。每个文件夹是一个技能，里面有介绍和 `SKILL.md`。

| 技能 | 用途 | 来源 |
| --- | --- | --- |
| [reframe](reframe/) | 用内行术语把想法说准，再重写描述，提高提问质量 | 改编自 Lauren Tan（@poteto）的 [pstack](https://github.com/cursor/plugins/tree/main/pstack)，MIT |

## 安装

把想用的技能文件夹复制到 AI 工具的技能目录。以 Claude Code 为例：

```bash
git clone https://github.com/Xiaoxiaokangkang/my-skills.git
mkdir -p ~/.claude/skills
cp -r my-skills/reframe ~/.claude/skills/
```

各技能的许可见其文件夹内的 `LICENSE`。
