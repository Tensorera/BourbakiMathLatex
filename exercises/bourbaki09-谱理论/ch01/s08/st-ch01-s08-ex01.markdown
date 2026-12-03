## 题面

下面所有的 Banach 空间与所有的 Banach 代数都是复的。

设 X 为拓扑空间，$\mathcal{C}_{b}(\mathrm{X})$ 为 X 上有界连续复函数所成的星代数，并设 $\widehat{\mathrm{X}} = \mathrm{X}(\mathcal{C}_{b}(\mathrm{X}))$。

**a)** 设 A 为 $\mathcal{C}_{b}(\mathrm{X})$ 的一个幺 Banach 子代数，设 $R_{A}$ 为 X 上的如下等价关系：x 与 $x'$ 等价，如果 $f(x) = f(x')$ 对每个函数 $f \in A$ 成立。X 的紧子集 K 的 $R_{A}$-饱和集 S 是闭的。（设 $x \in \overline{S}$；对一切 $f \in A$ 及每个 $\varepsilon > 0$，设 $V_{f,\varepsilon}$ 为由那些 $x' \in X$（满足 $|f(x) - f(x')| \leqslant \varepsilon$）所组成的集合；若 $f_{1}, \ldots, f_{n} \in A$ 且 $\varepsilon_{1}, \ldots, \varepsilon_{n} > 0$，则有

$$
\mathrm{V} _ {f _ {1}, \varepsilon_ {1}} \cap \dots \cap \mathrm{V} _ {f _ {n}, \varepsilon_ {n}} \cap \mathrm{K} \neq \varnothing ,
$$

因此

$$
\bigcap_{\substack{f\in \mathrm{A}\\ \varepsilon >0}}\mathrm{V}_{f,\varepsilon}\cap \mathrm{K}\neq \varnothing
$$

从而 $x \in S$。）

**b)** 假设 X 是正规的。设 R 为 X 上的闭等价关系，并设 $A = A_{R}$ 为由在模 R 的诸类上取常值的函数所组成的 $\mathcal{C}_{b}(X)$ 的子代数。证明 $R = R_{A}$（利用 TG，IX，第 105 页，习题 19，a）。

**c)** 假设 X 是紧的。$R \mapsto A_{R}$ 是从 X 上分离等价关系所成的集合到 $\mathcal{C}(X)$ 的星子代数所成的集合上的一个双射（设 A 为 $\mathcal{C}(X)$ 的一个星子代数。证明 $R_{A}$ 是分离的，并对由 A 过渡到商而得到的 $X/R_{A}$ 上的连续函数代数应用 Weierstrass–Stone 定理。）

## 解答

**a)** 令 $j_A:X\to\mathbb C^A$ 为所有函数值组成的映射，乘积拓扑下连续。则 $R_A$ 的类是 $j_A$ 的纤维，而饱和集 $S=j_A^{-1}(j_A(K))$。$j_A(K)$ 紧且目标 Hausdorff，故闭，遂得 $S$ 闭。

**b)** 按《一般拓扑》的术语，“闭等价关系”是指商映射 $p:X\to X/R$ 为闭映射。此时每类闭，因为是单点闭集的饱和。商空间正规：对两个不交闭集，其原像是分离的闭饱和集，利用 $X$ 正规选取不交开邻域 $U,V$。$X/R\setminus p(X\setminus U)$ 与 $X/R\setminus p(X\setminus V)$ 即为商空间中所需不交开邻域。由 Urysohn 引理，商空间的不同点可由有界连续函数分离，拉回即说明 $R_A=R$。

**c)** 若 $R$ 分离，即 $X/R$ Hausdorff，则它是紧 Hausdorff 空间，且 $A_R$ 是 $C(X/R)$ 的拉回，特别为含单位的闭对合子代数。反过来，给定含单位的闭对合子代数 $A$，$X/R_A$ 同胚于 $j_A(X)$（连续双射从紧空间到 Hausdorff 空间），所以 $R_A$ 分离。$A$ 下降为商空间的连续函数代数，含常数、对合稳定且分离各点；Stone–Weierstrass 定理及闭性给出它为整个 $C(X/R_A)$。于是 $A=A_{R_A}$，与 b) 或商空间函数分离性结合得双射。若“星子代数”未要求含单位，则印本的满射性需加此条件，因为所有 $A_R$ 含 $1$，而例如在固定点消失的闭对合子代数一般不含 $1$。

---
