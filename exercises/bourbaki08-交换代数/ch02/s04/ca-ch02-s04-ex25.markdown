## 题面

**第 25 题**

设 A 是一个 Noether 环，$X = \text{Spec}(A)$ 是它的谱，M 是一个有限生成 A-模，$Y = \text{Supp}(M)$ 。设 $Y_k (1 \leqslant k \leqslant n)$ 是 Y 的互不相同的连通分支。

**(a)** 证明存在 M 作为直和的唯一分解 $M = M_{1} \oplus M_{2} \oplus \cdots \oplus M_{n}$ ，使得对所有 k 有 $\text{Supp}(M_{k}) = Y_{k}$ 。

**(b)** 若 $\mathfrak{a} = \operatorname{Ann}(\mathbf{M})$ ，$\mathfrak{a}_k = \operatorname{Ann}(\mathbf{M}_k)$ ，证明诸 $\mathfrak{a}_k$ 两两互素，且 $\prod_{k=1}^{n} \mathfrak{a}_k = \mathfrak{a}$ 。

（利用第 4 节命题 17，归结到 $\mathfrak{a} = 0$ 且 $\mathbf{Y} = \mathbf{X}$ 的情形，并应用第 3 节命题 15。）

## 解答

**(a)** 一个有限生成模的支撑等于其零化子的 $V$，故令 $\mathfrak a=\operatorname{Ann}M$ 并过商 $B=A/\mathfrak a$ 后，$M$ 在 $B$ 的谱上支撑为全空间。该谱的不可约分支有限，所以连通分支也有限且开闭（练习 14）。对应的开闭分解给出一组两两正交的幂等元 $e_k\in B$，和为 $1$，且 $Y_k=D(e_k)$。置 $M_k=e_k M$，即得直和分解。在 $Y_k$ 上 $e_k$ 局部化为 $1$，在其他分支上为零，故 $\operatorname{Supp}M_k=Y_k$。若另有分解 $M=\bigoplus N_k$ 且有相同支撑，则对 $i\ne k$，$e_iN_k$ 的支撑包含于 $Y_i\cap Y_k=\varnothing$，故为零。因 $\sum_i e_i=1$，$e_kN_k=N_k$，从而 $N_k=e_kM$，证明唯一。

**(b)** $\mathfrak a_k$ 的 $V$ 等于 $Y_k$（各 $M_k$ 有限生成），故不同的 $\mathfrak a_k$ 互素：若和为真，就有一个素理想同时包含二者。又直和的零化子为各零化子的交，有限互素族的交等于积，所以 $\prod_k\mathfrak a_k=\mathfrak a$。

---
