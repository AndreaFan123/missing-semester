---
layout: page
title: 歷年課程
description: >
  查看 Missing Semester 歷年開課內容。
---

{% comment %} pop to remove default "posts" collection {% endcomment %}
{% assign sorted_collections = site.collections | sort: 'label' | pop | reverse %}
<ul>
{% for collection in sorted_collections %}
    {% if forloop.index == 1 %}
        <li><a href="/">{{ collection.label }}</a>（目前）</li>
    {% else %}
        <li><a href="/{{ collection.label }}/">{{ collection.label }}</a></li>
    {% endif %}
{% endfor %}
</ul>

每一年的課程內容都是完整獨立的。我們建議你從最新版教材開始學習。由於每年涵蓋的主題會有些差異，因此我們仍持續提供這門課較早版本的講義與影片。
