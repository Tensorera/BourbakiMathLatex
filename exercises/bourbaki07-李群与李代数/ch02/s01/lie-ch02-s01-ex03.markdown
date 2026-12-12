## 题面

**第 3 题**

令 $G$ 为幺半群，$E = K[G]$ 为其代数（《代数》，第 III 章，§2，第 6 号）。

**(a)** 证明 E 上存在唯一的余代数结构，使得对所有 $c(g) = g \otimes g$ 有 $g \in G$；这个结构与 E 上的代数结构相容，并使 E 成为余交换双代数，其余单位 $\varepsilon$ 满足对所有 $\varepsilon(g) = 1$ 有 $g \in G$。

**(b)** 证明 E 的每个本原元素都为零。由此推出，若 $G \neq \{e\}$，则双代数 E 不存在与其双代数结构相容的滤子（应用习题 2）。

**(c)** 假设 $\mathbf{K}$ 是整环。证明，$\mathrm{G}$ 中的元素是满足 $x\in \mathrm{E}$ 且 $c(x) = x\otimes x$ 的唯一非零元素。证明，$\mathrm{E}$ 有逆运算 $i$（参见《代数》，第 III 章，§ 11，习题 4）当且仅当 $\mathrm{G}$ 是群，并且在该情形下 $i(g) = g^{-1}$ 对所有 $g\in \mathrm{G}$ 成立。

## 解答

**(a)** 将 $c(g)=g\otimes g$、$\varepsilon(g)=1$ 分别按基 $G$ 线性延拓。余结合性和余单位恒等式在每个 $g$ 上直接成立；余单位也由恒等式在 $g$ 上唯一确定。又 $c(gh)=c(g)c(h)$、$\varepsilon(gh)=\varepsilon(g)\varepsilon(h)$，两映射保持单位，故得到相容且余交换的结构。

**(b)** 若 $x=\sum_g a_g g$ 本原，比较 $c(x)=x\otimes e+e\otimes x$ 中的 $g\otimes g$ 系数，$g\ne e$ 时得到 $a_g=0$。比较 $e\otimes e$ 时有 $a_e=2a_e$，故 $a_e=0$。若 $G\ne\{e\}$，则 $E\ne K1$，上一题排除相容滤子。

**(c)** 若 $c(x)=x\otimes x$，比较基 $g\otimes h$ 的系数，有 $a_g a_h=0$（$g\ne h$）及 $a_g^2=a_g$。整环性给出至多一个非零 $a_g$，且该系数为 $1$，所以非零 $x$ 正是 $G$ 中的基元素。若双代数有逆运算 $i$，它在群状元 $g$ 上满足 $g\,i(g)=i(g)g=e$。两边比较 $e$ 的系数，可知至少有 $h,k\in G$ 使 $gh=e$、$kg=e$，由结合律 $h=k$，所以每个 $g$ 为可逆元，且 $i(g)=g^{-1}$。反向若 $G$ 是群，将 $g\mapsto g^{-1}$ 线性延拓，双侧卷积逆恒等式在每个基元素上显然成立。

---
