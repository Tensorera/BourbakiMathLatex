## 题面

**第 11 题**

在 § 2 的习题中，$p$ 是一个固定的素数。若 $a$ 是环 A 的理想，则用 $a^p$ 表示由元素 $a^p$（其中 $a$ 取遍 $a$）所生成的理想。

设 $k$ 是特征为 $p$ 的域，$(\xi_{\lambda})_{\lambda \in \Lambda}$ 是一个 $p$-基（$k$ 的），$C$ 是 $\mathrm{W}(k)$ 的 Cohen 子环，它包含 $\tau(\xi_{\lambda})$（对每个 $\lambda \in \Lambda$）。设 $(\varepsilon_j)_{j \in J}$ 是 $k^*/(k^{*p})$ 作为 $\mathbf{F}_p$-向量空间的基。设 $n$ 是 $\geqslant 0$ 的整数，$(x_j)_{j \in J}$ 是 $k^*$ 中元素的族，使得 $x_j$ 在 $k^*/k^{*p}$ 中的像是 $\varepsilon_j$（对所有 $j \in J$）。

**a)** 群 $k^{*} / k^{*p^{n}}$ 是自由 $(\mathbf{Z} / p^{n}\mathbf{Z})$-模，以 $(\overline{x}_j)_{j\in J}$ 为基，其中 $\overline{x}_j$ 是 $x_j$ 在 $k^{*} / k^{*p^{n}}$ 中的类。

**b)** 对每个 $j \in J$，写出 $x_{j}$ 沿基 $(\xi^{m})_{m \in M_{n}}$（k 在 $k^{p^{n}}$ 上的基）的分解（记号见第 69 页习题 3）：

$$
x _ {j} = \sum_ {\boldsymbol {m} \in \mathbf {M} _ {n}} a _ {j, \boldsymbol {m}} ^ {p ^ {n}} \xi^ {\boldsymbol {m}}, \quad a _ {j, \boldsymbol {m}} \in k.
$$

置

$$
\sigma_ {n} (x _ {j}) = \sum_ {m \in \mathbf {M} _ {n}} \tau (a _ {j, m} ^ {p ^ {n}} \xi^ {m}) \quad \text { for all } \quad j \in J
$$

以及

$$
\sigma_ {n} (x) = \tau (x) \quad \text { for } \quad x \in k ^ {* p ^ {n}}.
$$

于是 $\sigma_{n}$ 以唯一的方式扩张为从 $k^{*}$ 到 $\mathrm{C} / p^{n + 1}\mathrm{C}$ 中的乘法映射，仍记作 $\sigma_{n}$，它通过过渡到商决定 $k^{*}$ 到 $k = \mathrm{C} / p\mathrm{C}$ 中的包含映射。c) 设 $\sigma_{n}^{\prime}$ 是从 $k^{*}$ 到 $\mathrm{C} / p^{n + 1}\mathrm{C}$ 中的另一个乘法映射，它通过过渡到商定义 $k^{*}$ 到 $k$ 中的包含映射。则对每个 $x\in k^{*}$，有 $\sigma_{n}(x) = v(x)\sigma_{n}^{\prime}(x)$，其中 $v$ 是从 $k^{*}$ 到乘法群 $(1 + p\mathrm{C}) / (1 + p^{n + 1}\mathrm{C})$ 中的、在 $k^{*p^n}$ 上平凡的同态。任意一个族 $(\beta_j)_{j\in J}$（元素属于 $\mathrm{C} / p^n\mathrm{C}$）都由公式

$$
v (x _ {j}) = 1 + p \beta_ {j} \quad \text { for all } \quad j \in J.
$$

**d)** 对每个整数 $n \geqslant 0$ 以及每个乘法映射 $s_{n}: k^{*} \to C/p^{n+1}C$（通过过渡到商定义 $k^{*}$ 到 k 中的包含映射），存在乘法映射 $s_{n+1}: k^{*} \to C/p^{n+2}C$，它通过过渡到商决定 $s_{n}$。

**e)** 证明存在乘法截面 $s:k\to C$。可以要求 $s(\xi_{\lambda})=\tau(\xi_{\lambda})$（对每个 $\lambda\in\Lambda$）。

$f)$ 设 A 是分离且完备的局部环。设 $k$ 是其剩余域，$(\xi_{\lambda})_{\lambda \in \Lambda}$ 是一个 $p$-基（$k$ 的），且对 $\lambda \in \Lambda$，用 $a_{\lambda}$ 表示 $\xi_{\lambda}$ 在 A 中的一个提升。证明存在乘法截面 $k^{*} \to A$，满足 $s(\xi_{\lambda}) = a_{\lambda}$。

## 解答

**a)** 写 $G=k^*$，它无非平凡 $p$-挠元。逐次将一个元素写为有限个 $x_j$ 的积乘一个 $p$ 次幂，再对该幂的底重复，得到模 $G^{p^n}$ 的生成性。若 $\prod_j x_j^{r_j}\in G^{p^n}$，先模 $G^p$ 得 $p\mid r_j$，随后利用 $p$ 次幂单射，将关系降到模 $G^{p^{n-1}}$，归纳知 $p^n\mid r_j$。$n=0$ 时商和平凡环上的自由模均为零。

**b)** 把 $C/p^{n+1}C$ 看成习题 10 的 $C_{n+1}$。指定的每一项 $\tau(a_{j,m}^{p^n}\xi^m)$ 等于 $\tau(a_{j,m}^{p^n})\tau(\xi)^m$，故属于此子环，其和的剩余为 $x_j$，因而是单位。该和与 $\tau(x_j)$ 首坐标相同；习题 2 用于 Witt 滤过，表明它们的 $p^n$ 次幂相同，所取值正是 $\tau(x_j^{p^n})$。a) 给出模 $G^{p^n}$ 后所有关系只来自每个 $x_j$ 的 $p^n$ 次幂关系，因此指定赋值与 $G^{p^n}$ 上的 $\tau$ 唯一延成乘法截面。

**c)** 两个截面之比是到 $(1+pC)/(1+p^{n+1}C)$ 的同态。该群被 $p^n$ 零化，因为 $(1+p^iC)^p\subset1+p^{i+1}C$ 对 $i\ge1$ 成立。故同态在 $G^{p^n}$ 上平凡。反过来，利用 a)，任给 $1+p\beta_j$ 均可作为这些基元素的像而唯一确定这样的同态；乘以它或其逆给出所有截面。

**d)** 在第 $n+1$ 层先取 b) 给出的截面。其在第 $n$ 层的约化和指定截面之比由 c) 描述。将每个 $\beta_j$ 提升一层，用 c) 的比值同态修正第 $n+1$ 层，即得到指定提升。

**e)** $p$-基元素在 $G/G^p$ 中线性无关，因为非平凡的相应 $p$-基单项式与 $1$ 在 $k^p$ 上线性无关。取 $x_j$ 包含这些元素。在 b) 中，它们有恰一个 $p^n$-基展开项（$n=0$ 时直接取剩余），故指定值为 $\tau(\xi_\lambda)$ 的类。d) 中对这些基元素的比值可始终提升为 $1$。这样递归选择相容截面，取极限并约定 $s(0)=0$，即得所求。

**f)** 用习题 4 把这个 $C$ 映到 $A$，指定 $\tau(\xi_\lambda)$ 的像为 $a_\lambda$，剩余同态为恒等映射。与 e) 的截面复合便得命题要求的截面。

---
