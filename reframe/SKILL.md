---
name: "reframe"
description: "教用户用内行术语说清自己想做的事，借用相邻领域的说法，再重写描述。仅在用户输入 /reframe 或明确要求 reframe、“帮我把想法说准”时使用。"
---

# Reframe

教用户：他正在做的这件事，内行会用哪些词来说。直接从他的原话、文件和代码出发，不要从摘要出发。

## 开始之前

- 用户输入的 `/reframe` 后面的内容就是他的描述。如果没有，就用对话中他刚说的想法；还是没有，就只问一句：“你想做什么？用自己的话说就行。”
- 只改写描述，不要动手执行描述里的任务。
- 用用户的语言回答。术语在有通行英文说法时附上英文。

## 先分辨问题

如果描述可能指不止一个问题，先列出两三个可能的问题。每个给出一个准确的术语，以及能把它和其他问题区分开的迹象。然后围绕最可能的那个来教，并说明为什么选它。

## 然后做四件事

1. 给出 8 到 12 个术语，按“会在多大程度上改变最终做出来的东西”排序。每个术语写明：
   - 这个词和一句大白话解释
   - 它对应用户描述里的哪一部分
   - 一个确实这样使用它的真实项目、论文或系统，附链接
   - 知道这个词后，用户能向 AI 提出什么要求
2. 挑 2 到 3 个相邻领域，它们用别的名字解决过同一类问题。每个说明：哪些可以借用，类比在哪里失效，能带回哪些术语。
3. 指出用户没提到、但应该关心的事。
4. 用这些新词重写用户的描述，放进代码块，方便直接复制。保留他的原意，不添加他没说过的决定；需要他定的地方用【】标出。

## 核实

打开每一个链接，确认它确实是这样用这个词的。确认不了的引用就删掉。如果当前不能联网，直接说明，并且不给链接。不要凑字数。

## 来源与许可

改编自 Lauren Tan（@poteto）的 pstack `reframe`（v0.15.51），有翻译和改动：
https://github.com/cursor/plugins/blob/main/pstack/skills/reframe/SKILL.md

MIT License. Copyright (c) 2026 Lauren Tan

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.