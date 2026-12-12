## 题面

**a)** 证明，对于每个整数 $n \geqslant 2$，群 $\mathrm{SU}(n, \mathbf{C})$ 都是单连通的。（空间 $\mathrm{SU}(2, \mathbf{C})$ 同胚于 $S_{3}$。令 $\mathrm{SU}(n, \mathbf{C})$ 作用于 $C^{n}$ 的单位球面，把点 $(0, \ldots, 0, 1)$ 的稳定子识别为群 $\mathrm{SU}(n - 1, \mathbf{C})$，并使用练习 9。）

**b)** 证明，对于每个整数 $n \geqslant 2$，群 $\mathbf{SL}(n, \mathbf{C})$ 都是单连通的。（令 $B_{+}$ 为 $\mathbf{SL}(n, \mathbf{C})$ 中由对角系数为实数 > 0 的上三角矩阵组成的子群。证明从 $\mathrm{SU}(n, \mathbf{C}) \times \mathrm{B}_{+}$ 到 $\mathbf{SL}(n, \mathbf{C})$ 的映射 $(g, u) \mapsto g \cdot u$ 是同胚。）

## 解答

**a)** 元素
$$
\begin{pmatrix}a&-\overline b\\ b&\overline a\end{pmatrix},
\qquad |a|^2+|b|^2=1
$$
恰组成 $SU(2)$，故 $SU(2)\cong S^3$，道路单连通。$SU(n)$ 作用于 $\mathbb C^n$ 的单位球，传递：将单位向量补成酉基，再用其中另一列的相位使行列式为一。稳定子即 $SU(n-1)$。同样可局部用 Gram–Schmidt 正交化并连续校正相位，得到局部截面，所以有主丛 $SU(n-1)\to SU(n)\to S^{2n-1}$。归纳中纤维和底都道路连通，故总空间道路连通。由同伦正合列及 $\pi_1(S^{2n-1})=0$，$\pi_1(SU(n-1))$ 满射到 $\pi_1(SU(n))$，所以后者为零。李群上道路单连通即本书的单连通。

**b)** 用复 Hermite 内积作 Gram–Schmidt，得唯一分解 $A=QR$，其中 $Q$ 酉，$R$ 上三角且对角严格正实。$1=\det Q\det R$、$|\det Q|=1$、$\det R>0$ 给二者行列式都是一。构造连续，所以乘法给 $SU(n)\times B_+\cong SL(n,\mathbb C)$。$B_+$ 的严格上三角系数是自由复坐标，正实对角系数的对数只有和为零的约束，故它是可缩欧氏空间。因而 $SL(n,\mathbb C)$ 与 $SU(n)$ 具有同样的道路连通性和基本群，从 **a)** 得单连通。

---
