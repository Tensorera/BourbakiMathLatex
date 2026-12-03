## 题面

在 A-模的图中：

$$
\begin{array}{c} \mathrm{P} \xleftarrow {} \mathrm{M} \\ \Big \downarrow \quad \mathrm{R} ^ {\swarrow} \Big \downarrow \\ \mathrm{N} \xleftarrow {} \mathrm{Q} \end{array}
$$

图中提取出的两个三角形的交换性是否必然蕴含整个图的交换性？

## 解答

法文版 A X.168 页的图中，两条斜箭头都是指向 $R$，即 $M\to R$ 与 $N\to R$。两三角形交换只说明从 $M$ 到 $N$ 的外圈两路再合成 $N\to R$ 后相等。取 $R=0$，并令 $M,P,Q,N$ 都为域 $k$ 上的一维空间。令上方一路 $M\to P\to N$ 的箭头全为恒等，下方一路 $M\to Q\to N$ 中至少一个箭头为零。两个三角形当然都交换，但外圈两路一个为恒等、一个为零。若额外假设 $N\to R$ 单射，才可由两三角形推出外圈交换。

---
