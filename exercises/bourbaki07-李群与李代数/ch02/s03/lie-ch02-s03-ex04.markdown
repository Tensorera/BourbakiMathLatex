## 题面

**第 4 题** ¶

字母 X 表示一个集合。

设 K 是特征为 p > 0 的域。

**(a)** 设 $\mathbf{H}$ 是 $\mathbf{L}(\mathbf{X})$（它是 $\mathbf{A}(\mathbf{X})$ 的李子代数）的一组基。证明（利用同构 $\mathbf{U}(\mathbf{L}(\mathbf{X})) \to \mathbf{A}(\mathbf{X})$ 和庞加莱–伯克霍夫–维特定理），元素 $h^{p^n}$（$h \in \mathbf{H}$、$n \in \mathbf{N}$）在 $\mathbf{K}$ 上线性无关。

**(b)** 若 $m$ 是整数 $\geqslant 0$，令 $L_m$ 表示 $A(X)$ 中以 $h^{p^n}$（其中 $h \in H, n \leqslant m$）为基的子模。证明 $L_m$ 是 $A(X)$ 的李子代数，并且若 $a \in L_m - 1$，则 $a^p \in L_m$（对 $m$ 归纳，并使用 Jacobson 公式，参见~第一章，§ 1，习题 19）。推出 $L_m$ 与 $H$ 的选择无关，并且它是 $A(X)$ 中由 $x^{p^n}$（其中 $x \in X, n \leqslant m$）生成的李子代数。

**(c)** 令 $\mathbf{L}(\mathbf{X}, p)$ 为各 $\mathbf{L}_m$（$m \geqslant 0$）的并。证明 $\mathbf{L}(\mathbf{X}, p)$ 是最小李 $p$-子代数，包含于 $\mathbf{A}(\mathbf{X})$ 且包含 $\mathbf{X}$（参见~第一章 §1 的习题 20）；它以 $h^{p^n}$（其中 $h \in \mathbf{H}$、$n \in \mathbf{N}$）为基。

**(d)** 令 $\tilde{\mathbf{U}}(\mathbf{L}(\mathbf{X},p))$ 为 $\mathbf{L}(\mathbf{X},p)$ 的受限包络代数，参见~第一章 §2 的习题 6。证明 $\mathbf{L}(\mathbf{X},p)$ 到 $\mathbf{A}(\mathbf{X})$ 的嵌入可以延拓为 $\tilde{\mathbf{U}}(\mathbf{L}(\mathbf{X},p))$ 到 $\mathbf{A}(\mathbf{X})$ 的同构。（使用庞加莱–伯克霍夫–维特定理和上面引用的习题。）推出 $\mathbf{L}(\mathbf{X},p)$ 是 $\mathbf{A}(\mathbf{X})$ 的本原元素集合，参见~§1 的习题 12。

**(e)** 设 $f$ 是从 $\mathbf{X}$ 到李 $p$-代数 $\mathfrak{g}$ 的映射。证明 $f$ 可以唯一延拓为 $p$-同态 $\mathbf{F} \colon \mathbf{L}(\mathbf{X}, p) \to \mathfrak{g}$。（先将 $f$ 延拓为从 $\mathrm{A}(\mathbf{X})$ 到 $\tilde{\mathrm{U}}\mathfrak{g}$ 的代数同态。）

（李 $p$-代数 $\mathbf{L}(\mathbf{X}, p)$ 称为自由李 $p$-代数（集合 $\mathbf{X}$ 上）。）

## 解答

**(a)** 将 $H$ 全序化。PBW 定理与 $U(L(X))=A(X)$ 给出由 $H$ 的有序单项式组成的基，各 $h^{p^n}$ 都是其中互异的单项式，所以线性无关。

**(b)** 写 $L=L(X)$。在结合代数的交换子李代数中，$\operatorname{ad}(a^{p^r})=(\operatorname{ad}a)^{p^r}$。因此若 $a,b\in L$，有 $[a^{p^r},b]=(\operatorname{ad}a)^{p^r}(b)\in L$，再用 $\operatorname{ad}(b^{p^s})=(\operatorname{ad}b)^{p^s}$，得 $[a^{p^r},b^{p^s}]\in L$。这证明各 $L_m$ 对括号闭合。若 $a\in L_{m-1}$，写成幂基向量的有限线性组合，逐次应用 Jacobson 公式。和的 $p$ 次幂等于各分项的 $p$ 次幂加上这些项的迭代括号。前者属于 $L_m$，后者已经属于 $L_{m-1}$。所以 $a^p\in L_m$。

由此 $L_0=L$，且 $L_m$ 恰为 $L_{m-1}$ 与 $\{a^p:a\in L_{m-1}\}$ 的线性张成：一个包含关系刚已证，另一个由每个 $h^{p^m}$ 是上一层元素的 $p$ 次幂。故定义与基 $H$ 无关。题末若仅用通常李括号由 $x^{p^n}$（$x\in X$）生成，结论一般不成立。取 $X=\{x,y\},m=1$。利用上述括号包含关系，这种李子代数只在 $L+K x^p+K y^p$ 中；而选取包括 $x,y,[x,y]$ 的 Hall 基，由 (a) 知道 $[x,y]^p$ 不属于这个和。正确的生成过程是从 $L$ 出发逐层允许取整个上一层元素的 $p$ 次幂，或以所有 $h^{p^n}$（$h\in H,n\le m$）为通常李生成元。

**(c)** 递增并对括号及 $p$ 次幂闭合。任何含 $X$ 的受限李子代数先含 $L$，再按 (b) 的层递推包含各 $L_m$。故它是最小者，且由 (a) 得到题中的基。

**(d)** 对 $L(X,p)$ 的基 $h^{p^j}$ 先按 $h$ 排列，再按 $j$ 排列。受限 PBW 基由这些元素的有序乘积组成，每个指数 $d_{h,j}<p$。映到 $A(X)$ 后，同一个 $h$ 的指数合并为 $\sum_j d_{h,j}p^j$。每个非负整数具有唯一的 $p$ 进展开，这就将受限 PBW 基逐个对应到 $A(X)=U(L)$ 的普通 PBW 基。因此此态射为同构。它也保持余乘法，因为 $h$ 本原而本原元的 $p$ 次幂仍本原。由 §1 第 12 题，本原元正是 $L(X,p)$。

**(e)** 由受限 PBW，可将 $\mathfrak g$ 嵌入其受限包络代数。先由自由结合代数的泛性质将 $f$ 延拓为 $A(X)\to\widetilde U(\mathfrak g)$。它保持交换子和 $p$ 次幂，所以将由 $X$ 受限生成的 $L(X,p)$ 送入受限李子代数 $\mathfrak g$。限制给出所求 $p$-同态，唯一性也由受限生成性得到。

---
