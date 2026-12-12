## 题面

**第 12 题**

在 § 2 的习题中，$p$ 是一个固定的素数。若 $a$ 是环 A 的理想，则用 $a^p$ 表示由元素 $a^p$（其中 $a$ 取遍 $a$）所生成的理想。

设 A 是剩余域特征为 p 的完备局部环。

**a)** 设 $x \in \mathfrak{m}_{\mathrm{A}}$。映射 $n \mapsto (1 + x)^n$（从 $\tilde{\mathbf{Z}}$ 到 $1 + \mathfrak{m}_{\mathrm{A}}$）唯一地扩张为从 $\mathbf{Z}_p$ 到 $1 + \mathfrak{m}_{\mathrm{A}}$ 中的连续映射，记作 $\alpha \mapsto (1 + x)^{\alpha}$。这样就定义了一个 $\mathbf{Z}_p$-模结构，作用在乘法群 $1 + \mathfrak{m}_{\mathrm{A}}$ 上。

**b)** 用 $\delta$ 表示第 68 页习题 58 中的形式级数 $\exp\left(-\sum_{n=0}^{\infty}\mathrm{T}^{p^n}/p^n\right)$。映射 $x \mapsto \delta(x)$（从 $\mathfrak{m}_{\mathrm{A}}$ 到 $1 + \mathfrak{m}_{\mathrm{A}}$）是双射。

**c)** 设 $k$ 是特征为 $p$ 的完美域，$\varphi$ 是从 $\mathbf{W}(k)$ 到 A 中的局部同态。对 $\alpha \in \mathbf{W}(k)$，考察级数 $\varphi \mathrm{E}_{\mathrm{F}}(\alpha, \mathrm{T})$，它是由 $\varphi$ 作用于第 68 页习题 58 f) 中的级数 $\mathrm{E}_{\mathrm{F}}(\alpha, \mathrm{T})$ 的系数而得到的。对 $\alpha \in \mathbf{W}(k)$，$x \in 1 + m_{\mathbf{A}}$，置 $x^{\alpha} = \varphi \mathrm{E}_{\mathrm{F}}(\alpha, \xi^{-1}(x))$。证明这定义了加法群 $\mathbf{W}(k)$ 在集合 $1 + m_{\mathbf{A}}$ 上的一个作用，它扩张了 a) 中定义的 $\mathbf{W}(\mathbf{F}_p)$（等同于 $\mathbf{Z}_p$）的作用。证明对 $a \in \mathbf{Z}_p$，$\alpha \in \mathbf{W}(k)$，$x \in 1 + m_{\mathbf{A}}$，还有关系式 $(x^{\alpha})^{a} = x^{a\alpha}$。

**d)** 利用第 44 页习题 15 证明：对 $a \in \mathbf{Z}_{p}$、$\alpha \in \mathbf{W}(k)$ 与 $x \in 1 + m_{\mathbf{A}}$，关系式 $(x^{a})^{\alpha} = x^{a\alpha}$ 并不总成立。同样，对 $\alpha \in \mathbf{W}(k)$ 以及 $x, y$（属于 $1 + m_{\mathbf{A}}$），关系式 $(xy)^{\alpha} = x^{\alpha}y^{\alpha}$ 也不总成立。

## 解答

**a)** 记 $\mathfrak m=\mathfrak m_A$。因 $p\in\mathfrak m$，二项式给出 $(1+\mathfrak m^i)^p\subset1+\mathfrak m^{i+1}$（$i\ge1$）。所以 $a-b\in p^r\mathbb Z$ 时，整数幂的商属于 $1+\mathfrak m^{r+1}$。完备性给出唯一的连续延拓。幂的相加、复合和对乘积的分配律都在每个 $A/\mathfrak m^i$ 中由整数幂的相应恒等式得到，取极限即得 $\mathbb Z_p$-模。

**b)** Artin–Hasse 级数 $\delta(T)$ 属于 $1+T\mathbb Z_{(p)}[[T]]$，一次项是 $-T$。故 $\delta(T)-1$ 有唯一的复合逆元，其系数也在 $\mathbb Z_{(p)}$ 中，由逐次比较系数得到。两级数在 $\mathfrak m$ 上收敛且可复合，给出双射及其逆。

**c)** 题式中的 $\xi^{-1}$ 是 $\delta^{-1}$。对完美 $k$，所引级数满足
$$
E_F(\alpha,T)=\exp\left(-\sum_{j\ge0}\frac{F^j(\alpha)}{p^j}T^{p^j}\right).
$$
比较形式指数，$E_F(\alpha+\beta,T)=E_F(\alpha,T)E_F(\beta,T)$。因此对每个固定的 $x$，参数映射 $\alpha\mapsto x^\alpha$ 是从加法群到乘法群的同态。这是题中所谓的指数运算；若按通常定义理解为加法群在集合上的群作用，则该说法不成立，因为 $x^0=1$，而且参数相加对应值相乘。$F$ 在 $\mathbb Z_p\subset W(k)$ 上为恒等映射，故 $E_F(a,T)=\delta(T)^a$。其中整数 $a$ 的等式直接成立，一般情形可取整数的 $p$-进极限，因为固定次的形式系数关于 $a$ 连续，而代入 $\mathfrak m$ 时模任意 $\mathfrak m^i$ 只需有限项。这样得到 a) 的运算。相同的连续性及整数次的重复相乘给出 $(x^\alpha)^a=x^{a\alpha}$。

**d)** 取 $k=\mathbb F_{p^2}$、$A=W(k)[[T]]$，令 $\alpha=\tau(b)$，其中 $b^p\ne b$，并取 $x=\delta(T)$ 和 $a=p$。写 $g=\delta^{-1}(\delta(T)^p)$，对形式级数取对数给出
$$
\sum_{j\ge0}g^{p^j}/p^j=p\sum_{j\ge0}T^{p^j}/p^j.
$$
比较至 $p$ 次得 $g=pT+(1-p^{p-1})T^p+O(T^{p+1})$。因此 $\log E_F(\alpha,g)-\log E_F(p\alpha,T)$ 在 $T^p$ 的系数为 $(1-p^{p-1})(F(\alpha)-\alpha)\ne0$，所以 $(x^p)^\alpha\ne x^{p\alpha}$。若同一个参数 $\alpha$ 的运算总满足关于两个底数的乘法性，反复使用就会给出 $(x^p)^\alpha=(x^\alpha)^p=x^{p\alpha}$，与此例矛盾。

---
