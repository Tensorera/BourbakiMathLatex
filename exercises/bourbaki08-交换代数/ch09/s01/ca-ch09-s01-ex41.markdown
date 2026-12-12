## 题面

**第 41 题**

设 A 是一个环。

**a)** 设 $\mu: A \to U(A)$ 是环同态，满足 $\Phi_1 \circ \mu = \text{Id}_A$。令 $\sigma = \Phi \circ \mu$ 且 $\sigma(a) = (\sigma_n(a))_{n \in J}$（对 $a \in A$）。诸映射 $\sigma_n: A \to A (n \in J)$ 满足下列条件：

**(1)** $\sigma_{n}$ 是环同态（对每个 $n\in\mathbf{J}$），且 $\sigma_{1}=\mathrm{Id}_{\mathbf{A}}$。

**(2)** 对每个素数 $p$ 与所有 $a \in \mathbf{A}$，有 $\sigma_p(a) \equiv a^p \mod p\mathbf{A}$ and

$$
\sigma_ {p} \left(\sigma_ {n} (a)\right) \equiv \sigma_ {p n} (a) \bmod . p ^ {w _ {p} (p n)} \mathrm{A} \quad \text { for every } \quad n \in \mathbf {J}.
$$

**b)** 设 A 的加法群在 Z 上无挠。设 $\sigma = (\sigma_n)_{n \in \mathbf{J}}$ 是一族映射 $\sigma_n: A \to A$，满足 $a$）中的条件 (1) 与 (2)。存在唯一的环同态 $\mu: A \to U(A)$，使得 $\Phi_1 \circ \mu = Id_A$ 且 $\Phi \circ \mu = \sigma$（应用 A, 第 51 页，习题 32 与 33, $d$）。）

**c)** 设 A 的加法群在 Z 上无挠。存在唯一的环同态

$$
\mu^ {\mathrm{A}}: \mathrm{U} (\mathrm{A}) \rightarrow \mathrm{U} (\mathrm{U} (\mathrm{A}))
$$

使得 $\Phi^{\mathrm{U(A)}}\circ \mu^{\mathrm{A}}$ 是映射

$$
\mathbf {F} ^ {\mathbf {A}}: \mathrm{U} (\mathbf {A}) \rightarrow \mathrm{U} (\mathbf {A}) ^ {\mathbf {J}}
$$

它由 $\mathbf{F}^{\mathrm{A}}(\boldsymbol{a}) = (\mathbf{F}_n(\boldsymbol{a}))_{n\in \mathbf{J}}$ 定义（化归到 $\mathbf{A} = \mathbf{Z}[\mathbf{X}]$ 的情形，并应用 $b$）以及 A, 第 52 页习题 36 与 A, 第 53 页习题 38, $b$）。）

**d)** 设 $\mathbf{X} = (\mathbf{X}_n)_{n\in \mathbf{J}}$ 是一个未定元族，视为 $\mathrm{U}(\mathbf{Z}[\mathbf{X}])$ 的一个元素。令

$$
\mu^ {\mathbf {Z} [ \mathbf {X} ]} (\mathbf {X}) = \left(\mu_ {n} (\mathbf {X})\right) _ {n \in \mathbf {J}} = \left(\left(\mu_ {n, m} (\mathbf {X})\right) _ {m \in \mathbf {J}}\right) _ {n \in \mathbf {J}}
$$

其中 $\mu_{n,m}(\mathbf{X})\in\mathbf{Z}[\mathbf{X}]$（对 $n,m\in\mathbf{J}$）。对每个环 A，定义 $\mu^{\mathbf{A}}:\mathrm{U}(\mathbf{A})\to\mathrm{U}(\mathrm{U}(\mathbf{A}))$：$\mu^{\mathbf{A}}(\boldsymbol{a})=(\left(\mu_{n,m}(\boldsymbol{a})\right)_{m\in\mathbf{J}})_{n\in\mathbf{J}}$。证明 $\mu^{\mathbf{A}}$ 是环同态，且使下列图交换

**(1)**

![原书插图](../../../../ConvertedLatex%28CH%29/08CommutativeAlgebra_ch8-ch9%28%E6%B3%95%E6%96%87%29/images/part001_e852df9c.jpg)

这里按定义，$f^{\mathrm{A}}(\boldsymbol{a}) = (f_n(\boldsymbol{a}))_{n \in \mathbf{J}}$（对 $\boldsymbol{a} \in \mathrm{A}^{\mathrm{J}}$），而 $\Phi^{\mathrm{A}}$（相应地，$\Phi^{\mathrm{U(A)}}$）是与环 A（相应地，U(A)）相伴的同态 $\Phi$。

**e)** 对每个环同态 $\rho: \mathbf{B} \to \mathbf{A}$，图

![原书插图](../../../../ConvertedLatex%28CH%29/08CommutativeAlgebra_ch8-ch9%28%E6%B3%95%E6%96%87%29/images/part001_6be88655.jpg)

是交换的。

**f)** 证明下列图是交换的。

![原书插图](../../../../ConvertedLatex%28CH%29/08CommutativeAlgebra_ch8-ch9%28%E6%B3%95%E6%96%87%29/images/part001_4b4fe1b3.jpg)

（化归到 A = $\mathbf{Q}[\mathbf{X}]$ 的情形。这时 A 是一个 Q -代数，因而 $\Phi^{\mathbf{A}}: \mathrm{U}(\mathrm{A}) \to \mathrm{A}^{\mathbf{J}}$ 是同构，且 U(A) 也是一个 Q -代数。若当 A 是 Q -代数时，利用图 (1) 并通过结构的转移把 $\mu^{\mathbf{A}}$ 换成 $f^{\mathbf{A}}$，则问题化为证明图的交换性

