# 说人话 · Plain Chinese Writing

给 GPT 和 Codex 用的中文写作插件。写论文时追问一句话的依据，写消息时把对方最关心的事放在前面。

## 试试看

假设图书馆延长了开放时间，夜间进馆记录从每周 80 人次增至 120 人次。

**原稿**

> 值得注意的是，开放时间的优化显著提升了学生的阅读热情，充分彰显了服务创新的重要意义。

**改稿**

> 延长开放时间后，每周夜间进馆人次从 80 增至 120。单看进馆记录，还分不清是来了更多学生，还是原来那批学生来得更勤了。

换成发给同学的消息，写成“图书馆今晚开到十点，我吃完饭再去”就够了。时间和安排需由用户提供。

## 怎么用

**自定义 GPT**　复制 [GPT.md](GPT.md) 全文到 GPT 的指令栏。普通对话也可以先粘贴指令，再发原稿。它只在载入这些指令的对话中生效。

**Codex**　仓库包含本地插件目录清单。也可以只用技能版。下载并解压源码，在仓库根目录运行下列命令之一，然后新开会话。目标目录已存在时先检查旧版。

Windows PowerShell

```powershell
$dest = "$HOME/.agents/skills/plain-chinese"
if (Test-Path $dest) { throw "已存在同名技能" }
New-Item -ItemType Directory -Force "$HOME/.agents/skills" | Out-Null
Copy-Item ./plugins/plain-chinese/skills/plain-chinese $dest -Recurse
```

macOS / Linux

```sh
mkdir -p ~/.agents/skills
test ! -e ~/.agents/skills/plain-chinese && cp -R plugins/plain-chinese/skills/plain-chinese ~/.agents/skills/
```

> $plain-chinese 请审阅这段综述。保留引文，指出哪些判断超出了材料能证明的范围。

## 三个验收用例

| 输入 | 检查点 |
| --- | --- |
| 改摘要。“本文根据校历发现，我校于九月开学。” | 直接写开学时间与来源。没有“本文”和第一人称，不猜校名。 |
| 润色正文。受访者说“我没去过”。 | 引号内逐字保留。正文不擅自解释缺席原因。 |
| 写条消息。我堵在路上，晚十分钟到。 | 保留第一人称和十分钟，不补虚构路线或理由。 |

插件只含文本指令和配置，不自带联网检索功能。重要引文请对照原件。修改规则时同步更新 [技能正文](plugins/plain-chinese/skills/plain-chinese/SKILL.md) 和 GPT.md。

[MIT License](LICENSE)
