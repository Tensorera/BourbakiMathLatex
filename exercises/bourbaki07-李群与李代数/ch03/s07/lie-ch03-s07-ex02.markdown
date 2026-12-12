## 题面

**第 2 题**

设 G 是李群, $\phi: \mathrm{U} \to \mathrm{G}$ 是具有命题 3 所述性质的指数映射, V 是 U 中 0 的一个邻域, 满足 $\mathbf{ZV} \subset \mathrm{V}$, $\psi: \mathrm{V} \to \mathrm{G}$ 是 $\phi$ 在 0 处的切映射, 且对所有 $\psi(nx) = \psi(x)^n$$n \in \mathrm{V}$ 和所有 $n \in \mathbf{Z}$ 有 . 若 $p > 0$, 则 $\psi = \phi \mid \mathrm{V}$. (给 L(G) 赋予一个范数. 令 $x \in \mathrm{V}$. 当 n 趋于  时, $p^n x$ 趋于 0, 因而存在 $n$$+\infty$$\alpha_n > 0$, 使 $\alpha_n$ 趋于 0 且 $\|(\phi^{-1} \circ \psi)(p^n x) - p^n x \| \leqslant \alpha_n \|p^n x\|$. 但 $\psi(p^n x) = \psi(x)p^n$, 所以 $\|(\phi^{-1} \circ \psi)(x) - x \| \leqslant \alpha_n \|x\|$。)

## 解答

原断言对一般的 $G$ 不成立，因为单位的局部切向性不会限制远离单位的离散 $p$-挠分量。取加法李群
$$
G=\mathbb Q_p\times (\mathbb Z/p\mathbb Z)_d,\qquad U=V=\mathbb Z_p,
$$
令 $\phi(x)=(x,0)$、$\psi(x)=(x,\bar x)$，其中第二项为模 $p$ 的类。$\phi$ 有命题 3 的性质，而 $\psi$ 解析且在 $p\mathbb Z_p$ 上甚至与 $\phi$ 相同，因此在零点切于 $\phi$。两者均满足整数倍给整数次群幂的关系，但在 $x=1$ 不相同。

若添加 $\psi(V)\subset\phi(U)$，则题给论证成立。设 $F=\phi^{-1}\psi$，由零点切向性 $F(z)=z+o(\|z\|)$。整数幂关系与第 1 题的单射性给出 $F(p^j x)=p^jF(x)$，因为 $U$ 在整数倍下稳定。固定 $x$，代入 $p^j x\to0$ 并约掉 $|p|^j$，即 $\|F(x)-x\|=0$，故 $\psi=\phi|_V$。

---
