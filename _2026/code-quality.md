---
layout: lecture
title: "程式碼品質"
description: >
  了解格式化、Lint、測試、持續整合等主題。
thumbnail: /static/assets/thumbnails/2026/lec9.png
date: 2026-01-23
ready: true
video:
  aspect: 56.25
  id: XBiLUNx84CQ
---

有很多工具與技巧可以幫助開發者寫出高品質程式碼。在這堂課中，我們會介紹：

- [格式化（Formatting）](#formatting)
- [Lint（Linting）](#linting)
- [測試（Testing）](#testing)
- [Pre-commit hooks](#pre-commit-hooks)
- [持續整合（Continuous integration）](#continuous-integration)
- [命令執行器（Command runners）](#command-runners)

另外，我們還會補充 [正規表示式（regular expressions）](#regular-expressions) 這個跨領域主題。它不只可用在程式碼品質（例如只執行符合特定模式的一部分測試），也常用在 IDE（例如搜尋與取代）等場景。

這些工具很多都是語言專用（例如 Python 的 [Ruff](https://docs.astral.sh/ruff/) lint/formatter）。也有些工具支援多種語言（例如 [Prettier](https://prettier.io/)）。不過核心概念幾乎是通用的：不論哪種程式語言，你都能找到 formatter、linter、測試函式庫等工具。

# 格式化（Formatting） {#formatting}

程式碼自動格式化工具（auto-formatter）會自動把程式碼排版得更整齊。這讓你能把注意力放在更深層、更有挑戰的問題上，而把瑣碎細節交給工具處理，例如字串要用 `'` 還是 `"`、二元運算子兩側加空白（`x + y` 而非 `x+y`）、`import` 排序、避免行長過長等。Formatter 的一大好處，是能讓同一個專案中的所有開發者使用一致的程式碼風格。

像 Prettier 這類工具通常[可高度設定](https://prettier.io/docs/configuration)；你應該把設定檔一起放進專案的[版本控制](/2026/version-control/)。也有些工具（如 [Black](https://github.com/psf/black) 與 [gofmt](https://pkg.go.dev/cmd/gofmt)）幾乎不能設定或可設定項目很少，藉此降低[無謂爭論（bikeshedding）](https://en.wikipedia.org/wiki/Law_of_triviality)。

你可以把 formatter 與 [IDE 整合](/2026/development-environment/#code-intelligence-and-language-servers)，讓程式碼在輸入時或儲存檔案時自動格式化。你也可以在專案加入 [EditorConfig](https://editorconfig.org/) 檔案，把像是各種檔案類型縮排寬度等專案層級設定傳達給 IDE。

# Lint（Linting） {#linting}

Linter 會做靜態分析（不執行程式就分析程式碼）來找出反模式與潛在問題。這類工具比 auto-formatter 分析得更深入，不只看表面語法；至於深度多深，會因工具而異。

Linter 內建一組組 _rules_（規則），通常也有可在專案層級設定的預設組合。有些規則可能會出現誤判（false positive），所以通常也能針對單一檔案或單行程式碼停用規則。

好的 linter 通常會提供內建說明或文件，解釋每一條規則在找什麼、為什麼這樣寫不好、以及更好的替代寫法。例如可參考 [Ruff](https://docs.astral.sh/ruff/) 的 [SIM102](https://docs.astral.sh/ruff/rules/collapsible-if/) 規則文件，它會抓出 Python 中不必要的巢狀 `if`。

有些 linter 不只能標示問題，也能自動修正部分問題。

除了語言專用 linter 之外，另一個好用工具是 [semgrep](https://github.com/semgrep/semgrep)。它是「語意版 grep」，在 AST 層級（而不是像 grep 一樣在字元層級）做比對，且支援多種語言。你可以用 semgrep 很方便地為專案撰寫自訂 lint 規則。舉例來說，如果你想避免 Python 裡危險的 `subprocess.Popen(..., shell=True)`，可以這樣找：

```bash
semgrep -l python -e "subprocess.Popen(..., shell=True, ...)"
```

# 測試（Testing） {#testing}

軟體測試是提升你對程式正確性信心的標準做法。你先寫程式，再寫另一段程式去驗證它；如果實際結果不符合預期，就讓測試報錯。

你可以用不同粒度來寫測試：針對單一函式的 _unit tests_、針對模組或服務互動的 _integration tests_、針對端到端情境的 _functional tests_。你也可以做 _test-driven development_（先寫測試再寫實作）。當你修掉 bug 後，可以補 _regression tests_，避免未來同樣功能再次壞掉。你還能寫 _property-based tests_：這類方法最早由 Haskell 的 [QuickCheck](https://hackage.haskell.org/package/QuickCheck) 推廣，後來在許多函式庫實作，例如 Python 的 [Hypothesis](https://hypothesis.readthedocs.io/)。哪種測試策略最好，要看你的專案；實務上通常會混合使用多種方法。

如果你的程式依賴外部系統（像資料庫或 Web API），在測試中常會 _mock_ 這些依賴，而不是在測試時真的去呼叫第三方服務。

## 程式碼覆蓋率（Code coverage）

程式碼覆蓋率是一種衡量測試品質的指標。它會看測試執行時，哪些程式碼行有被跑到，幫你確認是否覆蓋了各種路徑。Coverage 工具能顯示逐行覆蓋情況，幫助你補強測試。[Codecov](https://app.codecov.io) 這類服務也提供網頁介面，讓你追蹤專案歷史中的覆蓋率變化。

但和任何指標一樣，覆蓋率並不完美；不要過度追求數字，重點仍是寫出高品質測試。

# Pre-commit hooks {#pre-commit-hooks}

Git 的 pre-commit [hooks](https://git-scm.com/book/en/v2/Customizing-Git-Git-Hooks)（搭配 [pre-commit](https://pre-commit.com/) 框架會更好用）會在每次 Git commit 前自動執行你指定的程式。專案很常用 pre-commit hooks 在每次 commit 前自動跑 formatter、linter，有時也會跑測試，確保提交的程式碼符合專案風格且沒有特定問題。

# 持續整合（Continuous integration） {#continuous-integration}

像 [GitHub Actions](https://github.com/features/actions) 這類持續整合（CI）服務，可以在你每次 push（或每次 pull request、或依排程）時自動執行腳本。開發者常用 CI 來執行程式碼品質工具，包括 formatter、linter 與測試。對編譯式語言可確認能成功編譯；對靜態型別語言可確認能通過型別檢查。每次 push 都跑 CI，可抓到新提交引入主分支的錯誤；在 pull request 上跑可及早發現貢獻內容的問題；定期排程跑則能發現外部依賴造成的問題（例如有人誤發了表面上 [semver 相容](/2026/shipping-code/#releases--versioning) 但實際破壞相容性的版本）。

因為 CI 腳本是獨立於開發者本機執行，所以很適合跑較耗時的工作。例如你可以跑跨不同作業系統、不同語言版本的測試 _matrix_，確認軟體在各環境都能正常運作。

一般來說，CI 中執行的腳本不會直接修改你的程式碼：它通常會用「只檢查（check-only）」模式而不是「修正（fix）」模式。例如 formatter 在格式不符合時會回報錯誤，而不是直接改檔。

很多專案會在 README 放上 [狀態徽章（status badges）](https://docs.github.com/en/actions/how-tos/monitor-workflows/add-a-status-badge)，顯示 CI 狀態與覆蓋率等資訊。以下是 Missing Semester 目前的建置狀態：

[![Build Status](https://github.com/missing-semester/missing-semester/actions/workflows/build.yml/badge.svg)](https://github.com/missing-semester/missing-semester/actions/workflows/build.yml) [![Links Status](https://github.com/missing-semester/missing-semester/actions/workflows/links.yml/badge.svg)](https://github.com/missing-semester/missing-semester/actions/workflows/links.yml)

> 我們的 [連結檢查器](https://github.com/missing-semester/missing-semester/blob/master/.github/workflows/links.yml)（使用 [proof-html](https://github.com/anishathalye/proof-html) GitHub Action）常常失敗，通常是第三方網站本身的問題。不過它仍然幫我們抓出並修好許多壞連結（有時是打字錯誤，但更多時候是網站搬移內容卻沒設 redirect，或網站直接消失）。

想學會 CI 服務、formatter、linter 與測試函式庫的細節，一個很好的方式就是看範例。去 GitHub 找高品質開源專案——越接近你的專案越好（語言、領域、規模等）——然後研究它們的 `pyproject.toml`、`.github/workflows/`、`DEVELOPMENT.md` 等相關檔案。

## 持續部署（Continuous deployment）

持續部署會利用 CI 基礎設施來實際 _deploy_ 變更。以 Missing Semester 為例，我們把持續部署接到 GitHub Pages，所以每次 `git push` 更新講義後，網站都會自動建置並部署。你也可以在 CI 建立其他類型的[產物（artifacts）](/2026/shipping-code/)，例如應用程式二進位檔或服務用 Docker 映像檔。

# 命令執行器（Command runners） {#command-runners}

像 [just](https://github.com/casey/just) 這樣的命令執行器，可以簡化在專案中執行命令的流程。當你逐步建立專案的程式碼品質基礎設施時，不會希望每位開發者都要記住像 `uv run ruff check --fix` 這種長指令。有了命令執行器，這可以變成 `just lint`；同理也可有 `just format`、`just typecheck` 等指令，對應專案裡各種常用工具。

有些語言專用的專案/套件管理器本身就支援這類功能，代表你不一定要用 `just` 這種語言無關工具。例如 [npm](https://nodejs.org/en/learn/getting-started/an-introduction-to-the-npm-package-manager)（Node.js）的 `package.json` 裡 `scripts` 區段，以及 [Hatch](https://hatch.pypa.io/)（Python）的 `pyproject.toml` 裡 `tool.hatch.envs.*.scripts` 區段，都能做到。

# 正規表示式（Regular expressions） {#regular-expressions}

_Regular expressions_（常簡寫為「regex」）是一種用來表示字串集合的語言。Regex 模式常用在各種情境的樣式比對，例如命令列工具與 IDE。舉例來說，[ag](https://github.com/ggreer/the_silver_searcher) 支援 regex 做全程式庫搜尋（例如 `ag "import .* as .*"` 可找出 Python 中重新命名的匯入），而 [go test](https://pkg.go.dev/cmd/go#hdr-Test_packages) 提供 `-run [regexp]` 參數，可只執行部分測試。再者，多數程式語言都內建或有第三方函式庫支援 regex，因此你可以用在模式比對、驗證、剖析（parsing）等功能。

為了幫助你建立直覺，下面列出幾個 regex 模式範例。本講義採用 [Python regex 語法](https://docs.python.org/3/library/re.html)。Regex 有很多「方言」，彼此會有些差異，尤其在進階功能上。你可以用 [regex101](https://regex101.com/) 這類線上測試工具開發與除錯正規表示式。

- `abc` --- 比對文字 `"abc"`。
- `missing|semester` --- 比對字串 `"missing"` 或字串 `"semester"`。
- `\d{4}-\d{2}-\d{2}` --- 比對 YYYY-MM-DD 格式日期，例如 `"2026-01-14"`。它只檢查「四位數字-兩位數字-兩位數字」的型態，不會驗證日期是否合法，所以 `"2026-01-99"` 也會被比對到。
- `.+@.+` --- 比對電子郵件地址這類型態：前面有些文字、接著 `@`、後面再有些文字。這只做很基本的驗證，像 `"nonsense@@@email"` 也會被接受。理論上有可完美比對 email 且無誤判的 regex [存在](https://pdw.ex-parrot.com/Mail-RFC822-Address.html)，但實務上不太可用。

## Regex 語法

你可以在[這份文件](https://docs.python.org/3/library/re.html#regular-expression-syntax)找到完整的 regex 語法說明（網路上也有很多其他資源）。以下是一些基本積木：

- `abc`：當字元本身沒有特殊意義時，會比對該字面字串（這裡是 `"abc"`）
- `.`：比對任意單一字元
- `[abc]`：比對方括號內任一單一字元（這裡是 `"a"`、`"b"` 或 `"c"`）
- `[^abc]`：比對任一不在方括號內的單一字元（例如 `"d"`）
- `[a-f]`：比對範圍內任一單一字元（例如 `"c"`，但不是 `"q"`）
- `a|b`：比對任一模式（例如 `"a"` 或 `"b"`）
- `\d`：比對任一數字字元（例如 `"3"`）
- `\w`：比對任一單字字元（例如 `"x"`）
- `\b`：比對任一單字 _邊界_（例如在 `"missing semester"` 中，會比對 `"m"` 前、`"g"` 後、`"s"` 前、`"r"` 後）
- `(...)`：比對並分組一段模式
- `...?`：比對某模式 0 次或 1 次，例如 `words?` 可比對 `"word"` 或 `"words"`
- `...*`：比對某模式任意次，例如 `.*` 可比對任意長度的任意字元
- `...+`：比對某模式 1 次以上，例如 `\d+` 可比對一個以上的數字
- `...{N}`：精確比對某模式 N 次，例如 `\d{4}` 表示 4 位數字
- `\.`：比對字面上的 `.`
- `\\`：比對字面上的 `\`
- `^`：比對行首
- `$`：比對行尾

## 擷取群組與參照

如果你使用 regex 群組 `(...)`，就能在擷取或搜尋取代時引用其中子片段。舉例來說，若你只想從 YYYY-MM-DD 日期中取出月份，可用以下 Python 程式碼：

```python
>>> import re
>>> re.match(r"\d{4}-(\d{2})-\d{2}", "2026-01-14").group(1)
'01'
```

在文字編輯器中，你也能在取代模式裡參照擷取群組。不同 IDE 語法可能不同。例如在 VS Code 可用 `$1`、`$2` 等變數；在 Vim 可用 `\1`、`\2` 等方式參照群組。

## 限制

[正規語言（Regular languages）](https://en.wikipedia.org/wiki/Regular_language) 很強大，但也有限制；有些字串集合無法用標準 regex 表示（例如無法[寫出](https://en.wikipedia.org/wiki/Pumping_lemma_for_regular_languages)一個正規表示式去比對集合 {a^n b^n \| n &ge; 0}，也就是「若干個 `a` 後面接上相同數量 `b`」；更實際地說，像 HTML 這類語言就不是正規語言）。現代 regex 引擎在實務上支援像 lookahead、backreference 等功能，能力超出純正規語言，實際上也非常好用；但仍要知道它的表達能力依舊有邊界。若要處理更複雜語言，你可能需要更強的 parser（例如 [pyparsing](https://github.com/pyparsing/pyparsing)，一種 [PEG](https://en.wikipedia.org/wiki/Parsing_expression_grammar) parser）。

## 學習 regex

我們建議先掌握基礎（也就是本講義涵蓋的內容），再依需要查詢 regex 參考資料，而不是硬背整個語言。

對話式 AI 工具也很適合幫你產生 regex 模式。例如你可以用下面這個提示詞問你喜歡的 LLM：

```
Write a Python-style regex pattern that matches the requested path from log lines from Nginx. Here is an example log line:

169.254.1.1 - - [09/Jan/2026:21:28:51 +0000] "GET /feed.xml HTTP/2.0" 200 2995 "-" "python-requests/2.32.3"
```

# 練習 {#exercises}

1. 在你正在做的專案中設定 formatter、linter 與 pre-commit hooks。若錯誤很多，auto-formatting 應可先處理格式問題。對於 linter 錯誤，可以嘗試用 [AI agent](/2026/agentic-coding/) 一次修完。請確保 AI agent 能執行 linter 並看到結果，才能透過迭代循環把問題修乾淨。最後務必仔細檢查，確認 AI 沒有把你的程式改壞！
1. 學習一個你熟悉語言的測試函式庫，並在你的專案寫一個單元測試。執行 coverage 工具、產生 HTML 格式報告並觀察結果。你找得到被覆蓋到的程式碼行嗎？一開始覆蓋率很可能很低。請手動補一些測試來提升它。你也可以用 [AI agent](/2026/agentic-coding/) 幫忙提升覆蓋率；請確保 coding agent 能跑 coverage 測試並產出逐行報告，才知道該補哪裡。AI 產生的測試真的有品質嗎？
1. 在你正在做的專案中設定每次 push 都會跑的 CI。讓 CI 執行格式化、lint 與測試。故意把程式弄壞（例如新增一個 linter 違規），確認 CI 真的抓得到。
1. 試著寫一個 [regex 模式](#regular-expressions)，並用 `grep` 這個[命令列工具](/2026/course-shell/)去找程式碼中的 `subprocess.Popen(..., shell=True)`。接著嘗試「破壞」你的 regex。這時 [semgrep](#linting) 還能不能成功比對到會讓 grep 失效的危險程式碼？
1. 在 IDE 或文字編輯器練習 regex 搜尋取代：把[這份講義](https://raw.githubusercontent.com/missing-semester/missing-semester/refs/heads/master/_2026/code-quality.md)中的 `-` [Markdown 項目符號](https://spec.commonmark.org/0.31.2/#bullet-list-marker)改成 `*`。注意，直接把檔案裡所有 `-` 全部替換是錯的，因為很多 `-` 並不是項目符號。
1. 針對 `{"name": "Alyssa P. Hacker", "college": "MIT"}` 這種 JSON 結構，寫一個 regex 擷取 name（本例中是 `Alyssa P. Hacker`）。提示：你第一次可能會寫出擷取到 `Alyssa P. Hacker", "college": "MIT` 的 regex；請閱讀 [Python regex 文件](https://docs.python.org/3/library/re.html)裡關於 greedy quantifier 的說明，找出修正方式。
    1. 讓 regex 在 name 內含 `"` 字元時也能正常運作（在 JSON 中，雙引號可用 `\"` 跳脫）。
    1. 實務上我們**不建議**用 regex 解決複雜 parsing。請改用你程式語言的 JSON parser 完成此任務：撰寫一個命令列程式，從 stdin 讀入上述格式 JSON，並在 stdout 輸出 name。這應該只需要幾行程式。以 Python 來說，除了 `import json` 外，一行就能做到。
