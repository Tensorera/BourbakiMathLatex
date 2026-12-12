## 题面

设 $\mathbf{H}$ 是 Hausdorff 局部凸空间 $\mathbf{E}$ 中一个不包含 0 的闭超平面，$S$ 是含于 $\mathbf{H}$ 中的一个紧单纯形（II, 第 71 页, 习题 41）。

**a)** 设 C 是由 S 生成的以 0 为顶点的锥。证明：如果 $(x_{i})_{i\in \mathbf{I}}$ 与 $(y_{j})_{j\in \mathbf{J}}$ 是 C 的点的两个有限族，满足 $\sum_{i\in \mathbf{I}}x_i = \sum_{j\in \mathbf{J}}y_j$ ，那么存在 C 的点的一个有限族 $(z_{ij})_{(i,j)\in \mathbf{I}\times \mathbf{J}}$ ，使得 $x_{i} = \sum_{j\in \mathbf{J}}z_{ij}$ 对所有 $i\in \mathbf{I}$ 成立，且 $y_{j} = \sum_{i\in \mathbf{I}}z_{ij}$ 对所有 $j\in \mathbf{J}$ 成立（用归纳法论证，化归到 $\mathrm{I} = \mathrm{J} = \{1,2\}$ 的情形）。

**b)** 设 $f$ 是 S 上一个上半连续的凸函数。证明：函数 $\tilde{f}$ （在习题 38 中定义）是一个仿射函数。（首先利用习题 38, b) 与 II, 第 81 页, 习题 28 化归到 $f$ 连续的情形。然后利用这样的事实：如果 $f$ 连续，那么 $\tilde{f} = f'$ （习题 38, e)），并证明 $f'$ 是凸的，办法是利用 a) 对 $f'(\alpha_1 x_1 + \alpha_2 x_2)$ 加以上界估计，其中 $\alpha_1 \geqslant 0$ ，$\alpha_2 \geqslant 0$ ，$\alpha_1 + \alpha_2 = 1$ 。）

## 解答

**a)** 按单纯形的定义，$C$ 的张成空间在 $C$ 所定义的序下为格。若 $0\le x\le u+v$，可分解为 $x_1=x\wedge u$、$x_2=x-x_1=(x-u)^+$，于是 $0\le x_1\le u$、$0\le x_2\le v$。反复应用得到 $x\le\sum_{j}y_j$ 时可把 $x$ 分解为各被 $y_j$ 控制的非负分量。先对 $x_1$ 与全部 $y_j$ 使用这种分割，取得第一行 $z_{1j}$，再将 $y_j$ 替换为 $y_j-z_{1j}$，并对余下各行重复。最后各行列和符合所求。

**b)** 先设 $f$ 连续。任取 $\alpha_1,\alpha_2\ge0$、$\alpha_1+\alpha_2=1$，以及 $\alpha_1x_1+\alpha_2x_2=\sum_j t_j y_j$ 的有限凸表示。由 a) 将列 $t_jy_j$ 细分为 $z_{1j}+z_{2j}$，行和分别为 $\alpha_i x_i$。取定义 $H$ 的线性型 $\ell$ 使 $\ell=1$ 在 $S$ 上。写 $z_{ij}=s_{ij}w_{ij}$，其中 $s_{ij}=\ell(z_{ij})\ge0$、$w_{ij}\in S$，零项任取 $w_{ij}$。于是 $\sum_i s_{ij}=t_j$、$\sum_j s_{ij}=\alpha_i$，且凸性给出
$$
\sum_j t_j f(y_j)\le\sum_{i,j}s_{ij}f(w_{ij})\le\sum_i\alpha_i f'(x_i).
$$
第二个不等式对每个 $\alpha_i>0$ 使用归一化的行重心表示，零行没有贡献。取上确界得 $f'$ 凸。由练习 38，$f'$ 已是凹函数且等于 $\tilde f$，故 $\tilde f$ 仿射。

若 $f$ 仅上半连续且凸，用 II.81 页习题 28，将 $f$ 写为一族连续凸上界的递减定向下包络。由练习 38 b)，$\tilde f$ 是这些仿射包络的递减定向下包络。对任何两点可用同一指标同时逼近两个下确界，故其逐点极限保持仿射等式。因此 $\tilde f$ 仿射。

---
