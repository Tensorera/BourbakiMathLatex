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

---
