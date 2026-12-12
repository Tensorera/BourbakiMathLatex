## 题面

**第 13 题**

在下列习题中，字母 G 表示一个群。

**(a)** 令 $\mathbf{F}$ 是具有两个元素的基本族 $\{\overline{x},\overline{y}\}$ 的自由群，令 $c$ 是整数 $\geqslant 2$，并令 $m$ 是整数 $\geqslant 1$。记 $\mathrm{F}^c = \mathrm{F} / C^c\mathrm{F}$，并令 $x,y$ 为 $\overline{x},\overline{y}$ 在 $\mathrm{F}^c$ 中的像。令 $\mathrm{F}_m^c$ 为 $\mathrm{F}^c$ 中由 $\{x^{m},y\}$ 生成的子群。证明存在整数 $\mathrm{N}\geqslant 0$，使 $z^{mN}\in \mathrm{F}_{m}^{c}$ 对所有 $z\in \mathrm{F}^c$ 成立（使用习题 11）。

**(b)** 令 $\mathrm{I}^c$（相应地，$\mathbf{I}_m^c$）为 $\mathrm{F}^c$（相应地，$\mathbf{F}_m^c$）的由 $y$ 生成的正规子群。证明若 $N$ 如上选取且 $z \in \mathrm{I}^c$，则 $z^{n^k} \in \mathbf{I}_m^c$（注意 $\mathrm{F}^c / \mathrm{I}^c$ 是无限循环群，其生成元为 $x$ 的像，并推出 $\mathbf{F}_m^c / \mathbf{I}_m^c \to \mathbf{F}^c / \mathrm{I}^c$ 是单射，从而 $\mathbf{I}_m^c = \mathbf{F}_m^c \cap \mathbf{I}^c$）。特别地，$xy^m x^{-1} \in \mathbf{I}_m^c$。

**(c)** 假设 G 是幂零群。令 H 是 G 的一个子群，L 是 H 的一个正规子群。令 $g \in G$，并令 $m \geqslant 1$ 使得 $g^{m} \in H$。证明当 N 充分大时，$gl^{m^{N}} g^{-1} \in L$ 对所有 $l \in L$ 成立。（若 G 的类 < c，取 (a) 中的 N，并使用同态 $f: F^{c} \to G$，满足 $f(x) = g, f(y) = l$；注意 $f(F_{m}^{c}) \subset H, f(I_{m}^{c}) \subset L$，然后应用上面的 (b)。）

## 解答

**(a)** $F^c=F/C^cF$ 的类至多为 $c-1$。两个生成元的 $m$ 次幂都在 $F_m^c$ 中，故第 11 题 (b) 给出统一的 $N$，使 $z^{m^N}\in F_m^c$。

**(b)** 杀掉 $y$ 后，$F^c/I^c$ 是由 $x$ 生成的无限循环群。另一方面 $F_m^c/I_m^c$ 由 $x^m$ 的类生成，其像在前一商中仍有无限阶，故自然映射为单射。这给出 $I_m^c=F_m^c\cap I^c$。所以对 $z\in I^c$，(a) 的 $z^{m^N}$ 落在 $I_m^c$。取 $z=xyx^{-1}$ 可得 $xy^{m^N}x^{-1}\in I_m^c$。

题面特例若只取指数 $m$，一般为假。取 $m=2,c=4$，令加法群 $A=\mathbb Z[T]/(T^3)$，令 $x$ 的共轭作用为乘以 $1+T$，组成半直积 $A\rtimes\langle x\rangle$；令 $y$ 对应 $1\in A$。群的三次迭代交换作用在 $A$ 上为零，故其类至多为三，是 $F^4$ 的同态像。$\langle x^2,y\rangle$ 内 $y$ 的正规闭包在 $A$ 中的像由 $(1+T)^{2j}$（$j\in\mathbb Z$）张成。令 $u=(1+T)^2-1=2T+T^2$，该张成包含于 $\mathbb Z+\mathbb Zu+\mathbb Zu^2$（因为 $u^3=0$）。而 $xy^2x^{-1}$ 的像是 $2+2T$；匹配常数与 $T$ 项后，$T^2$ 项将是 $1+4a$（$a\in\mathbb Z$），不可能为零。

**(c)** 取 $c$ 大于 $G$ 的类，对每个 $l\in L$ 将 $F^c$ 映入 $G$，令 $x\mapsto g,y\mapsto l$。因 $g^m,l\in H$，$F_m^c$ 的像在 $H$ 中；$L\lhd H$ 又使 $I_m^c$ 的像在 $L$ 中。由 (b) 的正确特例，$g l^{m^N}g^{-1}\in L$，且同一 $N$ 不依赖于 $l$。更大的 $N$ 也可由取幂得到。

---
