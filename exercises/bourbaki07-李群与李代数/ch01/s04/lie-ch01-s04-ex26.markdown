## 题面

**第 26 题**

第 4 节的约定除非另有说明均有效。

令$\mathbf{G}$为一个群，令$(\mathbf{H}_n)_{n\geqslant 1}$为$\mathbf{G}$的子群递减序列；设$\mathbf{H}_1 = \mathbf{G}$，并且若记$(x,y) = xyx^{-1}y^{-1}$，则关系$x\in \mathrm{H}_i,y\in \mathrm{H}_j$蕴含$(x,y)\in \mathrm{H}_{i + j}$。

**(a)** 令$G_{i} = H_{i}/H_{i+1}$；证明$G_{i}$为交换的，并且映射$x, y \mapsto (x, y)$在取商后定义了从$G_{i} \times G_{j}$到$G_{i+j}$的 Z-双线性映射。

**(b)** 令$\mathrm{gr}(\mathbf{G}) = \sum_{i=1}^{\infty} \mathbf{G}_i$，并将 (a) 中定义的映射$\mathbf{G}_i \times \mathbf{G}_j \to \mathbf{G}_{i+j}$按线性延拓为从$\mathrm{gr}(\mathbf{G}) \times \mathrm{gr}(\mathbf{G})$到$\mathrm{gr}(\mathbf{G})$的 Z-双线性映射。证明$\mathrm{gr}(\mathbf{G})$关于此映射是李 Z-代数（验证 Jacobi 恒等式时，使用下列公式：

$$
((x, y), z ^ {y}) \cdot ((y, z), x ^ {z}) \cdot ((z, x), y ^ {x}) = e \quad x, y, z \text {   in   } G,
$$

其中$x^{y}$表示$yxy^{-1}$，$e$表示 G 的单位元）。

**(c)** 若存在$n$使得$\mathrm{H}_n = \{e\}$，证明$\operatorname{gr}(G)$是幂零李 $\mathbf{Z}$-代数。

## 解答

写 ${}^xv=xvx^{-1}$。

**(a)** 因 $(G,H_i)\subseteq H_{i+1}$，各 $H_i$ 正规。又 $(H_i,H_i)\subseteq H_{2i}\subseteq H_{i+1}$，故 $G_i$ 交换。恒等式
$$
(xx',y)={}^x(x',y)\,(x,y),\qquad
(x,yy')=(x,y)\,{}^y(x,y')
$$
由乘开即得。此处 $x,x'\in H_i,\ y,y'\in H_j$ 时，在模 $H_{i+j+1}$ 意义下，作用于 $H_{i+j}$ 的这些共轭可略，因为 $(G,H_{i+j})\subseteq H_{i+j+1}$；替换代表造成的附加交换子也在 $H_{i+j+1}$。因此括号良定义且分别为群同态，即 $\mathbb Z$-双线性。

**(b)** 有 $(x,x)=e,\ (y,x)=(x,y)^{-1}$。于是齐次元素的自括号为零、混合括号交换次序变号，双线性展开得到一般的交错性。题给的群恒等式可直接验证：第一因子乘开为 $xyx^{-1}zxy^{-1}x^{-1}yz^{-1}y^{-1}$，与其另外两个循环代换相乘逐项抵消。若 $x\in H_i,y\in H_j,z\in H_k$，则 $z^y\equiv z\pmod{H_{k+1}}$，其余两项同理，故将该恒等式读入 $G_{i+j+k}$ 正给出 Jacobi 恒等式。由三线性即得整个直和上的恒等式。

**(c)** 由构造，长度 $r$ 的迭代括号的每个分次项次数至少 $r$。若 $H_n=e$，所有次数至少 $n$ 的分次项为零，故李代数幂零。

---
