# reframe

知道自己想要什么，却不知道内行怎么叫它？这个技能教你用专业术语把想法说准，再替你重写描述，让你向 AI 提出更好的问题。

它是一个 Agent Skill，适用于 Claude 等支持 `SKILL.md` 的 AI 工具，改编自 Lauren Tan（[@poteto](https://github.com/poteto)）的 [pstack `reframe`](https://github.com/cursor/plugins/blob/main/pstack/skills/reframe/SKILL.md)。

## 它会做什么

1. 列出你的描述可能指的两三个问题，挑出最可能的一个
2. 教你 8 到 12 个专业术语，按对结果的影响排序，并附上核实过的链接
3. 从 2 到 3 个相邻领域借用解决同类问题的说法
4. 指出你没提到、但应该关心的事
5. 用新词重写你的描述，方便直接复制去提问

它只改写描述，不会动手执行描述里的任务。

## 怎么用

输入 `/reframe`，后面写上你的原话，粗糙也没关系：

```text
/reframe 我想让孩子动手做一个桌宠，不想变成照着步骤抄，但又怕他们卡住就放弃
```

建议打开联网搜索，这样它才能逐个核实链接。如果你已经知道准确的术语，或者只是查一个事实，直接提问更快。

## 安装

**Claude Code**

```bash
git clone https://github.com/Xiaoxiaokangkang/my-skills.git
mkdir -p ~/.claude/skills
cp -r my-skills/reframe ~/.claude/skills/
```

**其他工具**：把 `reframe` 文件夹复制到该工具的技能目录。

## 和原版的区别

- 翻译成中文，并用用户的语言回答，术语附英文
- 针对聊天场景补充了没写描述、不能联网时的处理方式
- 明确只改写、不执行，需要用户决定的地方用【】标出

## 许可

[MIT](LICENSE)。原作版权归 Lauren Tan 所有。
