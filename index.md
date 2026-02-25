---
layout: page
title: 你的電腦科學教育中遺漏的一學期
description: >
  精通強大的工具，讓你成為更高效的電腦科學家與程式設計師。
subtitle: IAP 2026
nositetitle: true
---

課堂會教你許多電腦科學的進階主題，從作業系統到機器學習都有，
但有一個關鍵主題卻很少被涵蓋，通常是留給學生自己摸索：
那就是熟練使用各種工具。我們會教你如何精通命令列、
使用強大的文字編輯器、善用版本控制系統的進階功能，還有更多內容！

學生在求學期間會花上數百小時使用這些工具（整個職涯更可能上千小時），
因此讓使用體驗盡可能順暢無阻是非常值得的。熟練這些工具不只能讓你
少花時間摸索「怎麼讓工具照你的方式工作」，也能讓你解決以前看起來
幾乎不可能完成的複雜問題。

近年來，隨著 AI 驅動與 AI 強化工具、工作流程的導入，
軟體工程的許多面向也正在快速變化。只要在了解其限制的前提下
恰當使用，這些工具通常能為電腦科學實務工作者帶來顯著效益，
因此很值得培養實際操作能力。由於 AI 是跨領域的賦能技術，
我們不會另外開一堂獨立的 AI 課程；而是把最新、適用的
AI 工具與技巧直接整合到每一堂課中。

歡迎閱讀這門課的[開課動機](/about/)。

{% comment %}
# 報名

