# Engineer

我的跨專案工程心法與實作技能。

## [Ship-it 心法](skills/ship-it/SKILL.md)

用最少必要的複雜度解決真正的問題，以符合風險的成本證明結果，並為錯誤保留復原的能力。

十條原則涵蓋需求釐清、根因調查、設計取捨、驗證與交付。依任務風險選用，專案的必要檢查仍須保留。

### 在 Codex 使用

在 repo 根目錄執行以下指令，將技能連結到個人目錄。若已有同名技能，請改用下方的完整路徑方式。

```sh
mkdir -p "$HOME/.agents/skills"
ln -s "$PWD/skills/ship-it" "$HOME/.agents/skills/ship-it"
```

在新工作階段中呼叫技能，例如「$ship-it 修正匯出遺漏資料的問題，先重現，再驗證修正，做到本機測試通過為止。」

如果其他外掛也提供同名技能，可以直接指定檔案，例如「請依照 ~/Developer/engineer/skills/ship-it/SKILL.md 的 Ship-it 心法完成這個功能。」
