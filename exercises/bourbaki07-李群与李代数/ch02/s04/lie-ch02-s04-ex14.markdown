## 题面

**第 14 题** ¶

在下列习题中，字母 G 表示一个群。

设 P 是素数集合。若整数 n 满足 n ≠0 且其所有素因子都属于 P，则称 n 为 P-整数。若元素 $x \in G$ 满足存在 P-整数 n 使 $x^{n} = \epsilon$，则称其为 P-挠元素；若 G 的每个元素都是 P-挠元素（相应地，除 e 外 G 中没有 P-挠元素），则称 G 为 P-挠群（相应地，P-无挠群）。若对所有 $x \in G$ 和每个 P-整数 n，都存在 $y \in G$ 使 $x = y^{n}$，则称 G 为 P-可除群。

假设 G 是幂零群。

**(a)** 令 H 是 G 的一个子群，令 $H_{P}$ 为满足对 $x \in G$ 存在 P-整数 n 使 $x^{n} \in H$ 的元素所成的集合。证明 $H_{P}$ 是 G 的子群（使用习题 12），且 $(\mathrm{H}_{\mathrm{P}})_{\mathrm{P}} = \mathrm{H}_{\mathrm{P}}$。群 $H_{P}$ 称为 H 在 G 中的 P-饱和。若 G 是 P-可除群，则 $H_{P}$ 也是 P-可除群。

**(b)** 令 $\mathbf{L}$ 是 $\mathbf{H}$ 的正规子群。证明 $\mathbf{L}_{\mathbb{P}}$ 是 $\mathbf{H}_{\mathbb{P}}$ 的正规子群。（使用习题 13 (c) 证明：若 $g \in \mathbf{H}_{\mathbb{P}}$ 且 $l \in \mathbf{L}$，则 $glg^{-1} \in \mathbf{L}_{\mathbb{P}}$。）

特别地，若 L 是 G 的正规子群，则 $L_{P}$ 也是正规子群，且 $G/L_{P}$ 是 P-无挠的。推出 G 的 P-挠元素集合是使 G/N 为 P-无挠群的最小正规子群 N。

**(c)** 假设 G 是 P-无挠的。令 $n$ 是 P-整数，且 $x, y \in G$ 满足 $x^n = y^n$。证明 $x = y$。（对 $r = s = n$ 应用习题 10 (a)。推出存在 P-整数 N 使 $(x, y)^{\mathbb{N}} = e$，于是 $(x, y) = e$，因为 G 是 P-无挠的；然后 $(x^{-1}y)^n = e$，最终得到 $x = y$。）

**(d)** 令 H 是 G 的一个子群，L 是一个幂零群，且 $f: H \to L$ 是同态。令 $\Gamma$ 为 f 在 $H \times L$ 中的图，令 $\Gamma_{P}$ 为它在 $G \times L$ 中的 P-饱和。证明 $\Gamma_{P}$ 包含于 $H_{P} \times L$，并且当 L 是 P-可除群时 $pr_{1}: \Gamma_{P} \to H_{P}$ 是满射，当 L 是 P-无挠群时是单射。

假设 L 是 P-可除且 P-无挠的。证明 f 可唯一延拓为同态 $f_{P}: H_{P} \to L$，且 $f_{P}$ 的图就是 $\Gamma_{P}$。

## 解答

---
