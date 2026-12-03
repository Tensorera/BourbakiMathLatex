## 题面

a) 设 K 是一个域，$\Omega$ 是 K 的一个代数闭扩张，$E \subset \Omega$ 与 F 是 K 的两个扩张；假设 $\operatorname{tr} \cdot \deg_E \Omega \geqslant \operatorname{tr} \cdot \deg_K F$ 。证明 E 与 F 的每个复合扩张都同构于形如 $(L_w, 1, w)$ 的复合，其中 $w$ 是 F 到 $\Omega$ 的一个子域上的一个 K-同构，而 $L_w$ 是 $\Omega$ 中由 E 与 $w(F)$ 生成的子域。

b) 由 a) 推出：若 F 在 K 上是 n 次有限代数扩张，则 E 与 F 的复合扩张中两两不同构的至多有 n 个。

## 解答

**a)** 设 $(L,u,v)$ 为复合，先用 $u$ 将 $E$ 与 $u(E)$ 识别。取 $F/K$ 的超越基 $B$。由于 $v(F)$ 在 $v(K)(v(B))$ 上代数，$L$ 在 $E(v(B))$ 上代数，即
$$
\operatorname{trdeg}_E L\le |B|\le\operatorname{trdeg}_E\Omega.
$$
选择 $L/E$ 的超越基，把它映入 $\Omega/E$ 的一组代数无关元素，得到有理函数域之间的 $E$-同构。由于 $\Omega$ 代数闭，该映射延拓为 $E$-嵌入 $\iota:L\to\Omega$。取 $w=\iota\circ v$，便有 $\iota(L)=E(w(F))$，且 $\iota$ 保持指定嵌入，给出所述同构。

**b)** $F/K$ 代数时，a) 的超越次数条件总成立。$F$ 向 $\Omega$ 的 $K$-嵌入数为可分次数，至多为 $n$。每个 $w$ 决定至多一种复合类型，所以结论成立。

---
