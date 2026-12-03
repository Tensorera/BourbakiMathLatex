## 题面

设 A 是 (I, I) 型的不可约且正的实矩阵。对每个非零的 $x \in R^{I}$ ，我们置

$$
r_{x} = \inf_{\substack{i\in \mathrm{I}\\ x_{i}\neq 0}}\frac{(Ax)_{i}}{x_{i}},
$$

其中 $(Ax)_i = \sum_{k\in I}a_{ik}x_k$ 是 $Ax$ 的以 $i$ 为指标的坐标。

**a)** 若 $x \succcurlyeq 0$ 且 $x \neq 0$ ，则 $r_x$ 是最大的实数 $\varrho$ ，使得 $\varrho x \preccurlyeq Ax$ 。

**b)** 假设 $x \succcurlyeq 0$ ，并置 $y = (1_{\mathrm{I}} + A)x$ 。则有 $r_x \leqslant r_y$ 。

**c)** 限制在 $(\mathbf{R}_{+}^{*})^{\mathrm{I}}$ 上时，函数 $x \mapsto r_{x}$ 是连续的。

$d)$ 由此推出存在 $z \in \mathbf{R}^{\mathrm{I}}$ 满足 $z \succcurlyeq 0$ 且 $r_z = \sup_{x \succcurlyeq 0} r_x$ （利用紧集 $\mathrm{M} = \{x \in \mathbf{R}_{+}^{\mathrm{I}} \mid \sum_{i \in \mathrm{I}} x_i = 1\}$ 以及 $(1_{\mathrm{I}} + A)^{n-1}(\mathrm{M})$ ，再用习题 10。）

我们置 $r = r_{z}$ 。$R^{I}$ 中满足 $z \succcurlyeq 0$ 且 $r_{z} = r$ 的元素 z 称为极端元素。

**e)** 我们有 r > 0 。

**f)** 若 z 是极端向量，则 Az = rz。（若 $u = Az - rz \succcurlyeq 0$ 非零，则由习题 10，$(1_{\mathrm{I}} + A)^{n-1}u$ 将为 $\succ 0$ ，且对 $x = (1_{\mathrm{I}} + A)^{n-1}z$ 将有 $Ax \succ rx$ 。）

**g)** 每个极端元素都 $\succ 0$ 。

对每个向量 $y$ （在 $\mathbf{C}^{\mathrm{I}}$ 中），用 $y^{+}$ 表示向量 $(|y_{i}|)_{i\in \mathrm{I}}$ ；于是有 $y^{+}\in \mathbf{R}^{\mathrm{I}}$ 且 $y^{+}\succcurlyeq 0$ 。

**h)** 设 $\alpha \in \mathbf{C}$ 是把 $A$ 视为复矩阵时的一个特征值，$y$ 是 $\mathbf{C}^{\mathrm{I}}$ 中相应的一个特征向量。我们有 $|\alpha|y^{+} \preccurlyeq Ay^{+}$ 且 $|\alpha| \leqslant r$ 。

**i)** 推出：若 $\alpha = r$ ，则 y 的所有坐标都非零，进而 A 的属于特征值 r 的特征空间（在 $C^{I}$ 中）的维数为 1。

用 $\Delta(\mathrm{X})$ 表示 $\mathrm{X} \cdot 1_{\mathrm{I}} - A$ 的行列式，用 $B(\mathrm{X})$ 表示 $\mathrm{X} \cdot 1_{\mathrm{I}} - A$ 的余子式矩阵的转置。我们记 $B(\mathrm{X}) = (B_{ij}(\mathrm{X}))_{i,j \in \mathrm{I}}$ 。于是有 $B(\mathrm{X})(\mathrm{X} \cdot 1_{\mathrm{I}} - A) = (\mathrm{X} \cdot 1_{\mathrm{I}} - A)B(\mathrm{X}) = \Delta(\mathrm{X}) \cdot 1_{\mathrm{E}}$ （A, III, p. 99, 命题 12）。

**j)** 对每个 $i \in I$ ，$B(r)$ 的以 i 为指标的列非零。（若不然，构造 A 的属于特征值 r 的一个特征向量，其第 i 个系数为零，这与 f) 矛盾。）

$k$ ) $B(r)$ 的所有系数都有相同的符号。（首先利用关系式 $(r1_{\mathrm{I}} - A)B(r) = 0$ 证明：对所有 $i\in \mathrm{I}$ ，以 $i$ 为指标的 $B(r)$ 的列的所有系数非零且同号，然后再对转置进行论证。）

$l)$ $\Delta'(r) > 0$ 且 $B_{ij}(r) > 0$ 对所有 $(i,j) \in \mathrm{I}^2$ 成立（利用公式 $\Delta'(X) = \sum_i B_{ii}(X)$ ，并注意 $\Delta'$ 在区间 $[r, +\infty]$ 上不变号。）

**m)** 由此得出 r 是 A 的特征多项式的单根。

## 解答

a) 对 $x_i>0$ 逐坐标除以 $x_i$；零坐标给自动满足的不等式。b) 若 $Ax\ge r_xx$，用非负、不改变交换次序的 $1+A$ 施于两侧得到 $Ay\ge r_xy$，故 $r_y\ge r_x$。c) 在严格正区域，各坐标比值连续，有限个取最小仍连续。

d) $r_x$ 在正伸缩下不变，故可先把 $x$ 归一到题给单纯形。将它们全施 $(1+A)^{n-1}$ 后所得紧集位于严格正区域，且各 $r_x$ 只会增大，故在该紧集取得整个上确界。e) 若 $n>1$，各行和正，取 $x=\mathbf1$ 得 $r>0$。一阶零矩阵是原文严格正的例外，以下的谱简单性在这一例仍直接成立。

f) 若 $Az-rz\ge0$ 非零，对它施 $(1+A)^{n-1}$ 得严格正，以同一幂作用于 $z$，就使所得新向量的比值严格大于 $r$，矛盾。g) 由 f)，$(1+A)^{n-1}z=(1+r)^{n-1}z$，再用前题。

h) 对复特征向量逐坐标应用三角不等式，得 $|\alpha|y^+\le Ay^+$，从而 $|\alpha|\le r$。i) 当 $\alpha=r$，$y^+$ 达上确界，故严格正。若特征空间至少二维，可线性组合出一个非零向量而某指定坐标为零，矛盾。

j)、k) 由 i)，$r1-A$ 秩为 $n-1$，故其伴随矩阵非零。对 $A^{\mathsf T}$ 使用完全相同的论证，有严格正的左特征向量 $w$（谱半径也为 $r$）。伴随矩阵 $B(r)$ 的列和行分别落在左右特征空间，故 $B(r)=c zw^{\mathsf T}$ 且 $c\ne0$。特别每列非零，所有系数同号。

l)、m) $\Delta'(r)=\operatorname{tr}B(r)=c w^{\mathsf T}z\ne0$，所以 $r$ 代数单重。又 $\Delta(\lambda)>0$ 对实数 $\lambda>r$ 成立（实根都 $\le r$，复根成对给正因子，首一），从右逼近 $r$ 可知 $\Delta'(r)>0$。故 $c>0$ 且所有 $B_{ij}(r)>0$。

---
