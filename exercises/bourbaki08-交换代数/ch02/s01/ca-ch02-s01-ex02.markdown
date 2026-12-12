## 题面

**第 2 题**

设 A 是一个不必交换的环，$a, p_{1}, \ldots, p_{n}$ 是 A 的双边理想。假设 a 含于诸 $p_{i}$ 的并，而且除至多两个以外所有 $p_{i}$ 都是素理想（《代数》第 VIII 章 §8 习题 6）。证明 a 含于某个 $p_{i}$ 之中。

## 解答

假设反结论，并从原覆盖中取最小子覆盖，仍记覆盖理想为 $\mathfrak p_1,\ldots,\mathfrak p_r$。若 $r\le2$，则加法群 $\mathfrak a$ 被至多两个真子群覆盖，与练习 1(a) 矛盾。若 $r\ge3$，可令 $\mathfrak p_1$ 为素理想。由覆盖极小，每个 $\mathfrak a\cap\mathfrak p_i$ 都有一个元素避开其余理想，特别是对 $i>1$，$\mathfrak a\cap\mathfrak p_i$ 不包含于 $\mathfrak p_1$。由双边理想的素性，
$$
\prod_{i=2}^r(\mathfrak a\cap\mathfrak p_i)\not\subseteq\mathfrak p_1 .
$$
取该积中不属于 $\mathfrak p_1$ 的 $y$，则 $y\in\mathfrak a\cap\bigcap_{i=2}^r\mathfrak p_i$。再取 $x\in\mathfrak a\cap\mathfrak p_1$ 避开其余理想。于是 $x+y$ 属于 $\mathfrak a$，却避开了所有 $\mathfrak p_i$，矛盾。

---
