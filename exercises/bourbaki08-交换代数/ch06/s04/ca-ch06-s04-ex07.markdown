## 题面

**第 7 题** ¶

若局部整环 A 不是域，且 A 除 (0) 与极大理想 m 外没有别的素理想，则称 A 的维数为 1。对 A 的每个理想 a，令 A: a 表示 A 的分式域中 a 在 A 中的传递子所成的 A-子模（它总是包含 A）。以下均假设 A 的维数为 1。

**(a)** 证明：若 A 是强 Lasker 环（第四章 § 2，习题 28），则 A: m ≠ A。（反设相反，注意对每个整数 r $^{r}$ 0 都有 A: m > = A；另一方面，A 中包含于 m 的每个理想 ≠ 0 都是 m-准素的，因而特别地，每个主理想 Ax ⊆ m（其中 x ≠ 0）都是 m-准素的；最后注意 h ≠ k 时 m $^{h}$ ≠ m $^{k}$（第四章 § 2，习题 29 (d)）。）

**(b)** 证明：对于维数为 1 的强 Lasker 局部整环 A，下列性质等价：

$(\alpha)$ A 是完全整闭的。

(β) 极大理想 m 是主理想。

(γ) 每个 m-准素理想都形如 $m^{k}$。

(δ) 理想 m 是可逆的（第二章 § 5，第 6 节），这等价于 m. (A: m) = A。

(ε) A 是离散赋值环。

（为证明  蕴含 $(\alpha)$，使用 (a)，并注意若对所有 $(\delta)$ 都有 ，则 $\mathfrak{m}.\left(\mathbf{A}:\mathfrak{m}\right)^k = \mathfrak{m}$ 不是完全整闭的（参见第七章 §1，习题 4）。为证明 $k > 0$$\mathbf{A}$ 蕴含 $(\delta)$，注意对于每个包含于 $(\gamma)$ 的理想 ，都可写成 $\mathfrak{a} \neq 0$，其中 $\mathfrak{m}$$\mathfrak{a} = \mathfrak{ma}_1$，然后使用第四章 §2，习题 29 (d)。最后，为证明 $\mathfrak{a}_1 \neq 0$ 蕴含 $(\gamma)$，注意 $(\beta)$，且 $\mathfrak{m} \neq \mathfrak{m}^2$ 蕴含 $(\gamma)$ 是一个 1 维的 $\mathfrak{m} / \mathfrak{m}^2$-向量空间。）$(\mathbf{A} / \mathfrak{m})$-向量空间。）

**(c)** 证明：用第三章 § 3，习题 15 (b) 的记号，局部环 $\mathbf{A}_{\mathfrak{m}}$ 是维数为 1 的 Noether 整环，但不是整闭的。

**(d)** 设 K 为代数闭域，A 为域 $\mathbf{K}(\mathbf{X},\mathbf{Y})$ 的子环；该域是 K 上两个不定元的有理函数域，而 A 由满足下述条件的元素 $f\in\mathbf{K}(\mathbf{X},\mathbf{Y})$ 组成：可将 X 代入 f 中的 0，且 $f(0,\mathbf{Y})$ 属于 K。证明 A 是强 Lasker 的整闭局部整环，维数为 1，但不是完全整闭的。（若 B 是多项式环 $\mathbf{K}[\mathbf{X},\mathbf{Y}]$，p 是 B 的素理想 BX，注意 A 是 $B_{p}$ 中等于 $K+pB_{p}$ 的子环。）(*)

## 解答

**(a)** 一维局部整环中任一非零真理想的根都是 $\mathfrak m$，且该理想自动为 $\mathfrak m$-准素（在根外的因子都是单位）。强 Lasker 性进一步使每个这样的理想包含 $\mathfrak m$ 的某次幂，因为它是有限个强准素理想的交，而这些理想都只有根 $\mathfrak m$。若 $A:\mathfrak m=A$，则 $A:\mathfrak m^n=A$ 对所有 $n$ 成立：从 $z\mathfrak m^n\subseteq A$ 得 $z\mathfrak m^{n-1}\subseteq A:\mathfrak m$，再归纳。取 $0\ne x\in\mathfrak m$，选择 $\mathfrak m^n\subseteq xA$，则 $1/x\in A:\mathfrak m^n=A$，矛盾。

