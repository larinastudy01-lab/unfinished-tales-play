# 糖果屋智慧大逃亡｜Unfinished Tales

> 讓運算思維不再只是紙上的題目，而是一場必須親自走完的童話冒險。

以《糖果屋》童話為背景，結合橫向捲軸、跑酷、邏輯解謎與運算思維的網頁教育遊戲。本作品為國立臺南大學數位學習科技學系運算思維課程專題，透過故事情境將抽象的問題解決概念轉化為可操作的遊戲挑戰。

**[立即開始冒險 →](https://larinastudy01-lab.github.io/unfinished-tales-play/)**

目前版本：**v0.24.7**

## 故事背景

兄妹誤入神祕的糖果屋，從三樓展開逃亡，在二樓躲避女巫的追趕，最後於一樓破解機關、收集徽章並尋找離開糖果屋的鑰匙。玩家必須觀察環境、理解規則、規劃行動，才能翻開故事的最後一頁。

## 遊戲設計

| 樓層 | 核心玩法 | 運算思維概念 |
| --- | --- | --- |
| 三樓 | 平台探索、機關與角色合作 | 問題分解、步驟規劃、條件判斷 |
| 二樓 | 跑酷、障礙閃避與題目選擇 | 邏輯推理、即時決策、規則辨識 |
| 一樓 | 甜點合成、空間探索與滑塊解謎 | 模式辨識、演算法思維、空間推理 |

遊戲以單人操作為設計方向，將兄妹合作融入關卡，而不要求兩位玩家同時遊玩。透過前導動畫、關卡引導、徽章回饋與結局漫畫，串聯完整的冒險體驗。

## 教育設計理念

- **問題分解（Decomposition）**：將複雜的逃脫任務拆解為可逐步完成的挑戰。
- **模式辨識（Pattern Recognition）**：觀察甜點、機關及題目中的規律。
- **抽象化（Abstraction）**：辨識與當前任務相關的資訊，忽略無關干擾。
- **演算法思維（Algorithmic Thinking）**：規劃操作順序，反覆驗證並修正解題策略。

上述概念為關卡的教育設計目標，並非已經透過實驗證實的學習成效。

## 系統功能

- 前導動畫、角色選擇與玩家暱稱。
- 正式冒險、關卡試玩與故事結局。
- 角色移動、跳躍、加速及場景機關互動。
- 關卡進度、徽章與通關條件管理。
- 遊戲題庫管理、學習紀錄與排行榜。
- 試玩模式與正式冒險紀錄隔離。

## 系統架構與開發技術

| 技術 | 用途 |
| --- | --- |
| HTML / CSS / JavaScript | 網頁介面、遊戲互動與狀態控制 |
| Google Apps Script | 後端 API 與資料處理 |
| Google Sheets | 遊戲相關資料與紀錄儲存 |
| GitHub Pages | 網頁遊戲部署 |
| UML | 系統需求、物件關係與互動流程建模 |

```mermaid
flowchart TD
    A[玩家] --> B[網頁遊戲介面]
    B --> C[關卡與遊戲狀態管理]
    C --> D[Google Apps Script API]
    D --> E[Google Sheets]
    E --> D
    D --> B
```

系統設計涵蓋使用案例圖、類別圖、物件圖、活動圖、時序圖與溝通圖等 UML 建模方式，以描述使用者需求、系統結構與遊戲互動流程。

## 視覺與互動設計

以童話繪本及糖果屋為統一美術主題，規劃角色、甜點、場景、機關、介面圖示與故事漫畫。透過動畫、音效及視覺回饋，降低操作理解負擔，並維持故事與關卡之間的連貫性。

## 最新版本與測試紀錄

### v0.24.7

- 關卡選擇新增第七張卡片「Final Ending」，沿用故事書封面，保留原有六個入口。
- 結局試玩沿用正式結局流程，包含三枚徽章暗格、鑰匙、大門、守護者、森林、簽名頁及故事書闔上。
- 試玩保留原有冒險進度，不產生學習紀錄或排行榜紀錄；可透過暫停選單返回正式冒險。
- Apps Script、Sheets、API、存檔結構及正式通關條件維持不變，保留歷史雜湊素材。

依原版本驗收紀錄：

| 測試項目 | 通過數量 |
| --- | ---: |
| 模型檢查 | 412 |
| 開發環境 Chrome 測試 | 7 |
| 編譯版本 Chrome 測試 | 5 |

另涵蓋五種視窗尺寸的完整結局試玩、原存檔保留、試玩零 POST 請求與返回正式冒險驗證。行動裝置檢查採用視窗及觸控模擬，並非實體裝置測試。

版本來源：[da9e74b](https://github.com/larinastudy01-lab/unfinished-tales-play/commit/da9e74b27849c3c9570a84f9c9ae190f15722c65)

## English Overview

Unfinished Tales is a browser-based educational adventure inspired by Hansel and Gretel. It combines platforming, obstacle avoidance, narrative puzzles, and computational thinking challenges. Players explore a candy house, solve problems, collect badges, and unlock the ending. The project integrates educational game design, interactive storytelling, web development, and software modeling.

## 專題資訊

- 課程：運算思維
- 系所：國立臺南大學數位學習科技學系
- 專案類型：教育遊戲、互動敘事、網頁應用
- [線上遊戲](https://larinastudy01-lab.github.io/unfinished-tales-play/)
- [GitHub 專案](https://github.com/larinastudy01-lab/unfinished-tales-play)
