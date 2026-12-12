## 题面

设 $\mathbf{m}$ 是 $\mathbf{T}$ 上的向量测度，取值于一个 Hausdorff 局部凸空间 $\mathbf{F}$ 。

**a)** 证明：若 $\mathbf{m}$ 的支集有限，则 $\mathbf{m} = \sum_{i=1}^{n} \mathbf{c}_i \varepsilon_{a_i}$ ，其中 $\mathbf{c}_i \in \mathbf{F}$ 。

**b)** 若 $\mathbf{F}$ 是 Banach 空间，且 $\mathbf{m}$ 对紧收敛拓扑连续，证明 $\mathbf{m}$ 具有紧支集。

**c)** 给出一个测度的例子：取值于 $\mathbf{R}^{\mathbf{N}}$ ，支集非紧，且对紧收敛拓扑连续。

## 解答

**a)** 若支集为 $\{a_1,\ldots,a_n\}$，取紧支集连续函数 $\chi_i$ 使 $\chi_i(a_j)=\delta_{ij}$，令 $c_i=m(\chi_i)$。标量测度 $z'\circ m$ 同样由这些点承载，在 $a_i$ 的质量为 $\langle z',c_i\rangle$。对每个测试函数积分，再用对偶分离即得 $m=\sum_i c_i\varepsilon_{a_i}$。

**b)** 紧收敛拓扑下的连续性给 $\|m(\varphi)\|\le C\sup_K|\varphi|$，其中紧 $K$ 为定义某控制零邻域所用的有限个紧集之并。支集与 $K$ 不交的测试函数积分为零，故测度的支集包含于 $K$。

**c)** 取离散 $T=\mathbf N$，令 $m(\varphi)=(\varphi(n))_n\in\mathbf R^{\mathbf N}$。每个坐标由单点紧集控制，故到积空间的映射对紧收敛拓扑连续。各点单位示性函数均有非零像，故支集为整个非紧 $\mathbf N$。

---
