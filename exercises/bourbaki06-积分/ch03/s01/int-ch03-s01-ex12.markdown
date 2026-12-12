## 题面

**a)** 试证：双线性映射 $(g, \mu) \mapsto g \cdot \mu$ （从 $\mathcal{C}(\mathrm{X}; \mathbf{C}) \times \mathcal{M}(\mathrm{X}; \mathbf{C})$ 到 $\mathcal{M}(\mathrm{X}; \mathbf{C})$ ）当 $\mathcal{C}(\mathrm{X}; \mathbf{C})$ 赋以紧收敛拓扑且 $\mathcal{M}(\mathrm{X};\mathbf{C})$ 赋以拟强拓扑（习题 8）或严格紧收敛拓扑时是连续的。

**b)** 试证：双线性映射 $(g,\mu)\mapsto g\cdot \mu$ （从 $\mathcal{C}(\mathrm{X};\mathbf{C})\times \mathcal{M}(\mathrm{X};\mathbf{C})$ 到 $\mathcal{M}(\mathrm{X};\mathbf{C})$ ）是 $(\mathfrak{S},\mathfrak{T})$ -亚连续的（当 $\mathcal{C}(\mathrm{X};\mathbf{C})$ 赋以紧收敛拓扑且 $\mathcal{M}(\mathrm{X};\mathbf{C})$ 赋以淡拓扑时），其中 $\mathfrak{S}$ 表示 $\mathcal{C}(\mathrm{X};\mathbf{C})$ 的有限子集所成之集，$\mathfrak{T}$ 表示 $\mathcal{M}(\mathrm{X};\mathbf{C})$ 的淡有界子集所成之集。

**c)** 试证：映射 $(g, \mu) \mapsto g \cdot \mu$ （从 $\mathcal{C}(\mathrm{X};\mathbf{C}) \times \mathcal{M}_{+}(\mathrm{X})$ 到 $\mathcal{M}(\mathrm{X};\mathbf{C})$ ）当 $\mathcal{C}(\mathrm{X};\mathbf{C})$ 赋以紧收敛拓扑、$\mathcal{M}(\mathrm{X};\mathbf{C})$ 与 $\mathcal{M}_{+}(\mathrm{X})$ 赋以淡拓扑时是连续的。

**d)** 试给出一个紧空间 X 的例子，使得双线性映射 $(g,\mu)\mapsto g\cdot\mu$ （从 $\mathcal{C}(\mathrm{X};\mathbf{C})\times\mathcal{M}(\mathrm{X};\mathbf{C})$ 到 $\mathcal{M}(\mathrm{X};\mathbf{C})$ ）当 $\mathcal{C}(\mathrm{X};\mathbf{C})$ 赋以一致收敛拓扑且 $\mathcal{M}(\mathrm{X};\mathbf{C})$ 赋以淡拓扑时不连续。

## 解答

**(a)** 在拟强拓扑下，对 $f\in C_c(X)_+$ 有
$|g\mu|(f)\le \sup_{\operatorname{Supp} f}|g|\,|\mu|(f)$。
所以乘法在原点联合连续，且分别连续；展开差即得处处联合连续。相同估计也给源测度取拟强、目标取严格紧收敛的连续性。

若源和目标都取严格紧收敛，印本所称联合连续一般不成立。取 $X=[0,1]$，以目标测度在 $1$ 上的作用后复合，便是习题 11(d) 中不连续的配对，因为紧空间上严格紧集就是范数紧集。不过此乘法分别连续：固定 $g$ 时，乘 $g$ 保持严格紧测试集；固定 $\mu$ 时，对任一严格紧测试集 $S$ 有共同紧支集 $K$ 及共同一致有界性，估计
$\sup_{f\in S}|\mu(gf)|\le C_S\sup_K|g|$。

**(b)** 对每个固定测试函数 $f$，$\mu(gf)$ 对两变量分别连续。有限多个 $g$ 时只需有限多个淡测试条件，故在 $\mathfrak S$ 上一致。对淡有界测度族，在 $f$ 的支集阶段有统一算子范数界（习题 11(a)），故 $\sup_{\mu\in T}|\mu(gf)|\le C_{T,f}\sup_{\operatorname{Supp}f}|g|$，给另一方向的一致性。

**(c)** 对每个固定 $f$，写差为 $\mu((g-g_0)f)+(\mu-\mu_0)(g_0f)$。第二项淡连续；第一项由习题 10 在 $\mu_0$ 的正锥淡邻域上受常数倍 $\|f\|_\infty\sup_{\operatorname{Supp}f}|g-g_0|$ 控制。故乘积淡连续。

**(d)** 仍取 $X=[0,1]$ 和习题 11(d) 的 $\mu_n,g_n$。$\mu_n$ 淡趋零，而以目标测试函数 $1$ 作复合，得到同一不连续配对，故原乘法也不连续。

---
