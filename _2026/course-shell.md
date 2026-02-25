---
layout: lecture
title: "課程總覽 + Shell 入門"
description: >
  了解這門課的動機，並開始使用 shell。
thumbnail: /static/assets/thumbnails/2026/lec1.png
date: 2026-01-12
ready: true
video:
  aspect: 56.25
  id: MSgoeuMqUmU
---

# 我們是誰？

這門課由 [Anish](https://anish.io/)、
[Jon](https://thesquareplanet.com/) 和 [Jose](http://josejg.com/) 共同授課。我們都曾是 MIT 的學生，
並且在還是學生時就創辦了這門 MIT IAP 課程。你可以透過
[missing-semester@mit.edu](mailto:missing-semester@mit.edu) 聯絡我們。

我們不是領薪授課，也不會以任何方式將這門課商業化。我們把所有
[課程教材](https://missing.csail.mit.edu/) 和
[課程錄影](https://www.youtube.com/@MissingSemester) 都免費公開在網路上。
如果你想支持我們，最好的方式就是幫忙把這門課分享出去。如果你是公司、
大學，或其他讓更多學員使用這些內容的組織，也歡迎寄信給我們分享你的
使用經驗或回饋，讓我們知道這些內容對你們的幫助 :)

# 動機

身為資訊工作者，我們知道電腦非常擅長處理重複性工作。然而，我們太常忘記：
這件事不只適用在我們寫的程式上，也同樣適用在我們「使用電腦」這件事本身。
其實我們手邊有非常多工具，可以讓我們在處理各種電腦相關問題時更有效率，
也能解決更複雜的任務。但很多人只用了其中一小部分；只背得出幾句「魔法咒語」，
勉強能做事，一卡關就盲目地從網路上複製貼上指令。

這門課就是想[解決這個問題](/about/)。

我們希望教你把已知工具發揮到最大，介紹你新的工具加入工具箱，
也希望點燃你自己探索（甚至打造）更多工具的熱情。這就是我們認為多數
資工課程裡「缺少的那一學期」。

# 課程結構

這門不計學分的課程包含九堂每堂 1 小時的講座，每堂都聚焦在一個
[特定主題](/2026/)。各堂內容大多可獨立理解，不過隨著課程進行，
我們會預設你已熟悉前面幾堂的內容。我們會提供線上講義，但課堂上
可能會有一些講義裡沒有的內容（例如 demo）。和往年一樣，我們會錄影並上傳到
[online](https://www.youtube.com/@MissingSemester)。

我們想在幾堂 1 小時的課裡涵蓋很多內容，所以密度會比較高。為了讓你能依照自己的步調消化，每一堂都附有一組練習，帶你走過該堂重點。我們不會安排固定辦公時間
，但非常鼓勵你在 [OSSU Discord](https://ossu.dev/#community)
的 `#missing-semester-forum` 發問，或寄信到
[missing-semester@mit.edu](mailto:missing-semester@mit.edu)。

由於時間有限，我們沒辦法像完整學期課程那樣，對每個工具都深入到相同程度。
在可能的情況下，我們會提供延伸資源，幫你繼續深入某個工具或主題；如果你對
某個方向特別有興趣，也歡迎直接聯絡我們，我們很樂意給你建議！

最後，如果你對課程有任何回饋，也請寄信到
[missing-semester@mit.edu](mailto:missing-semester@mit.edu)。

# 主題 1：Shell

{% comment %}
lecturer: Jon
{% endcomment %}

## 什麼是 shell？

現代電腦有很多不同的操作介面：炫麗的圖形介面、語音介面、AR/VR，
以及近年常見的 LLM。這些對 80% 的情境都很好用，但它們常常在本質上
受到限制——你不能按不存在的按鈕，也不能下達沒被設計過的語音指令。
想完整發揮電腦提供的能力，我們得回到比較「傳統」的文字介面：Shell。

幾乎所有你會接觸到的平台，都有某種形式的 shell，而且很多平台還有多種
shell 可選。雖然細節各有不同，但核心概念差不多：讓你執行程式、提供輸入，
並以半結構化的方式查看輸出。

要打開 shell 的 _prompt_（也就是輸入指令的地方），你需要先有一個 _terminal_，
也就是 shell 的視覺化介面。你的裝置通常已經內建，沒有的話也很容易安裝：

- **Linux：**
  按 `Ctrl + Alt + T`（大多數發行版可用），或在應用程式選單搜尋
  "Terminal"。
- **Windows：**
  按 `Win + R`，輸入 `cmd` 或 `powershell`，再按 Enter。
  也可以在開始選單搜尋 "Terminal" 或 "Command Prompt"。
- **macOS：**
  按 `Cmd + Space` 開啟 Spotlight，輸入 "Terminal" 後按 Enter。
  或在 Applications → Utilities → Terminal 裡找到它。

在 Linux 和 macOS 上，這通常會開啟 Bourne Again SHell，簡稱 "bash"。
它是使用最廣的 shell 之一，語法也和許多其他 shell 很相近。在 Windows 上，
你通常會進到 "batch" 或 "powershell"，取決於你執行哪個命令。這兩者屬於
Windows 生態系，雖然多數概念有對應，但不是本課重點。你比較應該使用
[Windows Subsystem for Linux](https://docs.microsoft.com/en-us/windows/wsl/)
或 Linux 虛擬機。

也有其他 shell，常提供比 bash 更好的使用體驗（常見如 fish、zsh）。
它們很受歡迎（所有講師都有在用），但普及度仍不如 bash，而且底層概念
大多相同，所以本堂先不聚焦在這些 shell 上。

## 為什麼你該在意？

shell 不只是（通常）比「點來點去」更快，它還具備單一圖形化程式很難提供的表達能力。
接下來你會看到，shell 讓你能用很有創意的方式把多個程式 _組合_ 起來，
幾乎能自動化任何任務。

熟悉 shell 也很有助於你探索開源軟體世界（安裝教學常需要 shell）、
替專案建置持續整合（會在[程式碼品質講座](/2026/code-quality/)提到），
以及在其他程式出錯時進行除錯。

## 在 shell 中移動

打開 terminal 後，你會看到一個 _prompt_，通常長得像這樣：

```console
missing:~$
```

這就是 shell 的主要文字介面。它告訴你目前在主機 `missing` 上，
而且你的「目前工作目錄」（current working directory）是 `~`
（也就是 home 目錄的縮寫）。`$` 代表你現在不是 root 使用者
（稍後會再提）。在這個 prompt，你可以輸入 _command_，由 shell 解析執行。
最基本的操作就是執行程式：

```console
missing:~$ date
Fri 10 Jan 2020 11:49:31 AM EST
missing:~$
```

在這裡我們執行了 `date` 程式，它（不意外地）會印出目前日期與時間。
接著 shell 會等待下一個指令。你也可以帶 _arguments_（參數）來執行指令：

```console
missing:~$ echo hello
hello
```

這裡我們告訴 shell：執行 `echo`，參數是 `hello`。`echo` 只會把參數印出來。
shell 解析指令時，會先用空白切開，再把第一個字當作要執行的程式，
後續每個字都當成參數。如果參數裡面有空白或特殊字元（例如資料夾叫 "My Photos"），
你可以用 `'` 或 `"` 把整個參數包起來（`"My Photos"`），
或只對需要的字元用 `\` 跳出(中斷)（`My\ Photos`）。

對初學者來說，最重要的指令之一是 `man`（manual 的縮寫）。`man` 可以讓你查詢
系統中任何指令的詳細說明。比如執行 `man date`，你會看到 `date` 是做什麼、
有哪些參數可改變行為。多數指令也能用 `--help` 拿到精簡版說明。

> 除了 `man`，也建議安裝 [`tldr`](https://tldr.sh/)：它會直接在 terminal
> 顯示常見用法範例。LLM 也很適合拿來解釋指令如何運作，以及怎麼組合呼叫來完成你要的目標。

學完 `man` 後，下一個最重要的是 `cd`（change directory）。它其實是 shell 內建，
不是外部程式（所以 `which cd` 會顯示找不到）。你給它一個路徑後，該路徑就會成為
目前工作目錄。你也會在 prompt 中看到變化：

```console
missing:~$ cd /bin
missing:/bin$ cd /
missing:/$ cd ~
missing:~$
```

> 注意 shell 內建自動補全，很多時候按 `<TAB>` 就能更快補完整個路徑！

很多指令在沒特別指定時，都會以目前工作目錄為基準。如果你不確定自己在哪裡，
可以執行 `pwd`，或印出 `$PWD` 環境變數（`echo $PWD`），兩者都會顯示目前工作目錄。

目前工作目錄也讓我們可以使用 _relative_ path（相對路徑）。到目前為止看到的多半是
_absolute_ path（絕對路徑）——它們都從 `/` 開始，描述從檔案系統根目錄到目標位置的完整路徑。
實務上你會更常用相對路徑；之所以叫相對路徑，就是因為它相對於目前工作目錄。
在相對路徑（也就是 _不是_ 以 `/` 開頭）中，第一段路徑會先在目前工作目錄底下查找，
後面段落再照常往下走。例如：

```console
missing:~$ cd /
missing:/$ cd bin
missing:/bin$
```

每個目錄裡還有兩個「特殊」路徑元件：`.` 和 `..`。`.` 代表「目前目錄」，
`..` 代表「上一層目錄」。所以：

```console
missing:~$ cd /
missing:/$ cd bin/../bin/../bin/././../bin/..
missing:/$
```

對大多數指令參數來說，絕對路徑與相對路徑通常可以互換使用；只是用相對路徑時，
要時刻注意你目前工作目錄在哪裡！

> 建議安裝並使用
> [`zoxide`](https://github.com/ajeetdsouza/zoxide) 來加速 `cd`，
> `z` 會記住你常去的路徑，讓你用更少字就能跳轉。

## shell 裡有什麼可用？

但 shell 怎麼知道去哪裡找 `date` 或 `echo` 這些程式？當 shell 要執行指令時，
它會查看一個叫做 `$PATH` 的 _environment variable_（環境變數），裡面列出
shell 應該去哪幾個目錄找可執行程式：

```console
missing:~$ echo $PATH
/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
missing:~$ which echo
/bin/echo
missing:~$ /bin/echo $PATH
/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
```

當我們執行 `echo` 時，shell 會知道要找名為 `echo` 的程式，接著在 `$PATH`
中以 `:` 分隔的各目錄依序搜尋。找到後就執行它（前提是檔案有 _executable_ 權限，
稍後會提）。你可以用 `which` 查某個程式名稱實際對應哪個檔案。你也可以完全繞過 `$PATH`，
直接提供要執行檔案的 _path_。

這也給了我們一個線索，如何找出 shell 中 _所有_ 可執行程式：
把 `$PATH` 裡每個目錄的內容列出來。做法是把目錄路徑傳給用來列檔案的 `ls`：

```console
missing:~$ ls /bin
```

> 你可以考慮安裝並使用 [`eza`](https://eza.rocks/) 來取代 `ls`，可讀性更好。

在大多數電腦上這會列出 _非常多_ 程式，這裡我們只聚焦幾個重要的。先看簡單的：

- `cat file`：印出 `file` 內容。
- `sort file`：把 `file` 各行排序後輸出。
- `uniq file`：移除 `file` 中連續重複的行。
- `head file` 和 `tail file`：分別輸出 `file` 開頭幾行與結尾幾行。

> 你可以考慮安裝並使用 [`bat`](https://github.com/sharkdp/bat)
> 來取代 `cat`，會有語法高亮和更好的捲動閱讀體驗。

還有 `grep pattern file`，會在 `file` 裡找出符合 `pattern` 的行。這個值得多花點時間，
因為它不只 _非常_ 實用，功能也比多數人想像中豐富。`pattern` 其實是
_regular expression_（正規表達式），可以描述非常複雜的模式——我們會在
[程式碼品質講座](/2026/code-quality/#regular-expressions)
中介紹。你也可以指定目錄而不是檔案（或省略，預設是 `.`），再加 `-r`
遞迴搜尋整個目錄中的檔案。

> 你也可以考慮安裝並使用
> [`ripgrep`](https://github.com/BurntSushi/ripgrep) 取代 `grep`，
> 速度更快、介面更友善（但可攜性較低）。
> `ripgrep` 預設也會遞迴搜尋目前工作目錄！

還有一些介面稍微複雜，但很有用的工具。第一個是 `sed`，它是可程式化的檔案編輯器。
`sed` 有自己的語言可做自動化編輯，最常見的用法是：

```console
missing:~$ sed -i 's/pattern/replacement/g' file
```

這會把 `file` 中所有 `pattern` 替換成 `replacement`。`-i` 表示就地修改（inline），
而不是保留原檔並把替換後內容印到終端機。`s/` 在 sed 語言裡表示「替換」；
`/` 用來分隔 pattern 和 replacement；最後的 `/g` 則表示每一行中的 _所有_ 匹配都要替換，
而不只第一個。和 `grep` 一樣，這裡的 `pattern` 也是正規表達式，因此有很強的表達能力。
此外，正規表達式替換還能讓 `replacement` 參照匹配到的部分；等一下會看到例子。

接著是 `find`，可以用來（遞迴地）尋找符合條件的檔案。例如：

```console
missing:~$ find ~/Downloads -type f -name "*.zip" -mtime +30
```

找出下載目錄中超過 30 天的 ZIP 檔。

```console
missing:~$ find ~ -type f -size +100M -exec ls -lh {} \;
```

找出 home 目錄中大於 100M 的檔案並列出。注意 `-exec` 會接受一個 _command_，
並以獨立的 `;` 結束（就像空白一樣通常需要 escape）。其中 `{}` 會被 `find`
替換成每個匹配檔案的路徑。

```console
missing:~$ find . -name "*.py" -exec grep -l "TODO" {} \;
```

找出包含 TODO 的 `.py` 檔案。

`find` 的語法一開始可能有點嚇人，但希望這些例子能讓你感受到它有多實用！

> 你也可以考慮安裝並使用 [`fd`](https://github.com/sharkdp/fd)
> 取代 `find`，體驗更友善（但可攜性較低！）。

接下來是 `awk`，它和 `sed` 一樣也有自己的語言。`sed` 偏向編輯檔案，
`awk` 偏向剖析檔案。`awk` 最常見用途是處理語法規則固定的資料檔（例如 CSV），
只取出每筆記錄（也就是每一行）中的特定欄位：

```console
missing:~$ awk '{print $2}' file
```

印出 `file` 每一行以空白分隔後的第二欄。若加上 `-F,`，
就會改成印出每一行以逗號分隔的第二欄。`awk` 還可以做更多事——
像是過濾資料列、計算聚合值等等——練習題會讓你稍微體驗一下。

把這些工具組合起來，就能做出很厲害的操作，例如：

```console
missing:~$ ssh myserver 'journalctl -u sshd -b-1 | grep "Disconnected from"' \
  | sed -E 's/.*Disconnected from .* user (.*) [^ ]+ port.*/\1/' \
  | sort | uniq -c \
  | sort -nk1,1 | tail -n10 \
  | awk '{print $2}' | paste -sd,
postgres,mysql,oracle,dell,ubuntu,inspur,test,admin,user,root
```

這個指令會從遠端伺服器抓取 SSH 日誌（下一堂會講更多 `ssh`），
搜尋斷線訊息、從每則訊息擷取使用者名稱，最後輸出ㄒ出現次數最多的前 10 名，
並用逗號串起來。全部只用一行指令！拆解每一步做了什麼，就留給你當練習。

## shell 語言（bash）

前面的例子引入了新概念：pipe（`|`）。它可以把一個程式的輸出串接成另一個程式的輸入。
之所以可行，是因為多數命令列程式在沒有給 `file` 參數時，會從「標準輸入」
（也就是你平常打字輸入的地方）讀資料。`|` 會把前一個程式的「標準輸出」
（平常印到 terminal 的內容）接到後一個程式的標準輸入。這讓你可以把 shell 程式自由 _組合_，也是 shell 能大幅提升生產力的原因之一！

事實上，多數 shell 都實作了一整套程式語言（例如 bash），
就像 Python 或 Ruby 一樣，有變數、條件判斷、迴圈、函式。你在 shell 裡輸入指令時，
其實就是在寫一小段由 shell 解譯執行的程式。今天不會把 bash 全部教完，
但有幾個片段特別實用：

先看重新導向（redirect）：`>file` 會把程式的標準輸出寫進 `file`，
而不是顯示在 terminal。這讓你之後更容易分析。`>>file` 代表追加到 `file` 尾端，
不覆蓋原內容。還有 `<file`，表示程式的標準輸入要從 `file` 讀，而不是鍵盤輸入。

> 這裡也順便介紹 `tee`。`tee` 會把標準輸入印到標準輸出（像 `cat` 一樣），
> 但 _同時_ 也會寫進檔案。所以 `verbose cmd | tee verbose.log | grep CRITICAL`
> 可以一邊保留完整詳細 log，一邊讓 terminal 只顯示你關心的內容！

再來是條件判斷：`if command1; then command2; command3; fi`
會先執行 `command1`，如果它沒有出錯，就再執行 `command2` 和 `command3`。
你也可以加 `else` 分支。最常拿來當 `command1` 的是 `test`
指令，常簡寫成 `[`，可用來判斷像「檔案是否存在」（`test -f file` / `[ -f file ]`）
或「字串是否相等」（`[ "$var" = "string" ]`）。在 bash 裡還有 `[[ ]]`，
它是 `test` 的「較安全」內建版本，在 quoting 方面怪異行為較少。

bash 也有兩種迴圈：`while` 和 `for`。`while command1; do
command2; command3; done` 和對應的 `if` 很像，但只要 `command1` 持續成功，
就會一直重複整段。`for varname in a b c d; do command; done`
會執行 `command` 四次，每次把 `$varname` 設成 `a`、`b`、`c`、`d` 其中之一。
實務上常不會手動列出項目，而是用「命令替換」（command substitution），像這樣：

```bash
for i in $(seq 1 10); do
```

這會先執行 `seq 1 10`（印出 1 到 10），再把整個 `$()` 替換成其輸出，
於是得到一個跑 10 次的 for 迴圈。在舊程式裡你有時會看到反引號
（像 ``for i in `seq 1 10`; do``）取代 `$()`，但你應該優先用 `$()`，
因為它可以巢狀。

雖然你 _可以_ 在 prompt 直接寫很長的 shell 指令，但通常更建議寫進 `.sh` 檔。
例如下面這個腳本會反覆執行程式直到失敗，只在失敗那次輸出結果，
同時在背景施加 CPU 壓力（例如可用來重現偶發失敗的測試）：

```bash
#!/bin/bash
set -euo pipefail

# 在背景啟動 CPU 壓力測試
stress --cpu 8 &
STRESS_PID=$!

# 設定 log 檔
LOGFILE="test_runs_$(date +%s).log"
echo "Logging to $LOGFILE"

# 持續執行測試直到失敗
RUN=1
while cargo test my_test > "$LOGFILE" 2>&1; do
    echo "Run $RUN passed"
    ((RUN++))
done

# 清理與回報
kill $STRESS_PID
echo "Test failed on run $RUN"
echo "Last 20 lines of output:"
tail -n 20 "$LOGFILE"
echo "Full log: $LOGFILE"
```

這裡有好幾個新概念，建議你花點時間研究，因為都很實用：
像是背景工作（`&`）可同時跑多個程式、比較進階的 [shell
重導向](https://www.gnu.org/software/bash/manual/html_node/Redirections.html)，
以及[算術展開](https://www.gnu.org/software/bash/manual/html_node/Arithmetic-Expansion.html)。

另外，程式最前面兩行值得特別講一下。第一行是 "shebang" —— 不只 shell script，
很多腳本語言檔案都會看到。當一個以 `#!/path` 開頭的檔案被執行時，
shell 會啟動 `/path` 的程式，並把該檔案內容當作輸入。對 shell script 來說，
就是把腳本內容交給 `/bin/bash`，但你也可以寫 Python 腳本，把 shebang 設成
`/usr/bin/python`！

第二行是讓 bash 更「嚴格」的做法，可避免很多 shell script 常見陷阱。`set`
可以帶很多參數，這裡先簡述：`-e` 代表任何指令失敗就提早結束腳本；`-u`
代表使用未定義變數時直接報錯，而不是默默當空字串；`-o pipefail`
則代表 `|` 管線中的任一程式失敗時，整個腳本也視為失敗並提早結束。

> shell 程式設計和其他語言一樣，是很深的主題。不過先提醒你：
> bash 的坑特別多，多到有[不只一個網站](https://tldp.org/LDP/abs/html/gotchas.html)
> 專門[整理這些陷阱](https://mywiki.wooledge.org/BashPitfalls)。
> 我非常建議你寫 shell script 時大量使用
> [shellcheck](https://www.shellcheck.net/)。LLM 也很適合用來撰寫與除錯
> shell script；當腳本長到 bash 很難維護（100+ 行）時，也可以幫你轉成
> 比較「正式」的程式語言（例如 Python）。

# 下一步

到這裡，你已經具備足夠的 shell 基礎來完成基本任務。你應該可以在系統裡移動、
找到想要的檔案，也能使用多數程式的基本功能。下一堂我們會談如何用 shell 與各種
實用命令列工具來執行並自動化更複雜的任務。

# 練習

本課每一堂都搭配一系列練習。有些會指定你完成特定任務，有些則是開放式探索，
像是「試著用 X 和 Y 程式」。我們非常鼓勵你親自動手做。

我們沒有提供這些練習的標準答案。如果你卡住了，歡迎到
[Discord](https://ossu.dev/#community) 的 `#missing-semester-forum` 發文，
或寄信告訴我們你目前嘗試過什麼，我們會盡力協助。這些練習也很適合拿來當作
和 LLM 對話的起始提示，讓你互動式深入主題。這些練習真正的價值在於
「探索答案的過程」，而不是答案本身。我們鼓勵你在過程中跟著好奇心延伸、
持續問「為什麼」，而不只是找最短解法。

1. 這門課需要使用 Unix shell（例如 Bash 或 ZSH）。如果你用 Linux 或 macOS，
   不需要額外設定。若你用 Windows，請確認你不是在用 `cmd.exe` 或
   PowerShell；你可以使用 [Windows Subsystem for
   Linux](https://docs.microsoft.com/en-us/windows/wsl/) 或 Linux 虛擬機來使用
   Unix 風格命令列工具。要確認你目前 shell 是否正確，可以執行
   `echo $SHELL`。如果看到像 `/bin/bash` 或 `/usr/bin/zsh`，代表你使用的是正確程式。

1. `ls` 的 `-l` 旗標是做什麼？執行 `ls -l /` 觀察輸出。每行最前面的 10 個字元
   代表什麼？（提示：`man ls`）

1. 在 `find ~/Downloads -type f -name "*.zip" -mtime +30` 這個指令中，
   `*.zip` 是一種 "glob"。glob 是什麼？建立一個測試目錄，放幾個檔案，
   試試看 `ls *.txt`、`ls file?.txt`、`ls {a,b,c}.txt` 這些模式。
   參考 [Pattern
   Matching](https://www.gnu.org/software/bash/manual/html_node/Pattern-Matching.html)
   參考 Bash 手冊。

1. `'single quotes'`、`"double quotes"` 和 `$'ANSI quotes'` 的差別是什麼？
   寫一個指令，輸出一段同時包含字面上的 `$`、`!` 與換行字元的字串。
   參考
   [Quoting](https://www.gnu.org/software/bash/manual/html_node/Quoting.html)。

1. shell 有三個標準串流：stdin（0）、stdout（1）、stderr（2）。
   執行 `ls /nonexistent /tmp`，把 stdout 重導向到一個檔案、stderr 重導向到另一個檔案。
   如果要把兩者都重導向到同一個檔案，該怎麼做？參考
   [Redirections](https://www.gnu.org/software/bash/manual/html_node/Redirections.html)。

1. `$?` 保存上一個指令的結束狀態（0 = 成功）。`&&` 只有前一個成功才執行下一個；
   `||` 只有前一個失敗才執行下一個。寫一行指令，只有在 `/tmp/mydir`
   尚不存在時才建立它。參考 [Exit
   Status](https://www.gnu.org/software/bash/manual/html_node/Exit-Status.html)。

1. 為什麼 `cd` 必須是 shell 內建，而不是獨立程式？（提示：思考子行程能與不能影響父行程的哪些狀態。）

1. 寫一個腳本，接收檔名作為參數（`$1`），並用 `test -f` 或 `[ -f ... ]`
   檢查檔案是否存在。依照檔案是否存在輸出不同訊息。參考 [Bash
   Conditional
   Expressions](https://www.gnu.org/software/bash/manual/html_node/Bash-Conditional-Expressions.html)。

1. 把上一題腳本存成檔案（例如 `check.sh`）。嘗試用 `./check.sh somefile`
   執行，會發生什麼？接著執行 `chmod +x check.sh` 再試一次。為什麼這步驟是必要的？
   （提示：比較 `chmod` 前後 `ls -l check.sh` 的結果。）

1. 如果在腳本中的 `set` 旗標加入 `-x` 會怎樣？用一個簡單腳本試試並觀察輸出。
    參考 [The Set
    Builtin](https://www.gnu.org/software/bash/manual/html_node/The-Set-Builtin.html)。

1. 寫一個指令，把某檔案複製成包含今天日期的備份檔名
    （例如 `notes.txt` → `notes_2026-01-12.txt`）。（提示：`$(date
    +%Y-%m-%d)`）。參考 [Command
    Substitution](https://www.gnu.org/software/bash/manual/html_node/Command-Substitution.html)。

1. 修改講義中的 flaky test 腳本，讓它把測試指令改為由參數傳入，
    而不是硬編碼 `cargo test my_test`。（提示：`$1` 或 `$@`）。參考 [Special
    Parameters](https://www.gnu.org/software/bash/manual/html_node/Special-Parameters.html)。

1. 用 pipe 找出你 home 目錄中最常見的 5 種副檔名。（提示：組合
    `find`、`grep` 或 `sed` 或 `awk`、`sort`、`uniq -c`、`head`。）

1. `xargs` 會把 stdin 的每一行轉成命令列參數。請搭配 `find` 和 `xargs`
    （不要用 `find -exec`）找出目錄內所有 `.sh` 檔，並用 `wc -l`
    計算每個檔案行數。加分：讓它也能處理檔名含空白的情況。（提示：`-print0`
    和 `-0`）。參考 `man xargs`。

1. 使用 `curl` 抓課程網站的 HTML
    （`https://missing.csail.mit.edu/`），再透過 pipe 給 `grep`
    計算列出了幾堂課。（提示：找一個每堂課只會出現一次的模式；
    用 `curl -s` 關閉進度輸出。）

1. [`jq`](https://jqlang.github.io/jq/) 是處理 JSON 的強大工具。用
    `curl` 抓取範例資料
    `https://microsoftedge.github.io/Demos/json-dummy-data/64KB.json`，
    再用 `jq` 只取出 `version` 大於 6 的人名。（提示：先 pipe 到 `jq .`
    觀察結構；接著試 `jq '.[] | select(...) | .name'`）

1. `awk` 可以根據欄位值篩選行並調整輸出。例如
    `awk '$3 ~ /pattern/ {$4=""; print}'` 會只印出第三欄符合 `pattern` 的行，
    並省略第四欄。請寫一個 `awk` 指令：只印出第二欄大於 100 的行，
    並交換第一欄與第三欄。可用此資料測試：
    `printf 'a 50 x\nb 150 y\nc 200 z\n'`

1. 拆解講義中的 SSH log 管線：每一步各自做了什麼？
    接著做一個類似的管線，從 `~/.bash_history`（或 `~/.zsh_history`）
    找出你最常使用的 shell 指令。
