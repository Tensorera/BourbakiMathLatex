## 题面

让 $\Re = (X_{i})_{i\in I}$ 并且 $\mathfrak{S} = (Y_x)_{x\in K}$ 是集合的两个覆盖 $E$ .

(a) 证明如果 $\mathfrak{R}$ 并且 $\mathfrak{S}$ 是集合的分划 $\mathbf{E}$ 并且如果 $\mathfrak{R}$ 比……更细 $\mathfrak{S}$ ，那么对于每一个 $x \in K$ 存在 $\iota \in I$ 使得 $X_{\iota} \subset Y_{x}$ .

(b) 给出两个覆盖的例子 $\mathfrak{R}$ , $\mathfrak{S}$ 使得 $\mathfrak{R}$ 比……更细 $\mathfrak{S}$ 但使得 (a) 中所述性质不成立。

(c) 给出两个分划的例子 $\mathfrak{R}$ , $\mathfrak{S}$ 的 $\mathbf{E}$ 使得对于每一个 $x \in \mathbf{K}$ 存在 $\iota \in I$ 使得 $X_{\iota} \subset Y_{x}$ 但使得 $\mathfrak{R}$ 不是……的加细 $\mathfrak{S}$ .

## 解答

**(a)** 对给定块 $Y_x$，取 $e\in Y_x$，并取含 $e$ 的块 $X_\iota$。细化给出某个 $Y_y$ 包含 $X_\iota$，但 $e\in Y_x\cap Y_y$，分划的互不相交性迫使该块为 $Y_x$。

**(b)** 取 $E=\{1,2\}$，$\mathfrak R=\{E\}$，$\mathfrak S=\{E,\{1\}\}$。$\mathfrak R$ 中唯一成员包含于 $\mathfrak S$ 的成员 $E$，所以是细化；$\{1\}$ 却不包含任何 $\mathfrak R$ 成员。

**(c)** 取 $E=\{1,2,3,4\}$，$\mathfrak S=\{\{1,2\},\{3,4\}\}$，$\mathfrak R=\{\{1\},\{3\},\{2,4\}\}$。$\mathfrak S$ 的两个块分别包含 $\{1\},\{3\}$，而横跨两个块的 $\{2,4\}$ 不包含于任一个 $\mathfrak S$ 块，故 $\mathfrak R$ 不是细化。

---
