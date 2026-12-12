## 题面

**第 11 题**

在下列习题中，字母 G 表示一个群。

设 H 是 G 的一个子群，m 是满足 $\geqslant 1$ 的整数。假设 G 由一个族 $(x_{i})_{i\in I}$ 生成，且对所有 i 都有 $x_{i}^{m}\in H$。

**(a)** 令 H 带有由 G 上的滤过 (C $^{n}$ G) 诱导的滤过，并令 gr(H) 与 gr(G) 的一个分次李子代数相识别，参见~习题 2。证明对所有 $n \geqslant 0$，

$$
m ^ {n}. \mathrm{gr} _ {n} (\mathrm{G}) \subset \mathrm{gr} _ {n} (\mathrm{H}).
$$

推出对所有 $z \in \mathbf{H}.\mathbf{C}^n\mathbf{G}$，都有 $z^m \in \mathbf{H}.\mathbf{C}^{n+1}\mathbf{G}$。

**(b)** 若 G 是幂零群，证明存在整数 $N \geqslant 0$（只取决于 G 的幂零类），使得 $z^{mN} \in H$ 对所有 $z \in G$ 成立。

## 解答

**(a)** 次数一中，$H$ 的像含每个 $m[x_i]$。在关联李代数中，任一由一次生成元形成的长度 $n$ 括号，若把各因子的类乘以 $m$，由整数多线性便得到原括号乘 $m^n$，且整个括号属于 $\operatorname{gr}(H)$。这样的括号生成 $\operatorname{gr}_n(G)$，所以 $m^n\operatorname{gr}_n(G)\subset\operatorname{gr}_n(H)$；零次项为零。

由此推出的幂次应为 $m^n$。事实上 $z=h u$，$h\in H,u\in C^nG$。模 $C^{n+1}G$，$u$ 中心化，且 $u^{m^n}$ 的类来自 $H\cap C^nG$，故 $z^{m^n}\in H C^{n+1}G$。若把此处指数写成 $m$，则一般为假。取二步自由幂零群，生成元 $x,y$，其中心交换子 $w=(x,y)$ 有无限阶。取 $H=\langle x^m,y^m\rangle$，$m>1$。每个 $H$ 元素可写作 $x^{ma}y^{mb}w^{m^2d}$，由先取交换化再看中心可知 $H\cap\langle w\rangle=\langle w^{m^2}\rangle$。取 $n=2,z=w$，则 $z^m\notin H C^3G=H$。

**(b)** 若 $G$ 的类至多为 $c$，从 $z\in H C^1G$ 开始，对 $n=1,\ldots,c$ 依次使用 (a) 的正确幂次 $m^n$。最终得到 $z^{m^N}\in H C^{c+1}G=H$，其中 $N=1+2+\cdots+c$ 只取决于 $c$。题中指数 $mN$ 应读为 $m^N$。

---
