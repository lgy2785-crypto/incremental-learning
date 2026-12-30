# Incremental Learning 渐进式学习

[English](README.md) · 简体中文

用这个 Skill 学习复杂主题时，助手会先列出学习路线，由你选择从哪里开始。每轮只讲一个知识点，等你明确表示理解或愿意继续，再往下讲。

## 安装

安装 Node.js 和 npm 后，在项目目录中运行 [Skills CLI](https://github.com/vercel-labs/skills)。

```sh
npx skills add lgy2785-crypto/incremental-learning
```

如果你使用 Codex，想按默认选项安装到当前项目，可以直接运行下面这条命令。

```sh
npx skills add lgy2785-crypto/incremental-learning --agent codex --yes
```

也可以下载仓库，把 [skills/incremental-learning](skills/incremental-learning) 文件夹完整复制到助手的技能目录，保留文件夹名和其中的 `SKILL.md`。

## 试一试

> 我会写 SQL，想一步步弄懂数据库索引为什么能加快查询。能讲讲数据库内部是怎么做的吗？

## 对话示例

**助手**<br>
这个问题可以分四步来看。

1. 全表扫描要读哪些数据
2. B 树如何指引查找方向
3. 数据库如何取出匹配的行
4. 什么情况下全表扫描反而更快

你想从哪一步开始？

**你**<br>
全表扫描我懂，从第 2 步开始。

**助手**<br>
假设 B 树的一个节点用 20 和 50 把键分成三个范围，分别是小于 20、从 20 到不足 50、以及大于等于 50。每个范围对应一个分支。利用这两个分界值，就能排除不相关的分支。要查找 37，你会走哪个分支？

**你**<br>
中间那个。这就算找到那行数据了吗？

**助手**<br>
分支选对了。目前我们只确定了下一步去哪里找，到了下一个节点，可能还要再缩小一次范围。要继续吗？

## 教学方式

[教学规则](skills/incremental-learning/SKILL.md)要求助手列完路线就停下来，每轮只讲一个知识点。你可以随时追问，助手会先解决问题，再回到刚才的位置。如果还有误解，助手会换个角度解释。准备好后，回复“继续”即可。

如果你只想查“Python 怎么反转列表”这样的具体写法，助手会直接回答。

## 许可证

[Apache 许可证 2.0 或后续版本](LICENSE)。
