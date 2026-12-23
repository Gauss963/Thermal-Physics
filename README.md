# Thermal Physics

Kittel & Kroemer《Thermal Physics》第二版的 LaTeX 轉錄，目前完成前置部分與第 1–12 章。架構參照 [Theory-of-Elasticity](https://github.com/Gauss963/Theory-of-Elasticity)。

- `main.tex`：主檔、版面設定與巨集
- `chapter1.tex`–`chapter12.tex`：各章；`% Source PDF n` 標示掃描檔頁次
- `figures/`：以 TikZ／pgfplots 重繪的圖，另有兩張從掃描檔裁切的顯微照片
- `PROOFREADING.md`：校對紀錄、更正的誤植與存疑處

編譯：

```bash
latexmk -xelatex main.tex
```
# Thermal-Physics
