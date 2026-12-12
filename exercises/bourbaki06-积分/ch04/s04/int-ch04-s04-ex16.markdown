## 题面

设 X 是一个完全正则空间，$\mathcal{C}(X)$（相应地，$\mathcal{C}^b(X)$）是 X 上连续（相应地，连续且有界）数值函数的 Riesz 空间。

**a)** 试证：若线性形式 $\lambda$（$\mathcal{C}(\mathrm{X})$ 上的）关于紧收敛拓扑连续，则它是相对有界的。

**b)** 设 $\lambda$ 是 $\mathcal{C}(\mathrm{X})$ 上的一个正线性形式。试证：若 $\lambda$ 在 $\mathcal{C}^b (\mathrm{X})$ 上为零，则它在 $\mathcal{C}(\mathrm{X})$ 上为零（设 $\varphi$ 是 $\mathcal{C}(\mathrm{X})$ 到商 Riesz 空间 $\mathcal{C}(\mathrm{X}) / \mathcal{C}^b (\mathrm{X})$（Ch. II, §1, 习题 4）上的典范映射；试证：若 $h$ 是一个连续函数 $\geqslant 0$ 且在 $\mathrm{X}$ 上不有界，则 $n\varphi (h)\leqslant \varphi (h^{2})$（对每个整数 $n > 0$））。

**c)** 设 $\beta X$ 是 $X$ 的 Stone--Čech 紧化，即通过在 $X$ 上赋予以使 $\mathcal{C}^b(X)$ 中函数都一致连续的最粗一致结构、再把如此得到的一致空间完备化而得的紧空间；这时每个函数 $f \in \mathcal{C}(X)$ 都可连续延拓为连续函数 $\widetilde{f}$（在 $\beta X$ 上，可能取无穷值）（考虑 $f/(1 + |f|)$）。若 $\lambda$ 是 $\mathcal{C}(X)$ 上的一个正线性形式，则 $\lambda$ 在 $\mathcal{C}^b (\mathrm{X})$ 上的限制形如 $f\mapsto \mu (\widetilde{f})$，其中 $\mu$ 是 $\beta X$ 上的一个正测度；试证：对每个函数 $f\in \mathcal{C}(\mathrm{X})$，$\widetilde{f}$ 关于 $\mu$ 可积，且 $\lambda (f) = \mu (\widetilde{f})$（利用 $b$ )，并注意每个函数 $\geqslant 0$（属于 $\mathcal{C}(\mathrm{X})$ 的）都是 $\mathcal{C}^b (\mathrm{X})$ 中函数的一个序列的上包络）。

**d)** 试证：每个点 $x_{0}$（属于 $\mu$ 的支集而不属于 X 的）都具有下列性质：对每个递减序列 $(V_{n})$（由 $x_{0}$ 的邻域组成），诸 $V_{n}$ 的交至少含有 X 的一个点。逆命题成立。

**e)** 由 $d$ ) 推出：若 $X$ 局部紧且无穷远处可数，则 $\mu$ 的支集含于 $X$（与 $h$ ) 比较）。

**f)** 若 X 是离散的，试证：$\mu$ 的支集有限（在相反情形，造一个定义在 X 上的函数 $f \geqslant 0$，使 $\widetilde{f}$ 不是 $\mu$ -可积的）。

**g)** 试证：若线性形式 $\lambda$（$\mathcal{C}(\mathbf{X})$ 上的）是正的且关于紧收敛拓扑连续，则 $\mu$ 的支集含于 X（参见 Ch. III, §2, No. 3, 命题 11）。

**h)** 设 $X_{0}$ 是把 GT, I, §9, 习题 11 中定义的局部紧空间 X 添加一个无穷远点 $\omega$ 所得的紧空间，Y 是 $\overline{R}$ 中由整数 $\geqslant 0$ 与 $+\infty$ 组成的子空间，Z 是点 $(\omega, +\infty)$ 在乘积空间 $X_{0} \times Y$ 中的余空间（局部紧）。试证：Z 上每个连续数值函数都有界，且 $f(z)$ 当 z 趋于 Z 的无穷远点 $(\omega, +\infty)$ 时趋于一个极限。由此推出：若 $\mu$ 是 Z 上由把质量 $1/2^{n}$ 放在每个点 $(\omega, n)$ 处（对每个 $n \geqslant 0$）所定义的测度，则 Z 上每个连续函数都 $\mu$ -可积，但 $\mu$ 的支集不是紧的。

## 解答

**a)** 紧收敛连续性给出一个紧集 $K$ 和 $C\ge0$，使 $|\lambda(f)|\le C\sup_K|f|$。若 $|f|\le h$，其中 $h\in\mathcal C(X)$ 非负，则这个估计在所有这样的 $f$ 上有共同有限上界 $C\sup_K h$，即序区间上有界。

**b)** 对 $h\ge0$ 及每个整数 $n>0$，恒有 $nh\le h^2+n^2/4$。在商 Riesz 空间中常数类为零，故 $n\varphi(h)\le\varphi(h^2)$。若 $\lambda$ 在有界连续函数上为零，对上式应用正性，得 $0\le n\lambda(h)\le\lambda(h^2)$ 对所有 $n$ 成立，故 $\lambda(h)=0$。分解正负部可知 $\lambda=0$。

