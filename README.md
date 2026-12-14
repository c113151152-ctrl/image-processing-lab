# 影像處理實驗室（Image Processing Lab）

國立高雄科技大學「數位影像處理」期末作業－影像處理小程式。
上傳一張影像，調整 Kernel 大小、閾值與對比參數，即時觀察各種影像處理技術如何改變每一個像素。

## 線上執行

- 線上程式：https://c113151152-ctrl.github.io/image-processing-lab/
- GitHub Repository：https://github.com/c113151152-ctrl/image-processing-lab

開啟線上連結即可直接操作，不需安裝任何環境。

## 使用技術

- 原生 JavaScript + HTML5 Canvas API（無任何影像處理函式庫，演算法皆自行實作）
- 捲積（Convolution）與 Kernel 濾波、中值濾波、形態學運算
- Sobel 與 Canny 邊緣偵測、霍夫變換直線偵測（Hough Transform）
- Haar-like 特徵響應（積分影像）、膚色分割臉部偵測
- 直方圖等化（Histogram Equalization）、對比／亮度／Gamma、負片與對數轉換
- 色彩通道（R/G/B/HSV）、二值化、K-means 色彩量化
- 傅立葉頻譜、幾何旋轉
- 可見文字浮水印（Alpha 混合）與 LSB 隱形浮水印（嵌入／擷取）

## 功能列表

| 功能 | 說明 | 可調參數 |
|---|---|---|
| 影像上傳 | 點擊上傳或拖曳圖片，另內建 4 張範例圖（風景／城市／幾何圖形／人像） | — |
| 灰階轉換 | 加權平均法 Y = 0.299R + 0.587G + 0.114B | — |
| 高斯模糊 | 高斯 Kernel 捲積平滑，顯示實際 Kernel 數值 | Kernel 大小 3×3～9×9 |
| 銳化 | 中心正、周圍負的捲積 Kernel | 強度 |
| Sobel 邊緣偵測 | 水平／垂直梯度合成，閾值過濾弱邊緣 | 強度、閾值 |
| 浮雕 | 單方向梯度 Kernel + 128 偏移 | — |
| 直方圖等化 | 以累積分布函數（CDF）重新映射灰階 | — |
| 對比 / Gamma | 對比、亮度、Gamma 點運算 | 對比、亮度、Gamma |
| 二值化 | 閾值分割前景與背景 | 閾值 |
| 色彩通道 | 分開檢視 R / G / B 通道與 HSV 色相 | 類型 |
| 負片 / 對數 | 負片、對數、平方根、平方灰階轉換 | 類型 |
| 中值濾波 | 非線性濾波，去除椒鹽雜訊並保留邊緣 | Kernel 大小 |
| 形態學 | 侵蝕、膨脹、開運算、閉運算 | 類型、Kernel 大小 |
| Canny 邊緣偵測 | 高斯平滑 + 梯度 + 非極大值抑制 + 雙閾值遲滯 | 閾值 |
| 霍夫直線偵測 | 邊緣點在 (θ, ρ) 空間投票，畫出主要直線 | 閾值、直線數量 |
| Haar 特徵響應 | 積分影像計算 Haar-like 特徵響應圖 | 類型、Kernel 大小 |
| 臉部偵測 | YCbCr 膚色分割 + 連通元件框選（附人像範例圖） | 強度（寬容度） |
| K-means 量化 | 顏色聚類成 K 種代表色 | 群數 K |
| 傅立葉頻譜 | 2D FFT 振幅頻譜（對數縮放） | — |
| 幾何變換 | 以影像中心旋轉 | 角度 |
| 文字浮水印 | 半透明文字平鋪疊加 | 文字、不透明度 |
| LSB 隱形浮水印 | 文字位元寫入像素最低位並擷取還原，顯示 PSNR | 文字 |
| 直方圖顯示 | 即時顯示處理結果的灰階直方圖與平均亮度 | — |
| 下載結果 | 將處理後影像下載為 PNG | — |

介面同時顯示原圖與處理結果對照、目前技術的原理說明與公式、處理時間與影像尺寸。

## 操作方式

1. 開啟線上連結（或直接以瀏覽器開啟 `index.html`）。
2. 點擊左上方區塊上傳自己的圖片，或點選任一範例圖（風景／城市／幾何圖形／人像）。
3. 點選任一處理技術，把它**加入處理流程**；可加入多個步驟（最多 10 步），
   依序串接套用，例如「高斯模糊 → Canny → 霍夫直線」，也可重複加入同一種技術。
4. 每一步都能獨立調整全部參數：拖曳滑桿，或在右側欄位**直接輸入數值**。
   輸入超出範圍會自動修正到邊界，輸入非數字會恢復原值（防呆），不會造成演算錯誤。
   參數範圍刻意放大，例如 Kernel 最大 21×21、對比 0～3、Gamma 0.1～3、K 最大 32。
5. 每一步可勾選啟用／停用、用 ↑ ↓ 調整順序、按 ↺ 重置該步參數、✕ 移除；
   流程上方另有「重置全部參數」「恢復預設流程」「清空流程」。
6. 右側即時顯示原圖／結果對照、每一步的原理說明、Kernel 數值與灰階直方圖。
7. 滿意後按「下載處理結果 PNG」儲存成果。

## 本機執行

本專案為單一 `index.html` 檔案，不需安裝套件：

```bash
# 方法一：直接用瀏覽器開啟 index.html
# 方法二：啟動簡易伺服器
python3 -m http.server 8000
# 然後開啟 http://localhost:8000
```

## 部署方式（GitHub Pages）

1. 將 `index.html` 與本 `README.md` 上傳至 GitHub repository。
2. Repository → Settings → Pages → Source 選擇 `Deploy from a branch`，分支選 `main`、資料夾選 `/ (root)`。
3. 等待約 1 分鐘，取得 `https://<帳號>.github.io/<repository>/` 連結。
4. 以無痕視窗開啟該連結，確認可直接操作後，再填入繳交欄位與說明文件。

## 專案結構

```
.
├── index.html # 主程式（介面 + 全部演算法，單檔）
├── README.md # 本文件
├── report.pdf # 說明與操作文件（繳交用 PDF）
├── video-script.md # 介紹影片講稿與錄製步驟
└── assets/ # 說明文件使用的成果對照圖
```

## 參考資料

- 課程教材：捲積（convolution）、卷積範例與 Kernel、霍夫變換直線檢測、浮水印、對比強化技術介紹
- MDN Web Docs：Canvas API、ImageData
https://developer.mozilla.org/zh-TW/docs/Web/API/Canvas_API
- OpenCV 官方文件：Image Filtering、Histogram Equalization（原理對照）
https://docs.opencv.org/4.x/d4/d13/tutorial_py_filtering.html
