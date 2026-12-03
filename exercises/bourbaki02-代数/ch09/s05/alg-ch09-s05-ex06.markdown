## 题面

设 M 是交换环上的 m 阶方阵。证明：若令

$$
R = \left( \begin{array}{c c} 0 & M \\ - ^ {t} M & 0 \end{array} \right)
$$

则有 $\operatorname{Pf}(R) = \det M$ （先在 $M$ 可逆时证明它，利用公式 (7)）。

## 解答

用题中的块顺序，令 $R_0=\begin{pmatrix}0&I\\-I&0\end{pmatrix}$、$D=\operatorname{diag}(I_m,M)$，则 $R=D^{\mathsf T}R_0 D$。故由 (7)，$\operatorname{Pf}(R)=\det(M)\operatorname{Pf}(R_0)$。$R_0$ 只有匹配 $(i,m+i)$（$1\le i\le m$）贡献，按块顺序改为这一交替顺序的置换符号为 $(-1)^{m(m-1)/2}$。因此
$$
\operatorname{Pf}(R)=(-1)^{m(m-1)/2}\det M .
$$
按相邻辛对的交替顺序计算才没有此符号。原式例如在 $m=2$、$M=I_2$、底环 $\mathbb Z$ 时左边为 $-1$、右边为 $1$。

---
