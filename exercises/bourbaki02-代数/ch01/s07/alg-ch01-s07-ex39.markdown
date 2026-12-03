## 题面

\*设 G 是一个有限生成群，F 是 G 的包含 e 且生成 G 的对称有限子集的集合。

(a) 若 $\mathbf{X} \in \mathfrak{F}$ 且 $n \in \mathbf{N}$ ，设 $d_n(\mathbf{X})$ 表示 $\mathbf{G}$ 中形如 $x_1 \ldots x_n$ （其中 $x_i \in \mathbf{X}$）的元素的个数。若 $\mathbf{X}, \mathbf{Y} \in \mathfrak{F}$ ，证明存在一个整数 $a \geqslant 1$ ，使得

$$
d _ {n} (\mathbf {X}) \leqslant d _ {a n} (\mathbf {Y}) \quad \text { for   all } n \in \mathbf {N}.
$$

由此推出 $\limsup_{n\to \infty}\frac{\log(d_n(\mathbf{X}))}{\log(n)}$ 不依赖于 $\mathbf{X}$ 在 $\mathfrak{F}$ 中的选取；这一极限（有限或无限）记作 $e(\mathbf{G})$ 。

(b) 若 $\mathbf{X} \in \mathfrak{F}$ 且 $\mathbf{G}$ 是无限的，证明 $d_n(\mathbf{X}) < d_{n+1}(\mathbf{X})$ 对所有 $n$ 成立。由此推出 $e(\mathbf{G})$ $\geqslant 1$ 。

(c) 设 H 为一个有限生成群。证明 $e(\mathbf{H}) \leqslant e(\mathbf{G})$ ，如果 H 同构于 G 的一个子群（相应地，一个商群）。若 E 是 G 被 H 的扩张，证明 $e(\mathbf{E}) \geqslant e(\mathbf{H}) + e(\mathbf{G})$ ，且当 $E = G \times H$ 时等号成立。

(d) 证明 $e(\mathbf{Z}^n) = n$ 。

(e) 设 $\mathbf{X} \in \mathfrak{F}$ 。考虑下列性质：

(f) 存在一个实数 $a > 1$ ，使得 $d_n(\mathbf{X}) \geqslant a^n$ 对所有充分大的 $n$ 成立。

证明：若性质 (i) 对 $\mathfrak{F}$ 的某个元素成立，则它对 $\mathfrak{F}$ 的每个元素都成立。此时称 $\mathbf{G}$ 为指数型的；这蕴含 $e(\mathbf{G}) = +\infty$ 。

(f) 设 $G_{1}$ 与 $G_{2}$ 为包含同一子群 A 的两个群，令 $H = G_{1} *_{A} G_{2}$ 为相应的融合和。假设 $G_{1}$ 与 $G_{2}$ 是有限生成的（从而 H 也是），且对 i = 1, 2 有 $G_{i} \neq A$ 。证明：若指标 ( $G_{1}:A$ ), ( $G_{2}:A$ ) 中至少有一个 $\geqslant 3$ ，则 H 是指数型的。

(g) 证明秩 $\geqslant 2$ 的自由群是指数型的。\*

## 解答

以 $B_X(n)$ 表示长度至多 $n$ 的字球。由于 $e\in X$，可以补足单位元，因此题中 $d_n(X)=|B_X(n)|$。

**(a)** 若 $X,Y$ 是两组生成集，取 $a\ge1$ 使每个 $x\in X$ 都能写成至多 $a$ 个 $Y$ 中元素的乘积。则 $B_X(n)\subseteq B_Y(an)$，得到计数不等式。对数后除以 $\log n$，因 $\log(an)/\log n\to1$，取上极限得用 $X$ 算出的值至多等于用 $Y$ 算出的值，交换二者得相等。

**(b)** 若 $B_X(n)=B_X(n+1)$，则 $B_X(n)$ 在右乘 $X$ 下稳定。它含单位元，故含 $X$ 生成的整个 $G$，与 $G$ 无限而球有限矛盾。因此 $d_n\ge n+1$，给出 $e(G)\ge1$。

**(c)** 若 $H$ 为子群，$H$ 的有限生成集的各元素在 $G$ 中的字长有同一上界 $a$，故 $B_H(n)$ 嵌入 $B_G(an)$。若 $H$ 是商，用 $G$ 生成集的像生成 $H$，则 $B_G(n)$ 满射到 $B_H(n)$。这两种情形均有 $e(H)\le e(G)$。

