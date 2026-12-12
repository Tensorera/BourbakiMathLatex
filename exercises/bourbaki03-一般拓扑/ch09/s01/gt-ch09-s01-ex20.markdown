## 题面

a) 设 X 是一个完全正则空间，a 是 X 的一点。那么，存在 X 上的连续函数 $f \geqslant 0$ ，使 $f(a) = 0$ 且 $f(x) > 0$ 对每个 $x \neq a$ 成立，当且仅当存在 a 在 X 中的邻域序列 $(\mathbf{V}_n)$ ，使 $\bigcap_{n} V_n = \{a\}$ [参看习题 16 a)]。

b) 设 X 是一个完全正则空间，它的每个点都有可数的基本邻域系。证明在斯通–切赫紧化 $\beta\mathrm{X}$ 中，集 X 等于 $\beta\mathrm{X}$ 中具有可数基本邻域系的点所成的集[利用 a) 与习题 12]。设 $\mathbf{X}'$ 是另一个完全正则空间，它的每个点都有可数的基本邻域系。证明：若斯通–切赫紧化 $\beta\mathrm{X}$ 与 $\beta\mathrm{X}'$ 同胚，则 X 与 $\mathbf{X}'$ 同胚。

## 解答

**a)** 若有 $f$，则 $\{f<1/n\}$ 是所需邻域。反之可设 $V_n$ 开（用较小开邻域代替），则 $X\setminus\{a\}=\bigcup_n(X\setminus V_n)$。对这列闭集应用习题 16 a) 的级数构造即得，那里只用完全正则性。

**b)** 若 $x\in X$，设 $U_n$ 是其在 $X$ 中的开邻域基，取 $\beta X$ 中开集 $V_n$ 使 $U_n=V_n\cap X$。对 $x$ 的任一开邻域 $O$（在 $\beta X$ 中），取 $O'$ 使 $x\in O'\subset\overline{O'}\subset O$，再选 $n$ 使 $U_n\subset O'\cap X$。由 $X$ 稠密，$V_n\subset\overline{U_n}\subset\overline{O'}\subset O$。所以 $V_n$ 是可数邻域基。若 $p\in\beta X\setminus X$ 有可数邻域基，a) 产生连续非负函数，其唯一零点为 $p$。这与习题 12 a) 的非空余部零集基数下界矛盾。因此 $X$ 正是 $\beta X$ 的第一可数点集。任意给定同胚 $\beta X\to\beta X'$ 都保持这一性质，限制即为所求同胚。

---
