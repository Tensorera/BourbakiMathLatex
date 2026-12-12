## 题面

设 $\mathbf{X}$ 是一个局部紧空间；对每个紧子集 $\mathbf{K}$ ⊂ $\mathbf{X}$ 及每个整数 $n > 0$ ，设 $S_{\mathbf{K},n}$ 是由满足下述条件的函数 $f \in \mathcal{K}(\mathbf{X};\mathbf{C})$ 组成的集：支集含于 $\mathbf{K}$ 且 $\| f\| \leqslant n$ 。$\mathcal{M}(\mathbf{X};\mathbf{C})$ 上的拟强拓扑指的是在诸集 $S_{\mathbf{K},n}$ 上一致收敛的拓扑。它比强拓扑粗（当 $\mathcal{M}(\mathbf{X};\mathbf{C})$ 被视为空间 $\mathcal{K}(\mathbf{X};\mathbf{C})$ 的对偶时，参见 TVS, III, §3, No. 1），而当 $\mathbf{X}$ 仿紧时二者相同。

**a)** 试证：$\mathcal{M}(\mathrm{X};\mathbf{C})$ 上的拟强拓扑由诸半范数 $\mu \mapsto |\mu |(f)$ 定义，其中 $f$ 遍历 $\mathcal{K}_{+}(\mathrm{X})$ ；空间 $\mathcal{M}(\mathrm{X};\mathbf{C})$ 对于拟强拓扑是完备的。$\mathcal{M}(\mathrm{X};\mathbf{C})$ 中关于拟强拓扑的有界子集就是 $\mathcal{M}(\mathrm{X};\mathbf{C})$ 中的等度连续子集。

**b)** 试证：在 $\mathcal{M}(\mathrm{X};\mathbf{R})$ 上，拟强拓扑与序向量空间结构相容（TVS, II, §2, No. 7）。由此推出：若 H 是 $\mathcal{M}(\mathrm{X};\mathbf{R})$ 中有上界的递增有向集，则 H 在 $\mathcal{M}(\mathrm{X};\mathbf{R})$ 中的上确界与其截面滤子关于拟强拓扑的极限相同（loc. cit.）。

## 解答

**(a)** 记 $q_f(\mu)=|\mu|(f)$。对紧 $K$ 取 $\chi\in C_c(X)$、$\chi\ge1$ 于 $K$，则在 $S_{K,n}$ 上所有作用值的模都 $\le n q_\chi(\mu)$。反向由总变差公式，$q_f$ 是测试函数 $|g|\le f$ 的作用值的模的上确界，其 $g$ 均支撑于 $\operatorname{Supp}f$ 且一致范数 $\le\|f\|_\infty$。故两种半范数族生成同一拓扑。

拟强 Cauchy 网在每个紧支集阶段的一致算子范数中 Cauchy，因此点态极限给线性形式，且在每个阶段连续并在算子范数中收敛。由直极限性质是一个测度，且网拟强收敛，得完备。一个族拟强有界恰当 $f\mapsto\sup_\mu|\mu(f)|$ 这一半范数在每个紧支集阶段受一致范数控制，也即在直极限上连续；这正是等度连续。

**(b)** 实测度空间是 $C_c(X;\mathbb R)$ 的序有界对偶，因为正线性形式在每个固定紧支集阶段由截断函数估计而连续。所以它的格模就是测度变差。依 II §2 习题 8(b)，半范数 $q_f$ 生成的 Hausdorff 拓扑与序向量结构相容。再由拟强完备性及同题 (e)，任一有上界的递增有向集的截面滤子收敛到其上确界。

---
