## 题面

a) 设 A 是一个交换环，E 是具有 3 个元素的基的 A-模，$\Phi$ 是 E 上的对称双线性型。沿用习题 9 的记号，对 E 的任意两个元素 $x$、$y$，令 $x \overline{\wedge} y = d_{(2)}(x \wedge y)$，并称此元素为向量积

$$
\stackrel {{3}} {\wedge} \mathrm{E})
$$

即 $x$ 与 $y$ 的向量积（关于 $\Phi$ 以及 $e$ （$\wedge E$ 的基））。证明 $(x, y) \to x \overline{\wedge} y$ 是 $E \times E$ 到 $E$ 中的交错双线性映射，且 $x \overline{\wedge} y$ 与 $x$ 以及 $y$ 都正交。

b) 设 $\alpha, \beta$ 是 A 的两个可逆元素，B 是与偶 $(\alpha, \beta)$ 对应的 A 上的四元数代数（第 II 章，§ 7，第 8 小节），1, u, v, w 是 B 在 A 上的典范基；设 E 是以 u, v, w 为基的 B 的子模。证明：若 x, y 是属于 E 的两个四元数，则有

$$
x y = \Phi (x, y) + x \overline {{{{\wedge}}}} y
$$

其中 $\Phi$ 是 E 上的对称双线性型，与 $\Phi$ 相伴的线性映射是双射，而 $x\overline{\wedge}y$ 是 x 与 y 关于型 $\Phi$ 以及基 $\alpha^{-1}\beta^{-1}u\wedge v\wedge w$ （$\bigwedge^{3}\mathbf{E}$ 的）的向量积。

## 解答

**a)** $d_{(2)}$ 线性，而外积交错且双线性，因此向量积有同样性质。对 $z\in E$，习题 9 给出
$$
\Phi(z,x\overline{\wedge} y)e
=z\wedge d_{(1)}d_{(2)}(x\wedge y)
=\Delta\,z\wedge x\wedge y .
$$
令 $z=x$ 或 $y$，右边为零，故所述正交性成立，无须假设判别式可逆。

**b)** 按四元数关系 $u^2=\alpha,v^2=\beta,uv=w=-vu$，有 $w^2=-\alpha\beta$。令 $\Phi$ 在 $u,v,w$ 基下的矩阵为 $\operatorname{diag}(\alpha,\beta,-\alpha\beta)$，这与乘积的标量部分一致，且因 $\alpha,\beta$ 可逆，伴随双射。取 $e=(\alpha\beta)^{-1}u\wedge v\wedge w$。由习题 9 的外积公式，
$$
u\overline{\wedge}v=w,\qquad
v\overline{\wedge}w=-\beta u,\qquad
w\overline{\wedge}u=-\alpha v.
$$
例如在第一式中，$\Phi_{(2)}(u\wedge v,u\wedge v)=\alpha\beta$，补指标为 $w$，且顶次基的系数为 $(\alpha\beta)^{-1}$。其余两式同理。它们正是四元数的相异基元乘积，逆序变号而同一基元只贡献标量。由双线性，题给分解对任意 $x,y$ 成立。

---
