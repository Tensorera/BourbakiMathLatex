## 题面

¶ 设 A 是一个包含有理数域 Q 的交换环，并设 X 是 A 上一个偶数阶 $2n \geqslant 2$ 的方阵。设 L 为子集 $\{1, 2, \ldots, n + 1\}$ （属于 $\{1, 2, \ldots, 2n\}$ ），而 L' 为其补集。证明以下公式（“Redei 恒等式”）：

$$
(*) \quad \det (X _ {\mathrm{L}, \mathrm{L}}) \det (X _ {\mathrm{L} ^ {\prime}, \mathrm{L} ^ {\prime}}) = \sum_ {\mathrm{H}, \mathrm{K}} (- 1) \frac {r - 1}{n \binom {n - 1} {r}} \det (X _ {\mathrm{H}, \mathrm{K}}) \det (X _ {\mathrm{H} ^ {\prime}, \mathrm{K} ^ {\prime}})
$$

其中 H 遍历 $\{1,2,\ldots,2n\}$ 的包含 l 的 n 元子集组成的集合，而 K 遍历 L 的 n 元子集组成的集合，且 $r=\operatorname{Card}(H\cap L')$ 。（计算 (\*) 右端中项 $x_{\sigma(1),1}x_{\sigma(2),2}\ldots x_{\sigma(2n),2n}$ 对任意置换 $\sigma\in S_{2n}$ 的系数，注意该系数仅可能 $\neq0$ （当 $H=\sigma(K)$ ）；证明它仅可能 $\neq0$ （当 $\sigma(L)=L$ ）。）

## 解答

原书印刷页 644（本地 PDF 第 665 页）显示系数中的分子为 $(-1)^r$，并非转录的 $(-1)(r-1)$。此外，当各普通子矩阵按指标递增排列时，还必须加上 Laplace 符号 $(-1)^{\sum H+\sum K}$。若不加这一符号，则连 $n=1$ 都会把 $2$ 阶行列式的两个乘积同号相加。正确形式是
$$
\det(X_{L,L})\det(X_{L',L'})
=\sum_{H,K}\frac{(-1)^{r+\sum H+\sum K}}{n\binom{n-1}{r}}\,
  \det(X_{H,K})\det(X_{H',K'}).
$$

固定置换 $\sigma$，比较单项式 $\prod_j x_{\sigma(j),j}$。某个 $(H,K)$ 项能贡献恰当且仅当 $H=\sigma(K)$，且两个子式的置换符号连同 Laplace 符号合为 $\operatorname{sgn}\sigma$。所以只需计权 $w_r=(-1)^r/(n\binom{n-1}{r})$ 的总和。令 $s=|\sigma(L)\cap L'|$。若 $1\notin\sigma(L)$，无允许的 $H$，系数为零。否则 $K$ 是从 $L$ 中删去一个不同于 $\sigma^{-1}(1)$ 的指标。删去的像若在 $L'$，有 $s$ 种选择且 $r=s-1$；若在 $L$，有 $n-s$ 种，且 $r=s$。

因而 $s=0$ 时总权为 $nw_0=1$；若 $s>0$，总权为 $(n-s)w_s+s w_{s-1}=0$，由相邻二项式系数之比直接得到。$s=0$ 恰为 $\sigma(L)=L$。此时左边也给出 $\operatorname{sgn}\sigma$，而其他置换在左边不出现。逐项系数一致，证明修正后的式子。

---
