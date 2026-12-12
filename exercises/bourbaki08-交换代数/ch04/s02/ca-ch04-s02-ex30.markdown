## 题面

**第 30 题**

设 M 是 A-模，N 是 M 的一个子模，它有一个既约准素分解 $N = \bigcap_{i=1}^{n} Q_{i}$ ；设 $p_{i}$ 是伴随于 $Q_{i}$ 的素理想。

**(a)** 证明：若 $\mathfrak{b}$ 是 $\mathbf{A}$ 的理想且不含于任何 $\mathfrak{p}_i$ 之中，则 $\mathbf{N}:\mathfrak{b} = \mathbf{N}$ （参见习题 17）。

**(b)** 若诸 $Q_{i}$ 中每一个在 M 中都是强准素的，反之证明：若 N: b = N，则 b 不含于任何 $p_{i}$ 之中。（注意，若 b ⊂ $p_{i}$ 且 P = $\bigcap_{j \neq i} Q_{j}$ ，则对某个适当的整数 r 有 $b^rP \subset N$ ，并由此推出，若 N: b = N，则 P = N。）由此得出，这时存在 $\beta \in b$ 使 N: ( $\beta$ ) = N。

## 解答

**(a)** $N:\mathfrak b=\bigcap_i(Q_i:\mathfrak b)$，而每个分量的根都不含 $\mathfrak b$，所以各冒号等于该分量，由第 17 题。

**(b)** 若 $\mathfrak b\subseteq p_i$，取 $P=\bigcap_{j\ne i}Q_j$，既约性给 $P\supsetneq N$。强准素性给 $\mathfrak b^r M\subseteq Q_i$ 对足够大的 $r$ 成立，故 $\mathfrak b^r P\subseteq N$。若 $N:\mathfrak b=N$，反复取冒号得 $N:\mathfrak b^r=N$，于是 $P\subseteq N$，矛盾。由此每个 $p_i$ 都不包含 $\mathfrak b$；有限素理想避让给 $\beta\in\mathfrak b\setminus\bigcup_i p_i$，再用 (a) 对 $(\beta)$ 即得。

---
