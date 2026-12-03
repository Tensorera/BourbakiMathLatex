## 题面

a) 设 K 是特征为 2 的体，J : $\xi \to \bar{\xi}$ 是 K 的一个对合反自同构，Z 是 K 的中心。证明：若 J 在 Z 上的限制不是恒等映射，则 K 中每个元素 $\mu$ 都在 $\bar{\mu} = \mu$ 时具有 $\lambda + \bar{\lambda}$ 的形式（注意 Z 中存在一个元素 $\rho \neq 0$ ，它可以写成 $\zeta + \bar{\zeta}$ 的形式，其中 $\zeta \in \mathbb{Z}$ ）；于是 K 上的向量空间上的每个埃尔米特型都满足条件 (T)。

b) 举出特征 2 的一些体的例子，它们容许一个异于恒等映射的对合反自同构 $\xi \to \overline{\xi}$ ，并且对它们存在元素 $\mu = \bar{\mu}$ 不具有 $\lambda + \bar{\lambda}$ 的形式（参见第 VIII 章，§ 11，习题 4）。

## 解答

**a)** 取 $\zeta\in Z$ 使 $\bar\zeta\ne\zeta$，令 $\rho=\zeta+\bar\zeta$，则 $\rho\ne0$，且 $\rho\in Z$、$\bar\rho=\rho$。若 $\bar\mu=\mu$，取 $\lambda=\rho^{-1}\zeta\mu$，则 $\lambda+\bar\lambda=\rho^{-1}(\zeta+\bar\zeta)\mu=\mu$。Hermite 型的对角值固定于反对合，故满足 (T)。

**b)** 取任一特征 $2$ 的可分二次域扩张 $L_0/K_0$，例如 $\mathbb F_4/\mathbb F_2$，令 $L=L_0(t)$、$K=K_0(t)$，$\sigma$ 为延拓到 $L$ 的非平凡自同构。取 $D=L\oplus Lj$，令 $j^2=t$、$ja=\sigma(a)j$。它是体，因为 $t$ 不是 $\sigma(a)a$：在 $t=0$ 的赋值，后者总为偶数，而 $t$ 的赋值为 $1$（见 §3 习题 4 a)）。赋予反对合 $\bar a=\sigma(a)$、$\bar j=j$；可在上述生成关系上检查它反转乘法且平方恒等。此时 $\overline{a+bj}=\sigma(a)+bj$，故所有 $x+\bar x$ 都在 $K$ 中，而 $j=\bar j$ 不在 $K$ 中。

---
