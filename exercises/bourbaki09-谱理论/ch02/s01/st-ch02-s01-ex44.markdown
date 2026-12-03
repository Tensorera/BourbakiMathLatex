## 题面

在第 II 章的所有习题中，我们按照 II，第 236 页推论 3，把 $R^{n}$（相应地，$(\mathbf{R}/\mathbf{Z})^{n}$、$Z^{n}$）的对偶与 $R^{n}$（相应地，$Z^{n}$、$(\mathbf{R}/\mathbf{Z})^{n}$）等同。对 $R^{n}$ 中的 x 与 y，我们记 $x \cdot y = \sum_{i} x_{i} y_{i}$。我们置 T = R/Z，并给 T 赋以其实 Lie 群结构（LIE，III，第 105 页，命题 11）。我们常把函数 f 的 Fourier 变换记作 $\widehat{f}$。

对每个非零实数 t，我们记 $s(t) = t/|t|$，并置 $s(0) = 0$（符号函数）。

若 E 是一个拓扑向量空间，$(x_{h})_{h\in\mathbf{Z}}$ 是 E 的元素的一个族，我们称通项为 $x_{h}$ 的级数在 E 中对称收敛到 $x\in E$，如果序列 $(s_{n})_{n\geqslant1}$（由

$$
s _ {n} = \sum_ {- n \leqslant h \leqslant n} x _ {h}
$$

所定义）在 E 中收敛到 $x$。

局部紧拓扑空间 X 上的概率测度是总质量为 1 的正测度。我们用 $\mathcal{P}(\mathrm{X})$ 表示 X 上概率测度所成的集合。

除另有说明外，G 表示一个局部紧交换拓扑群。

设 I = [a, b] 是 R 的一个紧区间。设 f 是从 I 到 $R^{2}$ 中的连续映射，它在 I 的内部是单射，并且是分段 $C^{1}$ 的（即存在 I 分成区间 J 的一个有限划分，使得 f| J 可微，且 $f(f|\mathrm{J})'$ 连续）。我们称 $f$ 是平面中的一条参数化曲线。我们说

$$
\ell (f) = \int_ {\mathrm{I}} | f ^ {\prime} (t) | d t
$$

（其中 $f'(t)$ 等同于一个复数）是参数化曲线 $f$ 的长度。若此外 $f(a) = f(b)$，我们称 $f$ 定义一条 Jordan 曲线。于是存在 $\mathbf{R}^2 - f(\mathrm{I})$ 的唯一的有界连通分量 C（TA，待出版）。C 的 Lebesgue 测度称为 Jordan 曲线 $f$ 所围的面积，记作 $\mathrm{A}(f)$。

**a)** 假设 $f$ 是一条 Jordan 曲线。对每个 $t \in I$，限制 $f_t$（$f$ 在 $[a, t]$ 上的）是一条参数化曲线，且函数 $s: t \mapsto \ell(f_t)$ 是从 I 到 $J = [0, \ell(f)]$ 中的一个严格递增双射。函数 $g = f \circ s^{-1}: J \to \mathbf{R}^2$ 是一条 Jordan 曲线，且对每个 $t \in J$，有 $\ell(g_t) = t$。b) 设 $f = (f_1, f_2)$ 是一条 Jordan 曲线。我们有

$$
\mathrm{A} (f) = \frac {1}{2} \int_ {\mathrm{I}} (f _ {1} f _ {2} ^ {\prime} - f _ {2} f _ {1} ^ {\prime}),
$$

其中积分关于 I 上的 Lebesgue 测度取。（应用 Stokes 公式。）此外，我们有 $A(g) = A(f)$，其中 g 是问题 a) 中的函数。

**c)** 我们有 $4\pi\mathrm{A}(f)\leqslant\ell(f)^{2}$（“平面等周不等式”）。（化归到 $\ell(f)=1$ 的情形；考察 g 的实部与虚部的 Fourier 级数，并证明 $|g'(t)|^{2}=1$（对 $t\in J$）。）

$\text{d)}\quad\text{若 }4\pi\mathrm{A}(f)=\ell(f)^{2},\text{ 则 }f\text{ 的像是一个圆，位于 }\mathbf{R}^{2}.$

## 解答

**(a)** 弧长函数 $s(t)=\int_a^t|f'(u)|\,du$ 连续。若在非退化子区间不增长，则 $f'=0$ 几乎处处于该段，而 $f$ 绝对连续，故在那里恒定，与内部的单射性矛盾。于是 $s$ 严格递增且为同胚。由
$$
|f(v)-f(u)|\le s(v)-s(u)\qquad(u<v)
$$
得 $g$ 是 Lipschitz 常数为一的同一 Jordan 曲线的参数化。折线逼近定义的曲线长度在递增重参数下不变，且对绝对连续曲线等于速度积分，故 $\ell(g|_{[0,t]})=t$。因此 $|g'|=1$ 几乎处处。

这里的弧长参数一般只保证 Lipschitz 正则性，未必满足题首的有限分段 $C^1$ 定义。例如令一段图线在长度依次为 $4^{-j}$ 的横坐标区间上交替具有斜率 $0$ 和 $1$，再用别的线段在图线外侧闭合。以长度为 $2^{-j}$ 的参数区间描出第 $j$ 段并在每段两端使速度为零，速度可以取为 $O(2^{-j})$，故这部分可用单个 $C^1$ 参数化。但弧长参数在无穷多个拐点不可微。以下只需 Lipschitz 弧长参数。

**(b)** Green 公式对正向的 Jordan 曲线给出
$$
A(f)=\frac12\int_a^b(f_1f'_2-f_2f'_1)\,dt.
$$
反向参数改变右端符号，所以在未规定方向的题面中右端须加绝对值。$g$ 与 $f$ 围住同一区域，因此面积相同；有向积分在递增重参数下也保持不变。

**(c)** 按相似变换使 $\ell(f)=1$，并将 $g$ 看作 $\mathbb T$ 上复值 Lipschitz 函数。设其 Fourier 系数为 $c_n$。绝对连续性及分部积分给 $g'$ 的系数 $2\pi i n c_n$，由 Parseval，
$$
1=\int|g'|^2=4\pi^2\sum_n n^2|c_n|^2,\qquad
A(f)=\tfrac12\left|\operatorname{Im}\int\bar g g'\right|
=\pi\left|\sum_n n|c_n|^2\right|.
$$
使用 $|n|\le n^2$ 即得 $4\pi A(f)\le1$。恢复尺度得到结论。

**(d)** 等号要求当 $|n|\ge2$ 时 $c_n=0$，并且 $c_1,c_{-1}$ 至多一个非零，后者来自三角不等式取等。由 $\int|g'|^2=1$，两者恰有一个非零。因此 $g(t)=c_0+c_{\pm1}e^{\pm2\pi it}$，其像为圆。

---
