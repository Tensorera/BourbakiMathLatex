## 题面

**第 2 题**

用 K 表示域 R、C 或 H 之一，用 n 表示一个整数 $\geq 1$。给空间 $K_{s}^{n}$ 赋以通常的埃尔米特型。

**a)** 证明 $\mathbf{U}(n,\mathrm{K})$ 是紧实李群。

**b)** 证明 $\mathrm{K}_s^n$ 中半径为 1 的球面是 $\mathbf{U}(n,\mathbf{K})$ 的（实）李齐性空间；一点的稳定子群同构于 $\mathbf{U}(n - 1,\mathbf{K})$。

**c)** 推出群 $\mathbf{U}(n,\mathbf{C})$ 与 $\mathbf{U}(n,\mathbf{H})$ 都连通，而 $\mathbf{O}(n,\mathbf{R})$ 有两个连通分支。

**d)** 证明群 $\mathbf{SO}(n,\mathbf{R})$ 与 $\mathbf{SU}(n,\mathbf{C})$ 都连通。

**e)** 证明群 $\mathbf{O}(n,\mathbf{R})$（相应地 $\mathbf{U}(n,\mathbf{C})$）是 Z/2Z（相应地 T）借助于 $\mathbf{SO}(n,\mathbf{R})$（相应地 $\mathbf{SU}(n,\mathbf{C})$）的半直积。

## 解答

a) 写 \(U(n,K)=\{A:A^\dagger A=I\}\)。它在实矩阵空间中闭且有界（列向量全为单位向量），故紧，并作为一般线性实李群的闭子群而为实李群。

b) 每个单位向量都可以用 \(K\) 上的正交规范化补成标准正交基，故群在实单位球上传递。固定首基向量者恰为右下块 \(U(n-1,K)\)（第一正交补稳定）。所以球面与相应商解析同构。

c) 对 \(K=\mathbb C,\mathbb H\)，按 b) 由球面和纤维递推连通性，秩一分别为圆与三维球。实情形可用 \(\mathrm{SO}(n)\) 的对应纤维：当 \(n\ge2\)，在补出的正交基中若定向为负，翻转其中最后一个补向量，所以 \(\mathrm{SO}(n)\) 亦传递于 \(S^{n-1}\)，稳定子为 \(\mathrm{SO}(n-1)\)。归纳知它连通，因此 \(O(n)\) 按行列式恰有两个分支，\(n=1\) 亦然。

d) \(\mathrm{SO}(n)\) 已由上段证明。复情形同理：\(n\ge2\) 时在一个补向量上乘合适单位复数可将行列式改成 \(1\)，故 \(\mathrm{SU}(n)\) 传递于 \(S^{2n-1}\)，其稳定子为 \(\mathrm{SU}(n-1)\)。起于平凡 \(\mathrm{SU}(1)\) 归纳得连通。

e) 两种情况下行列式的核分别是上述特殊群，且到 \(\{\pm1\}\) 或 \(U\) 的映射由单对角块 \(z\mapsto\operatorname{diag}(z,1,\ldots,1)\) 分裂，故得到所述半直积。

---
