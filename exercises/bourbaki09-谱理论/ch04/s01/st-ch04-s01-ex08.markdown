## 题面

我们赋予群 R/Z 以其归一化的哈尔测度 $\mu$。

**a)** 设 $h \in \mathcal{L}^{2}(\mathbf{R}/\mathbf{Z})$。对 $f \in \mathcal{L}^{2}(\mathbf{R}/\mathbf{Z})$，按下式在 R/Z 上定义函数 $\mathrm{C}_{h}(f)$：

$$
\mathrm{C} _ {h} (f) (x) = \int_ {\mathbf {R} / \mathbf {Z}} f (t) h (x - t) d \mu (t).
$$

映射 $f \mapsto \mathrm{C}_h(f)$ 是 $\mathcal{L}^2(\mathbf{R}/\mathbf{Z})$ 的连续自同态，并通过取商定义 $\mathrm{L}^2(\mathbf{R}/\mathbf{Z})$ 的紧正规自同态。

**b)** 确定 $C_{h}$ 的谱以及该谱中各元素的谱重数。（将 h 展开为傅里叶级数。）

**c)** 存在 $h \in \mathcal{C}(\mathbf{R}/\mathbf{Z})$，使得 $C_{h}$ 不是有限迹的。

## 解答

a) 由 Cauchy–Schwarz，有 $\|f*h\|_\infty\le\|f\|_2\|h\|_2$；平移在 $L^2$ 中范数连续，故上式定义一个连续函数且只依赖等价类。以 $e_n(x)=e^{2\pi inx}$ 为标准正交基，$C_h e_n=\widehat h(n)e_n$。由 Parseval，$\widehat h(n)\to0$，故对角算子紧且正规。

b) 谱是 $\{\widehat h(n):n\in\mathbb Z\}$ 的闭包。因系数趋零，只有零可为额外的谱点。对每个谱点 $\lambda$，它的谱投影的秩为 $\#\{n:\widehat h(n)=\lambda\}$。特别地若无系数为零，则零不是特征值。

c) 假若每个连续函数都有绝对可和的傅里叶系数，则由闭图像定理，映射 $h\mapsto\widehat h$ 从 $C(\mathbb R/\mathbb Z)$ 到 $\ell^1$ 有界，因为各坐标是连续函数。用多项式 $P_0=Q_0=1$、$P_{k+1}=P_k+z^{2^k}Q_k$、$Q_{k+1}=P_k-z^{2^k}Q_k$ 反驳：$P_k$ 的 $2^k$ 个系数都是 $\pm1$，但单位圆上 $|P_k|^2+|Q_k|^2=2^{k+1}$。所以 $\|\widehat P_k\|_1/\|P_k\|_\infty$ 无界。取一个系数不绝对可和的连续 $h$，则 $C_h$ 的奇异值之和发散。

---
