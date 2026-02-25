---
layout: lecture
title: "我們為什麼要開這門課"
---

在傳統的電腦科學教育中，你很可能會修很多介紹電腦科學進階主題的課，
從作業系統、程式語言到機器學習都有。但在許多學校裡，
有一個重要主題卻很少被正式教授，通常留給學生自己摸索：
對整個運算生態系的素養。

多年來，我們在 MIT 協助教授過多門課程，也一再發現許多學生對自己手邊
可用的工具了解有限。電腦本來就是為了自動化手動工作而設計，但學生常常
仍用人工方式做重複作業，或沒有充分發揮版本控制、文字編輯器等強大工具的價值。
最好的情況是效率不佳、浪費時間；最糟則可能導致資料遺失，
或無法完成某些任務。

這些主題通常不在大學正式課程中：學生往往沒有被教過如何使用這些工具，
至少沒有被教到高效率的使用方式，因此把大量時間與心力花在本來 _應該_ 很簡單的事上。
標準電腦科學課程中缺少了運算生態系的關鍵內容，而這些內容原本能讓學生的學習與工作
輕鬆許多。

# 你的電腦科學教育中遺漏的一學期

為了改善這個狀況，我們開設了一門課，涵蓋我們認為成為高效電腦科學家與程式設計師
所需的關鍵主題。這門課重視務實與實作，會用動手做的方式介紹工具與技巧，
讓你能立刻應用在各種實際情境中。這一版課程內容經過大幅修訂，
於 2026 年 1 月 MIT 的「Independent Activities Period」期間開課——
這是一個為期一個月、以短期學生課程為主的學期。雖然實體課程僅開放 MIT 社群參與，
我們會將所有教材與課程錄影公開給大眾。

如果你覺得這門課很適合你，以下是一些課程內容的具體範例：

## 命令層（Shell）

如何使用別名（alias）、腳本（script）與建置系統（build system）
自動化常見且重複的任務。不再需要從文件裡複製貼上指令，
不再需要「把這 15 個指令一個接一個跑完」，
也不再有「你忘了跑這一步」或「你忘了加這個參數」。

例如，快速搜尋歷史指令就能省下大量時間。下方示範會介紹幾個技巧，
教你如何在 shell 歷史中快速找出 `convert` 相關指令。

<video autoplay="autoplay" loop="loop" controls muted playsinline  oncontextmenu="return false;"  preload="auto"  class="demo">
  <source src="/static/media/demos/history.mp4" type="video/mp4">
</video>

## 版本控制

如何_正確地_使用版本控制，並善用它避免災難，與他人協作，
以及快速找出並隔離有問題的變更。不再需要 `rm -rf; git clone`，
不再被合併衝突困擾（至少會少很多），
也不再有大段被註解掉卻捨不得刪除的程式碼。
不用再焦慮「到底是哪裡把程式弄壞了」，
也不再出現「糟了，我們是不是把可用版本刪掉了？！」
我們甚至會教你如何透過 pull request 貢獻到別人的專案！

在下方示範中，我們會使用 `git bisect` 找出是哪個 commit 讓單元測試失敗，
再用 `git revert` 修復問題。
<video autoplay="autoplay" loop="loop" controls muted playsinline  oncontextmenu="return false;"  preload="auto"  class="demo">
  <source src="/static/media/demos/git.mp4" type="video/mp4">
</video>

## 文字編輯

如何在本機與遠端環境中，透過命令列高效率地編輯檔案，
並善用編輯器的進階功能。不再需要把檔案來回複製，
也不再做重複性的手動編輯。

Vim 巨集是它最好用的功能之一。下方示範會使用巢狀 Vim 巨集，
快速把一個 HTML 表格轉成 CSV 格式。
<video autoplay="autoplay" loop="loop" controls muted playsinline  oncontextmenu="return false;"  preload="auto"  class="demo">
  <source src="/static/media/demos/vim.mp4" type="video/mp4">
</video>

## 遠端機器

如何在遠端工作時，透過 SSH 金鑰與終端多工（terminal multiplexing）
保持流程穩定、腦袋清楚。不再需要為了同時跑兩個指令就開一堆終端機，
不再每次連線都要重打密碼，也不會因為網路斷線或筆電重開機就把工作全弄丟。

在下方示範中，我們會使用 `tmux` 讓遠端伺服器上的工作階段持續存在，
並使用 `mosh` 支援網路切換與暫時斷線。

<video autoplay="autoplay" loop="loop" controls muted playsinline  oncontextmenu="return false;"  preload="auto"  class="demo">
  <source src="/static/media/demos/ssh.mp4" type="video/mp4">
</video>

## 尋找檔案

如何快速找到你要的檔案。不再需要在專案裡一層一層點開，
才找到你想修改的那份程式碼。

在下方示範中，我們會用 `fd` 快速找檔案、用 `rg` 快速找程式片段。
也會示範如何使用 `fasd` 快速 `cd` 或 `vim` 到最近／常用的檔案與資料夾。

<video autoplay="autoplay" loop="loop" controls muted playsinline  oncontextmenu="return false;"  preload="auto"  class="demo">
  <source src="/static/media/demos/find.mp4" type="video/mp4">
</video>

## 資料整理（Data Wrangling）

如何直接在命令列中，快速又輕鬆地修改、檢視、解析、繪圖與運算資料與檔案。
不再需要從日誌檔反覆複製貼上，不再手動計算統計數據，
也不再依賴試算表手動畫圖。

## 程式碼品質與持續整合

如何使用自動格式化、Lint、測試與程式碼涵蓋率工具，提升程式碼品質。
不再有難以閱讀的程式碼，不再反覆出現回歸問題，
也不再有「在你電腦上可以跑、在別人電腦上就壞掉」的情況。

## 不只程式碼

如何寫出高品質文件、和開源維護者清楚溝通、提交可執行的 issue，
以及送出容易被合併的 pull request。不再讓使用者因為看不懂而無法上手你的軟體，
也不再遇到維護者長期沒有回應的情況。

# 結語

以上內容與更多主題，會在 9 堂課中逐步涵蓋；每堂課也都會附上練習，
幫助你自己更熟悉這些工具。如果你不想等到 2026 年 1 月，
也可以先看看這門課[上一屆](/2020/)的內容，涵蓋了許多相同主題。

不論你是線上或實體參與，我們都期待在一月見到你！

祝你 hacking 愉快，<br>
[Anish](https://anish.io/)、[Jon](https://thesquareplanet.com/)、與 [Jose](https://josejg.com/)