**(b)** 由第 IV 章 §2 练习 29(d)，在强 Lasker 的局部整环中 $\bigcap_n\mathfrak m^n=0$，因为 $x\in x\mathfrak m$ 只可能有 $x=0$。若 $A$ 完全整闭但 $\mathfrak m(A:\mathfrak m)$ 为真理想，便包含于 $\mathfrak m$。由 (a) 取 $z\in(A:\mathfrak m)\setminus A$，则 $z\mathfrak m\subseteq\mathfrak m$，故任取 $0\ne d\in\mathfrak m$，$dz^n\in A$ 对所有 $n$ 成立，违背完全整闭。由此 $(\alpha)\Rightarrow(\delta)$。若 $\mathfrak m(A:\mathfrak m)=A$，写 $1=\sum x_i z_i$，其中 $x_i\in\mathfrak m$、$z_i\in A:\mathfrak m$；局部性使某个 $x_i z_i$ 为单位，此时对 $y\in\mathfrak m$，$y=x_i(z_i y)/(z_i x_i)$，故 $\mathfrak m$ 主，得 $(\beta)$。若 $\mathfrak m$ 主且各幂交为零，第 II 章 §3 练习 2(a) 应用于整环即得到离散赋值环，故 $(\beta)\Rightarrow(\varepsilon)$。离散赋值环的非零真理想都是极大理想的幂，且由 $v(dz^n)=v(d)+nv(z)$ 可知完全整闭，故 $(\varepsilon)$ 蕴含 $(\gamma)$ 与 $(\alpha)$。最后，若 $(\gamma)$，取 $x\in\mathfrak m\setminus\mathfrak m^2$（若相等，各幂交不为零）。$(x)$ 为 $\mathfrak m$-准素，恰为某次幂，只能是 $\mathfrak m$。故 $(\gamma)\Rightarrow(\beta)$，五者等价。

**(c)** 所引环为 $A=K[X,Y]/((X-1)Y^2+X^2(X+1))$。多项式不可约，因在 $K(X)$ 上 $X^2(X+1)/(1-X)$ 不是平方（在 $X=-1$ 处为奇数阶）；Gauss 引理给整性。曲线坐标环维数一，或在 $X-1$ 局部化后观察到它是 $K[X,(X-1)^{-1}]$ 的有限整扩张，故在所给非零极大理想处的局部环维数一且 Noether。令 $x,y$ 为两坐标类，则 $y/x$ 在 $A_\mathfrak m$ 上整，因为其平方为 $(1+x)/(1-x)$。但它不在 $A_\mathfrak m$，否则 $y\in x A_\mathfrak m$，而在 $A_\mathfrak m/(x)\simeq K[Y]_{(Y)}/(Y^2)$ 中 $y$ 的类非零。所以该环不整闭。

**(d)** 写 $V=K(Y)[X]_{(X)}$，则 $A=K+XV$，$\mathfrak m=XV$。不在 $\mathfrak m$ 的元素在 $V$ 中可逆，且逆的剩余仍在 $K$，故在 $A$ 中可逆，所以局部。若 $0\ne x\in\mathfrak m$ 的 $X$-阶为 $n$，则 $x\mathfrak m=X^{n+1}V=\mathfrak m^{n+1}$，故任何非零真理想都包含某个 $\mathfrak m$ 的幂，只有根 $\mathfrak m$，它已是强准素理想。这说明维数一且强 Lasker。若 $z$ 整于 $A$，也整于 $V$，故 $z\in V$，其剩余在 $K(Y)$ 中代数于 $K$，因 $K$ 代数闭便在 $K$ 内。故 $z\in A$，证明整闭。可是 $Y\notin A$，而 $XY^n\in A$ 对每个 $n\ge0$ 成立，故 $Y$ 几乎整而不在 $A$，所以 $A$ 不完全整闭。

---
