# Thermal Physics

Kittel & Kroemer《Thermal Physics》第二版的 LaTeX 轉錄，包含前置部分、第 1–15 章、附錄 A–E、索引與封底內頁。架構參照 [Theory-of-Elasticity](https://github.com/Gauss963/Theory-of-Elasticity)。

- `main.tex`：主檔、版面設定與巨集
- `chapter1.tex`–`chapter15.tex`、`appendixA.tex`–`appendixE.tex`：各章與附錄；`% Source PDF n` 標示掃描檔頁次
- `index.tex`：索引，頁碼為原書頁碼，可點選跳到對應位置
- `endpapers.tex`：單位換算與常數表
- `figures/`：以 TikZ／pgfplots 重繪的圖，另有兩張從掃描檔裁切的顯微照片
- `PROOFREADING.md`：校對紀錄、更正的誤植與存疑處

編譯：

```bash
latexmk -xelatex main.tex
```
# Thermal-Physics
