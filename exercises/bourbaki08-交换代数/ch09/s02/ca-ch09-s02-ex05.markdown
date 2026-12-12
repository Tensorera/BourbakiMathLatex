## 题面

**第 5 题**

在 § 2 的习题中，$p$ 是一个固定的素数。若 $a$ 是环 A 的理想，则用 $a^p$ 表示由元素 $a^p$（其中 $a$ 取遍 $a$）所生成的理想。

设 A 是环，$(\mathrm{J}_n)_{n\in \mathbb{N}}$ 是 A 的理想的递降序列，满足 $p\mathbf{J}_n + \mathbf{J}_n^p\subset \mathbf{J}_{n + 1}$（对每个整数 $n\geqslant 0$）。设 R 是特征为 $p$ 的环，$\overline{\varphi}$ 是从 R 到 $\mathrm{A} / \mathrm{J}_0$ 的环同态。称 $\overline{\varphi}$ 到 $\mathrm{A} / \mathrm{J}_n$ 中的一个提升为一个映射 $\varphi_n:\mathbb{R}\to \mathbb{A} / \mathbb{J}_n$，它满足 $\varphi_n(x^p) = \varphi_n(x)^p$（对 $x\in \mathbb{R}$），且通过过渡到商重新给出 $\overline{\varphi}$。a) 设 $\varphi_n$ 与 $\widetilde{\varphi}_n$ 是 $\overline{\varphi}$ 在 $\mathrm{A} / \mathrm{J}_n$ 中的两个提升。则 $\varphi_n$ 与 $\widetilde{\varphi}_n$ 在 $\mathbb{R}^{p^n}$ 上一致。b) 若 R 是完美的，则存在 $\varphi_n$（$\overline{\varphi}$ 在 $\mathrm{A} / \mathrm{J}_n$ 中的唯一提升）。我们有 $\varphi_n(1) = 1$，且有 $\varphi_n(xy) = \varphi_n(x)\varphi_n(y)$（对 $x,y\in \mathbb{R}$）。

## 解答

由第 2 题的二项式估计，若 $c,d$ 在 $A/J_0$ 中有相同的类，则 $c^{p^n},d^{p^n}$ 在 $A/J_n$ 中相等。因此任何符合要求的提升在 $x^{p^n}$ 上的值都等于 $\overline\varphi(x)$ 的任一代表元的 $p^n$ 次幂模 $J_n$，证明 **a)**。

**b)** 在完美环中，定义 $\varphi_n(x)$ 为 $\overline\varphi(x^{p^{-n}})$ 的任一代表元的 $p^n$ 次幂模 $J_n$。上述估计保证良定义。用某代表元的 $p$ 次幂作为 $\overline\varphi((x^p)^{p^{-n}})$ 的代表元，即知该定义与取 $p$ 次幂交换。取代表元 $1$，以及取两个代表元的积作为乘积的代表元，分别得到保单位元和乘法性；唯一性由 a) 给出。

---
