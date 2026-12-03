## 题面

设 X 是局部紧拓扑空间，$\mu$ 是 X 上的正有界测度且支撑为 X，并令 $N \in \mathcal{C}_{b}(X \times X)$。

**a)** 存在一个自同态 $u$，其作用于 $\mathcal{C}_b(\mathrm{X})$，使得

$$
u (f) (y) = \int_ {\mathrm{X}} \mathrm{N} (x, y) f (x) d \mu (x)
$$

对每个函数 $f \in \mathcal{C}_b(\mathrm{X})$ 和每个 $y \in \mathrm{X}$ 都成立。下文假设 $u$ 是紧的；例如当空间 $\mathrm{X}$ 紧时就是如此。

**b)** $u_{\mathrm{N}}$ 的像包含于 $\mathcal{C}_b(\mathrm{X})$ 中，且 $u_{\mathrm{N}}$ 定义了从 $\mathrm{L}_{\mathbf{C}}^{2}(\mathrm{X})$ 到 $\mathcal{C}_b(\mathrm{X})$ 的连续线性映射。

**c)** 设 $f \in \mathrm{L}_{\mathbf{C}}^{2}(\mathrm{X})$ 且 $\lambda \in \mathbf{C}^*$，满足 $u_{\mathrm{N}}(f) = \lambda f$。则 $f \in \mathcal{C}_b(\mathrm{X})$。

$d)$ 存在一个可数族 $(f_i)_{i\in I}$，其元素属于 $\mathcal{C}_b(\mathrm{X})$，以及一个非零实数族 $(\lambda_i)_{i\in I}$，使得对所有 $f\in \mathrm{L}_{\mathbf{C}}^2 (\mathrm{X})$，有

$$
u (f) = \sum_ {i \in I} \lambda_ {i} \langle f _ {i} | f \rangle f _ {i}
$$

在 $\mathcal{C}_b(\mathrm{X})$ 中。

**e)** 假设 $u_{\mathrm{N}}$ 是 $\mathrm{L}_{\mathbf{C}}^{2}(\mathrm{X})$ 的正自同态。对每个 $i \in \mathrm{I}$，记 $h_i \in \mathcal{C}_b(\mathrm{X} \times \mathrm{X})$ 为由 $h_i(x,y) = \overline{f_i(x)} f_i(y)$ 定义的函数。则

$$
N = \sum_ {i \in I} \lambda_ {i} h _ {i}
$$

在赋予紧收敛拓扑的 $\mathcal{C}(\mathrm{X}\times\mathrm{X})$ 中。（使用迪尼定理（TG，第 X 卷，第 34 页，定理 1）证明该级数收敛，然后证明等式。）

## 解答

a) 对任意 $f\in C_b(X)$，积分的绝对值不超过 $\mu(X)\|N\|_\infty\|f\|_\infty$。连续性可先将 $x$ 限制在大测度紧集上，在其上由联合连续性得对 $y$ 的局部一致连续，再将其余部分由有限测度和统一有界性估计。若 $X$ 紧，单位球的像一致有界而等度连续，故由 Arzelà–Ascoli 定理相对紧。

b) 同一公式对 $f\in L^2$ 成立，范数上界为 $\|N\|_\infty\mu(X)^{1/2}\|f\|_2$。连续性的紧集估计用 $f\in L^1$ 即可，积分与代表元无关。因 $\mu$ 全支撑，所得连续代表元唯一。

c) 由 b)，$f$ 的连续有界代表元是 $\lambda^{-1}u_N f$。

d) 题述实谱展开还需 $u_N$ 自伴。例如 $N(x,y)=i$ 在 $X=[0,1]$ 时给出紧算子，非零特征值为 $i$，无法成为所列实特征值展开。在 Hermitian 对称条件 $N(x,y)=\overline{N(y,x)}$ 下，$u_N$ 是紧自伴（因为 $N\in L^2(\mu\otimes\mu)$）。取其非零特征空间的标准正交特征基 $f_i$，由 c) 各 $f_i\in C_b(X)$。谱展开在 $L^2$ 成立，且可写为对 $f$ 的正交展开再施 $u_N$。用 b) 的 $L^2\to C_b$ 有界性，得到 $C_b$ 中的收敛。

e) 正性和连续性使每个点值矩阵 $(N(x_j,x_i))_{i,j}$ 为半正定。可先合并重复点，再用归一化至积分为一、支撑在相应小邻域内的非负连续函数作为近似单位质量；全支撑保证可归一化，将积分二次型极限取到点上即得。于是可构造一个希尔伯特空间 $H$，其向量 $v_x$ 具有稠密线性张成且 $\langle v_y,v_x\rangle=N(x,y)$，只需对形式张成按此 Gram 矩阵定内积、除零空间并完备化。用内积写出范数差，得 $x\mapsto v_x$ 范数连续且有界。令 $T^*:H\to L^2(X)$ 为 $z\mapsto[y\mapsto\langle v_y,z\rangle]$，则 $T^*$ 有界、单射（连续函数为零几乎处处即处处为零），并且 $T^*T=u_N$，直接由定义求核可见。$g_i=\lambda_i^{-1/2}Tf_i$ 为 $H$ 的标准正交基，因为它们正交归一且 $T$ 像稠密，而 $T$ 杀掉 $u_N$ 的核。又 $T^*g_i=\sqrt{\lambda_i}f_i$。对 $v_y,v_x$ 应用 Parseval 得
$$
N(x,y)=\sum_i\lambda_i\overline{f_i(x)}f_i(y).
$$
对角余项连续、非负且单调趋零，故由 Dini 在每个紧集上一致趋零。一般余项的绝对值被两点对角余项的几何平均所界，由 Cauchy–Schwarz 得到紧收敛。

---
