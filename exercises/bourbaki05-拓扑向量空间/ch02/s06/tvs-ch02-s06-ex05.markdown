## 题面

设 E 是 $R^{n}$ 上二次型所成的向量空间，它等同于 R 上 n 阶方阵所成空间 $\mathbf{M}_{n}(\mathbf{R})$ 中由对称方阵组成的向量子空间。我们给 $\mathbf{M}_{n}(\mathbf{R})$ 装备内积 $\operatorname{Tr}(^{t}\mathbf{X},\mathbf{Y})$ ，借此可把它与其对偶等同起来；对 E 亦同样处理。

**a)** 设 $\mathbf{P} \subset \mathbf{E}$ 是其矩阵的元素全 $\geqslant 0$ 的二次型所成之集，$\mathbf{S} \subset \mathbf{E}$ 是 $\mathbf{R}^n$ 中正二次型所成之集。证明：$\mathbf{P} = \mathbf{P}^\circ$ ，且 $\mathbf{S} = \mathbf{S}^\circ$ 。

**b)** 设 B 是 $\mathbf{R}^n$ 上形如 $\sum_{j=1}^{m} x_j'^2$ （对某个 $m$ ）的二次型所成之集，其中 $x_{j}^{\prime}$ 是取值 $\geqslant 0$ 的线性型——对一切向量 $x = (x_{i})_{1\leqslant i\leqslant n}$ （其坐标 $x_{i}$ 全 $\geqslant 0$ ）而言；设 $C$ 是对所有向量取值 $\geqslant 0$ 的二次型所成之集，这里向量 $x = (x_{i})$ 的坐标 $x_{i}$ 全 $\geqslant 0$ 。证明：$B = C^{\circ}$ 且 $C = B^{\circ}$ （证明 $B$ 是闭的：证明 $B$ 的每个元素都可写成形式 $\sum_{j=1}^{m} x_{j}^{\prime 2}$ ，其中 $x_{j}^{\prime}$ 对一切 $x$ （坐标 $\geqslant 0$ ）为正，且 $m \leqslant 2^{n}$ ）。

## 解答

对锥，本节极集是配对在锥上非负的对偶锥。把矩阵配对写成 $\langle X,Y\rangle=\operatorname{Tr}(X^{\mathsf t}Y)$。

**a)** 对称矩阵中逐元素非负的锥，分别测试对角矩阵单位及对称的非对角矩阵单位，就得其极锥也要求对应元素非负；反向由逐元素乘积求和。正二次型在此指半正定。若 $X,Y$ 半正定，由谱分解把 $X$ 写成若干 $vv^{\mathsf t}$ 的非负线性组合，得 $\operatorname{Tr}(XY)\ge0$。若 $Y$ 在所有半正定 $X$ 上配对非负，取 $X=vv^{\mathsf t}$ 便有 $v^{\mathsf t}Yv\ge0$，故 $Y$ 半正定。这证明两锥均自极。

**b)** 线性型在所有坐标非负向量上非负，恰等于其系数 $v$ 逐坐标非负，所以 $B$ 由诸 $vv^{\mathsf t}$（$v\ge0$）生成。$\langle Y,vv^{\mathsf t}\rangle=v^{\mathsf t}Yv$ 立即给出 $C=B^\circ$。令 $K=\{vv^{\mathsf t}:v\ge0,\|v\|_2=1\}$，则 $K$ 紧，凸包紧，每点迹等于 $1$。$B=\{tX:t\ge0,X\in\operatorname{conv}K\}$，若 $t_iX_i$ 收敛，迹给出 $t_i$ 收敛，取 $X_i$ 的紧子网便知极限仍在 $B$。所以 $B$ 闭，由双极定理 $B=C^\circ$。

此外，若非负线性组合的项数超过 $\dim E=n(n+1)/2$，沿生成矩阵的一条线性关系调整系数使一项归零，保持其他非负。于是最多需要 $n(n+1)/2\le2^n$ 个项，各系数可吸收到平方根，从而得到要求的平方表示。

---
