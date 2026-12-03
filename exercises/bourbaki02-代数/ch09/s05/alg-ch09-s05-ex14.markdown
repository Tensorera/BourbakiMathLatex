## 题面

设 A 是特征 2 的交换域，E 是向量空间 $\mathrm{A}^{2m}$ ；我们把辛群 $\mathbf{Sp}(2m,\mathrm{A})$ 等同于辛矩阵 $U$ 所成的群，这些矩阵满足关系 $^t U.R.U = R$ ，其中 $R = \left( \begin{array}{cc}0 & I_m\\ I_m & 0 \end{array} \right)$ 。令 $D = \left( \begin{array}{cc}0 & 0\\ I_m & 0 \end{array} \right)$ ；证明：每个辛矩阵 $U$ （使 $I + U$ 可逆的）都可以以唯一的方式写成 $(^t D + S)^{-1}(D + S)$ 的形式，其中 $S$ 是一个使 $D + S$ 可逆的对称矩阵，反之亦然（参见 § 4，习题 11）。

## 解答

设 $R=D+D^{\mathsf T}$（特征 $2$）。若 $S=S^{\mathsf T}$，置 $X=D+S$，则 $X+X^{\mathsf T}=R$。$X$ 可逆时，$U=X^{-\mathsf T}X$ 也可逆，且
$$
U^{\mathsf T}RU=X^{\mathsf T}X^{-1}(X+X^{\mathsf T})X^{-\mathsf T}X
=R,\qquad I+U=X^{-\mathsf T}R.
$$
所以 $U$ 辛且 $I+U$ 可逆。

反过来，给定这样的 $U$，必有 $X^{\mathsf T}=R(I+U)^{-1}$。定义 $X$ 为其转置。由 $U^{\mathsf T}RU=R$ 得 $(I+U^{\mathsf T})RU=R(I+U)$。将两边乘相应逆，得 $X=R(I+U)^{-1}U=X^{\mathsf T}U$，故 $X+X^{\mathsf T}=R$。又 $X^{\mathsf T}$ 可逆，设 $S=X-D$ 则 $S+S^{\mathsf T}=0$，也即特征 $2$ 下的对称。所需表示及唯一性从 $X^{\mathsf T}$ 的公式得出。

---
