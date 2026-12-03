## 题面

设 $n \in N$ ，U 是 $R^{n}$ 的开集。设 $f \in \mathcal{D}'(U)$ 是支撑 C 在 U 中为紧的广义函数。

**a)** 存在整数 $m \in N$ ，使得广义函数 f 延拓为空间 $\mathcal{C}^{m}(U)$ 上的连续线性形式，该空间赋有函数及其阶 $\leqslant m$ 的偏导数在紧子集上一致收敛的拓扑。

满足该性质的最小整数 m 称为 f 的阶。

**b)** 设 $\varphi \in \mathcal{D}(\mathrm{U})$ 使得 $\partial^{\alpha}\varphi$ 对每个 $\alpha \in \mathbf{N}^{n}$ （满足 $|\alpha| \leqslant m$ ）在 C 上为零。我们则有 $\langle f, \varphi \rangle = 0$ 。（对充分小的 $\delta > 0$ ，考虑 C 的邻域 $\mathrm{U}_{\delta}$ ，它由 $x \in \mathrm{U}$ （满足 $d(x, \mathrm{C}) \leqslant \delta$ ）组成，并证明存在 $\eta \geqslant 0$ （当 $\delta$ 趋于 0 时趋于 0），使得对某个 $\mathrm{C}_{0} \geqslant 0$ ，有 $|\partial^{\alpha}\varphi(x)| \leqslant \mathrm{C}_{0}\delta^{m-|\alpha|}\eta$ 对 $x \in \mathrm{U}_{\delta}$ 与 $|\alpha| \leqslant m$ ；证明存在函数 $\beta_{\delta} \in \mathcal{D}(\mathrm{U})$ ，它在 $\mathrm{U}_{\delta/4}$ 上等于 1 且支撑含于 $\mathrm{U}_{\delta}$ ，并满足 $|\partial^{\alpha}\beta_{\delta}| \leqslant \mathrm{C}_{1}\delta^{-|\alpha|}$ 对某个 $\mathrm{C}_{1} \geqslant 0$ ；最后注意 $\langle f, \varphi \rangle = \langle f, \varphi\beta_{\delta} \rangle$ 且 $\varphi\beta_{\delta}$ 在 $\mathcal{C}^{m}(\mathrm{U})$ 中趋于 0。）

**c)** 设 $x \in U$ 。支撑化为单点 x 的广义函数 f 所成的空间以诸广义函数 $\partial^{\alpha}\varepsilon_{x}$ （其中 $\alpha \in N^{n}$ ）为代数基。

**d)** 设 $n = 1$ 。公式

$$
\langle f, \varphi \rangle = \lim _ {m \rightarrow + \infty} \left(\sum_ {1 \leqslant k \leqslant m} \varphi (k ^ {- 1}) - m \varphi (0) - \log (m) \varphi^ {\prime} (0)\right)
$$

在 $\mathbf{R}$ 上定义了一个阶为 1 的广义函数，其支撑是紧的，等于集 $C = \{0\} \cup \{1/(n+1) \mid n \in \mathbf{N}\}$ 。存在序列 $(\varphi_n)$ （在 $\mathcal{D}(\mathbf{R})$ 中），使得 $\partial^{\alpha}\varphi_{n}$ 对每个 $\alpha\in\mathbf{N}^{n}$ （满足 $|\alpha|\leqslant1$ ）在 C 上一致收敛于 0，但 $\langle f,\varphi_{n}\rangle\to+\infty$ 。

## 解答

**(a)** 取 $\chi\in C_c^\infty(U)$ 在 $C$ 邻域上等于 $1$。$f$ 在固定紧支撑空间中的连续性给出某个 $m$，使 $|f(\chi\varphi)|$ 受一个紧集上 $\varphi$ 的至多 $m$ 阶导数上确界控制。故 $\varphi\mapsto f(\chi\varphi)$ 在 $C^m(U)$ 上连续，且延拓原分布。

**(b)** 对 $x$ 到 $C$ 距离不超过 $\delta$，取最近点 $y\in C$。在足够小的紧邻域中作 Taylor 展开，利用 $y$ 处至 $m$ 阶导数为零，以及 $m$ 阶导数的一致连续性，得 $|\partial^\alpha\varphi(x)|\le C_0\delta^{m-|\alpha|}\eta(\delta)$，其中 $\eta(\delta)\to0$。可用半径 $\delta/8$ 的非负光滑卷积核对 $1_{U_{\delta/2}}$ 卷积，构造 $\beta_\delta$。它在 $U_{\delta/4}$ 为一，支撑含于 $U_\delta$，且微分后的卷积估计给出 $|\partial^\gamma\beta_\delta|\le C_\gamma\delta^{-|\gamma|}$。因此由 Leibniz 公式，$\varphi\beta_\delta$ 的至多 $m$ 阶导数均一致趋零。因 $\varphi(1-\beta_\delta)$ 的支撑避开 $C$，$f(\varphi)=f(\varphi\beta_\delta)\to0$。

**(c)** 由 (a, b)，若分布支撑于 $\{x\}$，其值只由 $x$ 处的有限阶 Taylor 数据决定。任意这类数据都可用乘以一个局部等于一的截断函数的多项式实现，因此相应的导数取值泛函是线性无关的基。乘符号 $(-1)^{|\alpha|}$ 后，正是 $\partial^\alpha\delta_x$。这里“支撑化为单点”在线性空间意义下包括零分布。

**(d)** 记 $\gamma=\lim_m(\sum_{k\le m}1/k-\log m)$。题面极限等于
$$
\sum_{k\ge1}\bigl[\varphi(1/k)-\varphi(0)-\varphi'(0)/k\bigr]+\gamma\varphi'(0).
$$
Taylor 余项由 $\|\varphi''\|_{\infty,[0,1]}/(2k^2)$ 控制，故定义了阶至多二的分布。每个 $1/k$ 的充分小邻域中它等于该点的质量，且在 $C$ 的补上为零。支撑的闭性给出恰为 $C$。

其阶实际为二，原文的“阶为一”不成立。取 $0\le\chi\le1$ 为紧支撑在 $[-1,1]$ 内、在 $[-1/2,1/2]$ 上等于一的光滑函数，令 $\delta_n=e^{-n^2}$、$\varphi_n(x)=-x\chi(x/\delta_n)/n$。则 $\|\varphi_n\|_\infty+\|\varphi_n'\|_\infty\to0$，而 $\varphi_n'(0)=-1/n$，所以
$$
f(\varphi_n)=\frac1n\lim_{m\to\infty}\left[\log m-\sum_{k\le m}\frac{\chi(1/(k\delta_n))}{k}\right]
\ge \frac{H_{\lfloor1/\delta_n\rfloor}-\gamma}{n}\longrightarrow+\infty .
$$
这里 $H_j=\sum_{k\le j}1/k$，估计来自 $k\le 1/\delta_n$ 时截断项为零（端点亦为零）。该序列既满足题末要求，也排除了阶一。

---
