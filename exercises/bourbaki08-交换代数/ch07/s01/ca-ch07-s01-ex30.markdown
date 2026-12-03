## 题面

**第 30 题** ¶

若在幺半群 D(A) 中，每个有限生成除子（习题 11）都是正则元，则称整环 A 为正则整闭的。每个完全整闭整环都是正则整闭的；每个伪 Bézout 整环（习题 21）都是正则整闭的。

**(a)** 若 A 是正则整闭的，且 $d, d', d''$ 是三个有限生成除子，则关系 $d + d'' \leqslant d' + d''$ 蕴含 $d \leqslant d'$。

**(b)** 由 (a) 推出，整环 A 为正则整闭的充要条件是：对 A 的每个分式理想 a，只要 $\text{div}(a)$ 是有限生成除子，就有 $a: a = A$；特别地，A 是整闭的（习题 6 (b)）。（使用事实 A: (bc) = (A: b): c，其中 b、c 是 A 的两个分式理想，并取 b = a、c = A: a。）此外，$\text{div}(a)$ 在 D(A) 中是可逆的。

**(c)** 设 A 为正则整闭整环，K 为其分式域；A 的有限生成除子幺半群 $\mathrm{D}_{f}(\mathrm{A})$ 在 $\mathrm{D}(\mathrm{A})$ 中生成一个格序群 $\mathrm{G}_{f}(\mathrm{A})$。对每个多项式 $p \in K[X]$，令 $d(p)$ 表示 A 的由 p 的系数生成的分式理想的除子；对 $\mathrm{K}(\mathrm{X})$ 中的每个有理函数 r = p/q，其中 p、q 属于 $K[X]$ 且 $q \neq 0$，$d(p) - d(q)$ 在 $\mathrm{G}_{f}(\mathrm{A})$ 上是良定义的（与将 r 表示为两个多项式之商的方式无关）；记为 $d(r)$（参见习题 12 (c)）。若记 $\gamma(r) = ((r), d(r))$，其中 (r) 是 $K[X]$ 中由 r 生成的分式主理想，则 $\gamma$ 是有序群 $\mathcal{P}^{*}(\mathrm{A}[\mathrm{X}])$（§3 第 2 节的记号）到乘积有序群的一个子群的同构

$$
\mathscr {P} ^ {*} (\mathrm{K} [ \mathrm{X} ]) \times \mathrm{G} _ {f} (\mathrm{A}) \subset \mathscr {P} ^ {*} (\mathrm{K} [ \mathrm{X} ]) \times \mathrm{D} (\mathrm{A}).
$$

证明 $\mathbf{A}[\mathbf{X}]$ 是正则整闭整环，且 $\mathrm{D}_f(\mathbf{A}[\mathbf{X}])$ 同构于 $\mathcal{P}^* (\mathbf{K}[\mathbf{X}])\times \mathrm{D}_f(\mathbf{A})$（使用 (a)、(b) 以及习题 29 (b)）。

**(d)** 设 B 为整闭整环，K 为其分式域，A 为多项式环 K[X, Y] 的子环，由常数项属于 B 的多项式组成。证明若 $B \neq K$，则 A 整闭但不是正则整闭（证明除子 $\inf(\text{div}(X), \text{div}(Y))$ 对应于某个除性理想 a，使 $a: a \neq A$）。

## 解答

---
