## 题面

**第 5 题**

令 $\mathfrak{g}$ 是赋予 Hausdorff 群律的幂零李 $\mathbf{Q}$-代数，将该群律记为 $(x,y)\mapsto x.y$。

**(a)** 证明若 $x \in \mathfrak{g}$、$y \in \mathfrak{g}$，则

$$
x. y. x ^ {- 1} = \sum_ {n = 0} ^ {\infty} \frac {1}{n !} (\operatorname{ad} x) ^ {n} (y).
$$

（使用习题 2。）

**(b)** 令 $\mathfrak{h}$ 是 $\mathfrak{g}$ 的子集。证明 $\mathfrak{h}$ 是 $\mathfrak{g}$ 的李子代数（相应地，理想），当且仅当它是群 $\mathfrak{g}$ 的饱和子群（相应地，饱和正规子群）。（使用习题 4(d) 的公式，将群律转换为李代数律。）

**(c)** 令 $\mathfrak{h}$ 是群 $\mathfrak{g}$ 的子群。证明 $\mathbf{P}$-饱和的 $\mathfrak{h}$ 是 $\mathbf{Q}.\mathfrak{h}$。

**(d)** 令 $\mathfrak{h}$ 是 $\mathfrak{g}$ 的李子代数。证明 $\mathfrak{h}$ 在群 $\mathfrak{g}$ 中的中心化子（相应地，正规化子）是所有 $x \in \mathfrak{g}$ 中满足 $(\operatorname{ad} x)(\mathfrak{h}) = 0$（相应地，$(\operatorname{ad} x)(\mathfrak{h}) \subset \mathfrak{h}$）者所成的集合。

**(e)** 证明李代数 g 的下中心列与群 g 的下中心列重合，并且相关的分次李代数 gr(g) 从“群”的观点看与从“李代数”的观点看相同。

## 解答

**(a)** 将第 1 题的形式恒等式代入 $\mathfrak g$。由于幂零，系列只剩有限项；又在 Hausdorff 群中 $x^{-1}=-x$。于是
$x.y.x^{-1}=\exp(\operatorname{ad}x)(y)$，即所求式。

**(b)** 李子代数因对有理数倍与括号闭合，对有限 Hausdorff 律及逆元闭合。唯一有理根由标量乘法给出，故此子群饱和。若为理想，再由 (a) 对所有群共轭不变，从而正规。

反过来，饱和子群对各有理次幂闭合。第 4 题的逆公式以有限乘积、群交换子及有理幂表达加法和李括号，故它对两者都闭合，是李子代数。若还正规，对任意 $x$，该子代数由 (a) 对 $\exp(\operatorname{ad}x)$ 不变。$\operatorname{ad}x$ 是幂零算子，可藉有限公式 $\log(1+N)=\sum_{j\ge1}(-1)^{j-1}N^j/j$ 从 $\exp(\operatorname{ad}x)$ 恢复。因此它也在 $\operatorname{ad}x$ 下稳定，即为理想。

**(c)** 这里 $P$ 是全体素数，$\mathbb Q\cdot\mathfrak h$ 指由元素的有理倍组成的集合。因为群的整数次幂就是相应整数倍，$x$ 在饱和中当且仅当某个非零整数倍 $nx$ 在 $\mathfrak h$，恰等价于它是其中一个元素的有理倍。由 (b) 这也等于由 $\mathfrak h$ 生成的李子代数。

**(d)** 令 $D=\operatorname{ad}x$。由 (a)，中心化条件为 $(e^D-1)(\mathfrak h)=0$，正规化条件为 $e^D(\mathfrak h)=\mathfrak h$。有限的指数与对数多项式分别把 $D$ 的零作用或稳定性变为 $e^D$ 的恒等作用或不变性，反向也成立。若由 $D$ 得稳定，则 $e^{-D}$ 亦稳定，故确有等号。这给出两个所求描述。

**(e)** 由 §5 第 7 题，$P$-局部幂零群的各下中心项都是饱和的，故这里从群得到的下中心项也是李理想。按 $n$ 归纳比较两列。若第 $n$ 项共同为 $\mathfrak h_n$，对 $x\in\mathfrak g,y\in\mathfrak h_n$，群交换子由以 $[x,y]$ 及其迭代李括号组成的有限式给出，故属于李代数的第 $n+1$ 项。反向，用第 4 题的逆括号式表达 $[x,y]$，其所有非平凡群基本交换子都包含 $x,y$ 两类（纯单字的次数大于一项为零，且 $[U,V]$ 的一次项为零），所以属于群第 $n+1$ 项，此项也对有理幂闭合。故两列相同。模下一阶对同一项的群乘法给出李加法，而群交换子模再下一阶给出李括号，源于 $H(x,y)$ 与交换子级数的最低项。因此两个关联分次李代数一致。

---
