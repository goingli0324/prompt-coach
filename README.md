# prompt-coach(問對問題教練)

A Claude skill that turns a vague, underspecified request into a clearly structured **Goal / Constraints / Obstacle** breakdown, then produces a ready-to-use structured prompt.

大多數「AI 給的答案沒用」不是 AI 的問題,是問題問得太模糊。這個 skill 在回答之前,先把模糊的請求轉譯成三個具體要素,再據此產出真正有用的結構化提問:

- **目標 Goal** — 真正想達成、可驗證的結果
- **限制 Constraints** — 無法改變、必須接受的邊界條件
- **障礙 Obstacle** — 真正卡住目標的核心難題(通常不是表面症狀)

依使用者已講清楚的要素數量,自動切換「對話式引導」(逐步追問補齊)或「表單式框架」(直接給骨架自己填)兩種模式,最後收斂成一段可直接拿去問 AI 的結構化 prompt。

## Install

### Claude Code

```
git clone https://github.com/goingli0324/prompt-coach.git ~/.claude/skills/prompt-coach
```

### Claude app / claude.ai

Zip the folder as `prompt-coach.skill`(a plain ZIP containing `prompt-coach/SKILL.md`)and upload it in **Settings → Skills**.

## Contents

- `SKILL.md` — skill definition, triggers, the Goal/Constraints/Obstacle framework, and both coaching modes

## License

MIT — see [LICENSE](LICENSE).
