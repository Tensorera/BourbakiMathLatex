## 题面

\* 设 $(r_n)_{n \geqslant 1}$ 是区间 $\mathbf{I} = [\mathbf{o}, \mathbf{i}]$ （属于 $\mathbf{R}$ ）中互异有理数按某个次序排成的序列。用归纳法定义闭区间序列 $\mathbf{I}_n \subset \mathbf{I}$ 如下：$\mathbf{I}_n$ 以点 $r_{k_n}$ （其下标是不含于 $\bigcup_{p < n} \mathbf{I}_p$ 的最小下标）为其中点；它的长度 $\leqslant \mathbf{i}/4^n$ ，且它与任何区间 $\mathbf{I}_p$ （ $p < n$ ）都不相交；于是 $(\mathbf{I}_n)$ 是两两不相交的闭区间序列。在乘积空间 $\mathbf{I} \times \mathbf{R}$ 上如下定义连续实值函数 $u$ ：对每个整数 $n \geqslant \mathbf{i}$ ，函数 $x \to u(x, n)$ 等于 $\mathbf{i}$ （在 $\mathbf{I}_n$ 的一个内点处），等于 $\mathbf{o}$ （在 $\mathbf{I}_n$ 的外部），且取值于 $[\mathbf{o}, \mathbf{i}]$ 中；另一方面，对每个 $x \in \mathbf{I}$ ，函数 $y \to u(x, y)$ 在每个区间 $[n, n + \mathbf{i}]$ 上是仿射线性的。证明 $u$ 在 $\mathbf{I} \times \mathbf{R}$ 中不能用形如 $v(x)w(y)$ 的函数的线性组合一致逼近，其中 $v$ 在 $\mathbf{I}$ 上连续，而 $w$ 在 $\mathbf{R}$ 上连续且有界。[在空间 $\mathcal{C}^\infty(\mathbf{R}; \mathbf{R})$ （由 $\mathbf{R}$ 上的连续有界实值函数组成）中，考察部分映射 $y \to u(x, y)$ （当 $x$ 跑遍 $\mathbf{I}$ 时）所成之集；证明在这些函数中存在无限序列 $(u_n)$ ，使得 $||u_n|| = \mathbf{I}$ 且 $||u_m - u_n|| = \mathbf{I}$ （只要 $m \neq n$ ）。由此推出：不存在任何有限维向量子空间 $\mathbf{E}$ （ $\mathcal{C}^\infty(\mathbf{R}; \mathbf{R})$ 的），使得每个 $u_n$ 到 $\mathbf{E}$ 的距离 $\leqslant 1/4$ ；否则将存在点的序列 $(v_n)$ （ $\mathbf{E}$ 中的），使得 $||v_n|| = 2$ 且 $||v_n - v_m|| \geqslant 1/2$ （只要 $m \neq n$ ），这与 $\mathcal{C}^\infty(\mathbf{R}; \mathbf{R})$ 的每个有限维子空间都是局部紧的这一事实相矛盾。] *

## 解答

若有理枚举包含端点 \(0,1\)，它们不能作包含在 \([0,1]\) 内的正长区间中点。实际构造可只枚举内部有理数或跳过这两个端点。每一步前面有限个区间总长小于 \(1\)，且其并闭，剩余的相对开集含内部有理数，故可取尚未使用的最早者为中点，并取充分短的区间与前面各区间不交。可在每个 \(I_n\) 取一个连续三角形峰值作 \(u(\cdot,n)\)，并在相邻两个整高度之间线性插值，低于首高度可连续接到零，得到题述连续 \(u\)。

令 \(x_n\in\operatorname{int}I_n\) 是该峰值处，记 \(v_n=u(x_n,\cdot)\)。有 \(v_n(n)=1\)，而由不交性 \(v_m(n)=0\) 对 \(m\ne n\)。函数全取值于 \([0,1]\)，故 \(\|v_n\|_\infty=1\)，且 \(\|v_n-v_m\|_\infty=1\) 对 \(m\ne n\)。

若某个有限维子空间 \(E\subset C_b(\mathbf R;\mathbf R)\) 使所有 \(v_n\) 到 \(E\) 的距离不超过 \(1/4\)，可选 \(w_n\in E\) 满足 \(\|v_n-w_n\|_\infty<1/3\)。则 \(w_n\) 范数都小于 \(4/3\)，且两两距离大于 \(1/3\)，与有限维空间的有界集全有界矛盾。任一有限和 \(\sum_i a_i(x)b_i(y)\) 的所有竖截面都落在由 \(b_i\) 张成的有限维子空间。若该和一致逼近 \(u\) 到误差 \(1/4\) 内，便违反上述结论，故所需一致逼近不存在。

---