**c)** 将有界函数 $f/(1+|f|)$ 连续延拓到 $[-1,1]$，再施以扩展实数上的逆换元，得到唯一连续 $\widetilde f$。有界连续函数正是 $\beta X$ 上连续有限函数的限制，故 $\lambda$ 在这部分由 Riesz 表示给出有限正测度 $\mu$。若 $f\ge0$，$\min(f,n)$ 的延拓为 $\min(\widetilde f,n)$，故
\[
\int\widetilde f\,d\mu=\sup_n\lambda(\min(f,n))\le\lambda(f)<\infty.
\]
对 $f^\pm$ 分别应用即得一般 $f$ 的可积性。映射 $f\mapsto\int\widetilde f\,d\mu$ 线性，因为在各延拓均有限的点，加法和比例等式由 $X$ 稠密、连续性得到，而延拓有限几乎处处。它与 $\lambda$ 的差由上不等式为正泛函，又在有界连续函数上为零，应用 b) 得相等。

**d)** 设 $p=x_0$ 属于支集。若存在递减邻域列 $(V_n)$ 的交不遇到 $X$，在紧 Hausdorff 空间 $\beta X$ 中选 $\phi_n:\beta X\to[0,1]$ 连续，在 $p$ 为零、在某个包含于 $V_n$ 的开邻域的余集上为一。令 $u=\sum_n2^{-n}\phi_n$，其零集含 $p$ 且不遇到 $X$。令 $a_n=\mu(\{u<1/n\})>0$，因为这些集合是 $p$ 的开邻域。选 $]0,1]$ 上非负连续递减函数 $\theta$（按自变量增大而递减），使 $\theta(1/n)\ge n/a_n$（用递增的这些界在各 $1/n$ 之间分段线性插值）。令 $f=\theta(u|_X)$，则 $f$ 在 $X$ 上有限且连续，延拓在 $\{u<1/n\}$ 上不小于 $n/a_n$。从而其积分 $\ge n$ 对每个 $n$ 成立，违背 c)。

反过来，若 $p$ 具有该交性质，则任一连续数值函数 $f$ 在其延拓处 $\widetilde f(p)$ 必有限，否则递减邻域 $\{|\widetilde f|>n\}$ 的交不遇到 $X$。于是 $f\mapsto\widetilde f(p)$ 是正线性形式，其在有界函数上的表示测度是 $\varepsilon_p$，支集含 $p$。这里的逆命题是说这样的点可以成为某个表示测度的支集点；对一个已固定的任意 $\mu$，该交性质不会强迫 $p$ 属于其支集，例如 $\mu=0$。

**e)** 若 $X=\bigcup_nK_n$，各 $K_n$ 紧，则对任意 $p\in\beta X\setminus X$，$V_n=\beta X\setminus\bigcup_{j\le n}K_j$ 是其递减开邻域，交不遇到 $X$。由 d) 排除这些支集点。

**f)** 离散 $X$ 的 Stone–Čech 紧化有开闭基（由有限分拆的一致结构，或对有限值特征函数取延拓）。若支集无限，在一个与支集有无限交的开闭集内，反复用开闭集分离其中两个支集点，保留仍含无穷多个支集点的一侧，将另一侧记为 $C_n$，得到两两不交且 $\mu(C_n)>0$ 的开闭集。令 $f$ 在 $C_n\cap X$ 上为 $1/\mu(C_n)$，其余处为零。$X$ 离散，故 $f$ 连续、处处有限。由 $X$ 稠密，延拓在每个 $C_n$ 上仍取相应常值，因而积分至少为任意多个一之和，违背 c)。所以支集有限。

**g)** 由紧收敛连续性得到 $|\lambda(f)|\le C\sup_K|f|$，其中 $K\subset X$ 紧。若 $p\in\beta X\setminus K$，取在 $K$ 为零且在 $p$ 正的非负连续函数 $\psi$，则 $\int\psi\,d\mu=\lambda(\psi|_X)=0$。故 $p$ 不可能为支集点，得支集包含于 $K$，特别包含于 $X$。

**h)** 写 $X=[0,\omega_1[$、$X_0=[0,\omega_1]$、$Y=\mathbb N\cup\{+\infty\}$（自然数趋于 $+\infty$）。先用一条事实：$[0,\omega_1[$ 上每个连续实值函数在某一尾段恒定。否则对某 $\varepsilon>0$ 每个尾段都存在函数值相差 $\ge\varepsilon$ 的两点；递归选互相交错且趋于同一个可数上确界的两列点，将违反该处连续性。于是对每个 $1/n$ 可取振幅小于 $1/n$ 的尾段，取可数个端点的共同上界，得到恒定尾段。对 $X_0$ 上的连续函数同理，尾段常值因连续性还等于在 $\omega_1$ 的值。

将 $f$ 分别限制到水平层 $X_0\times\{n\}$ 及 $X\times\{+\infty\}$，各有尾段常值，记为 $a_n=f(\omega_1,n)$ 及 $a_\infty$。取可数个尾段起点的共同上界 $c<\omega_1$。在 $(c,+\infty)$ 的连续性给 $a_n\to a_\infty$；而第一坐标 $\ge c$ 时各层函数都正取这些值。故 $f$ 在被删去的点有极限 $a_\infty$，连续延拓到整个紧乘积，因而有界。所述点质量之和为 $2$，故所有连续函数关于它可积。其支集正是闭离散集 $\{(\omega_1,n):n\in\mathbb N\}$，在原紧空间中唯一额外的极限点正是删去的点。因此支集无限离散且非紧。

---
