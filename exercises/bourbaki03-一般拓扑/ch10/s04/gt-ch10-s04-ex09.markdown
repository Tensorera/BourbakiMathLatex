## 题面

\* 设 $(r_n)_{n \geqslant 1}$ 是区间 $\mathbf{I} = [\mathbf{o}, \mathbf{i}]$ （属于 $\mathbf{R}$ ）中互异有理数按某个次序排成的序列。用归纳法定义闭区间序列 $\mathbf{I}_n \subset \mathbf{I}$ 如下：$\mathbf{I}_n$ 以点 $r_{k_n}$ （其下标是不含于 $\bigcup_{p < n} \mathbf{I}_p$ 的最小下标）为其中点；它的长度 $\leqslant \mathbf{i}/4^n$ ，且它与任何区间 $\mathbf{I}_p$ （ $p < n$ ）都不相交；于是 $(\mathbf{I}_n)$ 是两两不相交的闭区间序列。在乘积空间 $\mathbf{I} \times \mathbf{R}$ 上如下定义连续实值函数 $u$ ：对每个整数 $n \geqslant \mathbf{i}$ ，函数 $x \to u(x, n)$ 等于 $\mathbf{i}$ （在 $\mathbf{I}_n$ 的一个内点处），等于 $\mathbf{o}$ （在 $\mathbf{I}_n$ 的外部），且取值于 $[\mathbf{o}, \mathbf{i}]$ 中；另一方面，对每个 $x \in \mathbf{I}$ ，函数 $y \to u(x, y)$ 在每个区间 $[n, n + \mathbf{i}]$ 上是仿射线性的。证明 $u$ 在 $\mathbf{I} \times \mathbf{R}$ 中不能用形如 $v(x)w(y)$ 的函数的线性组合一致逼近，其中 $v$ 在 $\mathbf{I}$ 上连续，而 $w$ 在 $\mathbf{R}$ 上连续且有界。[在空间 $\mathcal{C}^\infty(\mathbf{R}; \mathbf{R})$ （由 $\mathbf{R}$ 上的连续有界实值函数组成）中，考察部分映射 $y \to u(x, y)$ （当 $x$ 跑遍 $\mathbf{I}$ 时）所成之集；证明在这些函数中存在无限序列 $(u_n)$ ，使得 $||u_n|| = \mathbf{I}$ 且 $||u_m - u_n|| = \mathbf{I}$ （只要 $m \neq n$ ）。由此推出：不存在任何有限维向量子空间 $\mathbf{E}$ （ $\mathcal{C}^\infty(\mathbf{R}; \mathbf{R})$ 的），使得每个 $u_n$ 到 $\mathbf{E}$ 的距离 $\leqslant 1/4$ ；否则将存在点的序列 $(v_n)$ （ $\mathbf{E}$ 中的），使得 $||v_n|| = 2$ 且 $||v_n - v_m|| \geqslant 1/2$ （只要 $m \neq n$ ），这与 $\mathcal{C}^\infty(\mathbf{R}; \mathbf{R})$ 的每个有限维子空间都是局部紧的这一事实相矛盾。] *

## 解答

---
