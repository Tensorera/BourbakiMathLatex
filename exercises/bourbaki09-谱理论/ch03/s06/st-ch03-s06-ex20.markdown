## 题面

设 A 是 (I, I) 型的正但未必不可约的实方阵；$\varrho$ 是 A 的谱半径。我们保留前面诸习题的记号 $B(\mathrm{X})$ 与 $C(\mathrm{X})$ 。

**a)** 实数 $\varrho$ 是 $A$ 的特征值，且存在至少一个特征向量 $\succcurlyeq 0$ 相伴于 $\varrho$ 。

**b)** 对每个实数 $\lambda \geqslant r$ ，矩阵 $B(\lambda)$ 与 $B'(\lambda)$ 都是正的。（对第二个矩阵，可对 I 的基数用归纳法。）

**c)** 矩阵 $C(\lambda)$ 对所有 $\lambda \geqslant r$ 都是正的。

**d)** 若 A 是不可约的，则对每个实数 $\lambda > r$ ，矩阵 $B(\lambda)$ 、$C(\lambda)$ 与 $(\lambda1_{\mathrm{I}} - A)^{-1}$ 都是严格正的。

**e)** 设 J 是 I 的异于 I 的子集。设 $\varrho_{\mathrm{J}}$ 是子矩阵 $(a_{i,j})_{i,j\in \mathrm{J}}$ 的谱半径。我们有 $\varrho_{\mathrm{J}}\leqslant \varrho$ ，且当 $A$ 不可约时该不等式是严格的。反之，若 $A$ 是可约的，则存在异于 I 的子集 $\mathrm{J}\subset \mathrm{I}$ 使得 $\varrho_{\mathrm{J}} = \varrho$ 。

**f)** 设 J 是 I 的异于 I 的子集，且子矩阵 $(a_{i,j})_{i,j\in\mathrm{J}}$ 的谱半径等于 $\varrho$ 。对每个满足 $J\subset K\subset I$ 的子集 K，矩阵 $(a_{i,j})_{i,j\in\mathrm{K}}$ 的谱半径等于 $\varrho$ 。由此推出 $A\succ0$ 当且仅当 $B(r)$ 的所有对角系数都严格为正。

$g)$ 对每个实数 $\lambda >\varrho$ 以及 I 的每个满足 $\mathrm{J}\neq \mathrm{I}$ 的子集 J，矩阵 $(\lambda \delta_{i,j} - a_{i,j})_{i,j\in \mathrm{J}}$ 的行列式严格为正。

**h)** 设 $\lambda$ 是实数；假设 $(\lambda \delta_{i,j} - a_{i,j})_{i,j \in \mathbf{J}}$ 的行列式对每个子集 $\mathbf{J} \subset \mathbf{I}$ （异于 $\mathbf{I}$ ）都严格为正。则有 $\lambda > \varrho$ 。

在下面的问题中，我们假设 $\mathrm{I}$ 是区间 $[1,n]$ （在 $\mathbf{N}$ 中）。i) 设 $(g_{i,j})_{1\leqslant i,j\leqslant n}$ 是一个实矩阵，使得 $g_{i,j}\leqslant0$ 对所有 $i\neq j$ 成立，且矩阵 $(g_{i,j})_{1\leqslant i,j\leqslant m}$ 的行列式对每个整数 $m$ （满足 $1\leqslant m\leqslant n$ ）都严格为正。则对 I 的每个子集 J 有 $\det(g_{i,j})_{i,j\in\mathrm{J}}>0$ 。

**j)** 设 $\lambda$ 是实数；假设对每个整数 $m$ （满足 $1 \leqslant m \leqslant n$ ），行列式 $\det(\lambda \delta_{i,j} - a_{i,j})_{1 \leqslant i,j \leqslant m}$ 严格为正。则 $\lambda > \varrho$ 。

**k)** 设 $C = (c_{i,j})_{1 \leqslant i,j \leqslant n}$ 是一个实矩阵，使得 $c_{i,j} \geqslant 0$ 对所有 $i \neq j$ 成立。若 $(-1)^{k} \det(c_{i,j})_{1 \leqslant i,j \leqslant m}$ 对每个满足 $1 \leqslant m \leqslant n$ 的整数 m 都严格为正，则 C（视为复矩阵）的特征值的实部都是负的。

