## 题面

**a)** 设 F、G 是处于分离对偶中的两个向量空间，C 是 F 中一个弱闭凸锥。设 M 是 G 的一个有限维向量子空间。证明：或者存在 $y_0 \in \mathbf{C}$ ，使 $y_0 \in \mathbf{M}^\circ$ 且 $y_0 \neq 0$ ，或者存在 $z_0 \in \mathbf{M}$ ，使 $z_0 \in \mathbf{C}^\circ$ 且 $z_0 \neq 0$ （对 M 的维数作归纳论证）。如果 C 不含任何直线，而上述两个性质同时成立，证明 $z_0$ 不可能是 $\mathbf{C}^\circ$ 的代数内点。b) 设 $(a_{ij}), (b_{ij})$ 是两个具有 $n$ 行 $m$ 列实元素的矩阵，且 $a_{ij} > 0$ 对每一对 $(i,j)$ 成立。证明：存在唯一的值 $\lambda \in \mathbf{R}$ ，使得存在两个向量 $x = (x_j) \in \mathbf{R}^m$ 、$y = (y_i) \in \mathbf{R}^n$ ，满足关系 $x \neq 0, y \neq 0, x_j \geqslant 0, y_i \geqslant 0$ （对一切 $i,j$ ），并且最后满足

$$
\lambda \sum_ {j = 1} ^ {m} a _ {i j} x _ {j} \geqslant \sum_ {j = 1} ^ {m} b _ {i j} x _ {j} \quad \text { for } \quad 1 \leqslant i \leqslant n\tag{1}
$$

$$
\lambda \sum_ {i = 1} ^ {n} a _ {i j} y _ {i} \leqslant \sum_ {i = 1} ^ {n} b _ {i j} y _ {i} \quad \text { for } \quad 1 \leqslant j \leqslant m\tag{2}.
$$

（令 $c_{ij} = \lambda a_{ij} - b_{ij}$ （对 $1 \leqslant i \leqslant n$ ，$1 \leqslant j \leqslant m$ ），并令 $c_{n + i,j} = \delta_{ij}$ （Kronecker 指标，对 $1 \leqslant i \leqslant m$ ），证明问题归结为求一个非零向量 $x \in \mathbf{R}^m$ 与一个非零向量 $z = (z_i) \in \mathbf{R}^{n + m}$ ，使它们满足关系

$$
\sum_ {j = 1} ^ {m} c _ {i j} x _ {j} \geqslant 0 \quad \text { for } \quad 1 \leqslant i \leqslant n + m\tag{3}
$$

$$
\sum_ {i = 1} ^ {n + m} c _ {i j} z _ {i} = 0 \quad \text { for } \quad 1 \leqslant j \leqslant m\tag{4}
$$

以及 $z_{i} \geqslant 0$ （对 $1 \leqslant i \leqslant n + m$ ）。注意：如果 (3) 在某个值 $\lambda_0$ （$\lambda$ 的一个值）处有解，那么它对 $\lambda \geqslant \lambda_0$ 也有解；如果 (4) 对 $\lambda_0$ 有解，那么它对 $\lambda \leqslant \lambda_0$ 也有解。最后利用 $a)$ 。

## 解答

**a)** 原文“或者”在所列全部条件下不成立。例如 $F=G=\mathbf R$、$M=\mathbf R$、$C=\mathbf R$，则 $M^\circ=C^\circ=\{0\}$，两候选者都不存在。精确的判据可由限制映射 $q:F\to M^*$ 看出。若 $C\cap\ker q\ne\{0\}$，第一种成立；否则第二种成立当且仅当 $q(C)\ne M^*$。的确，一个有限维适当凸锥的闭包仍适当，可取非零支承线性型，从而得到 $z_0\in M$ 在 $q(C)$ 上非负。反向直接。若 $C\cap\ker q=\{0\}$ 且 $q(C)=M^*$，对于 $u\in C$ 可找 $v\in C$ 使 $q(v)=-q(u)$，故 $u+v=0$，这迫使 $C$ 是向量子空间。因此若 $C$ 不含整直线且 $M\ne\{0\}$，原来的二择一结论成立。

若两种性质同时成立，则 $\langle y_0,z_0\rangle=0$。取 $w\in G$ 使 $\langle y_0,w\rangle<0$（分离性）。每个 $t>0$ 都有 $z_0+tw\notin C^\circ$，因此 $z_0$ 不是代数内点；此步不需要额外的无直线条件。

**b)** 令 $\Delta_m,\Delta_n$ 为两个概率单形，$C(\lambda)=\lambda A-B$。对双线性函数使用 II §5 第 27 题，有
$$
v(\lambda)=\max_{x\in\Delta_m}\min_{y\in\Delta_n}y^{\mathsf t}C(\lambda)x
=\min_{y\in\Delta_n}\max_{x\in\Delta_m}y^{\mathsf t}C(\lambda)x.
$$
所有极值都取得，因为内层极值是有限个坐标仿射函数的最大或最小，外层定义域紧。记 $a_-=\min_{ij}a_{ij}>0$、$a_+=\max_{ij}a_{ij}$。对 $\mu>\lambda$，每一个双线性函数值的变化在 $(\mu-\lambda)a_-$ 与 $(\mu-\lambda)a_+$ 之间，故 $v$ 同样满足这两个变化界。因此它连续严格递增，自 $-\infty$ 到 $+\infty$，有唯一零点。$v(\lambda)\ge0$ 等价于存在 $x\in\Delta_m$ 使 $C(\lambda)x\ge0$，而 $v(\lambda)\le0$ 等价于存在 $y\in\Delta_n$ 使 $y^{\mathsf t}C(\lambda)\le0$。归一化不影响题中不等式，所以要求恰等于 $v(\lambda)=0$。

---
