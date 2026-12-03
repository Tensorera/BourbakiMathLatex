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

---