设 $1\to H\to E\to G\to1$。取 $H$ 的有限对称生成集和 $G$ 的有限对称生成集的一组提升，连同其逆和单位元作为 $E$ 的生成集。它们生成 $E$，因为任一元素先可用提升调到核，再在 $H$ 中表示。对 $B_G(n)$ 每个元素 $g$ 选一个长度至多 $n$ 的提升 $\widetilde g$，则
$$
B_H(n)\times B_G(n)\longrightarrow B_E(2n),\qquad
(h,g)\longmapsto h\widetilde g
$$
单射：投影先恢复 $g$，继而右消去恢复 $h$。因此 $d_{2n}(E)\ge d_n(H)d_n(G)$。

若两个指数之一为无穷，由上文的子群或商的单调性已有 $e(E)=\infty$。若二者都有限，需避免把两个上极限直接相加。使用多项式增长的标准定理：有限生成群若有多项式增长上界，则含有限指数的幂零子群（Gromov），而有限生成幂零群的字球有同一指数 $d$ 的上下多项式界（Bass–Guivarc’h）。这些上下界经常数倍的半径调整保留到有限指数的超群：取有限陪集代表，用 Schreier 生成元把超群长度 $n$ 的字写成一个代表与一个子群长度至多 $n$ 的字的乘积，得上界；子群生成元在超群中长度一致有界，得下界。于是当 $e$ 有限时（上极限有限已给出 $d_n=O(n^k)$ 的某个多项式上界），确有上下界 $c n^{e}\le d_n\le C n^{e}$。对 $G,H$ 同时用下界于上述单射，即得 $e(E)\ge e(H)+e(G)$。[Gromov 的多项式增长定理](https://numdam.org/articles/10.1007/BF02698687/) [Bass 的幂零群增长定理](https://doi.org/10.1112/plms/s3-25.4.603)

若 $E=G\times H$，用两个因子的生成集在直积中的并生成。长度至多 $n$ 的元素投影到各因子的长度至多 $n$ 的球，故 $d_n(E)\le d_n(H)d_n(G)$。取上极限给出相反不等式，因此等号成立。

**(d)** 对 $\mathbf Z^r$ 用标准对称生成集。半径 $n$ 的球包含边界坐标绝对值至多 $\lfloor n/r\rfloor$ 的方盒，且包含于坐标绝对值至多 $n$ 的方盒（$r=0$ 时直接是平凡群）。两盒的点数与 $n^r$ 同阶，故 $e(\mathbf Z^r)=r$。

**(e)** 若取某生成集 $X$ 时 $d_n(X)\ge b^n$ 对 $n$ 充分大成立，其中 $b>1$，则由 (a) 对另一生成集 $Y$ 有 $d_{an}(Y)\ge b^n$。取任意整数 $m$ 并令 $n=\lfloor m/a\rfloor$，球的单调性给出 $d_m(Y)\ge b^{\lfloor m/a\rfloor}$。任取 $1<b'<b^{1/a}$，充分大时这个下界至少为 $(b')^m$，故指数型不依赖生成集。并且 $m\log b'/\log m\to\infty$，故 $e(G)=\infty$。

**(f)** 例如设 $[G_1:A]\ge3$。按融合积的正常形，取 $G_1$ 的两个不同非单位陪集代表 $p_0,p_1$，以及 $G_2$ 的一个非单位代表 $q$。对任意位串 $(\epsilon_1,\ldots,\epsilon_k)$，字
$$
p_{\epsilon_1}q\,p_{\epsilon_2}q\cdots p_{\epsilon_k}q
$$
是正常形，且不同位串给出不同元素。在 $H$ 的有限生成集中，$p_0q,p_1q$ 的字长有同一上界 $C\ge1$，因此 $d_{Ck}(H)\ge2^k$。取 $k=\lfloor n/C\rfloor$，得指数下界，如 (e) 的论证所示。若 $[G_2:A]\ge3$，互换因子即可。

**(g)** 在有限秩至少为 $2$ 的自由群中，任选两个不同基元，长度 $n$ 的正字共有 $2^n$ 种，由自由群正常形得到相异元素。因此群是指数型的。若将这句话推广到无限秩，仍有秩 $2$ 的指数增长子群，不过题面定义的“指数型”本身以有限生成群为对象。

---