![原书插图](../../../../ConvertedLatex%28CH%29/08CommutativeAlgebra_ch8-ch9%28%E6%B3%95%E6%96%87%29/images/part001_85799ba9.jpg)

我们有

$$
f ^ {(\mathrm{A} ^ {\mathrm{J}})} \left(f ^ {\mathrm{A}} (\mathbf {X})\right) = f ^ {(\mathrm{A} ^ {\mathrm{J}})} \left(\left(f _ {n} (\mathbf {X})\right) _ {n \in \mathbf {J}}\right) = \left(\left(f _ {m} \left(f _ {n} (\mathbf {X})\right)\right) _ {n \in \mathbf {J}}\right) _ {m \in \mathbf {J}} = \left(\left(f _ {m n} (\mathbf {X})\right) _ {n \in \mathbf {J}}\right) _ {m \in \mathbf {J}},
$$

以及

$$
(f ^ {\mathrm{A}}) ^ {\mathrm{J}} (f ^ {\mathrm{A}} (\mathbf {X})) = (f ^ {\mathrm{A}}) ^ {\mathrm{J}} ((f _ {n} (\mathbf {X})) _ {n \in \mathbf {J}}) = (f ^ {\mathrm{A}} (f _ {n} (\mathbf {X}))) _ {n \in \mathbf {J}} = ((f _ {m n} (\mathbf {X})) _ {m \in \mathbf {J}}) _ {n \in \mathbf {J}}.
$$

**g)** 对每个 $a \in \mathbf{A}$，有

$$
\mu_ {n} ^ {\mathrm{A}} (\tau (a)) = 0 \quad \text { for } \quad n \geqslant 2.
$$

**h)** 我们有下列交换图

![原书插图](../../../../ConvertedLatex%28CH%29/08CommutativeAlgebra_ch8-ch9%28%E6%B3%95%E6%96%87%29/images/part001_0d6c50d0.jpg)

其中映射 $s_{\mathbf{A}}$ 是 A, 第 44 页，习题 15 中定义的映射，映射 $\varphi$（从 U(A) 到 W(A) 中的映射）是通过把 W(A) 与 U $_{p\infty}$ (A) 等同（第 53 页，习题 39）而得到的，而映射 $\psi$ 是 U( $\varphi$ ) 与从 U(W(A)) 到 W(W(A)) 中的映射（通过把 W(W(A)) 与 U $_{p\infty}$ (W(A)) 等同而得到）的复合。

## 解答

**a)** 由鬼分量保环运算，(1) 成立。用习题 29，$\sigma_p(a)\equiv\sigma_1(a)^p=a^p\bmod pA$。既然 $\sigma_p$ 提升 Frobenius，习题 32(b) 应用于 $\Phi(\mu(a))$ 就给第二个同余。

**b)** 对每个 $a$，(2) 正是它的序列 $\sigma(a)$ 属于鬼像的条件。鬼映射单射给唯一原像，且由 (1) 逐点像保持环运算，故原像构成环同态 $\mu$。首分量为恒等。

**c)** 取系数环 $U(A)$，它由习题 35 无整数挠。令 $\sigma_n=F_n$，习题 36 给 $F_1=1$、$F_nF_m=F_{nm}$，习题 38(b) 给 $F_p$ 提升 Frobenius，故满足 b) 的条件。得到外层鬼分量 $\Phi_n^{U(A)}\mu^A=F_n^A$ 的环同态。

**d)** 外内双指标的 $\mu_{n,m}$ 各是整系数的有限多项式。在两组变量上用 c) 验证保加、乘、单位，再特化。鬼分量式也在泛环成立，继而处处成立。再对每个外层鬼分量施内层 $\Phi^A$，用 $\Phi^AF_n^A=f_n\Phi^A$，恰得图 (1)。

**e)** 两端都是对同一组整系数多项式求值再施 $\rho$（或先施 $\rho$ 再求值），故 $U(U(\rho))\mu^B=\mu^A U(\rho)$。

**f)** 证明 $U(\mu^A)\mu^A=\mu^{U(A)}\mu^A$。在泛无挠环，先用外层鬼分量：两端第 $r$ 项分别为 $\mu^AF_r^A$ 和 $F_r^{U(A)}\mu^A$。再用剩下的外层鬼分量 $\Phi_s^{U(A)}$，前者得 $F_s^AF_r^A=F_{sr}^A$，后者由其鬼层移位也得 $F_{sr}^A$。两层各可用单射，故图交换，再特化。

**g)** 外层 Teichmüller 元 $\tau_{U(A)}(\tau_A(a))$ 的第 $n$ 鬼分量是 $\tau_A(a)^n=\tau_A(a^n)=F_n^A(\tau_A(a))$。由泛环中的唯一性，此元等于 $\mu^A(\tau_A(a))$，故除首坐标外皆零。

**h)** 写 $\varphi$ 为 $p$ 幂坐标投影、$\psi$ 为先 $U(\varphi)$ 再取外层 $p$ 幂分量。比较 $p$-典型外层的第 $i$ 个鬼分量，$\psi\mu^A$ 给 $\varphi F_{p^i}^A$，而 $s_A\varphi$ 给 $F_A^i\varphi$，由习题 39(d) 相等。在无挠泛环中可约去鬼映射，最后特化，故图交换。

---
