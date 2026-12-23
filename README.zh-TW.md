# Alt+Tab Proportional Thumbnails

[安裝](#安裝) · [English](README.md)

讓 Windows 11 的 Alt+Tab 縮圖反映視窗的實際大小：大視窗看起來大，小視窗看起來小。這是一個 [Windhawk](https://windhawk.net/) 模組。

![同樣五個視窗：原生 Alt+Tab 的縮圖大多同高，使用本模組後保留大小比例](images/comparison.png)

上圖為原生 Alt+Tab，下圖為使用本模組。

## 為何需要

Windows 會把 Alt+Tab 內的大視窗縮到同一高度，小視窗則不會放大。結果大小懸殊的視窗，縮圖可能一模一樣，無法靠大小分辨。

本模組讓所有縮圖共用同一比例，並選用不會再被 Windows 縮小的最大比例。無論開啟兩個還是三十個視窗，大小關係都保持不變。

## 實測結果

在 2560×1440 螢幕上量得，括號內為縮圖寬度佔視窗實際寬度的百分比。

| 視窗大小 | 原生縮圖 | 使用本模組 |
| ---: | ---: | ---: |
| 1600×1000 | 374×234（23%） | 495×309（31%） |
| 800×500 | 374×234（47%） | 246×153（31%） |
| 400×250 | 374×234（94%） | 123×76（31%） |
| 400×1000 | 92×234（23%） | 123×310（31%） |
| 1200×300 | 624×156（52%） | 371×92（31%） |

比例取決於你的螢幕和已開啟的視窗。在這五個視窗之外再加 3、7、25 個 1400×900 的視窗，比例分別為 20%、23%、17%，五個量度視窗之間每次都相差不足 1 個百分點。

## 安裝

需要 Windows 11 24H2、25H2 或 26H2（x64）和 [Windhawk](https://windhawk.net/)。

1. 開啟 [`alt-tab-proportional-thumbnails.wh.cpp`](alt-tab-proportional-thumbnails.wh.cpp)，複製全文。
2. 在 Windhawk 按「Create a new mod」。
3. 清空編輯器原有內容，貼上剛才複製的程式碼。
4. 編譯並啟用模組。

本模組尚未收錄於 Windhawk 官方模組庫，在 Windhawk 內搜尋不到。

想恢復原生 Alt+Tab，在 Windhawk 停用本模組即可。

## 設定

| 設定 | 預設值 | 作用 |
| --- | ---: | --- |
| 固定比例（%） | `0` | `0` 為自動計算比例；`1` 至 `100` 為固定百分比。放不下的縮圖仍會被 Windows 縮小，數值過高時比例會失真。 |
| 縮圖最短邊下限（像素） | `0` | 縮圖最短邊的下限，單位為像素；`0` 為不設下限。極小的視窗難以辨認時可以調高，但被放大到下限的視窗不再按比例顯示，較大的縮圖亦可能因此被 Windows 縮小。 |

## 限制

- 適用於 Windows 11 24H2、25H2 和 26H2，三者共用相同的系統檔；在其他版本上模組不會載入。
- 只在 26H2（build 26300.10251）配合 Windhawk 1.7.3、x64、100% 顯示縮放測試過。ARM64 和其他縮放比例未經測試。
- 以單一項目顯示的貼齊群組已在程式中處理，但未經測試。
- 自動比例以主螢幕和目前的虛擬桌面計算，如有其他模組把 Alt+Tab 移到別的螢幕，或 Alt+Tab 同時列出瀏覽器分頁或其他桌面的視窗，部分縮圖可能會被 Windows 再縮小。
- 有置頂視窗時，部分縮圖可能會被 Windows 再縮小。
- 模組用到 Windows 的私有符號和排版規則，Windows 更新後可能失效，極少數情況下檔案總管可能停止回應。遇到這種情況，請先停用模組。
- 同時開啟很大的視窗時，小視窗的縮圖會變得很小，可調高「縮圖最短邊下限」。
- 只改變 Alt+Tab，工作檢視（Win+Tab）不受影響。

## 運作原理

Windows 排列 Alt+Tab 縮圖時，會透過 `DesktopSwitcherDataModel.dll` 的 `WindowThumbnailFactoryBase::get_SourceSize` 讀取每個視窗的來源尺寸。模組攔截這個函式，在排版之前把所有尺寸乘以同一比例；每次開啟 Alt+Tab 時，模組會重現原生的分行排版來計算比例。排版和繪製仍由 Windows 負責。

## 致謝

攔截 `get_SourceSize` 的做法改寫自 Choihyunseok1 的 [Sticky Notes: Alt+Tab group](https://github.com/ramensoftware/windhawk-mods/pull/6277)。原始碼和 [LICENSE](LICENSE) 均保留 Choihyunseok1、L3r0yThingz、David Trapp (CherryDT) 的 MIT 版權聲明。

## 授權

[MIT](LICENSE)
