## 题面

**第 24 题** ¶

设 A 是一个环，交换与否均可，F 是 A 的满足 $l \cap m \neq 0$ （对 A 的每个左理想 $m \neq 0$ ）的左理想 l 组成的集合。

为使 $l \in F$ ，充分必要条件是：对 A 的每个元素 $a \neq 0$ ，存在 $b \in A$ 使 $ba \neq 0$ 且 $ba \in l$ 。F 的每个理想 l 都包含 A 的左基座（《代数》第 VIII 章 §5 习题 9），而且若 A 是 Artin 环，则 F 由包含 A 的左基座的那些理想组成。

**(a)** 证明 $\mathcal{F}$ 是一个拓扑化集（习题 16）。由此推出，集合 $\mathfrak{a}$ ——由 $a \in \mathbf{A}$ 中满足 $\mathfrak{l}a = 0$ （对某个 $\mathfrak{l} \in \mathcal{F}$ ）的那些 a 组成（诸 $\mathfrak{l} \in \mathcal{F}$ 的右零化子的并）——是 $\mathbf{A}$ 的一个不含幂等元的双边理想。若 $\mathbf{A}$ 是左 Noether 环，证明 $\mathfrak{a}$ 是幂零的（先证明每个元素 $a \in \mathfrak{a}$ 都是幂零的，办法是考虑诸 $a^n$ 的左零化子；然后利用《代数》第 VIII 章 § 6 习题 26 (b)）。

设 K 是一个交换域，B 是系数在 K 中、未定元为 Y 与 $X_{i}$ ( $i \geqslant 1$ ) 的多项式环。设 b 是 B 的由诸 $X_{i}X_{j}$ ( $i \neq j$ ) 与诸 $Y^{i-1}X_{i}$ 生成的理想，令 A 为商环 B/b；证明在 A 中，上面定义的理想 a 包含 Y 的类，而 Y 的类不是幂零的。

**(b)** 证明对 A 的每个左理想 m，存在 A 的一个左理想 n 使 $m \cap n = 0$ 且 $m + n \in F$ 。（取 n 为在满足 $m \cap l = 0$ 的诸左理想 l 中为极大的一个理想。）

**(c)** 若 (a) 中定义的双边理想 a 化为 0，则称环 A 为（左）neat 环。若如此，则集合 F 是幂等的（设 l、m、n 是 A 的左理想，满足 $n \in F$ ，$l \subset n$ ，$n/l$ 是 F-可忽略的，且 $m \neq 0$ 。若 $x \neq 0$ 属于 $m \cap n$ ，则存在 $r \in F$ 使 $r.x \subset l \cap m$ ）。

## 解答

---
