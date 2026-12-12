## 题面

设 G 为幺模群 $\mathbf{SL}(n,\mathbf{R})$，$\Gamma$ 为由行列式为 1 且元素为整数的矩阵构成的 G 的子群。证明通过对 n 作归纳，齐性空间上每个不变测度 $\mu$ 在 $G/\Gamma$ 上都是有界的，并且对 $f \in \mathcal{K}(\mathbf{R}^{n})$，适当选取 $\mu$ 后有

$$
\int_ {\mathbf {R} ^ {n}} f (x) d x = \int_ {\mathrm{G} / \Gamma} \left(\sum_ {z \in \mathbf {Z} ^ {n}, z \neq 0} f (X \cdot z)\right) d \mu (\dot {X})\tag{1}
$$

$(\dot{X} = X\Gamma)$。令 $G'$ 为 $G$ 的子群，保持基向量 $(1,0,0,\ldots,0)$ 不变，从而可将 $G/G'$ 与 $\mathbf{R}^n$ 识别。令 $G'' = G' \cap \Gamma$。令 $H$ 为由形如 $\begin{pmatrix} 1 & w \\ 0 & Y \end{pmatrix}$ 的 $G'$ 中的矩阵组成的子群，其中 $Y \in \mathbf{SL}(n-1, \mathbf{R})$ 的元素为整数。则 $H/G''$ 是紧的，并且根据归纳假设，$G'/H$ 具有有限不变测度，因此根据命题 12, §2, No. 8，$G'/G''$ 具有有限不变测度。应用 §2 的 Exer. 6 以及 A, VII, §4 的 Exer. 20 b)，证明对 $f \in \mathcal{K}(\mathbf{R}^n)$，

$$
a \int_ {\mathbf {R} ^ {n}} f (x) d x = \int_ {\mathrm{G} / \Gamma} \left(\sum f (X \cdot m)\right) d \mu (\dot {X}),
$$

其中求和遍及向量 $m = (m_1, \ldots, m_n)$ 的集合，这些向量的坐标是互素的整数（A, VII, §1, No. 2, Th. 1）。将此应用于函数 $f(2x), f(3x), \ldots$ 并求和，证明 (1)。然后将 $f$ 替换为函数 $x \mapsto \varepsilon^n f(\varepsilon x)$，其中 $f \geqslant 0$，并令 $\varepsilon$ 趋于 0，证明 $G/\Gamma$ 的每个紧子集的测度都 $\leqslant 1$。

## 解答

求和恒等式取 $n\ge2$。$n=1$ 时 $G/\Gamma$ 是一点，有限性为归纳起点，但离散样点和不能表示实直线的 Lebesgue 积分（例如用支集在 $(0,1)$ 的非零连续函数）。另一个记号是 $G/G'\simeq\mathbf R^n\setminus\{0\}$；遗漏的原点测度为零。

设 $n\ge2$，并已知低一维的有限性。稳定 $e_1$ 的 $G'$ 由块矩阵 $\left(\begin{smallmatrix}1&w\\0&Y\end{smallmatrix}\right)$ 组成，且在坐标 $v=wY^{-1}$ 中是 $\mathbf R^{n-1}$ 与 $\mathrm{SL}(n-1,\mathbf R)$ 的半直积。后者在行向量上的作用 $v\mapsto vY^{-1}$ 保持 Lebesgue 测度，故由乘积 Haar 公式 $G'$ 幺模。题中 $H$ 是把第二因子限制为 $\mathrm{SL}(n-1,\mathbf Z)$ 的群，同理幺模。$G''=G'\cap\Gamma$ 离散。$H/G''$ 可将右侧整数块 $Y$ 消去为单位块，剩余正是行向量模 $\mathbf Z^{n-1}$，所以是紧环面。又
\[
G'/H\simeq\mathrm{SL}(n-1,\mathbf R)/\mathrm{SL}(n-1,\mathbf Z)
\]
有有限不变测度。商测度传递性遂给 $G'/G''$ 有有限非零不变测度。

当 $n\ge2$ 时，非零向量空间上 $\mathrm{SL}(n,\mathbf R)$ 传递，稳定子为 $G'$。这个轨道映射有局部连续截面：在某一给定非零坐标仍非零的邻域，可连续补全第一列为一组基，再调另一列使行列式为 $1$。所以该商确实是上述向量子空间的拓扑。其不变测度可以取 Lebesgue 测度。整数原始向量（坐标的最大公因子为 $1$）都能延为整数基，且用更改另一列的符号可取行列式为 $1$，故它们恰为 $\Gamma e_1$，由 $\Gamma/G''$ 参数化。

考察 $G/G''$ 上的非零不变测度。沿 $G/G'\!$ 分解，纤维 $G'/G''$ 的测度有限，所以对 $f(Xe_1)$ 积分是 $a_1\int f(x)\,dx$，其中 $a_1>0$。沿 $G/\Gamma$ 分解，纤维为离散的 $\Gamma/G''$，可取计数测度；所得积分由原始向量求和。由不变测度唯一性（或 §2 第 6 题），这说明对某正 $a$ 和一项非零正不变测度 $\mu$，
\[
\int_{G/\Gamma}\sum_{m\ {\rm 原始}} f(Xm)\,d\mu(X\Gamma)=a\int_{\mathbf R^n}f(x)\,dx.
\]
先对非零向量空间的紧支非负测试函数使用商公式，再用靠近原点的递增截断，就得到所有非负紧支 $f$；原点不进入任何向量求和。

每个非零整数向量唯一写为 $dm$，其中 $d\ge1$ 为正整数而 $m$ 为原始向量。对 $f(dx)$ 应用上式并用 Tonelli 求和，得左侧全体非零向量之和的积分为 $a\sum_{d\ge1}d^{-n}\int f$。因为 $n\ge2$，级数有限，适当重定 $\mu$ 的正常数即得 (1)，再按正负部分推广。

最后选 $f\ge0$ 紧支连续且 $\int f=1$，对 $f_\varepsilon(x)=\varepsilon^n f(\varepsilon x)$ 用 (1)。对固定 $X$，$\det X=1$，$\varepsilon X\mathbf Z^n$ 的格单元体积为 $\varepsilon^n$，所以格点 Riemann 和 $\sum_{z\ne0}\varepsilon^n f(\varepsilon Xz)$ 趋于 $\int f=1$。这个收敛可通过基本平行多面体铺砌，利用 $\varepsilon$ 缩放的单元直径趋零和 $f$ 在固定紧集上一致连续来验证；遗漏零点的项趋零。Fatou 给 $\mu(G/\Gamma)\le1$，因此每个紧子集也至多为 $1$。所有不变测度均为此测度的标量倍数，故均有界。这同时完成有限性的归纳步骤。

---
