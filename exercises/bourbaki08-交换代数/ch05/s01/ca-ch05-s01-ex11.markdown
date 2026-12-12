## 题面

**第 11 题**

**(a)** 设 R 为整环，$(\mathbf{A}_{\alpha})$ 为 R 的一个右定向的子环族，A 为诸 $A_{\alpha}$ 的并。证明：若每个 $A_{\alpha}$ 都整闭，则 A 也整闭。

**(b)** 设 K 为交换域，$\mathbf{R} = \mathbf{K}(\mathbf{X}, \mathbf{Y})$ 为 K 上两个未定元的有理函数域。对每个整数 n > 0，设 $A_{n}$ 表示 R 的子环 $\mathbf{K}[\mathbf{X}, \mathbf{Y}, \mathbf{Y}\mathbf{X}^{-n}]$。证明诸 $A_{n}$ 都是完全整闭的，但它们的并 A 不是。（为证形如 $\mathbf{P}(\mathbf{X}, \mathbf{Y}) \cdot \mathbf{X}^{-ns}$ 的元素（其中 $P \in K[X, Y]$）属于 $A_{n}$，证明其必要且充分条件是 P 属于 $S^{s}$，其中 S 表示 $K[X, Y]$ 中由 $X^{n}$ 与 Y 生成的理想。）

## 解答

**(a)** 若 $x\in\operatorname{Frac}(A)$ 整于 $A$，将 $x$ 的一个分式表示的分子、分母及其整方程全部系数置于同一个 $A_\alpha$（由右定向性）。于是 $x\in\operatorname{Frac}(A_\alpha)$ 且整于 $A_\alpha$，遂 $x\in A_\alpha\subset A$。

**(b)** 令 $Z=YX^{-n}$。$X,Z$ 代数独立，且 $Y=X^nZ$，故 $A_n=K[X,Z]$，为 Noether 整闭整环，因此完全整闭。题示判据也可逐单项式核验：$X^aY^b X^{-ns}=X^{a+n(b-s)}Z^b$ 属于 $A_n$ 当且仅当 $a+nb\ge ns$；而这恰说 $X^aY^b\in(X^n,Y)^s$，即当 $b<s$ 时 $a\ge n(s-b)$，当 $b\ge s$ 时自动成立。

$A_n\subset A_{n+1}$，因为 $YX^{-n}=X(YX^{-(n+1)})$。又对所有 $m\ge0$，$Y(X^{-1})^m\in A$，可是 $X^{-1}\notin A$：在每个 $K[X,Z]$ 中 $X$ 都是不可逆元。因此 $X^{-1}$ 几乎整于 $A$ 而不在其中，故 $A$ 不完全整闭；由 (a) 它仍整闭。

---
