# ai-portfolio-check · 车车的 AI 岗作品集检查 Skill

把你的作品集（个人网站）丢给 AI，它按车车的 10 条帮你过一遍：每条过不过、证据是什么、怎么改、最该先改哪三件。

v1 开源免费，拿去用。

10 条是什么，免费版全文在车车的 X 长文[《0 经验转 AI｜手把手教你作品集从 0 到 1 怎么做，我的焚诀就这 10 条》](https://x.com/Chechecheur/status/2129526073209876743)。这个 Skill 多的是每条「为什么」「怎么看」「不合格怎么改」和车车自己的例子。

## 怎么用

### Claude（Claude.ai 或 Claude Code）

1. 下载整个仓库（Code → Download ZIP），或者 `git clone https://github.com/ChecheChat/ai-portfolio-check`。
2. Claude.ai：设置 → Skills → 上传这个文件夹的 zip。Claude Code：把文件夹放进 `~/.claude/skills/ai-portfolio-check/`。
3. 新开对话，发：「帮我检查作品集，投 AI 产品经理，链接是 …」或者直接贴首页和项目页的文字、截图。

### ChatGPT、Gemini、豆包、Kimi 等

1. 打开 `prompts/system-prompt.md`。
2. 复制「---」之间的全部内容，作为对话的第一条发给 AI（ChatGPT 可以建一个 GPT 或 Project 把它放进 Instructions）。
3. 再把你的作品集链接、页面文字或截图发过去。

### 给 AI 什么材料效果最好

- 首页的全部文字 + 两三个你最看重的项目页的文字。
- 截图也行，首页一张、每个项目页一张。
- 你投的岗位和一份具体 JD。有 JD 检查会准很多。
- 只给链接的话，AI 不一定打得开，打不开它会让你贴文字。

## 文件

```
SKILL.md                  Claude 读的主文件：怎么查、输出什么格式、边界
references/checklist.md   10 条展开版：为什么、怎么看、不合格怎么改
references/examples.md    车车自己的例子，检查时引用
prompts/system-prompt.md  给不支持 Skill 的 AI 用的一整段提示词
CHANGELOG.md              版本记录
```

## 版本

v1.0（2026-12-06）：10 条检查，开源免费。后面的版本见 CHANGELOG。

## 许可

CC BY-NC-SA 4.0：可以用、可以改、可以转发，要署名车车，不能拿去卖。见 LICENSE。

## 作者

车车 · X [@Chechecheur](https://x.com/Chechecheur) · 微信 chilillll 备注「作品集」
