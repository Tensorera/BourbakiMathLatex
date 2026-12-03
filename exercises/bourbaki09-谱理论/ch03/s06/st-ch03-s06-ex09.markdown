## 题面

**a)** 设 $n$ 是整数，$M$ 是系数属于 $\mathbf{N}$ 的一个方阵。假设 $\varrho(M^t M) = \varrho(M)^2$ 且 $|\varrho(M)| < 2$ 。则存在整数 $m \geqslant 2$ 使得 $\varrho(M) = 2\cos(\pi/m)$ 。（利用克罗内克定理，参见 A, V, p. 155, 习题 17。）

**b)** 对每个整数 $m \geqslant 2$ ，存在一个系数属于 N 的方阵 M，使得 $\varrho(M) = 2 \cos(\pi/m)$ 。

**c)** 设 (A, B) 是一个秩有限的幺自然基础代数。设 $b \in B$ 。若 $\operatorname{pf}(b) < 2$ ，则存在整数 $m \geqslant 3$ 使得 $\operatorname{pf}(b) = 2 \cos(\pi/m)$ 。

习题 10 至 24 给出 III, p. 100 的推论 5 的另一个证明以及若干强化。其中将用到下列概念。

设 I 是有限集，n 是它的基数。

我们用 $1_{\mathrm{I}}$ 表示 (I, I) 型的实单位矩阵。

- 一个 (I, I) 型的实系数方阵称为正的，如果它的所有系数都 $\geqslant 0$ ；称为严格正的，如果它的所有系数都 $>0$ 。

- (I,I) 型的实系数方阵 $(a_{ij})_{i,j\in \mathrm{I}}$ 称为可约的，如果存在把 I 分成两个非空子集 I' 与 I' ' 的划分，使得 $a_{ij} = 0$ 对所有 $(i,j)\in \mathrm{I}'\times \mathrm{I}''$ 成立；若它不是可约的，则称为不可约的。

- 我们把 $\mathbf{R}^{\mathrm{I}}$ 的由典范基向量的某个子集生成的任一向量子空间称为 $\mathbf{R}^{\mathrm{I}}$ 的坐标子空间。坐标子空间共有 $2^{n}$ 个；对每个整数 $k\in\{0,\ldots,n\}$ ，其中维数为 $k$ 的坐标子空间有 $\binom{n}{k}$ 个。

因此，(I, I) 型的实矩阵是不可约的，当且仅当它所稳定的坐标子空间只有 $\{0\}$ 和 $R^{I}$ 。

对所有 $x$ 与 $y$ （$\mathbf{R}^{\mathrm{I}}$ 中的），我们记 $x \preccurlyeq y$ （及 $y \succcurlyeq x$ ），如果 $y - x$ 属于 $\mathbf{R}^{\mathrm{I}}$ 中坐标为正的元素所成的锥，亦即 $x_i \leqslant y_i$ 对所有 $i \in \mathrm{I}$ 成立。我们记 $x \prec y$ （及 $y \succ x$ ），如果 $y - x$ 的所有坐标都严格为正。

## 解答

a) 写 $\alpha=\rho(M)$。由题设，$\alpha^2$ 是整数对称正半定矩阵 $M^{\mathsf T}M$ 的最大特征值，故其共轭均实且落在 $[0,\alpha^2]$。$\alpha$ 是代数整数，其共轭落在 $[-\alpha,\alpha]\subset(-2,2)$。方程 $z^2-\alpha z+1=0$ 的任一根的所有共轭都在单位圆，Kronecker 定理给它是单位根。若其阶为 $k$，$\alpha=2\cos(2\pi a/k)$（$(a,k)=1$）。$\alpha$ 在这些余弦的绝对值中取最大：其它值是其共轭，而 $\alpha\ge0$。若 $k$ 为奇数，角最接近 $\pi$ 的可取 $a=(k-1)/2$，最大绝对值是 $2\cos(\pi/k)$。若 $k$ 为偶数且 $k\ge4$，角到 $0,\pi$ 的最小可能距离为 $2\pi/k$，在 $a=1$ 可取，故为 $2\cos(2\pi/k)$。阶一、二与 $\alpha<2$ 不符，得相应 $m\ge2$。

b) 取路径图的 $m-1$ 阶邻接矩阵。其特征向量坐标为 $\sin(j\ell\pi/m)$（$1\le j<m$，$1\le\ell<m$），对应特征值 $2\cos(\ell\pi/m)$，故谱半径所需；$m=2$ 为一阶零矩阵。

c) 取 $M=L_b$，由习题 8，$M^{\mathsf T}=L_{b^*}$，两者在同一严格正向量 $r_0$ 上的特征值都是 $\alpha=\mathrm{pf}(b)$。因此非负矩阵 $M^{\mathsf T}M$ 在 $r_0$ 上取特征值 $\alpha^2$，通过加权最大范数知它就是谱半径。用 a)，并由 $\alpha\ge1$ 排除 $m=2$。

---
