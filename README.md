# Copy Paste Muse（CPM）

把「多開一個 Meta Muse 帳號當 AI 員工」寫成一份 Claude Code skill。Agent 跑能自動的步驟，人只做本人才能做的：驗證碼、人機驗證、自拍、GitHub 登入、勾 repo。

A Claude Code skill (playbook) for onboarding a new Meta Muse account as an AI agent worker. The agent drives the browser for everything that can be automated; the human only handles verification codes, captcha, the selfie check, GitHub sign-in and repo selection.

- 2026-12-15 實際開了 6 隻（muse-9～muse-14）整理出來的，流程、分工、時間和踩過的坑都在 [SKILL.md](SKILL.md)。
- 只有流程說明，沒有附工具程式。

## 安裝

```sh
mkdir -p ~/.claude/skills/cpm
curl -fsSL https://raw.githubusercontent.com/HankHuang0516/copy-paste-muse/main/SKILL.md -o ~/.claude/skills/cpm/SKILL.md
```

開一個新的 Claude Code session，跟它說「用 cpm 開一個新的 muse」。

## 界線

密碼、驗證碼、人機驗證、自拍一律由帳號擁有者本人處理，agent 不打、不讀、不存。要電話就停下來，只用免費方案。細節見 [SKILL.md](SKILL.md)。

## 注意

Muse 是 Meta 的服務，使用前請自己看過它的使用條款。本 repo 和 Meta 沒有關係。

## License

MIT
