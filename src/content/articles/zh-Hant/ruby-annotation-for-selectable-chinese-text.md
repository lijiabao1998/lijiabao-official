---
title: "直排注音該做成圖片嗎？用原生 HTML 留住可選取的漢字"
description: "中文讀音不一定要塞進一張圖片。用原生 HTML 將漢字、讀音與退化顯示分開，並實測複製、換行和實際朗讀。"
date: 2026-12-05
tags: ["網頁開發", "HTML", "無障礙"]
draft: false
sources:
  - title: "MDN Web Docs：The Ruby Annotation element"
    url: "https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/ruby"
  - title: "W3C Internationalization: Ruby markup"
    url: "https://www.w3.org/International/questions/qa-ruby"
---

在地方文獻裡遇到一個生僻地名，讀者想知道它怎麼念，也希望複製漢字再查資料。注音標記若直接烤進圖片，這兩個動作便依賴另一套文字說明。用 HTML 的 ruby 保留正文與讀音，可以分別檢查它們帶給讀者的資訊。

![拼音讀本旁擺著活字，呈現正文與小字註音的比例。](../../../assets/articles/ruby-annotation-for-selectable-chinese-text/zh-Hant-hero.webp)

## 注音標記先問，哪些字需要附讀音？

若一行十二個字只有一個姓氏少見，就只在那個字或詞旁加讀音。一整行無差別配音會增加視覺負擔。多人名或地名讀法待考時，把出處和不確定性寫清楚，排版不會替你證明讀法。

## 用 ruby 包住基底，在 rt 裡寫讀音

例如基底放「甄」，rt 裡放「ㄓㄣ」。兩者留在同一個 ruby 元素內，排版引擎才能把小字與對應漢字放在一起。拼音或注音應依編輯目的選定；不要把讀音塞進 alt 再期待它顯示在旁邊。

## rp 解決的是退化顯示

在 rt 前後加入分別包住左、右括號的 rp，可以讓不支援 ruby 呈現的環境顯示「甄（ㄓㄣ）」的文字形式。支援的瀏覽器平時會隱藏這組括號。這並不能保證所有螢幕閱讀器都採同一種朗讀方式。

## 注音標記遇到窄欄，還能看出注的是哪個字嗎？

把文章縮到手機寬度，再放大字級。注意註音是否被固定行高裁掉、是否貼到上一行，尤其要測直排與橫排的交界。不要為了讓一張桌面截圖整齊，就把所有文字定位在固定像素裡。

## 用讀者真的會做的動作驗收

選取地名貼到純文字搜尋框，看看讀音與括號有沒有一起被帶入。再用目標瀏覽器搭配常見閱讀工具測讀，記下實際讀到什麼。注音標記若讓專名變得更難查，可以在旁邊另提供可直接複製的名稱。

## 小型網站可以從一個詞開始

挑一個已知讀音、讀者會查的地名，先做一頁。驗證正文仍可搜尋、讀音能對回正確漢字，再決定是否擴到整份文獻；有些圖版仍需保留原件影像供讀者比對。

對注音標記來說，驗收不是「旁邊出現了小字」就算結束。讀者能念、能選、能找回原字，這個元件才幫到了實際閱讀。

延伸閱讀：[no-cache不是不快取，網站更新怎麼分辨瀏覽器與CDN的舊回應](https://lijiabao.dev/articles/cache-control-no-cache-browser-cdn-revalidation/)、[網站地圖lastmod為什麼不該每次建置都變成今天](https://lijiabao.dev/articles/sitemap-lastmod-content-updates/)