填寫這份[報名表](https://forms.gle/j2wMzi7qeiZmzEWy9)，即可報名 IAP 2026 課程。
{% endcomment %}

# 課程時程

{% comment %}
**Lecture**: [35-225](https://whereis.mit.edu/?go=35), 1:30--2:30pm（_例外_：1/16 週五為 3--4pm）<br>
**Discussion**: [OSSU Discord](https://ossu.dev/#community)（`#missing-semester-forum` 可當作 Piazza 使用，`#missing-semester` 可和課程同學／講師聊天）
{% endcomment %}

<ul>
{% assign lectures = site['2026'] | sort: 'date' %}
{% for lecture in lectures %}
    {% if lecture.phony != true %}
        <li>
        <strong>{{ lecture.date | date: '%-m/%d/%y' }}</strong>:
        {% if lecture.ready %}
            <a href="{{ lecture.url }}">{{ lecture.title }}</a>
        {% else %}
            {{ lecture.title }} {% if lecture.noclass %}[停課]{% endif %}
        {% endif %}
        </li>
    {% endif %}
{% endfor %}
</ul>

{% comment %}
Lecture 影片會在課後立即提供給 MIT 學生（透過 Panopto）。系統有個限制：只有擁有 MIT Kerberos 帳號的人能存取原始課程影片。我們正在剪輯課程影片並上傳到 YouTube。目前已有幾支上線；其餘預計會在二月中前上傳完成。

如果你不想等到 2026 年 1 月，也可以先看看這門課
[上一屆](/2020/)的內容，涵蓋了許多相同主題。
{% endcomment %}

你可以在 [YouTube](https://www.youtube.com/playlist?list=PLyzOVJj3bHQunmnnTXrNbZnBaCA-ieK4L) 觀看課程影片。

你可以在 [OSSU Discord](https://ossu.dev/#community) 討論這門課（`#missing-semester-forum` 可當作 Piazza 使用，`#missing-semester` 可和課程同學／講師聊天）。

# 課程資訊

**授課教師**：本課由 [Anish](https://anish.io/)、[Jon](https://thesquareplanet.com/)、與 [Jose](https://josejg.com/) 共同授課。<br>
**聯絡方式**：如有問題，請寄信至 [missing-semester@mit.edu](mailto:missing-semester@mit.edu)。

# MIT 以外

我們也把這門課分享給 MIT 之外的社群，希望更多人能
受益於這些資源。你可以在以下平台看到相關貼文與討論：

 - Hacker News（[2026](https://news.ycombinator.com/item?id=47124171)、[2020](https://news.ycombinator.com/item?id=22226380)、[2019](https://news.ycombinator.com/item?id=19078281)）
 - Lobsters（[2026](https://lobste.rs/s/q4ykw7/missing_semester_your_cs_education_2026)、[2020](https://lobste.rs/s/ti1k98/missing_semester_your_cs_education_mit)、[2019](https://lobste.rs/s/h6157x/mit_hacker_tools_lecture_series_on)）
 - r/learnprogramming（[2026](https://www.reddit.com/r/learnprogramming/comments/1r93yk6/the_missing_semester_of_your_cs_education_2026/)、[2020](https://www.reddit.com/r/learnprogramming/comments/eyagda/the_missing_semester_of_your_cs_education_mit/)、[2019](https://www.reddit.com/r/learnprogramming/comments/an42uu/mit_hacker_tools_a_lecture_series_on_programmer/)）
 - r/programming（[2020](https://www.reddit.com/r/programming/comments/eyagcd/the_missing_semester_of_your_cs_education_mit/)、[2019](https://www.reddit.com/r/programming/comments/an3xki/mit_hacker_tools_a_lecture_series_on_programmer/)）
 - X（[2026](https://x.com/anishathalye/status/2024521145777848588)、[2020](https://twitter.com/jonhoo/status/1224383452591509507)、[2019](https://x.com/jonhoo/status/1090323977766137858)）
 - Bluesky（[2026](https://bsky.app/profile/jonhoo.eu/post/3mfa2bhyuj22i)）
 - Mastodon（[2026](https://fosstodon.org/@jonhoo/116098318361854057)）
 - LinkedIn（[2026](https://www.linkedin.com/posts/anishathalye_i-returned-to-mit-during-iap-january-term-activity-7430285026933522433-Ehr9)）
 - YouTube（[2026](https://www.youtube.com/playlist?list=PLyzOVJj3bHQunmnnTXrNbZnBaCA-ieK4L)、[2020](https://www.youtube.com/playlist?list=PLyzOVJj3bHQuloKGG59rS43e29ro7I57J)、[2019](https://www.youtube.com/playlist?list=PLyzOVJj3bHQuiujH1lpn8cA9dsyulbYRv)）

# 翻譯版本

{% comment %} 請依字母順序排列 {% endcomment %}

- [阿拉伯文](https://missing-semester-ar.github.io/)
- [孟加拉文](https://missing-semester-bn.github.io/)
- [簡體中文](https://missing-semester-cn.github.io/)
- [德文](https://missing-semester-de.github.io/)
- [義大利文](https://missing-semester-it.github.io/)
- [日文](https://missing-semester-jp.github.io/)
- [康納達文](https://missing-semester-kn.github.io/)
- [韓文](https://missing-semester-kr.github.io/)
- [波斯文](https://missing-semester-fa.github.io/)
- [葡萄牙文](https://missing-semester-pt.github.io/)
- [俄文](https://missing-semester-rus.github.io/)
- [塞爾維亞文](https://netboxify.com/missing-semester/)
- [西班牙文](https://missing-semester-esp.github.io/)
- [泰文](https://missing-semester-th.github.io/)
- [土耳其文](https://missing-semester-tr.github.io/)
- [越南文](https://missing-semester-vn.github.io/)

註：以上為社群提供的外部翻譯連結，我們尚未逐一審核其內容。

你有製作這門課講義的翻譯版本嗎？歡迎送出
[pull request](https://github.com/missing-semester/missing-semester/pulls)，
我們就能把它加入清單！

## 致謝

{% comment %}
2026 致謝；過往年度的致謝請見各年度頁面
{% endcomment %}

我們感謝 Elaine Mello 與 [MIT Open Learning](https://openlearning.mit.edu/)，讓我們能夠錄製課程影片。也感謝 Luis Turino 與 [SIPB](https://sipb.mit.edu/) 對這門課的支持，並將其納入 [SIPB IAP 2026](https://sipb.mit.edu/iap/) 的一部分。

---

<div class="small center">
<p><a href="https://github.com/missing-semester/missing-semester">原始碼</a>。</p>
<p>採用 CC BY-NC-SA 授權。</p>
<p>貢獻與翻譯指南請見<a href="/license/">此處</a>。</p>
</div>
