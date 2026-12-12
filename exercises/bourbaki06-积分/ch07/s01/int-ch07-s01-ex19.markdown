## 题面

设 X 为紧空间，A 为带单位元的 R 上赋范代数，G 为紧群；假设 G 连续地作用于 A 和 X，且对每个 $s \in G$，映射 $a \mapsto s \cdot a$ 是代数 A 的自同构，并且满足 $\|s \cdot a\| = \|a\|$ 对所有 $a \in A$。称从 X 到 A 的映射 f 在 G 下协变，如果

$$
f (s \cdot x) = s \cdot f (x)
$$

对所有 $s \in G$ 和 $x \in X$ 都成立。令 $B$ 为 $A^X$ 的一个子环，由协变连续函数组成，并包含所有从 $X$ 到 $R$ 的协变连续映射（其中 $R$ 被认同为 $A$ 的子代数；注意，对这样的映射 $g$，有 $g(s \cdot x) = g(x)$ 对所有 $s \in G$ 和 $x \in X$ 成立）。令 $f$ 为从 $X$ 到 $A$ 的协变连续映射，并假设对每个 $y \in X$，存在一个映射 $g_y \in B$，使得 $f(y) = g_y(y)$。证明，对每个 $\varepsilon > 0$，存在一个映射 $g \in B$，使得 $\|f(x) - g(x)\| \leqslant \varepsilon$ 对所有 $x \in X$ 成立。（利用适当的连续单位分解（$\varphi_i$）（定义在 $X$ 上）并引入函数 $h_i$，使 $h_i(x) = \int_G \varphi_i(s \cdot x) ds$。）

## 解答

固定 $\varepsilon>0$，对每个 $y$ 令 $U_y=\{x:\|f(x)-g_y(x)\|<\varepsilon\}$。它是含 $y$ 的开集，又因两个函数协变且群作用等距而 $G$-不变。从中取有限覆盖 $U_{y_1},\ldots,U_{y_m}$ 及从属的连续单位分解 $(\varphi_i)$。定义
\[
h_i(x)=\int_G\varphi_i(sx)\,ds,
\]
其中 Haar 测度归一。联合连续性及 $G$ 紧给 $h_i$ 连续，右不变性给 $h_i$ 在轨道上常值，所以 $h_i$ 是实值协变函数，属于 $B$。各 $h_i$ 非负且和为 $1$；因为 $U_{y_i}$ 不变，$h_i(x)>0$ 时 $x\in U_{y_i}$。

令 $g=\sum_i h_i g_{y_i}\in B$。由三角不等式，
\[
\|f(x)-g(x)\|\le\sum_i h_i(x)\|f(x)-g_{y_i}(x)\|\le\varepsilon .
\]
这对所有 $x$ 同时成立。

---
