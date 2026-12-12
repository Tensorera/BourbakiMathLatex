## 题面

设 E 是维数 $\geqslant 3$ 的实赋范空间，使得对 E 中每个齐次平面 P，都存在一个从 E 到 P 上的范数为 1 的连续投影算子。证明 E 上的范数是准希尔伯特的。借助 V, p. 60 的习题 2，化归为 E 是 3 维的情形，并依次建立下列命题。

**a)** 对 E 中每个齐次平面 P，存在唯一的从 E 到 P 上的范数为 1 的连续投影算子，且此投影的核是一条齐次直线 D(P)，使得 P ↦ D(P) 是从 E 的齐次平面空间到齐次直线空间上的连续双射（GT, VI, § 3, No. 5）。

**b)** 球面 $\mathrm{D}:\| x\| = 1$（在 $\mathrm{E}$ 中）的每个点都是球 $\mathbf{B}$（$\mathrm{E}$ 的，由 $\| x\| \leqslant 1$ 定义）中的极点。（首先证明：若 $x\in S$ 不是极点，则其截口 $F_{x}$（在 $\mathbf{B}$ 中，II, p. 87, 习题 3）将是 2 维的，方法是考虑所有的齐次平面 $\mathbf{P}$（过 $x$）；其次，在 $F_{x}$ 中的一点处（该点处 $F_{x}$ 在由 $F_{x}$ 生成的平面中只有一条支撑直线）类似地进行，以证明这一假设是矛盾的；这样的点的存在性可利用 II, p. 88, 习题 7 与 p. 88, 习题 8 建立。）

**c)** 球面 $\mathbf{S}'$（方程为 $\| x'\| = 1$，在对偶 $\mathrm{E}'$（$\mathrm{E}$ 的）中）的每个点都是球 $\mathbf{B}'$（$\mathrm{E}'$ 的，由 $\| x'\| \leqslant 1$ 定义）中的极点。（首先注意，对每条齐次直线 $\mathbf{D}'$（属于 $\mathrm{E}'$），存在唯一的齐次平面 $\mathrm{P}'(\mathbf{D}')$（在 $\mathrm{E}'$ 中），使得对 $\mathbf{S}' \cap \mathrm{P}'(\mathbf{D}')$ 中的每个点，$\mathbf{B}'$ 在该点处的支撑平面（由 $a$ 知其唯一）平行于 $\mathbf{D}'$；而且，映射 $\mathbf{D}' \mapsto \mathbf{P}'(\mathbf{D}')$ 是连续的。由此推出：若 $x' \in \mathbf{S}'$ 不是 $\mathbf{B}'$ 中的一个极点，则其截口 $\mathbf{F}_{x'}$（在 $\mathbf{B}'$ 中）的维数至少是 2；为此考虑所有的齐次直线 $\mathbf{D}'$（平行于 $\mathbf{B}'$ 在点 $x'$ 处的支撑平面）。其次，考虑一个严格凸点 $y'$（属于 $\mathbf{F}_{x'}$，II, p. 88, 习题 8），以及唯一的齐次直线 $\mathbf{D}_0'$（平行于 $\mathbf{F}_{x'}$ 在点 $y'$ 处（在由 $\mathbf{F}_{x'}$ 生成的平面中）的支撑直线），并证明函数 $\mathbf{D}' \mapsto \mathbf{P}'(\mathbf{D}')$ 关于 $\mathbf{D}' = \mathbf{D}_0'$ 将不连续。）$d)$ 证明：若 E 中三个齐次平面 $\mathbf{P}_1, \mathbf{P}_2, \mathbf{P}_3$ 含有同一条直线 $\Delta$，则三条直线 $\mathbf{D}(\mathbf{P}_1), \mathbf{D}(\mathbf{P}_2), \mathbf{D}(\mathbf{P}_3)$ 在同一齐次平面 $\pi(\Delta)$ 中（考虑 B 在 $\Delta$ 与 S 的一个交点处的唯一支撑平面）。应用射影几何的基本定理（A, II, § 9, 习题 16），推出存在一个双射线性映射 $\phi$（从 $\mathbf{E}'$ 到 E 上），使得对所有 $x' \in \mathbf{E}'$，点 $\phi(x')$ 属于直线 $\mathbf{D}(\mathbf{P})$，其中 $\mathbf{P}$ 是方程为 $\langle y, x' \rangle = 0$ 的平面。证明对每个点 $x' \in \mathbf{S}'$，方程为 $\langle \phi(x'), y' - x' \rangle = 0$ 的平面是 $\mathbf{B}'$ 在该点处的支撑平面，最后应用 V, p. 65, 习题 20 得出结论。

## 解答

这里采用 Kakutani 的三维投影刻画来完成范数的识别，再验证题列的几何命题。具体地，任取一个三维子空间 $F$；到其任意二维子空间 $P$ 的题给投影限制在 $F$，仍为范数 $1$ 的投影。Kakutani 的实三维定理断言，具有此性质的实三维赋范空间为 Euclid 空间。故所有实二维子空间均满足平行四边形律，习题 2 给全空间内积。[Kakutani 原论文](https://doi.org/10.4099/jjm1924.16.0_93)

**a)** 于三维用上面的内积。习题 16 已证，范数 $\le1$ 的投影必为正交投影。因此唯一，且 $D(P)=P^\perp$。正交补运算为 Grassmann 空间间的同胚，可由单位法向量模正负号的参数化直接看出。

**b)、c)** 由严格的 Euclid 三角等号描述，若两个不同的球内点的严格凸组合仍在球面，会违反等号方向条件，故每个球面点是极点。对偶经 Riesz 同构亦为欧氏空间，所得结论一样。对应于题中辅助映射，每条 $D'$ 给出 $P'(D')=(D')^\perp$；单位球面在 $x'$ 处的切面法向为 $x'$，所以条件正是 $x'\perp D'$。该映射的唯一性与连续性同 a)。

**d)** 若 $P_i\supset\Delta$，就有 $P_i^\perp\subset\Delta^\perp$，可取 $\pi(\Delta)=\Delta^\perp$。令 $\phi:E'\to E$ 为 Riesz 同构，则 $\mathbf R\phi(x')$ 恰为 $\ker(x')^\perp$。当 $\|x'\|=1$，对任意 $\|y'\|\le1$ 有 $\langle\phi(x'),y'\rangle\le1=\langle\phi(x'),x'\rangle$，故所列为支撑平面。这样也验证题中射影识别和习题 20 的支撑条件。

---
