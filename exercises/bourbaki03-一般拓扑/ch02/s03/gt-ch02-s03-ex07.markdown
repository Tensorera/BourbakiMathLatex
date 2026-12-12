## 题面

¶ 设 $\mathbf{X}$ 是 Hausdorff 一致空间，$\mathcal{U}$ 是它的一致结构，$\mathcal{U}_0$ 是 $\mathfrak{F}(\mathbf{X})$ 上由一致结构 $\tilde{\mathcal{U}}$ 诱导的一致结构（ $\S$ 2 习题 6 b)），$\mathcal{U}_{00}$ 是 $\mathfrak{F}(\mathfrak{F}(\mathbf{X}))$ 上由一致结构 $\tilde{\mathcal{U}}_0$ 诱导的一致结构。证明典范映射 $x \to \{\{x\}\}$（从 $\mathbf{X}$ 到 $\mathfrak{F}(\mathfrak{F}(\mathbf{X}))$ 中的）可延拓为 $\hat{\mathbf{X}}$ 到 $\mathfrak{F}(\mathfrak{F}(\mathbf{X}))$ 的一个闭一致子空间（赋有一致结构 $\mathcal{U}_{00}$）上的同构（利用第 4 目命题 9）。

## 解答

照题给的双重超空间，断言有反例，事实上典范嵌入的像本来就是闭的。先证一般事实：在任一 Hausdorff 一致空间 $Z$ 的非空闭集超空间中，所有单点集构成闭子空间。若闭集 $M$ 含 $z_1\ne z_2$，选对称邻近集 $V$ 使 $(z_1,z_2)\notin V^2$。若单点集 $\{z\}$ 与 $M$ 成 $\widetilde V$-近，则 $z_1,z_2\in V(z)$，与选择矛盾。所以 $M$ 有邻域避开单点集，所述闭性成立。且单点嵌入是一致同构到其像（§2 习题 6(a)）。

将此事实先应用到 $X$，再应用到 Hausdorff 一致空间 $\mathfrak F(X)$。第二次得到超空间中所有 $\{M\}$ 的集合闭，而其中 $\{\{x\}\}$ 的子集对应第一次得到的闭子空间。因此题给典范像已闭，并与 $X$ 一致同构。若其延拓存在，因 $X$ 在 $\widehat X$ 中稠密且延拓连续，整个像只能留在原来的闭子空间内。因此该延拓是一致同构只能在 $X$ 已完备时发生。取通常一致结构的 $\mathbf Q$，其完备化为 $\mathbf R$，便是反例。

---
