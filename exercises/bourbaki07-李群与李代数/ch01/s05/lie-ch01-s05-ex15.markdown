## 题面

**第 15 题**

第 5 节的约定除非另有说明均有效。

设 K 为特征 2 的域。幂零李代数 $\mathfrak{sl}(2,\mathbf{K})$ 在 $K^{2}$ 上的恒等表示定义了 $\mathfrak{sl}(2,\mathbf{K})$ 与 $K^{2}$ 的一个半直积 h。证明 h 可解，但 Dh 不幂零。由此推出 h 不容许任何以三角矩阵给出的忠实线性表示。再证明练习 5 的结论在此为假。

## 解答

令 $S=\mathfrak{sl}_2(K)$，$V=K^2$。特征二下 $I\in S$，且 $\mathcal D S=KI$（§4 第 9 题）；$I$ 在 $V$ 上为恒等，所以 $[S,V]=V$。因此
$$
\mathcal D\mathfrak h=KI\ltimes V,\qquad
\mathcal D^2\mathfrak h=V,\qquad
\mathcal D^3\mathfrak h=0.
$$
这证明可解性，但 $[KI,V]=V$ 使 $\mathcal D\mathfrak h$ 的下中心列稳定于非零 $V$，故它不幂零。若有忠实三角表示，其导出代数的像由严格三角矩阵组成，必幂零，矛盾。最后在第 5 题取 $n=3,i=1$，此处 $\dim(\mathcal D\mathfrak h/\mathcal D^2\mathfrak h)=1<2$，得到反例。

---
