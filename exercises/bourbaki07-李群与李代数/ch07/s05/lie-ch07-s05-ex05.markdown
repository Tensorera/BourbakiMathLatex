## 题面

**第 5 题** ¶

假定所有李代数及其上的模均在 $k$ 上有限维；从 §3 起，假定 $k$ 的特征为零。

设 g 是 gl(V) 的李子代数。若对一切 $x \in \mathfrak{g}$ ，$x$ 的复本（第一章 §5 习题 14）都属于 g，则称 g 为代数的。这样的代数是可分解的。

**a)** 用 $a(\mathfrak{g})$ 表示 $\mathfrak{gl}(\mathrm{V})$ 中包含 $\mathfrak{g}$ 的最小代数子代数。则

$$
a (\mathfrak {g}) \supset e (\mathfrak {g}) \supset \mathfrak {g}.
$$

给出一个 $a(\mathfrak{g})$ 与 $e(\mathfrak{g})$ 相异的例子（取 V 为 2 维，$\mathfrak{g}$ 为 1 维）。

**b)** 证明：若 $\mathfrak{n}$ 是 $\mathfrak{g}$ 的理想，则 $\mathfrak{n}$ 与 $a(\mathfrak{n})$ 都是 $a(\mathfrak{g})$ 的理想，且 $[a(\mathfrak{g}), a(\mathfrak{n})] = [\mathfrak{g}, \mathfrak{n}]$ （模仿命题 4 的证明）。推出 $\mathcal{D}^i a(\mathfrak{g}) = \mathcal{D}^i \mathfrak{g}$ 对 $i \geq 1$ 成立，且 $\mathcal{C}^i a(\mathfrak{g}) = \mathcal{C}^i \mathfrak{g}$ 对 $i \geq 2$ 成立。

**c)** 证明由幂零元素组成的李代数都是代数的。$^{8}$

## 解答

先记录一个复本的性质。若 $x'$ 是 $x$ 的复本，$W$ 是 $V$ 与 $V^*$ 的某个混合张量幂，记 $\rho$ 为该表示，则 $\rho(x')$ 也是 $\rho(x)$ 的复本：对 $W,W^*$ 再取混合张量幂，只是重新排列原来的 $V,V^*$ 因子。于是 $\rho(x')$ 中心化所有与 $\rho(x)$ 交换的算子，因为这些算子就是 $\operatorname{End}(W)=W\otimes W^*$ 上的零权向量。单个算子 $T$ 的双交换子是 $k[T]$：按有序整除的不变因子将 $W$ 写成 $k[T]$-循环模的直和，与各投影交换要求逐块作用，各块上作用为某个多项式；再与最大不变因子块到各其余块的商映射交换，要求各多项式来自同一个多项式。故 $\rho(x')=P(\rho(x))$。若 $\rho(x)$ 奇异，则 $\rho(x')$ 消去其核，故 $P(0)=0$；若可逆，则可减去最小多项式的合适倍数，使 $P(0)=0$。因此总可取无常数项的 $P$。

**(a)** 对任意 $x$，其半单分量 $x_s$ 是 $x$ 的复本，因为在所有混合张量表示中，Jordan 分量按第一章 §3 第 3 题相容，$\ker(x_q^p)\subseteq\ker((x_s)_q^p)$。差 $x-x_s=x_n$ 也为复本。所以代数性蕴含可分解性，取相应最小包络即得两包含。

例取二维空间上的 $x=\begin{pmatrix}0&1\\1&2\end{pmatrix}$，其本征值 $1+\sqrt2,1-\sqrt2$ 在 $\mathbb Q$ 上独立，$kx$ 由半单矩阵组成，故 $e(kx)=kx$。扩到代数闭包后，在任何混合张量幂中，零权的整数线性组合必须对两本征值各有零系数，所以其中原因子数与对偶因子数相等。因此恒等矩阵的张量导出作用在每个零权向量上为零，说明 $I$ 是 $x$ 的复本（此性质可沿扩域下降）。但 $I\notin kx$，所以 $a(kx)\ne e(kx)$。

**(b)** 对 $B\subseteq C\subseteq\mathfrak{gl}(V)$，满足 $[x,C]\subseteq B$ 的全体 $x$ 构成李子代数（Jacobi 恒等式），且是代数的。因为伴随表示是混合张量表示，若 $x'$ 是 $x$ 的复本，上一观察给 $\operatorname{ad}x'=P(\operatorname{ad}x)$ 且 $P(0)=0$；而 $\operatorname{ad}x$ 保持 $B$，故其各正次幂都把 $C$ 映入 $B$。先令 $C=\mathfrak n,\ B=[\mathfrak g,\mathfrak n]$，该传送子含 $\mathfrak g$，因而含 $a(\mathfrak g)$，得到 $[a(\mathfrak g),\mathfrak n]\subseteq[\mathfrak g,\mathfrak n]$。再令 $C=a(\mathfrak g),\ B=[\mathfrak g,\mathfrak n]$，此传送子含 $\mathfrak n$，所以含 $a(\mathfrak n)$。这得 $[a(\mathfrak g),a(\mathfrak n)]=[\mathfrak g,\mathfrak n]$，反向包含直接。又它包含于 $\mathfrak n$，遂证两个理想性。令 $\mathfrak n=\mathfrak g$ 得首个括号项相同，继而在导出列中继续取自身括号，在下中心列中用 $[a(\mathfrak g),\mathfrak n]=[\mathfrak g,\mathfrak n]$ 逐项归纳，得到所列等式。

**(c)** 设 $\mathfrak n$ 由幂零矩阵组成。用本节命题 8 将它写作满足 $\rho(x)F=0$ 的矩阵的集合。该命题构造的 $\rho$ 是混合张量幂的有限直和的子表示：其多项式函数部分来自有限次对 $\operatorname{End}(V)$ 左乘表示之对偶取对称幂（左乘表示是若干个 $V$ 的副本），其余是有限次外幂；特征零的对称化和交替化将这些实现为张量幂中的子空间。故任意 $x\in\mathfrak n$ 的复本 $x'$ 也在 $\rho$ 中消去被 $x$ 消去的向量，特别消去 $F$。所以 $x'\in\mathfrak n$，即 $\mathfrak n$ 代数。

---
