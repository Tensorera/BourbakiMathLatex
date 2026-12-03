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

---
