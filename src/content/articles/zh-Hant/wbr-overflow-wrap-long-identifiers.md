---
title: "一串很長的編號把手機版撐開了，能讓瀏覽器斷行又保留原文嗎？"
description: "長識別碼撐開手機畫面時，用 HTML 的 wbr 指定可以斷開的位置，或用 CSS 在空間不足時換行，另外測試複製結果。"
date: 2026-12-01
tags: ["網頁開發", "HTML", "無障礙"]
draft: false
sources:
  - title: "MDN 換行機會元素"
    url: "https://developer.mozilla.org/zh-TW/docs/Web/HTML/Reference/Elements/wbr"
  - title: "MDN overflow-wrap 屬性"
    url: "https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/overflow-wrap"
---

桌面上看起來很平常的一串訂單編號，到了手機上卻把整張卡片撐出螢幕。插入空白最快，代價是別人複製去查資料時，多出來的空格也可能跟著被帶走。瀏覽器需要的是一個斷行機會，資料本身並沒有少字的問題。

![寬螢幕旁的小型螢幕顯示多行文字。](../../../assets/articles/wbr-overflow-wrap-long-identifiers/zh-Hant-hero.webp)

## 斷行機會是可選的，窄到需要時才會發生

HTML 的 wbr 元素可以放在識別碼的自然邊界，例如專案代號和流水號之間。欄寬足夠時仍顯示一行；需要換行時，瀏覽器可以在標記處分段。它與 br 不同，後者直接要求換行。

## 程式知道分段位置時可以怎麼做？

假設原字串是 TW2026ORDER000471。輸出畫面時保留三段文字 TW2026、ORDER、000471，在段與段之間建立 wbr 元素。元素本身沒有文字，原值仍保存在資料欄；提供複製按鈕時直接使用那個原值。

## 沒有規律的長字串交給 CSS

若識別碼是一長串無分隔符號的內容，無從挑選邊界，文字容器可以使用 overflow-wrap: anywhere。在原本換行規則不足且空間太窄時，它提供額外的斷行機會；一般段落仍依正常規則排版。

## 有了斷行機會，Flex 卡片為何還是太寬？

先檢查文字容器有沒有被設為 white-space: nowrap，再看 Flex 子項目是否受自動最小尺寸限制。對需要收縮的子項目測試 min-width: 0，可幫助區分是外層不肯縮，還是內文無法折行。一次改一項，結果比較容易判讀。

## 不要用看不見的字元冒充標記

零寬空格仍然是一個字元。畫面可能相同，複製、搜尋和字串比對卻可能不同。若要保留可驗證的編號，從原資料產生顯示標記，別把格式需要的字元寫回資料庫。

## 如何證明複製後仍是同一串？

讓卡片在寬與窄兩種寬度各顯示一次，分別測試拖曳選取複製和產品自己的複製按鈕。貼到純文字欄位，以完整相等比較原值；再用鍵盤操作一次。也要試只有一個很長分段的資料，確認不會只拯救示範用編號。

斷行機會解決的是閱讀時的版面選擇。原始識別碼、螢幕呈現和剪貼簿三者能分別通過測試，才算把問題處理完整。

延伸閱讀：[首屏主圖該用lazy嗎？先讓瀏覽器及時找到LCP圖片](https://lijiabao.dev/articles/lcp-hero-image-lazy-loading-discovery/)、[能在瀏覽器開啟API，為什麼網頁程式仍被CORS擋下？](https://lijiabao.dev/articles/cors-browser-navigation-versus-script-access/)
