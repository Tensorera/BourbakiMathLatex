## 题面

**a)** 设 X 为拓扑空间，$f: X \to N$ 为上半连续函数。令 $X_0$ 为 X 中 $f$ 局部常值的点所成的集合，并令 $Y_0 = X - X_0$。按如下方式递归地定义 X 的两个子集序列 $(X_i)_{i \geqslant 0}$、$(Y_i)_{i \geqslant 0}$：$X_i$ 是 $Y_{i-1}$ 中使得 $f|_{Y_{i-1}}$ 局部常值的点所成的集合，而 $Y_i = Y_{i-1} - X_i$。证明 $X_i$ 是 $Y_{i-1}$ 的稠密开子集，并且 $\bigcap_i Y_i = \varnothing$。

（证明 $f(x) > i$ 对 $Y_i$ 的每一点成立。）

**b)** 设 X 为集合，H 为在 X 上右作用的群，$\pi$ 为 X 到 X/H 的典范映射，并令 A（分别地，B）为所有满足 $\pi|A:A\to X/H$ 为单射（分别地，为满射）的 A ⊂ X 所成的集合。令 $(V_{1},V_{2},\ldots)$ 为由 A 中元素构成的 X 的可数覆盖。令

$$
\mathrm{V} _ {i} ^ {\prime} = \mathrm{V} _ {i} \cap \complement \left(\mathrm{V} _ {1} \mathrm{H} \cup \mathrm{V} _ {2} \mathrm{H} \cup \dots \cup \mathrm{V} _ {i - 1} \mathrm{H}\right).
$$

证明 $\mathrm{F} = \bigcup_{i\geqslant 0}\mathrm{V}_i^\prime \in \mathfrak{A}\cap \mathfrak{B}$。

**c)** 设 X 为局部紧空间，H 为在 X 上连续且适当右作用的可数离散群，$\pi$ 为 X 到 X/H 的典范映射，$\mu$ 为 X 上满足 $\geqslant 0$ 的测度。证明若 b) 中的集合 $V_{i}$ 是可求积的（Ch. IV, §5, Exer. 17 d)），则 b) 中的集合 F 是一个可求积基本域。

**d)** 维持 $c$ ) 的假设，并使用 No. 10 的记号 $\mathbf{H}_x, n(x)$。若对某个 $x \in X$ 存在 $V$，它是 $x$ 在 $X$ 中的邻域，使得 $\mathrm{H}_y = \mathrm{H}_x$ 对所有 $y \in V$ 成立，则称 x 为一般点。证明 $X$ 的一般点正是函数 $n$ 局部常值的点。证明一般点具有一个属于 $\mathfrak{A}$ 且可求积的开邻域（使用 Ch. IV, §5, Exer. 17 d)）。

**e)** 维持 $c$ ) 的假设，并进一步假设 $X$ 在无穷远处可数。证明若 $X - X_0$ 是 $\mu$-可忽略的，则存在一个 Borel 且可求积的基本域 $F$。（将 $a$ ) 的构造应用于函数 $n$。然后应用 $c$ ) 和 $d$ ) 的结果于 $X_0$。在每个 $X_i$ 中作类似论证。）

**f)** 设 $U \in B$ 为开集。证明可以使 e) 中的集合 F 具有下列附加性质：1) $F \subset U$；2) 对 X 的每个紧子集 K，使得 Fs 与 K 相交的 $s \in H$ 所成的集合是有限的。

## 解答

---
