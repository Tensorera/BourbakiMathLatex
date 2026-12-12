## 题面

设 $\mathbf{T}$ 与 $\mu$ 为 Ch. IV, §1 的习题 5 中定义的局部紧空间与测度，并设 $\mathbf{D}$ 为 $\mathbf{T}$ 中形如 $(0,y)$ 的点所成的（闭）集。

**a)** 证明：测度 $\mu_{\mathrm{D}}$（由 $\mu$ 诱导到 D 上的）为零；然而 $\int^{*}\varphi_{\mathrm{D}}d\mu = +\infty$（参见习题 3 a)）。

**b)** 设 $\mathrm{X} = \mathrm{T} - \mathrm{D}$，并设 $j$ 为 $\mathrm{X}$ 到 $\mathrm{T}$ 中的典则单射；则 $j(\mu_{\mathrm{X}}) = \mu$，但 $\int^{*} (\varphi_{\mathrm{D}} \circ j) d\mu_{\mathrm{X}} = 0$，$\int^{*} \varphi_{\mathrm{D}} d\mu = +\infty$（参见习题 4）。

## 解答

**a)** 第 IV 章 §1 习题 5 的 $\mu$ 是各个孤立点质量的和。$D$ 自身不含任何质量非零的点，$D$ 的所有紧子集的 $\mu$ 测度为零，所以诱导测度 $\mu_D=0$。然而包含 $D$ 的任意开集，借实直线的 Baire 定理，在一个固定非退化区间内包含所有充分大层的孤立格点（第 IV 章 §1 同题的论证）。第 $n$ 层这样的格点数为 $\gtrsim n^2$，每点质量为 $n^{-3}$，故开集的测度无穷。取开外包下确界得到 $\mu^*(D)=+\infty$。

**b)** $D$ 局部 $\mu$ 零，故 $\mathbf1_X=1$ 局部 $\mu$ 几乎处处，$j_*\mu_X=\mathbf1_X\mu=\mu$。另一方面 $\mathbf1_D\circ j=0$，其上积分为 0，而上项表明 $\int^*\mathbf1_D\,d\mu=+\infty$。这里 $j$ 不是适当映射，例如任何含 $D$ 中一点的第 IV 章习题 5 基本紧邻域，去掉该中心后不再紧。

---