## 解答

a) 对严格正矩阵 $A+\epsilon J$（$J$ 全 1）取归一的正 Perron 向量，令 $\epsilon\downarrow0$，由谱半径对有限矩阵连续及单位单纯形紧，得到所求实特征值与非负特征向量。

b) 对 $\lambda>r=\rho(A)$，$\Delta(\lambda)>0$，而 $(\lambda1-A)^{-1}=\sum_{m\ge0}\lambda^{-m-1}A^m$ 非负，所以 $B(\lambda)$ 非负，连续延到端点。把 $B_{ij}$ 记为行列式对第 $(j,i)$ 项的偏导。再对 $\lambda$ 微分即对各对角项求和。对 $k=i$ 或 $j$ 的项导数为零，其余恰是删掉 $k$ 的主子矩阵对应的伴随系数（先对第 $(k,k)$ 项求导）。各主子矩阵的谱半径不超过 $r$，见 e)，故各项非负，$B'$ 也非负。

c) 公因子首一、整除 $\Delta$，故对 $\lambda>r$ 严格正；于是 $C(\lambda)$ 非负，由多项式连续性延到 $r$。d) 不可约时，每对坐标由某个非负次幂连通，Neumann 级数给逆每项位置严格正。再乘或除严格正的标量得另两断言。

e) 把主子矩阵补零嵌入成同阶矩阵，记作 $A_J^0$。$0\le A_J^0\le A$，逐次幂相同比较，取单调矩阵范数及谱半径公式，得 $\rho_J\le r$。若 $A$ 不可约且 $J$ 真而非空，等号会给补零后的 Perron 向量 $z$ 满足 $Az\ge rz$；习题 19 迫使 $z>0$，矛盾。可约时按稳定坐标子空间把矩阵写为分块三角；其中至少一对角块达谱半径，给出真子集。空矩阵采用谱半径零约定，一阶零矩阵对「真子集严格」须排除空集或把空谱的约定另行说明。

f) 包含关系由 e) 的弱比较即得。又 $B_{ii}(r)=\det(r1-A_{I\setminus\{i\}})$，恰当相应谱半径小于 $r$ 时为正（空行列式为 1）。若 $A$ 可约，必有真子集达到 $r$，扩大至缺一个指标即出现某零对角项。若不可约，各对角严格正。故原句的 $A\succ0$ 若意指每个元素严格正，则条件应改成「$A$ 不可约」；二维坐标互换矩阵即反例。

g) $\lambda>r$ 也超过所有主子矩阵的谱半径；实因子均正，复因子对乘积正，故行列式严格正。

h) 只查真子集不足。例如二维坐标互换矩阵和 $\lambda=1/2$ 的两个一阶主子式均正而 $r=1$。补上全行列式的正性后，由 i)、j) 的证明即可。

i) 对 $G$ 作不换行的消元。正的顺序主子式使每个主元（相邻顺序主子式之比）为正。取 Schur 补时，新的非对角项为原非正项减去两非正数乘积除以正主元，仍非正。因此三角分解 $G=LDU$ 中 $D$ 对角严格正，$L,U$ 分别为单位下、上三角且非对角非正。两者逆由严格三角非负矩阵的有限 Neumann 和给出，故 $G^{-1}\ge0$ 且对角正。令 $z=G^{-1}\mathbf1>0$。对任意主子集 $J$，$G_Jz_J\ge\mathbf1_J$，因为删去的非对角项非正。用 $z_J$ 对角相似缩放后，矩阵各行和严格正、非对角非正，Gershgorin 盘给全部特征值实部正，故行列式正。

j) 对 $G=\lambda1-A$ 用 i) 的消元，得 $Az<\lambda z$ 对某 $z>0$。加权最大范数给 $\rho(A)\le\max_i (Az)_i/z_i<\lambda$。

k) 符号应为 $(-1)^m$。以 $G=-C$ 应用 i) 的证明，得到对角缩放后 Gershgorin 盘位于右半平面，故 $C$ 的特征值实部负。

---
