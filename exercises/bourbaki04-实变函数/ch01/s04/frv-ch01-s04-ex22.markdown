## 题面

设 $f_{1}, \ldots, f_{n}$ 是紧区间 $I \subset \mathbf{R}$ 上的连续凸函数；假设对一切 $x \in I$ 有 $\sup(f_{j}(x)) \geqslant 0$。证明存在 $n$ 个数 $\alpha_{j} \geqslant 0$，使得 $\sum_{j=1}^{n} \alpha_{j} = 1$，并且 $\sum_{j=1}^{n} \alpha_{j} f_{j}(x) \geqslant 0$ 在 $I$ 上成立。（先处理 $n = 2$ 的情形，考虑一个

点 $x_{0}$（上包络 $\sup(f_{1}, f_{2})$ 在其处达到其极小值）；当 $x_{0}$ 是 I 的内点时，确定 $\alpha_{1}$，使 $\alpha_{1}f_{1} + (1 - \alpha_{1})f_{2}$ 的左导数在 $x_{0}$ 处为零。通过对 n 的归纳过渡到一般情形；对 $f_{1}, \ldots, f_{n-1}$ 在使 $f_{n}(x) \leqslant 0$ 的紧区间上的限制使用归纳假设。

## 解答

在 $\mathbf R^n$ 中令
$$
C=\{y:\text{存在 }x\in I,\ y_j\ge f_j(x)\quad(1\le j\le n)\}.
$$
各 $f_j$ 凸使 $C$ 凸（对见证 $x$ 取相同的凸组合）；它闭，因为沿收敛的 $y$ 的见证可在紧区间中取收敛子列，利用 $f_j$ 连续。题设恰使 $C$ 与严格负正交象限不交。以超平面分离这两个凸集，其中负象限开。取定向的非零线性型 $\ell(y)=\sum_j\alpha_j y_j$，使 $\inf_C\ell\ge\sup_{y_j<0}\ell$。因 $C$ 向各正坐标方向无界，这要求所有 $\alpha_j\ge0$；此时右边上确界为零。将 $\alpha_j$ 除以正的总和，代入 $y=(f_1(x),\ldots,f_n(x))\in C$，即得结论。

---
