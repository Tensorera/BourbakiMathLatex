## 题面

**第 14 题**

在 § 2 的习题中，$p$ 是一个固定的素数。若 $a$ 是环 A 的理想，则用 $a^p$ 表示由元素 $a^p$（其中 $a$ 取遍 $a$）所生成的理想。

设 A 是特征为零的完备离散赋值环，其剩余域 $k$ 是特征为 $p$ 的完美域。设 K 是 A 的分式域。设 $n$ 是 $\geqslant 1$ 的整数，$\zeta$ 是 K 中一个本原 $p^n$-次单位根。设 $\overline{\mathbf{K}}$ 是 K 的一个代数闭包，赋以延拓 K 的赋值的唯一赋值 $v$。

**a)** 用 C 表示 A 的 Cohen 子环，T 表示其分式域；它是 K 的一个子域。从 W(k) 到 C 的典范同构诱导从 $W(k) \otimes_{\mathbb{Z}} \mathbb{Q}$ 到 T 的一个同构。对 k 的每个有限扩张 l，域 $W(l) \otimes_{\mathbb{Z}} \mathbb{Q}$ 是 $W(k) \otimes_{\mathbb{Z}} \mathbb{Q}$ 的有限扩张，且当 l 是 Galois 扩张时它也是 Galois 的。若 l 是 Galois 的，T 的唯一扩张 $(T_l)$（$\overline{\mathbf{K}}$ 中同构于 $W(l) \otimes_{\mathbb{Z}} \mathbb{Q}$ 的那个）的剩余域同构于 l。特别地，当 l 取遍 k 的有限 Galois 扩张（在 k 的一个固定代数闭包中）时，并 $T_{\infty}$（诸域 $(T_l)$ 的并）以 k 的一个代数闭包 $\overline{k}$ 为其剩余域。对 K 同样成立。对 $\overline{k}$ 中 k 的每个扩张 l，用 $(T_l)$ 表示 $T_{\infty}$ 中剩余域为 $\overline{k}$ 的子域 l 的 T 的唯一扩张，并用 $(K_l)$ 表示 K 与 $(T_l)$ 的合成。于是，若 l 在 k 上是 Galois 的，则 $(K_l)$ 在 K 上是 Galois 的，且其 Galois 群典范地等同于 l 在 k 上的 Galois 群。

**b)** 用 $k_n$ 表示 $k$ 在 $\overline{k}$ 中的其 Galois 群被 $p^n$ 零化的最大交换扩张。根据第 45 页习题 19，我们有典范同构

$$
\operatorname{Gal} (k _ {n} / k) \to \operatorname{Hom} (\mathrm{W} _ {n} (k) / \wp \mathrm{W} _ {n} (k), \mathbf {Z} / p ^ {n} \mathbf {Z}).
$$

由 A, V, 第 85 页定理 4，我们有典范同构

$$
\operatorname{Gal} \left(\mathrm{K} _ {k _ {n}} / \mathrm{K}\right)\rightarrow \operatorname{Hom} \left(\mathrm{H} _ {n} / \mathrm{K} ^ {* p ^ {n}}, \mu_ {p _ {n}} (\mathrm{K})\right)
$$

$\text{其中 }\mathbf{H}_n = (\mathbf{K}_{\overline{k}}^*)^{p^n}\cap \mathbf{K}^*$

证明存在唯一的映射

$$
\mathrm{E} ^ {*}: \mathrm{W} _ {n} (k) / \wp \mathrm{W} _ {n} (k) \rightarrow \mathrm{H} _ {n} / \mathrm{K} ^ {* p ^ {n}}
$$

使得下图交换：

$$
\begin{array}{c} \operatorname{Gal} (K _ {k _ {n}} / K) \xrightarrow {} \operatorname{Hom} (H _ {n} / K ^ {* p ^ {n}}, \mu_ {p ^ {n}} (K)) \\ \Bigg \downarrow \\ \operatorname{Gal} (k _ {n} / k) \xrightarrow {} \operatorname{Hom} (W _ {n} (k) / \wp W _ {n} (k), Z / p ^ {n} Z), \end{array}
$$

