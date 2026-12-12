## 题面

**第 12 题** ¶

设 A 是环，M 是 A-模，N 是 M 的子模。

**(a)** 要使 $\operatorname{Ass}_f(\mathbf{M} / \mathbf{N})$ （§ 1，习题 17）只含单个元素 $\mathfrak{p}$ ，必须且只需 $\mathbf{N} \neq \mathbf{M}$ ，且对所有 $a \in \mathbf{A}$ ，以 $a$ 为比的位似映射在 $\mathbf{M} / \mathbf{N}$ 上是单射或殆幂零的；此时 $\mathfrak{p} = \mathfrak{r}_{\mathbf{M}}(\mathbf{N})$ （习题 11），我们也说 $\mathbf{N}$ 是准素的（或 $\mathfrak{p}$ -准素的）于 $\mathbf{M}$ 之中。于是对每个子模 $\mathbf{M}'$ （$\mathbf{M}$ 的），只要 $\mathbf{N} \subset \mathbf{M}'$ 且 $\mathbf{N} \neq \mathbf{M}'$ ，则 $\mathbf{N}$ 是 $\mathfrak{p}$ -准素的于 $\mathbf{M}'$ 之中。

**(b)** 若 $\mathfrak{r}_{\mathbb{M}}(\mathbf{N})$ 是 $\mathbf{A}$ 的极大理想，证明 $\mathbf{N}$ 在 $\mathbf{M}$ 中是准素的。特别地，每个理想 $q$ （$\mathbf{A}$ 的），若只含于唯一一个素理想 $m$ （必为极大），便是 $m$ -准素的。

**(c)** 设 $\mathbf{A}$ 是整环，$x$ 是 $\mathbf{A}$ 的元素且 $\mathfrak{p} = \mathbf{A}x$ 是素的；那么对每个整数 $n \geqslant 1$ ，$\mathrm{Ax}^n$ 是 $\mathfrak{p}$ -准素的。证明这个结果不能推广到 A 不是整环的情形（取 A = B/b，其中 B = K[X, Y] （K 是域），b = BX² + BXY）。

**(d)** 若 A 是绝对平坦环（第 I 章，§ 2，习题 17），则 A 的准素理想与 A 的素理想相同。

**(e)** 给出一个 Z-模 M 的例子，使 $\{0\}$ 是 p-准素的（p 为素数），但对 Z 中任何 $a \neq 0$ ，位似映射 $a_{M}$ 都不是幂零的（参见第 II 章，§2，习题 3）。

## 解答

**(a)** 写 $L=M/N$。由第 1 节第 17 题 (b)，非单射倍乘的元素组成 $\bigcup\operatorname{Ass}_f(L)$，而殆幂零倍乘的元素组成 $\bigcap\operatorname{Ass}_f(L)$。若 $L\ne0$ 且每个非单射倍乘都殆幂零，这两个集合相等，且弱伴随素理想集合非空，故其中各素理想相等。反向直接由同一判据。第 11 题即给唯一素理想为模根。对任一 $N\subsetneq M'\subseteq M$，$M'/N$ 是非零子模，其非空弱伴随集包含于 $\{\mathfrak p\}$，故同样准素。

**(b)** 若模根极大，则商非零，且每个弱伴随素理想都包含该极大根，故等于它。对于理想 $q$，模根为 $\sqrt q$，若只有一个素理想含 $q$，其根就是该极大素，结论适用。

**(c)** $x=0$ 时立即成立。否则对 $a\notin(x)$，若 $a y\in(x^n)$，素性先给 $y=xy_1$，再在整环中消去 $x$，得到 $a y_1\in(x^{n-1})$。归纳得 $y\in(x^n)$。又 $x$ 在商上幂零，故 $(x^n)$ 为 $(x)$-准素。若 $A=K[x,y]/(x^2,xy)$，$(x)$ 仍素，因为其商为 $K[y]$，但 $(x)^2=0$ 非准素：$x\ne0$ 被 $y$ 零化，而 $y$ 不是幂零元。

**(d)** 绝对平坦性的商环仍绝对平坦，因而约化，故每个理想等于其根。准素理想的根为素，故该理想本身素；素理想始终准素。

**(e)** 取 $M=\bigoplus_{n\ge1}\mathbb Z/p^n$。$p$ 的倍乘在每个有限支撑元素上某次幂为零，且与 $p$ 互素的整数在每个因子上可逆，故 $0$ 为 $(p)$-准素。但若 $a\ne0$ 且给定 $r$，选 $n>r v_p(a)$，则 $a^r$ 并不零化第 $n$ 个因子的生成元，故任何此类倍乘都不幂零。

---
