## 题面

在以下习题中，所考虑的代数除特别声明外均以 C 为基域。

设 $\Delta$ 为圆盘 $|z| \leqslant 1$（在 $\mathbf{C}$ 中），A 为由 $f \in \mathcal{C}(\Delta)$ 中在 $\Delta$ 的内部全纯的 f 所成的集合，而 $\mathrm{A}_1$ 为由 A 与函数 $\mathcal{C}(\Delta)$ 生成的 $z \mapsto |z|$ 的 Banach 子代数。证明 $\mathrm{X}(\mathrm{A}_1)$ 同胚于由 $(x_{1}, x_{2}, x_{3}) \in \mathbf{R}^{3}$（满足 $x_{1}^{2} + x_{2}^{2} \leqslant x_{3}^{2}$ 与 $0 \leqslant x_{3} \leqslant 1$）所成的集合。

## 解答

圆盘代数由坐标 $z$ 拓扑生成（先用 $f(rz)$，再用 Taylor 多项式），故 $A_1$ 由 $z$ 和 $r(z)=|z|$ 生成。它含由 $r$ 生成的 $C([0,1])$，故字符 $\chi$ 在其上的值为某 $s\in[0,1]$ 的评价。令 $a=\chi(z)$。对任意 $\epsilon>0$，取 $\eta\in C([0,1])$，$\eta(s)=1$、$0\le\eta\le1$ 且支撑在 $[0,s+\epsilon]$，则 $|a|=|\chi(z\eta(r))|\le s+\epsilon$，故 $|a|\le s$。

反之，给 $|a|\le s$，在生成多项式上定义 $P(z,r)\mapsto P(a,s)$。固定 $r=s$，最大模原理表明 $|P(a,s)|\le\sup_{|z|=s}|P(z,s)|\le\|P\|_\infty$；$s=0$ 时直接成立。因此良定义并连续延拓成字符。两生成值唯一决定字符，所得坐标映射连续，由紧性是到所列集合的同胚。

---