其中右侧的竖直箭头表示这样的映射：它把同态 $\varphi$（从 $\mathbf{H}_n / \mathbf{K}^{*p^n}$ 到 $\mu_{p^n}(\mathbf{K})$ 中的）映为同态 $\psi$（从 $\mathrm{W}_n(k) / \wp\mathrm{W}_n(k)$ 到 $\mathbf{Z} / p^n\mathbf{Z}$ 中的），后者由 $\zeta^{\psi (\alpha)} = \varphi (\mathrm{E}^{*}(\alpha))$（对 $\alpha \in \mathrm{W}_n(k) / \wp\mathrm{W}_n(k)$）定义。映射 $\mathrm{E}^*$ 是同构。

## 解答

**a)** $C\simeq W(k)$，而 $\mathbb Z$ 中素于 $p$ 的数在 $W(k)$ 中可逆；故 $T=W(k)[1/p]\simeq W(k)\otimes_{\mathbb Z}\mathbb Q$。对有限 $l/k$，$l$ 的一组 $k$-基的任意 Witt 提升组成 $W(l)$ 的 $W(k)$-基：模 $p$ 有此结论，逐次提升并用 $p$-进完备性得张成，在任一非零关系中除去最小的 $p$ 幂并约化则证明独立。因此分式域扩张的次数是 $[l:k]$，单值化元仍为 $p$，剩余域为 $l$。

说明这种扩张在固定代数闭包中如何选取。若 $l/k$ 有限，取 $l$ 的一个分离原始元，并提升其首一极小多项式。对任一个给定的剩余根，Hensel 引理在具有该剩余域的完备扩张中给出唯一的提升根。它生成的扩张次数恰为 $[l:k]$（下界由剩余次数给出，上界由多项式次数给出），非分歧。因此具有这个指定剩余子域的有限非分歧扩张唯一。剩余域嵌入也因简单根的提升唯一性，恰与这些扩张的嵌入对应。这一论证对 $T$ 与 $K$ 同样适用；若 $l/k$ 正规，则所得域正规，约化诱导 Galois 群同构。$T_l$ 与 $K$ 的合成次数不超过 $[l:k]$，剩余域包含 $l$，从而正是 $K$ 的相应非分歧扩张。取有限子扩张之并便得到所有所述域及其无限 Galois 群。此处 $T_l$ 的剩余域为 $l$，而所有有限正规扩张的并才有剩余域 $\bar k$。

**b)** 记 $N=p^n$、$D=W_n(k)/\wp W_n(k)$ 以及 $H=H_n/K^{*N}$。若 $z\in K^*$ 在最大非分歧扩张中有一个 $N$ 次根，则其根所生成的扩张是指数整除 $N$ 的循环非分歧扩张，因为 $K$ 包含 $\mu_N$。因此原版的 $H_n=(K_{k_n}^*)^N\cap K^*$ 也等于题面所用的集合。令 $\mu_N\simeq\mathbb Z/N$，对应由 $\zeta$ 指定。两条配对把同一个 Galois 群（以 a) 的约化同构等同）分别等同于 $H^\vee,D^\vee$，其中 $M^\vee=\operatorname{Hom}(M,\mathbb Z/N)$，赋予逐点评值拓扑。两同构连续，因为配对里的每个元素只涉及一个有限扩张；目标是有限离散群乘积中的闭子群，故由紧性可知它们都是同胚。

对被 $N$ 零化的离散群 $M$，从 $M$ 到 $(M^\vee)^\vee_{\mathrm{cont}}$ 的求值映射是同构。确实，连续特征的核含有限多个坐标的共同零化子，故它只依赖于一个有限生成子群 $M_0\subset M$ 上的限制。限制映射满射，因为 $M_0$ 的特征可以延成到 $\mathbb Q/\mathbb Z$ 的同态，而 $NM=0$ 迫使该延拓取值在其中的 $N$-挠子群。有限群的对偶性于是给出由 $M_0$ 的一个元素求值；同一延拓性质说明求值映射单射。将此自然同构用于 $D,H$，右边的同胚唯一地反向给出 $E^*:D\to H$，其求值等式正是题设等式。

---
