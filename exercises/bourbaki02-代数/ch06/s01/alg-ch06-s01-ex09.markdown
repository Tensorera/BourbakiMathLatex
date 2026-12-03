## 题面

在格序群 G 中，证明一族 $(H_{\alpha})$ 滤过凸子群之和是滤过凸子群（利用 VI，第 12 页，推论）。

## 解答

记 $H=\sum_\alpha H_\alpha$。每个 $H_\alpha$ 都满足 $x\in H_\alpha,\ |y|\le|x|\Rightarrow y\in H_\alpha$。若 $x=\sum_{j=1}^n x_j\in H$ 且 $|y|\le |x|$，则 $0\le y^+,y^-\le\sum_j |x_j|$。由 VI 第 12 页的分解推论，$y^+$ 和 $y^-$ 都可写成若干非负项之和，第 $j$ 项不超过 $|x_j|$。这些项全在相应的 $H_\alpha$ 中，所以 $y=y^+-y^-\in H$。由习题 4，$H$ 是滤过凸子群。

---
