## 题面

**第 3 题**

**a)** 举出一个域 K 上的 Z-型分次代数 H 的例子：它由有限多个次数 > 0 的齐次元素生成，且映射 $n \mapsto \dim_{\mathbf{K}} \mathrm{H}_{n}$ 在无穷远处不是多项式。

**b)** 采用第 4 节第 2 号定理 1 的记号和假设，令 D 为 $d_{i}$ 的最小公倍数。证明 H 是环 $\mathrm{H}_{0}[(\mathrm{X}_{i}^{\mathrm{D}/d_{i}})_{i\in\mathbb{I}}]$ 上的有限生成模。

推出对于每个 $n_{0}\in\mathbf{N}$，级数 $\sum_{n\in\mathbf{Z}}\mathrm{long}_{\mathrm{H}_{0}}(\mathbf{M}_{n_{0}+n\mathbf{D}})\mathbf{T}^{n}$ 具有形式 $\frac{\mathbf{P}_{n_{0}}(\mathbf{T})}{(1-\mathbf{T})^{c}}$，其中 $c=\mathrm{Card}(\mathbf{I})$ 且 $\mathbf{P}_{n_{0}}(\mathbf{T})\in\mathbf{Q}[\mathbf{T},\mathbf{T}^{-1}]$。推出映射 $n\mapsto\mathrm{long}_{\mathrm{H}_{0}}(\mathbf{M}_{n_{0}+n\mathbf{D}})$ 在无穷远处为多项式。

## 解答

**a)** 取 $H=k[X]$，$\deg X=2$。$H_n$ 的维数在非负偶数为 $1$、奇数为 $0$，任何在所有充分大整数处与其相等的多项式都因有无限多个奇数零点而恒为零，矛盾。

**b)** 在多项式环 $H$ 中，将每个指数除以 $D/d_i$ 取余，所有余数都在有限范围内的单项式即可生成 $H$ 作为所述子环的模。该子环是所有新变量均有旧度数 $D$ 的多项式环。$M$ 是它的有限模，按旧度数模 $D$ 的各同余类作有限个分次直和分解；对指定 $n_0$，重编度数使原 $M_{n_0+nD}$ 在次数 $n$，此时变量全为一次且各分量有限长度。Hilbert–Serre 定理给 Laurent 分子、分母 $(1-T)^c$（分子实际可取整系数）。再用习题 2 的正确展开，系数最终为多项式。

---
