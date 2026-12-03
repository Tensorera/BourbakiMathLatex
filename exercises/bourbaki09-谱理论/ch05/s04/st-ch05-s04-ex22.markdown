## 题面

设 $r \geqslant 1$ 为整数，$\mathrm{H} \subset \mathbf{GL}(r, \mathbf{C})$ 为闭子群。

**a)** H 上形如 $g \mapsto \langle \varrho(g)x, \lambda \rangle$ 的函数所成的集合（其中 $\varrho$ 是 H 在有限维复向量空间 E 中的连续线性表示，$x \in E$ ，$\lambda \in E'$ ）是 $\mathcal{C}(\mathrm{H})$ 的稠密对合子代数。

**b)** 对任意非零的函数 $f \in \mathcal{K}(\mathrm{H})$ ，存在 H 在有限维复向量空间中的一个连续线性表示 $\varrho$ ，使得 $\varrho(f)$ 非零。

**c)** 假设 H 是连通半单实李群。对每个非零的 $f \in \mathcal{K}(H)$ ，存在 H 在有限维复向量空间中的不可约连续线性表示 $\varrho$ ，使得 $\varrho(f)$ 非零。

## 解答

**(a)** 两个矩阵系数相加可通过表示直和实现，相乘可通过张量积实现，取共轭可通过共轭表示实现。平凡表示给出常数。标准表示的坐标函数分离 $H\subset\mathrm{GL}_r(\mathbb C)$ 的点，故由 Stone–Weierstrass 定理，限制到任一紧集的系数代数一致稠密。这正给出在紧收敛拓扑下的稠密性。

**(b)** 设 $f\ne0$，在其紧支撑上用上述系数一致逼近 $\bar f$。由于 $\int |f|^2>0$，逼近足够精确时，某个矩阵系数 $u(g)=\langle\rho(g)x,\lambda\rangle$ 满足 $\int f(g)u(g)\,dg\ne0$。但这正是 $\rho(f)$ 的一个矩阵元，故 $\rho(f)\ne0$。

**(c)** 连通半单实李群的有限维复表示完全可约：微分并复化后由半单李代数的 Weyl 完全可约性，再由连通性将不变分解提升到群。将 (b) 的 $\rho$ 作此分解，$\rho(f)$ 的某个不可约块非零，即为所求。

---
