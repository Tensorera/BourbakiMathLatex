## 题面

设 E 是一个 Hausdorff 局部凸空间，X 是 E 中一个紧凸集。用 $\mathcal{A}(X)$ 表示 X 上连续仿射函数所成之集（不必是 E 上连续仿射函数在 X 上的限制，参见 II, 第 78 页, 习题 11）。对 X 上有上界的每个实值函数 f，令 $\tilde{f}(x) = \inf_{h}(h(x))$ （对所有 $x \in X$ ），其中 h 取遍 $\mathcal{A}(X)$ 中满足 $h \geqslant f$ 的函数所成之集。

**a)** 证明：$\tilde{f}$ 是上半连续的凹函数。如果 $f$ 本身上半连续且凹，那么 $\tilde{f} = f$ （参见 II, 第 39 页, 命题 5）。

**b)** 假设 $f$ 上半连续。证明：$\tilde{f}$ 是诸函数 $\tilde{g}$ （$g$ 取遍一个函数集合，其中的函数在 $X$ 上连续且以 $f$ 为下包络）的下包络。

**c)** 对所有 $x \in \mathbf{X}$ ，用 $\mathcal{M}_x$ 表示有限族 $\mu = ((\mu_j, x_j))$ 所成之集，其中 $x_j$ 是 $\mathbf{X}$ 的点，诸 $\mu_j$ 是数 $\geqslant 0$ ，满足 $\sum_j \mu_j = 1$ ，使得 $x = \sum_j \mu_j x_j$ 。对每个实值函数 $f$ （在 $\mathbf{X}$ 上有上界），令 $f'(x) = \sup_{\mu \in \mathcal{M}_x} \sum \mu_j f(x_j)$ （对所有 $x \in \mathbf{X}$ ）。证明：$f'$ 是 $\mathbf{X}$ 上的一个凹函数，且 $f' \leqslant \tilde{f}$ 。

**d)** 假设 $f$ 在 $\mathbf{X}$ 上连续。给定 $\varepsilon > 0$ ，设 $(\mathrm{U}_k)_{1 \leqslant k \leqslant N}$ 是 $\mathbf{X}$ 的一个由凸开集组成的覆盖，使得关系 $x \in \mathrm{U}_k$ 与 $y \in \mathrm{U}_k$ 蕴含不等式 $|f(x) - f(y)| \leqslant \varepsilon$ 。令 $\mathrm{A}_1 = \mathrm{U}_1$ ，且对 $k > 1$ ，令 $\mathrm{A}_k = \mathrm{U}_k \cap \complement(\mathrm{U}_1 \cup \mathrm{U}_2 \cup \mathrm{U}_3 \cup \ldots \cup \mathrm{U}_{k-1})$ 。证明：对所有 $x \in \mathbf{X}$ ，存在一个族 $\mu = ((\mu_k, x_k))$ （由 $N$ 项组成，属于 $\mathcal{M}_x$ ），其中 $x_k \in \mathrm{U}_k$ （对 $1 \leqslant k \leqslant N$ ），使得 $\sum_k \mu_k f(x_k) \geqslant f'(x) - 2\varepsilon$ （如果我们有不等式 $\sum_j \lambda_j f(y_j) \geqslant f'(x) - \varepsilon$ ，就把诸 $y_j$ （属于同一个 $A_k$ 的那些）归并在一起）。

**e)** 由 $d$ 推出：当 $f$ 连续时，$f'$ 上半连续且 $f' = \tilde{f}$ 。（如果 $\mathfrak{U}$ 是 $\mathbf{X}$ 上一个比某点 $x \in \mathbf{X}$ 的邻域滤子更细的超滤子，且若 $f'(y) \geqslant r$ 对所有这样的点 $y$ 成立：这些点属于 $\mathfrak{U}$ 中的某个集合，那么证明 $f'(x) \geqslant r - 2\varepsilon$ ，办法是让一个族 $\mu_y \in \mathcal{M}_y$ 对应于每个 $y$ （该族满足条件 $d$ ) ），然后沿 $\mathfrak{U}$ 取极限。）

## 解答

---
