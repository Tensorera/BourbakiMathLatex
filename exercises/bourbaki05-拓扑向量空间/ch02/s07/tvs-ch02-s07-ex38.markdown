## 题面

设 E 是一个 Hausdorff 局部凸空间，X 是 E 中一个紧凸集。用 $\mathcal{A}(X)$ 表示 X 上连续仿射函数所成之集（不必是 E 上连续仿射函数在 X 上的限制，参见 II, 第 78 页, 习题 11）。对 X 上有上界的每个实值函数 f，令 $\tilde{f}(x) = \inf_{h}(h(x))$ （对所有 $x \in X$ ），其中 h 取遍 $\mathcal{A}(X)$ 中满足 $h \geqslant f$ 的函数所成之集。

**a)** 证明：$\tilde{f}$ 是上半连续的凹函数。如果 $f$ 本身上半连续且凹，那么 $\tilde{f} = f$ （参见 II, 第 39 页, 命题 5）。

**b)** 假设 $f$ 上半连续。证明：$\tilde{f}$ 是诸函数 $\tilde{g}$ （$g$ 取遍一个函数集合，其中的函数在 $X$ 上连续且以 $f$ 为下包络）的下包络。

**c)** 对所有 $x \in \mathbf{X}$ ，用 $\mathcal{M}_x$ 表示有限族 $\mu = ((\mu_j, x_j))$ 所成之集，其中 $x_j$ 是 $\mathbf{X}$ 的点，诸 $\mu_j$ 是数 $\geqslant 0$ ，满足 $\sum_j \mu_j = 1$ ，使得 $x = \sum_j \mu_j x_j$ 。对每个实值函数 $f$ （在 $\mathbf{X}$ 上有上界），令 $f'(x) = \sup_{\mu \in \mathcal{M}_x} \sum \mu_j f(x_j)$ （对所有 $x \in \mathbf{X}$ ）。证明：$f'$ 是 $\mathbf{X}$ 上的一个凹函数，且 $f' \leqslant \tilde{f}$ 。

**d)** 假设 $f$ 在 $\mathbf{X}$ 上连续。给定 $\varepsilon > 0$ ，设 $(\mathrm{U}_k)_{1 \leqslant k \leqslant N}$ 是 $\mathbf{X}$ 的一个由凸开集组成的覆盖，使得关系 $x \in \mathrm{U}_k$ 与 $y \in \mathrm{U}_k$ 蕴含不等式 $|f(x) - f(y)| \leqslant \varepsilon$ 。令 $\mathrm{A}_1 = \mathrm{U}_1$ ，且对 $k > 1$ ，令 $\mathrm{A}_k = \mathrm{U}_k \cap \complement(\mathrm{U}_1 \cup \mathrm{U}_2 \cup \mathrm{U}_3 \cup \ldots \cup \mathrm{U}_{k-1})$ 。证明：对所有 $x \in \mathbf{X}$ ，存在一个族 $\mu = ((\mu_k, x_k))$ （由 $N$ 项组成，属于 $\mathcal{M}_x$ ），其中 $x_k \in \mathrm{U}_k$ （对 $1 \leqslant k \leqslant N$ ），使得 $\sum_k \mu_k f(x_k) \geqslant f'(x) - 2\varepsilon$ （如果我们有不等式 $\sum_j \lambda_j f(y_j) \geqslant f'(x) - \varepsilon$ ，就把诸 $y_j$ （属于同一个 $A_k$ 的那些）归并在一起）。

**e)** 由 $d$ 推出：当 $f$ 连续时，$f'$ 上半连续且 $f' = \tilde{f}$ 。（如果 $\mathfrak{U}$ 是 $\mathbf{X}$ 上一个比某点 $x \in \mathbf{X}$ 的邻域滤子更细的超滤子，且若 $f'(y) \geqslant r$ 对所有这样的点 $y$ 成立：这些点属于 $\mathfrak{U}$ 中的某个集合，那么证明 $f'(x) \geqslant r - 2\varepsilon$ ，办法是让一个族 $\mu_y \in \mathcal{M}_y$ 对应于每个 $y$ （该族满足条件 $d$ ) ），然后沿 $\mathfrak{U}$ 取极限。）

