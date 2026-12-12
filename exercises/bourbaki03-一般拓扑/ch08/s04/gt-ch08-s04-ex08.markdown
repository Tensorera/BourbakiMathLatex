## 题面

把第六章 § 3 的习题 7、8 与 9 推广到空间 $\mathbf{W}_{n,p}$ （第 4 号）。

在四元数体上的向量空间 $H^{n}$ 中，我们仍用 $W_{n,p}$ 表示所有序列 $(x_{k})_{1\leqslant k\leqslant p}$ （由 p 个向量 $x_{k}=(x_{kj})_{1\leqslant j\leqslant n}$ 组成）的全体所成的集，这些向量满足

$$
\sum_ {j = 1} ^ {n} x _ {i j} \overline {{{x}}} _ {i j} = \mathrm{I} \quad (\mathrm{I} \leqslant i \leqslant p)
$$

且

$$
\sum_ {j = 1} ^ {n} x _ {i j} \bar {x} _ {i j} = 0 \quad (i \neq k)
$$

（ $\bar{x}$ 表示四元数 $x$ 的共轭）。把第六章 § 3 的习题 7、8 与 9 推广到这些空间 $\mathbf{W}_{n,p}$ 。

## 解答

同时处理 $K=\mathbf C,\mathbf H$，记 $d=\dim_{\mathbf R}K$。四元数情形印本的异行正交式误用了同一个行指标，正确条件是 $\sum_j x_{ij}\overline{x_{kj}}=0$（$i\ne k$）；若照写成 $x_{ij}\overline{x_{ij}}$，当 $p\ge2$ 就与行范数为一矛盾。以下以正确的左 Hermite 正交条件定义 $W_{n,p}$。

对满秩左行矩阵作 Gram–Schmidt。内积取 $\langle x,y\rangle=\sum_j x_j\overline{y_j}$，减去向量 $y$ 的分量用 $\langle x,y\rangle y$，系数置于左侧。各步的余向量以正实范数归一，给出连续且唯一的分解 $X=UY$，其中 $Y\in W_{n,p}$，$U$ 是下三角矩阵且对角为正实数，逆由矩阵乘法给出。用对数处理对角与实坐标处理严格下三角项，该因子同胚于 $\mathbf R^{p+d p(p-1)/2}$。所以第 VI 章 §3 第 7(a) 题的乘积同胚成立。

在指定可逆列子块的图中，以 $B_\sigma$ 表示该子块为 $I_p$ 的归一矩阵，正交化映射 $f$ 限制到 $B_\sigma$ 后仍同胚到像，逆是 $Y\mapsto Y_\sigma^{-1}Y$。两同一行空间的正交单位标架相差唯一的 $Q\in W_{p,p}$，给出 $X=QY$ 及连续公式 $Q=XY^*$。故 $D_\sigma\simeq W_{p,p}\times K^{p(n-p)}$，推广第 7(b) 题。

截取前 $q$ 行是满秩矩阵空间间的开映射，因为它是开子集上的坐标投影，且 Gram–Schmidt 前 $q$ 行只取决于这 $q$ 行。设满秩框上的正交化为 $f_p$，则 $g f_p=f_qg$，而 $f_q$ 由乘积同胚为开。因此对 $W_{n,p}$ 中开集 $O$，有 $g(O)=f_q(g(f_p^{-1}(O)))$ 开。截取显然连续，正交标架可扩充又给满射，推广第 8 题。

最后 $W_{n,1}$ 是实球面 $\mathbf S_{dn-1}$。取前 $p-1$ 行的开连续满射的纤维，是正交补中的一个实球面 $\mathbf S_{d(n-p+1)-1}$。这些球面在 $1\le p\le n$、$d=2,4$ 时皆连通。递归使用连通底、连通纤维及开映射，知整个 $W_{n,p}$ 连通。这样第 9 题甚至包括 $p=n$。

---
