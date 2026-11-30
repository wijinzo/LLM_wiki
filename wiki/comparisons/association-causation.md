---
title: "關聯、預測與因果"
aliases: ["association", "causal inference", "因果推論", "因果"]
group: "概念比較"
---
# 關聯、預測與因果

描述變數一起變動、準確預測結果、以及識別介入的因果效果，是不同的問題。

## 核心辨析

迴歸係數在模型設定下描述條件關聯。標準化係數與相對權重，也不會單獨解決未觀察因素造成的內生性。

研究問題需要因果解釋時，應另檢查設計與識別假設，而非把係數名稱或統計顯著性當成充分證據。

## 來源與相關概念

- [S04](../sources/S04.md)：[第 8 頁](../../raw/S04.pdf#page=8)、[第 11 頁](../../raw/S04.pdf#page=11)。
- [S02](../sources/S02.md)：[第 7 頁](../../raw/S02.pdf#page=7) 區分研究目的。
- [迴歸](../concepts/regression.md)、[研究方法選擇](../concepts/methods.md)、[係數與相對權重](../concepts/weights.md)。

## 由模型走到設計

迴歸描述條件關聯；實驗以操弄、比較與隨機分派改善識別條件，但仍須檢查替代解釋與實際執行。整合 [S05](../sources/S05.md)，[第 4 頁](../../raw/S05.pdf#page=4)、[第 6 頁](../../raw/S05.pdf#page=6)。參閱 [隨機實驗](../concepts/experiment.md) 與 [效度](../concepts/validity.md)。

## DID 提供的是有前提的設計

DID 不只看單組前後差，而是比較兩組的變化；因果解讀仍需平行趨勢等條件。依據 [S06](../sources/S06.md)，[第 7 頁](../../raw/S06.pdf#page=7)、[第 9–11 頁](../../raw/S06.pdf#page=9)。參閱 [DID](../concepts/did.md)。
