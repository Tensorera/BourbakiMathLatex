## 题面

在空间 $\mathbf{R}^n$ 中，设 $(\mathrm{K}_{\alpha})$ 是一族紧集，其个数 $\geqslant n + 1$ ，且其中没有一个含于一个仿射超平面。假设对仿射自同构的每一族 $(u_{\alpha})$ （$\mathbf{R}^n$ 的仿射自同构），如果任何 $n + 1$ 个集合 $u_{\alpha}(\mathrm{K}_{\alpha})$ 有公共点，那么所有 $u_{\alpha}(\mathrm{K}_{\alpha})$ 有公共点。证明：在这些条件下诸 $\mathbf{K}_{\alpha}$ 是凸的。（反之，设存在 $n + 1$ 个点 $x_1, \ldots, x_{n+1}$ 属于同一集合 $\mathbf{K}_{\alpha}$ ，且存在一点 $x_0$ 属于诸 $x_i$ ( $i \geqslant 1$ )所成之集的凸包，但不属于 $\mathbf{K}_{\alpha}$ 。注意对每个指标 $i \geqslant 1$ ，存在一个仿射自同构 $u_i$ （$\mathbf{R}^n$ 的）与一个指标 $\alpha_i$ ，使得 $x_0$ 与诸 $x_j$ （指标 $j \neq i$ 的那些）都是 $u_i(\mathrm{K}_{\alpha_i})$ 的极点，并证明这 $n + 2$ 个集合 $\mathbf{K}_{\alpha}$ 与 $u_i(\mathrm{K}_{\alpha_i})$ 没有公共点。）

## 解答

原书 II.90 页同样写成「至少 $n+1$ 个」。若恰有 $n+1$ 个，条件是同一断言蕴含自身，因而不能推出凸性。例如 $n\ge1$ 时，可令每个 $K_\alpha$ 都为一个 $n$ 维单形的顶点集。正确的下限为 $n+2$，如下证明。

若某个 $K=K_\alpha$ 不凸，由闭性与满维性，$\operatorname{int}(\operatorname{conv}K)\setminus K$ 非空且在 $\mathbf R^n$ 中开。取此开集中的一点，先用有限多个 $K$ 中点的凸包将其包在内部。为此可在 $\operatorname{conv}K$ 中取包住该点的小单形，再把每个顶点写成 $K$ 中点的有限凸组合。用所得有限点中的点对其凸包作单形剖分，再略移所选的点以避开低维单形，可得 $x_0\notin K$ 严格处于单形 $[x_1,\ldots,x_{n+1}]$ 内，其中各 $x_j\in K$。写
$$
x_0=\sum_{j=1}^{n+1} \lambda_j x_j,\qquad \lambda_j>0,\quad \sum_j\lambda_j=1.
$$

另外取 $n+1$ 个不同的集合 $K_i$，$1\le i\le n+1$。在 $\operatorname{conv}K_i$ 中取一个暴露点 $q_i$，它属于 $K_i$，因为暴露它的线性泛函在紧集 $K_i$ 上达到同一极值。选 $K_i$ 中另外 $n$ 点与 $q_i$ 仿射独立。存在仿射自同构 $u_i$，把 $q_i$ 映到 $x_0$，把另 $n$ 点分别映到 $x_j$（$j\ne i$）。于是 $u_i(K_i)$ 落在 $x_0$ 处的一个支撑闭半空间中，写作 $\ell_i(x-x_0)\ge0$，且 $\ell_i(x_j-x_0)>0$ 对 $j\ne i$ 成立。

这 $n+1$ 个半空间的交只有 $x_0$。令 $v_j=x_j-x_0$；对任一非零方向 $v=\sum_j c_jv_j$，减去关系 $\sum_j\lambda_jv_j=0$ 的倍数，使系数全都非正而其中第 $i$ 个为零，具体取相减倍数为 $\max_j c_j/\lambda_j$。因 $v\ne0$，至少一个系数严格负，故 $\ell_i(v)<0$。因此 $K$ 和这 $n+1$ 个像无共同点。去掉 $K$ 时交集含 $x_0$；去掉 $u_i(K_i)$ 时交集含 $x_i$。若另有集合，用仿射自同构使每个额外集合均包含 $x_1,\ldots,x_{n+1}$，其满维性保证能做到。含任一额外集合的 $n+1$ 个集合至多使用 $n$ 个原集合，故必漏掉某个 $u_i(K_i)$，于是仍有公共点 $x_i$。得到与假设冲突的仿射像族。

---
