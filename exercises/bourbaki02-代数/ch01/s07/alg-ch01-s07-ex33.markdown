## 题面

设 $E = G *_{A} G'$ 为两个群沿公共子群 A 的融合和。设 P（相应地 $P'$ ）为 G（相应地 $G'$ ）的满足第 3 号的条件 (A) 的子集。

设 $n$ 为一个整数 $\geqslant 1$ 。设 $L_n$ 表示 $x \in E$ 中既约分解的长度 $\leqslant 2n - 1$ 者组成的集合。设 $\mathbf{M}_n$ 表示 $x \in \mathbf{E}$ 中形如 $ap_1p_1'p_2p_2'\ldots p_np_n'$ 的元素组成的集合，其中 $a \in \mathbf{A}, p_i \in \mathbf{P} - \{e\}, p_i' \in \mathbf{P}' - \{e\}$ ；类似地，令 $\mathbf{M}_n'$ 表示形如 $ap_1'p_1p_2'p_2\ldots p_np_n'$ 的元素组成的集合，其中 $a, p_i, p_i'$ 满足相同的条件。

(a) 证明 $L_{n}$ , $M_{n}$ 与 $M_{n}^{\prime}$ 两两不相交，且它们的并是 E 中既约分解的长度 $\leqslant2n$ 的元素组成的集合。

(b) 构造一个双射 $\varepsilon$ ——$\mathbf{M}_n$ 到 $\mathbf{M}_n'$ 上的双射——使得 $\varepsilon(ax) = a\varepsilon(x)$ （若 $a \in \mathbf{A}$ , $x \in \mathbf{M}_n$）。

(c) 设 $\mathbf{X}_n = \mathbf{L}_n \cup \mathbf{M}_n$ 与 $\mathbf{X}_n' = \mathbf{L}_n \cup \mathbf{M}_n'$ ；证明 $\mathbf{G} \cdot \mathbf{X}_n = \mathbf{X}_n$ 且 $\mathbf{G}' \cdot \mathbf{X}_n' = \mathbf{X}_n'$ 。

(d) $\varepsilon$ 扩充为 $\mathbf{X}_n$ 到 $\mathbf{X}_n'$ 上的一个双射，扩充方式为令 $\varepsilon(x) = x$ （若 $x \in \mathbf{L}_n$）。证明 E 可以如下作用在 $\mathbf{X}_n$ 上： $g(x) = gx$ （若 $g \in G$ , $x \in \mathbf{X}_n$），且 $g'(x) = \varepsilon^{-1}(g' \varepsilon (x))$ （若 $g' \in G'$ , $x \in \mathbf{X}_n$）。证明，若 $g \in \mathbf{X}_n$ ，则 $g(e) = g$ 。

(e) 设 $\tau_{n}\colon\mathbf{E}\to\mathfrak{S}_{\mathbf{X}_{n}}$ 为由上述 $\mathbf{E}$ 在 $\mathbf{X}_{n}$ 上的作用所定义的同态，并令 $\mathbf{R}_{n}$ 为 $\tau_{n}$ 的核。证明 $\mathbf{R}_{n}\cap\mathbf{X}_{n}=\{e\}$ ；由此推出诸 $\mathbf{R}_{n}$ 的交化为 $e$ 。

(f) 当 G 与 G' 有限时，证明 E 是剩余有限的（参见 § 5 习题 5）。（注意此时诸 R $_{n}$ 都是有限指数的子群。）

## 解答

题面中 $M'_n$ 的最后两块应是 $p'_np_n$，即该交错字始于 $P'$ 而终于 $P$。按字面末尾再写 $p_np'_n$ 将不保持所需的交错形式。例如 $n=1$ 时写成 $p_1p'_1$ 就与 $M_1$ 重合。以下按交换两类代表所得的定义证明。

**(a)** 每个长度恰为 $2n$ 的正常形或者从 $P$ 开始，或者从 $P'$ 开始，分别给出 $M_n,M'_n$。由正常形唯一性两者互不相交，且都与长度 $\le2n-1$ 的 $L_n$ 不交。这也说明它们的并是整个长度 $\le2n$ 的部分。

**(b)** 定义
$$
\varepsilon(ap_1p'_1\cdots p_np'_n)
=a p'_1p_1\cdots p'_np_n.
$$
正常形唯一使定义无歧义，交换回来是其逆。左乘 $a_0\in A$ 只把正常形的前系数 $a$ 换成 $a_0a$，所以该双射与 $A$ 的左乘相容。

**(c)** 左乘 $g\in G$ 后，若原来首块来自 $P$，先将 $g$ 与原前系数和首块合并，长度不会增加。若原首块来自 $P'$，或原来没有块，则至多增加 $1$，且若有增加，新首块来自 $P$。特别地，$L_n$ 中的字若增加到 $2n$，就进入 $M_n$，而 $M_n$ 中的字保持在 $L_n\cup M_n$。所以 $gX_n\subseteq X_n$，对 $g^{-1}$ 同理得到相等。交换 $G,G'$ 给出另一断言。

**(d)** 在 $L_n$ 上以恒等扩充 $\varepsilon$。它仍与 $A$ 的左乘相容，因为左乘 $A$ 保持正常形长度。这使 $G$ 的左乘作用与经 $\varepsilon$ 搬回的 $G'$ 作用在 $A$ 上一致，故由融合积的泛性质诱导 $E$ 在 $X_n$ 上的作用。

取 $g\in X_n$，按其正常形从右到左逐块作用于 $e$。每个中间得到的真后缀长度都 $\le2n-1$；在后缀及下一步结果均落在 $L_n$ 时，两种作用都恰是左乘，因为 $\varepsilon$ 在 $L_n$ 上是恒等。若长度达到 $2n$，只能在加入最后一个块时发生，并且该首块来自 $P$，相应作用也定义为左乘。最后再左乘前系数（在 $A$ 中），遂得 $g(e)=g$。

**(e)** 若 $g\in R_n\cap X_n$，则 $g(e)=e$，由 (d) 得 $g=e$。每个 $g\in E$ 都在某个 $L_n\subseteq X_n$，取 $n$ 足够大即可，所以 $\bigcap_n R_n=\{e\}$。

**(f)** 因子群有限时，每个 $X_n$ 由有界长度的有限字母形成，故有限。于是 $R_n$ 是到有限置换群的同态的核。由 (e)，每个非单位元在某个有限商中非平凡，这就是剩余有限性。

---