## 解答

**a)** 所有参与下确界的连续仿射函数都在 $f$ 上方，且存在一个这样的常数函数。其逐点下确界有限、上半连续且凹。若 $f$ 上半连续且凹，则其下方图形 $\{(x,t):x\in X,\ t\le f(x)\}$ 为闭凸集。对任意 $r>f(x)$，严格分离 $(x,r)$ 与这个集合。分离泛函的 $t$ 系数必须非负，因为下方图形向下无界，且必须严格正，因为图形含点 $(x,f(x))$。除以此系数，得到一个在 $f$ 上方的连续仿射函数，在 $x$ 处的值小于 $r$。令 $r\downarrow f(x)$ 即得 $\tilde f=f$。

**b)** 上半连续 $f$ 是其所有连续上界的下包络。事实上若 $r>f(x)$，存在 $x$ 的一个邻域 $U$，使 $f<r$ 在 $U$ 上成立。用紧 Hausdorff 空间的正规性取连续函数，使它在 $x$ 取值 $r$、在 $X\setminus U$ 等于一个大于 $\sup f$ 的常数且处处至少为 $r$。这给出所述上界族。它可取为递减定向的，因为两个连续上界的最小值仍是连续上界。

更一般地，若有递减定向的连续族 $g_\alpha$ 以 $f$ 为下包络，给定任一连续仿射上界 $h$ 与 $\varepsilon>0$，开集 $\{g_\alpha<h+\varepsilon\}$ 随指标递增覆盖 $X$，故有一个已覆盖 $X$。于是某个 $\tilde g_\alpha\le h+\varepsilon$。同时每个 $\tilde g_\alpha\ge\tilde f$。这就证明 $\tilde f=\inf_\alpha\tilde g_\alpha$。若理解为任意无定向假设的上界族，则断言一般不成立。例如在 $[0,1]$ 取 $g_1=(1-3x)_+$、$g_2=(3x-2)_+$，二者的下包络是零，但其包络分别是 $1-x$ 与 $x$。

**c)** 组合两个有限重心表示，便得到对应凸组合点的重心表示。用任意接近上确界的表示，证明 $f'$ 凹。对任一 $h\in\mathcal A(X)$ 且 $h\ge f$，有 $\sum_j\mu_j f(x_j)\le\sum_j\mu_j h(x_j)=h(x)$。依次取上确界与下确界，得 $f'\le\tilde f$。

**d)** 取有限表示 $x=\sum_j\lambda_j y_j$，使 $\sum_j\lambda_j f(y_j)\ge f'(x)-\varepsilon$。对每组 $A_k$ 定义 $\mu_k=\sum_{y_j\in A_k}\lambda_j$。若 $\mu_k>0$，取 $x_k=\mu_k^{-1}\sum_{y_j\in A_k}\lambda_j y_j$，由于 $U_k$ 凸，有 $x_k\in U_k$。若 $\mu_k=0$，任取 $x_k\in U_k$（可事先删除空的覆盖项）。然后 $\sum_k\mu_k x_k=x$。同组内 $f$ 振幅至多 $\varepsilon$，故把各组压成其重心的总误差至多 $\sum_k\mu_k\varepsilon=\varepsilon$，给出所需不等式。

**e)** 设有网 $y_i\to x$ 满足 $f'(y_i)\ge r$。对任一 $\varepsilon>0$，由紧性和局部凸性可选如 d) 的有限覆盖，并选 d) 中的 $N$ 项表示。参数处在紧集 $[0,1]^N\times X^N$，取收敛子网至 $(\mu_k,x_k)$。连续性给出 $\sum_k\mu_k=1$、$\sum_k\mu_k x_k=x$ 与 $\sum_k\mu_k f(x_k)\ge r-2\varepsilon$。极限点是否仍在相应 $U_k$ 不影响它作为重心表示。故 $f'(x)\ge r-2\varepsilon$，令 $\varepsilon\downarrow0$，得所有 $f'$ 的上水平集闭，即上半连续。由 a)、c) 及 $f'\ge f$，有 $\tilde f\le\widetilde{f'}=f'\le\tilde f$。

---
